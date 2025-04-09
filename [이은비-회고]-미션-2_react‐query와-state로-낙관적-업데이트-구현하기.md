[📌 PR 링크](https://github.com/Frontend-Deepdive/React-Opimistic-Update/pull/2)

## ✨ 들어가며
이번 미션의 주제는 '낙관적 업데이트' 입니다. <br/>

### 💡 낙관적 업데이트
API요청 등 비동기 작업을 처리하는 과정에서 시간이 오래 걸릴 경우, 사용자에게 결과 화면을 전달하는데 오랜 시간이 걸리게 되는데요, 이때 UI결과값을 반영해 미리 보여주는 것을 **낙관적 업데이트**라 부릅니다 <br/>
즉, 서버로 보낸 요청이 정상적일 것이라고 예상하고 클라이언트에서 요청에 대한 응답이 오기전에 클라이언트의 데이트를 미리 변경시키는 작업이라고 할 수 있죠 <br/>

- 기존에는 `react-query`의 `onMutate`와 `onError`를 조합해 구현하였지만
- React19에서 새롭게 `useOptimistic` hook이 등장하며 이를 대체하였습니다
	- 이 훅은 비동기 작업이 진행 중일 때 다른 상태를 보여줄 수 있게 해주며 error시 원래 적용 전 화면으로 전환됩니다

### 🎯 미션 목표
이번 실습의 핵심은 API 호출의 지연 상황을 낙관적 UI로 처리하는 것입니다.<br/>
간단한 서버를 구축해 Notion의 데이터베이스를 연동하고, 클라이언트에서 데이터를 조회 및 업데이트하는 구조로 구현했습니다. 특히, 사용자가 '좋아요' 버튼을 누르면 즉시 UI에 반영되도록 하여 데이터 패칭, 상태 동기화, 사용자 경험까지 고려한 낙관적 UI를 적용하는 것이 주요 목표였습니다.

## 🔧 1. Notion API연동을 위한 서버 구축
<img width="650" alt="image" src="https://github.com/user-attachments/assets/3bbdfb0a-0ae0-4047-b5b9-09b2352ac0f4" />

처음엔 클라이언트에서 직접 Notion API를 호출하려 했지만,<br/>
보안 이슈(API 키 노출), CORS 문제로 인해 Node.js 기반 백엔드 서버를 구성했습니다.

### 🏗️ 서버 구조
- GET /api/notion: Notion DB 데이터를 조회
- POST /api/notion/like/:id: 특정 페이지의 좋아요 수 증가
Notion의 구조상, DB의 각 row는 page로 불리며, 특정 속성(예: likes) 값을 업데이트하려면 페이지 ID와 함께 수정값을 전달해야 합니다.

### 🛑 트러블 슈팅 : CORS 이슈와 PUT → POST 방식 변경
원래는 PUT 요청으로 좋아요 수를 수정하려 했지만, 브라우저의 CORS 프리플라이트 요청(OPTIONS) 처리 문제로 인해 오류가 발생했습니다.<br/>
서버에 OPTIONS 요청을 허용하는 코드를 추가했음에도 문제가 완전히 해결되지 않았습니다.<br/>

결국, 프리플라이트 없이 작동하는 POST 방식으로 전환해 문제를 우회했습니다. REST 원칙에는 다소 어긋날 수 있으나, 실용성과 안정성을 우선시한 결정이었습니다.<br/>

# ⚛️ 2. FE구현과 Optimistic UI적용
프론트엔드는 React + TypeScript + Vite 기반으로 개발했습니다. <br/>
Notion 데이터를 리스트로 출력하고, 각 항목에 좋아요 버튼을 추가해 즉각적인 UI 반응을 목표로 했습니다.

### 🧪 초기 구현

- react-query를 이용해 데이터 조회 및 좋아요 요청 처리
- 요청 후 invalidateQueries로 전체 데이터를 다시 불러옴
하지만 이 방식은 요청 응답 전까지 UI에 변화가 없어 UX가 떨어졌고, 특히 네트워크가 느릴 경우 사용자는 "버튼이 안 먹히는 것 같은" 경험을 하게 됩니다.

### ⚡ Optimistic UI 적용

초기에는 React 19의 useOptimistic 훅을 적용해봤습니다. 코드가 간결하고 선언적이라 매력적이었지만,<br/>

- 상태가 제대로 동기화되지 않거나
- 이벤트 핸들러 내에서 원하는 대로 동작하지 않거나
- 서버 응답 이후 상태 갱신과 충돌하는 문제
등으로 인해 실제 프로젝트에서는 적용이 어려웠습니다.<br/>

결국, 더 제어가 쉬운 react-query의 useMutation 방식으로 회귀했습니다:
```ts
onMutate: ({ id, currentLikes }) => {
  const prevLikes = optimisticLikes[id] ?? currentLikes;
  setOptimisticLikes((prev) => ({ ...prev, [id]: prevLikes + 1 }));
  setPendingLikeIds((prev) => new Set(prev).add(id));
  return { prevLikes };
}
```
동작 흐름은 다음과 같습니다:

1.  **onMutate**  단계에서 좋아요 수를 미리 증가시켜 UI에 즉시 반영
    
2.  서버 요청이 성공하든 실패하든  **onSettled**  단계에서 상태 정리
    
3.  실패 시에는  **onError**에서 이전 값으로 롤백
    

결과적으로  `invalidateQueries`  없이도 성능과 UX를 모두 챙길 수 있었고, 실제 사용자 경험도 훨씬 자연스럽고 빠르게 느껴졌습니다.<br/>

### 🛠 트러블슈팅:  `invalidateQueries`와 낙관적 UI의 충돌

초기에는 좋아요 요청 후에도  `invalidateQueries`를 사용해 전체 데이터를 다시 불러오는 방식으로 구현했습니다. <br/>
하지만 이 과정에서 낙관적으로 증가시킨 좋아요 수가 잠깐  **원래 상태로 돌아갔다가 다시 반영되는 깜빡임 현상**이 발생했습니다. <br/>

예를 들어, 사용자가 좋아요를 눌렀을 때 UI에서는 수치가 1 증가하지만, 직후  `invalidateQueries`로 다시 불러온 서버의 이전 상태(좋아요 반영 전 데이터)가 화면에 덮이면서 일시적으로 좋아요 수가 줄어드는 문제가 있었습니다. 이후 최종적으로는 서버의 응답이 반영되어 다시 증가하지만, 사용자 입장에서는  **버튼을 눌러도 반응이 없는 듯한 어색한 UX**가 발생했습니다.

#### ✅ 해결 방법
- invalidateQueries를 제거
- 낙관적 UI 상태를 직접 관리
- useMutation의 onSettled에서 서버 응답 기반 상태 동기화

```ts
onMutate: ({ id, currentLikes }) => {
  const prevLikes = optimisticLikes[id] ?? currentLikes;
  setOptimisticLikes((prev) => ({ ...prev, [id]: prevLikes + 1 }));
  setPendingLikeIds((prev) => new Set(prev).add(id));
  return { prevLikes };
},
onError: (err, { id }, context) => {
  if (context?.prevLikes !== undefined) {
    setOptimisticLikes((prev) => ({ ...prev, [id]: context.prevLikes }));
  }
},
onSettled: (_, __, { id }) => {
  setPendingLikeIds((prev) => {
    const next = new Set(prev);
    next.delete(id);
    return next;
  });
},
```

이 방식은 데이터의 일관성을 유지하면서도, UI는 서버 요청과 관계없이  **즉시 반응하는 듯한 자연스러운 흐름**을 제공할 수 있었습니다. 결과적으로 사용자 경험은 훨씬 매끄러워졌고, 낙관적 UI의 장점을 극대화할 수 있었습니다.

# 📝 마무리하며
이번 프로젝트는 단순히 Notion API를 연동하는 것을 넘어, 데이터를 어떻게 다루고 사용자에게 빠르고 자연스러운 경험을 제공할 수 있을지 고민해볼 수 있는 좋은 기회였습니다.  
처음에는 클라이언트 단에서 바로 데이터를 불러오고 처리하려 했지만, 보안 이슈와 API 제한, CORS 문제 등을 겪으면서 백엔드 서버를 직접 구축하게 되었고, 덕분에 전체 흐름을 제어할 수 있는 경험을 쌓을 수 있었습니다.

또한 낙관적 UI 처리를 위해  `useOptimistic`을 사용해보려는 시도는 비록 그대로 적용되진 않았지만, 대체 가능한 방법을 고민하고  `react-query`로 유연하게 전환하는 과정을 통해  **새로운 기술을 무조건 도입하는 것보다, 안정성과 실용성을 바탕으로 상황에 맞는 기술을 선택하는 것이 더 현명할 수 있다는 점**을 배울 수 있었습니다.