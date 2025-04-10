## 1. 들어가며

안녕하세요. 이번 글에서는 React Tanstack Query를 사용하여, 낙관적 업데이트(Opimistic Update)를 구현하는 방법에 대해서 알아보겠습니다.

---

## 낙관적 업데이트란?

먼저, 낙관적 업데이트(Optimistic Update)가 무엇인지 알아보겠습니다. 낙관적 업데이트는 사용자가 요청을 보내기 전에, 사용자의 요청이 성공할 것이라고 가정하고, UI를 업데이트하는 방식입니다. 이 방법은 사용자가 요청을 보내고, 응답을 받을 때까지 기다릴 필요 없이 빠른 피드백을 제공하기 때문에 더욱 원활한 사용자 경험을 제공합니다. 예를 들어, 사용자가 좋아요 토글 버튼을 클릭하면, 즉시 좋아요 여부와 좋아요 수를 업데이트합니다. 이후에 서버의 응답을 받으면, 다시 한번 업데이트를 해줍니다.

## 2. 설계

구현에 앞서 설계를 해보겠습니다. 저는 React와 @tanstack/react-query를 활용하여 카드에 대한 좋아요 기능을 개발하려고 합니다. 이 기능을 구현하기 위해 useCardLikeManager라는 커스텀 hook을 만들어, 사용자가 좋아요를 토글하는 기능을 구현할 것입니다.

이제 useCardLikeManager에서 좋아요 토글 기능이 어떻게 동작하는지, 그 과정을 순서대로 살펴보겠습니다.

1. 사용자가 좋아요 토글 버튼을 클릭하면 toggleLike 함수가 호출한다.

- 현재 좋아요 여부에 따라서, like 또는 unlike mutation을 호출한다.

2. mutation이 시작되기 전에 아래의 작업을 수행한다.

- queryKey를 통해, 카드 상세 정보를 요청하는 쿼리의 실행을 취소한다.
- 좋아요 여부와 좋아요 개수를 업데이트한다.
- 예외가 발생하는 상황을 대비해서 카드 상세 정보 쿼리에 대한 값을 저장한다.

3. (mutation이 실패할 시)

- 2번에서 저장한 카드 상세 정보 쿼리 값을 복구한다.
- 좋아요 여부와 좋아요 수를 복구한다.

4. mutation이 완료될 시 (성공,실패 모두)

- 카드 상세 정보 쿼리를 무효화해서 다시 요청한다.

---

## 3. 구현

위의 설계를 바탕으로, useCardLikeManager의 기본 틀을 구현해보겠습니다.

좋아요 여부와 좋아요 수를 응답이 오기 전에 변경해야하므로, queryClient.setQueryData를 통해 카드 상세 정보에 대한 정보를 변경할 수도 있고, useState에 저장할 수 있습니다. 저는 useState를 사용하여, 좋아요 여부와 좋아요 수를 저장하겠습니다.

```tsx
interface UseCardLikeManagerProps {
  cardId: number;
  initialIsLiked: boolean;
  initialLikeCount: number;
}

const useCardLikeManager = ({
  cardId,
  initialIsLiked,
  initialLikeCount,
}: UseCardLikeManagerProps) => {
  const queryClient = useQueryClient();

  const [isLiked, setIsLiked] = useState<boolean>(initialIsLiked);
  const [likeCount, setLikeCount] = useState<number>(initialLikeCount);
};

export default useCardLikeManager;
```

다음으로, 좋아요 토글 기능에 대한 뼈대를 만들어보겠습니다. 좋아요와 좋아요 취소같은 경우 중복되는 코드가 많기 때문에 useLikeMutation이라는 커스텀 hook을 만들어서 코드 중복을 줄였습니다. 이 커스텀 hook은 mutation 함수와 좋아요 여부를 받아서, 해당 mutation 함수를 호출하는 useMutation을 반환합니다.

toggleLike 메서드에서는 좋아요 여부에 따라서 like 또는 unlike mutation을 호출합니다.

```tsx
interface UseCardLikeManagerProps {
  cardId: number;
  initialIsLiked: boolean;
  initialLikeCount: number;
}
const useCardLikeManager = ({
  cardId,
  initialIsLiked,
  initialLikeCount,
}: UseCardLikeManagerProps) => {
  const queryClient = useQueryClient();

  const [isLiked, setIsLiked] = useState<boolean>(initialIsLiked);
  const [likeCount, setLikeCount] = useState<number>(initialLikeCount);

  const useLikeMutation = (
    mutationFunction: (cardId: number) => Promise<void>,
    isLikeAction: boolean
  ) => {
    return useMutation({
      mutationFn: mutationFunction,
      // onMutate, onError, onSettled 구현
    });
  };

  const { mutate: like } = useLikeMutation(CardAPI.like, true);
  const { mutate: unlike } = useLikeMutation(CardAPI.unlike, false);

  const toggleLike = () => {
    if (isLiked) {
      unlike(cardId);
      return;
    }

    like(cardId);
  };

  return {
    isLiked,
    likeCount,
    toggleLike,
  };
};

export default useCardLikeManager;
```

이제 useLikeMutation에서 낙관적 업데이트를 구현해보겠습니다. 위의 코드에서 useLikeMutation의 onMutate, onError, onSettled만 추가되었습니다. 전체 코드를 한 번 보시고, onMutate, onError, onSettled 각각에 대해서 설명을 보시면 좋을 것 같습니다.

```tsx
interface UseCardLikeManagerProps {
  cardId: number;
  initialIsLiked: boolean;
  initialLikeCount: number;
}
const useCardLikeManager = ({
  cardId,
  initialIsLiked,
  initialLikeCount,
}: UseCardLikeManagerProps) => {
  const queryClient = useQueryClient();
  const [isLiked, setIsLiked] = useState<boolean>(initialIsLiked);
  const [likeCount, setLikeCount] = useState<number>(initialLikeCount);
  const useLikeMutation = (
    mutationFunction: (cardId: number) => Promise<void>,
    isLikeAction: boolean
  ) => {
    return useMutation({
      mutationFn: mutationFunction,
      onMutate: async () => {
        await queryClient.cancelQueries({
          queryKey: useGetCardDetail.getKey(cardId),
        });
        setIsLiked(isLikeAction);
        setLikeCount((prevCount) => prevCount + (isLikeAction ? 1 : -1));
        const previousData = queryClient.getQueryData<CardDetailResponse>(
          useGetCardDetail.getKey(cardId)
        );
        return { previousData };
      },
      onError: (_error, _variables, context) => {
        if (context) {
          queryClient.setQueryData(useGetCardDetail.getKey(cardId), context.previousData);
        }
        setIsLiked(!isLikeAction);
        setLikeCount((prevCount) => prevCount - (isLikeAction ? 1 : -1));
      },
      onSettled: () => {
        queryClient.invalidateQueries({
          queryKey: useGetCardDetail.getKey(cardId),
          refetchType: "all",
        });
      },
    });
  };

  const { mutate: like } = useLikeMutation(CardAPI.like, true);
  const { mutate: unlike } = useLikeMutation(CardAPI.unlike, false);
  const toggleLike = () => {
    if (isLiked) {
      unlike(cardId);
      return;
    }
    like(cardId);
  };
  return {
    isLiked,
    likeCount,
    toggleLike,
  };
};
export default useCardLikeManager;
```

## onMutate 구현

onMutate는 mutation이 시작되기 전에 호출되는 함수입니다. 먼저, queryClient.cancelQueries를 통해 이전에 요청된 카드 상세 정보 쿼리를 취소합니다. tanstack query 공식문서에서 설명하듯이, cancelQueries는 낙관적 업데이트를 구현할 때 유용합니다.

만약 cancelQueries를 사용하지 않는다면, 사용자가 좋아요 토글 버튼을 클릭했을 때 낙관적 업데이트에 의해 좋아요 여부와 좋아요 수가 즉시 변경되지만, 동시에 카드 상세 정보 쿼리가 refetch되고 있는 상황이라면, 서버에서 가져온 데이터가 적용되어 이전 상태의 값이 다시 보일 수 있습니다. 이로 인해 사용자가 기대한 UI 상태와 다르게 보일 수 있습니다.

이러한 문제를 방지하기 위해 cancelQueries를 사용하여 쿼리 키를 통해 이전 쿼리를 취소함으로써 해결할 수 있습니다. 사용자가 좋아요 버튼을 클릭하면 onMutate에서 cancelQueries를 호출하여 이전에 요청된 카드 상세 정보 쿼리를 취소합니다. 이렇게 하면 데이터가 이전 상태로 돌아가는 것을 방지하고, 사용자가 기대하는 UI 상태를 유지할 수 있습니다.

- 참고로, queryClient.cancelQueries는 실제 네트워크 요청을 취소하는 것이 아닙니다.

그 다음으로, 좋아요 여부와 좋아요 수를 업데이트합니다. 아직 요청이 가지 않았지만 낙관적으로 성공할 것이라 보고 좋아요 여부와 좋아요 수를 업데이트하는 부분입니다.

마지막으로, 예외 상황에 대비해서 카드 상세 정보에 대한 이전 값을 가져와 return { previousData }를 통해 context에 저장합니다.

useGetCardDetail.getKey(cardId)는 카드 상세 정보를 가져오는 쿼리의 queryKey를 반환하는 함수입니다.
개인적으로, tanstack query를 사용하는 커스텀 hook을 만들고, queryKey를 저장하는 방식을 선호합니다.

```tsx
return useMutation({
  mutationFn: mutationFunction,
  onMutate: async () => {
    await queryClient.cancelQueries({
      queryKey: useGetCardDetail.getKey(cardId),
    });

    setIsLiked(isLikeAction);
    setLikeCount((prevCount) => prevCount + (isLikeAction ? 1 : -1));

    const previousData = queryClient.getQueryData<CardDetailResponse>(
      useGetCardDetail.getKey(cardId) // 개인적으로 사용하는 queryKey 저장 방식
    );

    return { previousData };
  },
  // 이하 생략
});
```

## onError 구현

onError는 mutation이 실패했을 때 호출되는 함수입니다. mutation이 실패했을 때, 이전에 저장한 카드 상세 정보 쿼리 값을 복구하고, 좋아요 여부와 좋아요 개수를 복구하는 부분입니다.

```tsx
return useMutation({
  mutationFn: mutationFunction,
  onMutate: async () => {
    // 생략
  },
  onError: (_error, _variables, context) => {
    if (context) {
      queryClient.setQueryData(useGetCardDetail.getKey(cardId), context.previousData);
    }

    setIsLiked(!isLikeAction);
    setLikeCount((prevCount) => prevCount - (isLikeAction ? 1 : -1));
  },
  // 이하 생략
});
```

## onSettled 구현

onSettled는 mutation이 완료되었을 때 호출되는 함수입니다. 성공, 실패 모두 호출됩니다. mutation이 완료되면, invalidateQueries를 통해 캐시된 카드 상세 정보 쿼리를 무효화하고, refetchType을 'all'로 설정하여 새로운 데이터를 요청합니다.

```tsx
return useMutation({
  mutationFn: mutationFunction,
  onMutate: async () => {
    // 생략
  },
  onError: (_error, _variables, context) => {
    // 생략
  },
  onSettled: () => {
    queryClient.invalidateQueries({
      queryKey: useGetCardDetail.getKey(cardId),
      refetchType: "all",
    });
  },
});
```

## 구현된 결과

이제 useCardLikeManager 사용하여, 낙관적 업데이트가 구현된 좋아요 토글 기능을 사용할 수 있습니다. 아래의 코드는 useCardLikeManager를 사용한 예시입니다.

```tsx
const CardDetailPage = ({ cardId }: CardDetailPageProps) => {
  const { data } = useGetCardDetail(cardId);

  const { isLiked, likeCount, toggleLike } = useCardLikeManager({
    cardId,
    initialIsLiked: data.isLiked,
    initialLikeCount: data.likeCount,
  });

  return (
    <button onClick={toggleLike}>
      {isLiked ? "좋아요 취소" : "좋아요"}
      {likeCount}
    </button>
  );
};

export default CardDetailPage;
```

---

## 8. 고려해볼 점  
낙관적 업데이트가 적용되었지만 사용자가 좋아요 토글 버튼을 여러 번 클릭할 경우, 캐시된 카드 상세 정보 쿼리를 여러 번 무효화하고, 새로운 데이터를 요청하게 됩니다. 그럴 경우 좋아요 요청만큼 쿼리가 쌓이는 문제가 생깁니다. 이러한 문제를 debounce를 사용하여 해결할 수 있습니다.
또한, 좋아요 요청을 여러 번 보내는 것도 문제가 있지 않을까라고 생각할 수 있습니다. 실제 네트워크 요청을 취소하기 위해서는 AbortController를 사용할 수 있습니다. 요청에 singal을 전달하고, 요청을 취소할 때 singal.abort()를 호출하여, 실제 네트워크 요청을 취소할 수 있습니다.

---  

## 9. 마치며  
이번 글에서는 낙관적 업데이트를 사용하여 좋아요 기능에서 사용자 경험을 향상시키는 방법을 알아보았습니다. 읽어주셔서 감사합니다.