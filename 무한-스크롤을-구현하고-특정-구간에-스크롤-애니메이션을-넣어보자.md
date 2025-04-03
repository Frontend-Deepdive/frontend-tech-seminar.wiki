## 1. 들어가며  
안녕하세요. 이번 글에서는 1. 스크롤 이벤트(Scroll Event) 2. Intersection Observer API 를 사용하여 웹에서 무한 스크롤을 구현하는 2가지 방식을 알아보고 React의 hook 들을 사용하여, 리렌더링 시 불필요한 API 호출을 방지하는 방법에 대해서도 알아보겠습니다.
또한, framer motion으로 특정 구간에 스크롤 애니메이션을 적용하는 방법을 알아보겠습니다.

---  

## 2. 구현 전 설계  

구현에 앞서 설계를 해보겠습니다. 서버측에서 1페이지 당 데이터를 10개씩 가져오며 추가 데이터 페칭 중에는 로딩중임을 보여주는 기능을 개발하려고 합니다. 
이 기능을 구현하기 위해 아래 순서대로 코드의 흐름이 이어집니다.

1. 사용자가 스크롤할 때마다 지속적으로 위치를 확인
2. 지정한 위치 도달 시 새로운 데이터 요청 

스크롤 이벤트를 감지하여 무한 스크롤을 구현한 코드는 아래와 같습니다.
 ```tsx
const ScrollEventPage = () => {
  const [images, setImages] = useState<ImageResponse[]>([]);
  const [page, setPage] = useState(1);
  const [isFetching, setIsFetching] = useState(false);

  const fetchImages = useCallback(async (currentPage: number) => {
    setIsFetching(true);

    try {
      const newImages = await imageAPI.getImages({ page: currentPage, limit: 10 });
      setImages((prev) => [...prev, ...newImages]);
    } catch (error) {
      console.error("Failed to fetch images:", error);
    } finally {
      setIsFetching(false);
    }
  }, []);

  useEffect(() => {
    fetchImages(page);
  }, [page, fetchImages]);

  const handleScroll = useCallback(() => {
    if (window.innerHeight + window.scrollY >= document.body.offsetHeight - 100 && !isFetching) {
      setPage((prev) => prev + 1);
    }
  }, [isFetching]);

  useEffect(() => {
    window.addEventListener("scroll", handleScroll);
    return () => window.removeEventListener("scroll", handleScroll);
  }, [handleScroll]);

  return (
    <div>
      {images.map((image) => (
        <img
          key={image.id}
          src={image.download_url}
          alt="Fetched content"
          style={{ width: "50%", height: "200px", objectFit: "cover" }}
        />
      ))}
      {isFetching && <p>Loading...</p>}
    </div>
  );
};

export default ScrollEventPage;

```
컴포넌트 마운트 시 fetchImages 를 호출해 데이터를 요청하고 스크롤을 감지하여 페이지 값이 변경되면 새로운 데이터를 호출하는 방식입니다.

스크롤 위치를 확인하는 코드는 아래와 같습니다.
 ```tsx
const handleScroll = useCallback(() => {
  if (window.innerHeight + window.scrollY >= document.body.offsetHeight - 100 && !isFetching) {
    setPage((prev) => prev + 1);
  }
}, [isFetching]);

```
handleScroll 함수는 현재 스크롤 위치(window.scrollY) + 뷰포트 높이(window.innerHeight)가 문서 전체 높이 - 100px (document.body.offsetHeight - 100px)에 도달했는지 확인하고 조건을 만족하면 새로운 데이터를 요청합니다.

---  

## 3. Scroll Event를 사용한 무한 스크롤 한계점  
이렇게 기능 구현을 완료하고 스크롤 이벤트 핸들러에 콘솔 로그를 넣고 확인해보니 아래와 같이 호출이 여러 번 되는 것을 볼 수 있었습니다. 
![image](https://github.com/user-attachments/assets/a90c2e2c-d00d-4d35-8a25-7039089bace5)

조건에 만족할 때만 API 호출이 발생하여 개선의 필요성을 못 느낄 수도 있지만 documentElement.offsetHeight는 reflow가 발생하는 참조이므로 렌더링 성능에 영향을 주므로 개선해야할 부분이라고 생각했습니다.  

---  

## 4. Intersection Observer API
Intersection Observer API는 기본적으로 브라우저 Viewport와 Target으로 설정한 요소의 교차점을 관찰하여 그 Target이 Viewport에 포함되는지 구별하는 기능을 제공합니다. 이를 통해 Target요소가 Viewport에 진입하는 시점만 감지하여 불필요한 이벤트 호출 없이 데이터를 로딩할 수 있다는 장점이 있습니다.
앞서 언급한 스크롤 이벤트 문제를 해결하기 위해 Intersection Observer API를 사용해보았습니다.

먼저, 구현 전 옵션값인 IntersectionObserverInit 인터페이스를 살펴보겠습니다.

```tsx
interface IntersectionObserverInit {
   root?: Element | Document | null;
   rootMargin?: string;
   threshold?: number | number[];
}
```
속성은 root, rootMargin, threshhold 3가지가 있고 각 속성에 대한 설명은 MDN 공식문서를 통해 알아보았습니다.

| 속성 | 설명 |
|------|----------|
| `root` | Target의 가시성을 체크하기 위한 Viewport로 사용되는 요소 상위 요소. 만약 뷰포트를 지정하지 않거나 null 이면 브라우저 Viewport가 기본으로 설정. |
| `rootMargin` | root에 마진값을 주어 범위를 확장 가능. 기본값은 0px 0px 0px 0px이며, 반드시 단위 입력 필요|
| `threshhold` | 콜백이 실행되기 위해 target의 가시성이 얼마나 필요한지 백분율로 표시. 기본값은 배열 [0] 이며, Number 타입의 단일 값으로도 작성 가능|

## 5. Intersection Observer API를 사용한 무한 스크롤 구현 

구현 전 코드의 흐름은 아래와 같습니다.

1. 화면에 마지막 이미지(lastImageRef)가 나타나면 새로운 데이터를 요청
2. API에서 데이터를 가져와 useFetchImages 훅으로 상태 관리
3. IntersectionObserver를 설정하여 마지막 이미지가 화면에 나타나는 순간 데이터를 요청 

아래는 Intersection Observer API 사용하는 부분을 Custom Hook으로 분리한 코드입니다.
```tsx
import { useRef, useEffect, useCallback } from "react";

type IntersectHandler = (entry: IntersectionObserverEntry, observer: IntersectionObserver) => void;

interface IntersectionObserverInit {
  root?: Element | Document | null;
  rootMargin?: string;
  threshold?: number | number[];
}

const useIntersect = (onIntersect: IntersectHandler, options?: IntersectionObserverInit) => {
  const ref = useRef<HTMLImageElement>(null);
  const callback = useCallback(
    (entries: IntersectionObserverEntry[], observer: IntersectionObserver) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) onIntersect(entry, observer);
      });
    },
    [onIntersect]
  );

  useEffect(() => {
    if (!ref.current) return;

    const observer = new IntersectionObserver(callback, options);
    observer.observe(ref.current);

    return () => observer.disconnect();
  }, [ref, options, callback]);

  return ref;
};

export default useIntersect;
```
먼저 관찰할 요소(target 요소)를 저장하기 위한 ref를 선언합니다. 그다음, useCallback을 사용하여 Intersection Observer의 콜백 함수(callback)을 정의합니다.

이 콜백 함수는 entries 배열을 순회하면서, 각 요소의 isIntersecting 값이 true이면 onIntersect(entry, observer)를 실행합니다. 즉, target 요소가 root 영역과 교차하는 순간 onIntersect가 호출됩니다.

그리고 useEffect 콜백에서 IntersectionObserver 객체를 생성하고 observe 호출을 통해 target 요소의 관찰을 시작합니다.
컴포넌트가 언마운트될 때는 cleanup을 통해 disconnect를 호출하여 모든 요소의 관찰을 중지하도록 합니다.

Intersection Observer API를 사용하여 무한 스크롤을 구현한 코드는 아래와 같습니다.
```tsx
import useIntersect from "../hooks/useIntersect";
import ImageCard from "../components/ImageCard";
import useFetchImages from "../hooks/useFetchImages";
import { useCallback } from "react";

const IntersectionPage = () => {
  const { images, isFetching, setPage } = useFetchImages();

  const onIntersect = useCallback(
    (entry: IntersectionObserverEntry) => {
      if (!isFetching && entry.isIntersecting) {
        setPage((prev) => prev + 1);
      }
    },
    [isFetching, setPage]
  );

  const lastImageRef = useIntersect(onIntersect, {
    root: null,
    rootMargin: "0px",
    threshold: 0.3,
  });

  return (
    <div>
      {images.map((image, index) => (
        <ImageCard
          key={`${image.id}-${index}`}
          imageUrl={image.download_url}
          author={image.author}
          ref={index === images.length - 1 ? lastImageRef : null}
        />
      ))}
      {isFetching && <p>Loading...</p>}
    </div>
  );
};

export default IntersectionPage;
```
전체 코드의 동작 방식을 정리하면 아래와 같습니다.
1. useIntersect 훅은 ref를 반환하며, 이 ref는 관찰할 타겟 요소(즉, 리스트의 마지막 이미지)로 사용됨.
2. 해당 요소가 Viewport와 일정 비율(threshold 값) 이상 교차하면, onIntersect 콜백이 실행됨.
3. onIntersect에서 setPage((prev) => prev + 1);이 호출되면서 다음 페이지 데이터를 요청함.

결론적으로 사용자가 스크롤하여 리스트의 마지막 이미지(Target)가 화면(Viewport)에 들어오면 다음 페이지 데이터를 불러오게 됩니다.

위와 같이 구현을 완료하고 콘솔 로그를 넣고 확인해보니 Scroll Event처럼 여러번 불필요한 호출이 일어나는 것이 아니라, 아래와 같이 감지된 시점에만 호출이 일어나는 것을 확인할 수 있습니다.
![image](https://github.com/user-attachments/assets/ca27c955-7a74-4dc8-aa79-3a05e35a05c0)

---  

## 6. 스크롤 애니메이션 구현 전 설계  
제가 구현하고 싶은 스크롤 애니메이션은 카드가 스크롤되며 상단 Viewport 밖으로 벗어나기 전 특정 지점에서 카드의 위치가 천천히 올라가며 점차 투명해져 카드가 사라지는 애니메이션입니다.

구현 전 요구사항을 정의하면 아래와 같습니다.
1. 사용자가 스크롤을 내릴 때 이미지 카드가 점점 투명해지면서 아래로 이동
2. 특정 구간에서만 애니메이션 적용
3. Intersection Observer를 활용한 무한 스크롤 로직과 스크롤 애니메이션이 함께 동작

## 7. 구현을 위해 사용한 framer motion 라이브러리  

framer motion은 초기 상태 값, 목표 상태 값을 선언하여 간단히 애니메이션을 구현 할 수 있는 라이브러리입니다. 사용법이 간단하며 코드가 직관적이고 다양한 기능을 제공하고, 특정 요소를 타켓으로 스크롤을 추적하는 기능을 제공하고 있기때문에 학습해보았습니다.

에니메이션을 구현하기 위해 사용한 기능은 useScroll, useTransform, motion.section 이고 각 기능에대한 설명 및 구현 방법은 공식문서를 통해 알아보았습니다.

`useScroll`
- 페이지 스크롤을 추적하여 4가지 motion value를 반환해주는 훅입니다. 
여기서 motion value란 framer motion에서 애니메이션을 적용하는데 사용하는 값입니다.
```tsx
const {scrollX, scrollY, scrollXProgress, scrollYProgress} = useScroll()
```
- scrollX/Y : px 단위의 절대 스크롤 위치로 wondow.scrollX/Y와 동일한 값입니다.
- scrollXProgress / YProgress : 정의된 offset 사이의 스크롤 위치로 0~1 사이 값을 가집니다.

useScroll를 사용할 때 아무런 옵션도 전달하지 않으면 기본적으로 window에서의 스크롤을 추적합니다.
하지만 저는 특정 구간에서 스크롤을 추적하고 싶기 때문에 추가할 옵션에 대해 알아보겠습니다.
```tsx
  const sectionRef = useRef<HTMLElement>(null);
  const { scrollYProgress } = useScroll({
    target: sectionRef,
    offset: ["start start", "end start"],
  });
```
- container : 스크롤 값이 추적되는 요소입니다. 기본 값은 window이며 스크롤이 발생하는 다른 요소를 ref로 전달할 수 있습니다. 저는 값을 넣지 않았으니 window의 스크롤을 추척합니다.
- target : container 내에서 진행 상황을 추적할 수 있는 요소입니다. 추적하고 싶은 요소를 ref로 전달할 수 있습니다.
- offset : target과 container가 만나는 교차점을 지정합니다. offset은 두개의 교차점을 배열로 전달합니다. offset은 다양하게 적용 가능하기 때문에 공식문서를 읽어보시고 상황에 맞게 적용하시는 것을 추천드립니다.
저는 ImageCard의 상단이 window 상단에 도달한 순간부터 section의 하단이 window 상단의 도달한 지점까지의 값을 원하기 때문에 ["start start","end start"]를 전달했습니다.

그럼 특정 구간에서 애니메이션이 동작하려면 어떻게 해야할까요? 그럴 때 필요한 게 바로 useTransform 입니다.
`useTransform`
- useTransform은 하나 이상의 motion value 값을 입력받고 이를 변환하여 새로운 motion value를 생성하는 훅입니다. 

입력 범위와 출력 범위를 정의하여 입력 값에 매핑된 출력 값을 받아올 수 있습니다. 
useTransform(입력값, 입력범위, 출력범위) 형태로 사용하며, 입력 값이 주어진 범위에 있을 때, 
출력 값으로 변환하는 기능을 합니다. 아래 ImageCard 컴포넌트에 적용한 코드입니다.
```tsx
const opacity = useTransform(scrollYProgress, [0.2, 0.5], [1, 0.5]);
const translateY = useTransform(scrollYProgress, [0.2, 0.5], [0, 180]);
```
opacity는 useScroll을 통해 받아온 scrollYProgress의 값을 기준으로
scrollYProgress = 0 → 요소가 처음 화면에 나타납니다.
scrollYProgress = 1 → 요소가 완전히 화면에서 사라집니다.

입력 값 scrollYProgress가 0.2일 때 opacity = 1
입력 값 scrollYProgress가 0.5일 때 opacity = 0.5

즉, 스크롤 진행도가 20%일 때 투명도는 1이고, 50%일 때 투명도가 0.5로 줄어드는 애니메이션을 적용합니다.
마찬가지로 translateY 도 스크롤 진행도가 20%에서 50% 사이일 때, 요소가 아래로 180px 이동하는 애니메이션이 적용됩니다.

---  

## 8. 고려해볼 점  
저는 스크롤 진행도에 따라 애니메이션을 적용하기 위해 useScroll + useTransform 을 사용하여 입력 값을 매핑하였지만, 특정 요소가 viewport에 진입하는 순간 애니메이션을 실행하고 싶다면,useInVIew 사용을 추천드립니다. 무한 스크롤 구현 시 사용했던 interSerctionObserver처럼 요소가 화면에 보이고 사라질 때를 감지해서 boolean 값을 리턴해주기 때문에 useScroll보다 성능에 유리합니다.

---  

## 9. 마치며  
이번 글에서는 Scroll Event 방식의 한계를 극복하고, Intersection Observer API를 활용하여 무한 스크롤을 구현하는 방법을 알아보았습니다. Framer Motion을 이용해 스크롤 기반 애니메이션을 적용하는 여러 방법도 학습해보며 재밌게 구현해보았습니다. 읽어주셔서 감사합니다.
