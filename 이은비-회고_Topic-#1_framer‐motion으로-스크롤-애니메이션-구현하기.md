[📌PR 링크 - Topic#1 이은비 미션제출](https://github.com/Frontend-Deepdive/react-scroll-animation/pull/1)

## 1. 미션 배경
[이번 주 Topic](https://github.com/Frontend-Deepdive/frontend-tech-seminar/wiki/Topic-#1-React-%EC%8A%A4%ED%81%AC%EB%A1%A4-%EC%95%A0%EB%8B%88%EB%A9%94%EC%9D%B4%EC%85%98-%EA%B5%AC%ED%98%84)은 React에서 다양한 js라이브러리를 사용한 스크롤 애니메이션 구현입니다.<br/>
최근 웹사이트에서 스크롤 애니메이션은 단순한 시각적 효과 이상으로 사용자 경험을 향상시키는 주요 요소입니다.<br/>
UIUX에서 많이 참조하는 [애플 웹페이지](https://www.apple.com/kr/apple-intelligence/) 같은 경우도 스크롤을 내림에 따라 제품이 회전하거나 텍스트가 등장하는 등의 효과로 사용자에게 몰입감을 제공합니다.<br/>
저는 이번 미션에서 가장 대표적으로 사용되는 애니메이션 라이브러리인 framer-motion을 사용해 스크롤 애니메이션을 구현해보며 기존 vanila js와 css만을 사용한 구현방식과 비교해보았습니다.

## 2. 라이브러리 선택 배경
이번 미션에서 애니메이션 구현을 위해 framer-motion, gsap, animejs 같은 다양한 라이브러리를 후보로 고려하였습니다. 이는 아래 Toss 공고에서도 확인할 수 있듯이 UX를 다루는 프론트 직군에서 기술스택으로 많이 올라오는 라이브러리 입니다. <br/>
<img width="589" alt="image" src="https://github.com/user-attachments/assets/1d9d139a-91b2-4196-b919-5c34ffe8835d" /><br/>
이 중 Framer Motion은 <br/>
1. React와의 통합이 용이하다는 점
2. IntersetionObserver을 직접 다루지 않고도 다양한 훅을 통해 스크롤 기반 애니메이션을 구현할 수 있다는 점에서 <br/>

선택해 구현했습니다.

## 3. 프로젝트 구조
```
📂 base-react/  
├── 📄 package.json  
├── 📂 src/  
│   ├── 🎨 App.css  
│   ├── ⚛️ App.tsx  
│   ├── 📂 components/  
│   │   ├── 📂 Box/  
│   │   │   ├── 🎨 Box.css  
│   │   │   ├── ⚛️ Box.tsx  
│   │   ├── 🍽️ FoodItem.tsx  
│   │   ├── 📊 ProgressBar.tsx  
│   │   ├── 🎨 style.css  
├── ⚙️ tsconfig.app.json  
├── ⚙️ tsconfig.node.json  

```
과제는 기본적으로 다음 2가지 기능을 가지고 있습니다
1. Scroll-trigger event로 viewport안에 이미지가 들어왔을 때 pop되는 애니메이션 기능
2. Scroll-linked event로 scroll정도에 따라 상단 ProgressBar의 길이와 색이 변화하는 기능
<br/>
이를 위해 `App.tsx`가 하위 컴포넌트로 1번 기능의 FoodItem리스트, 2번 기능의 ProgressBar를 가지고 있습니다
하나씩 구현 방식을 살펴보겠습니다

## 4. Scroll-trigger 애니메이션
> `framer-motion`의 scroll-trigger animation관련 내용은 다음과 같습니다
> - normal animations that fire when an element enters or leaves the viewport
> - `viewport = {{once : true}}` ⇒ viewport에 들어왔을 때 한번만 실행
> - `viewport={{ root: scrollRef }}` ⇒ 다른 scrollable element와 연동 가능
> - `useInView`
>     - view와 state를 함께쓰는 hook
>     - HTML element를 추적해 viewport 밖에 있다면 `false`, view내로 들어오면 `true` 반환

핵심은 `useInView`훅을 사용해 element가 viewport내에 들어왔는지 탐지하는 기능입니다. <br/>
vanilajs로 처리하면 observer와 같은 복작한 구현을 해야하는데 이를 훅을 불러와 간단히 이용할 수 있습니다

### useInView로 element탐지
```tsx
  const ref = useRef(null);
  const isInView = useInView(ref, { once: true, margin: "-50px" });
...
  return (
    <motion.div
      ref={ref}
      className="emoji"
      style={{ opacity: springOpacity, scale: springScale }}
    >
      {emoji}
    </motion.div>
```
이 `useInView`훅을 사용해서 현재 컴포넌트 즉 화면상 다양한 과일 이모지가 나오는 부분을 useRef로 달아두고 이를 탐지하도록 했습니다<br/>
이제 `isInView`는 viewport내에 ref가 들어왔는지 여부에 따라 boolean값을 업데이트할 수 있습니다.

### transition에서 useSpring으로 마이그레이션 
처음에는 기본 css기능인 transition을 활용해서 애니메이션을 적용했는데요, framer-motion을 사용한 만큼 `useSpring`훅을 사용해 애니메이션을 처리하도록 변경했습니다.<br/>
간단한 애니메이션이라 큰 차이는 없지만 추후 애니메이션의 세밀한 조정이 필요할 때 유용할 것 같네요
```tsx
//기존 코드
<motion.div
  transition={{
    duration: 0.4,
    scale: { type: "spring", bounce: 0.5 },
  }}
>
```
```tsx
//마이그레이션 코드
// Motion values
  const opacity = useMotionValue(0);
  const scale = useMotionValue(0);

  // Spring animations
  const springOpacity = useSpring(opacity, { stiffness: 100, damping: 10 });
  const springScale = useSpring(scale, { stiffness: 200, damping: 10 });

  useEffect(() => {
    if (isInView) {
      opacity.set(1);
      scale.set(1);
    }
  }, [isInView, opacity, scale]);

  return (
    <motion.div
      ref={ref}
      className="emoji"
      style={{ opacity: springOpacity, scale: springScale }}
    >
      {emoji}
    </motion.div>
```
- 자세한 구현 방식은 [🔗블로그로 정리글](https://velog.io/@ekdldkaa/Framer-motionuseSpring%EC%9D%84-%ED%99%9C%EC%9A%A9%ED%95%9C-%EC%95%A0%EB%8B%88%EB%A9%94%EC%9D%B4%EC%85%98-%EC%B5%9C%EC%A0%81%ED%99%94)을 확인해주세요~! 


## 5. Scroll-link 애니메이션
다음은 스크롤로 트리거된 애니메이션을 넘어 스크롤의 상태와 연동해 애니메이션을 적용하는 Scroll-link방식의 기능입니다! <br/>
상단 ProgressBar가 스크롤의 위치에 따라 변화하는데요<br/>

공식 문서에서는 useScroll, useSpring, useTransform 이렇게 3가지 훅을 활용하도록 권유하고 있습니다<br/>
> Scroll-linked animations
> - `useScroll`
>         scroll progress를 0과 1사이로 나타내는 `scrollX`와 `scrollY` 반환
> - `useSpring`
>    - 부드러운 전환 처리 가능
>    
>    ```jsx
>    const { scrollYProgress } = useScroll();
>    const scaleX = useSpring(scrollYProgress, {
>      stiffness: 100,
>      damping: 30,
>      restDelta: 0.001
>    })
>    
>    return <motion.div style={{ scaleX }} />
>    ```
>    
>- `useTransform`
>    - progress motion value를 다른 value와 섞기 편함
>    
>    ```jsx
>    const backgroundColor = useTransform(
>      scrollYProgress,
>      [0, 0.5, 1],
>      ["#f00", "#0f0", "#00f"]
>    )
>    
>    return <motion.div style={{ backgroundColor }} />
>    ```

- 기능구현은 그리 어렵지 않게 완성하였는데 motionValue와 css 자체 속성을 혼동해 문제상황이 발생했습니다
- 기본 css속성인 widht에 useTransform으로 만든 motionValue를 할당해 그 변화를 탐지하지 못해 스크롤 이벤트가 일어났음에도 화면이 리렌더링되지 않는 원인이었습니다
- width를 motion의 property인 scaleX로 변경함에 따라해결했는데요 자세한 해결 방법은 [🔗블로그 글](https://velog.io/@ekdldkaa/Framer-Motion-scrollYProgress-%EB%A6%AC%EB%A0%8C%EB%8D%94%EB%A7%81-%ED%8A%B8%EB%A6%AC%EA%B1%B0-%EB%AC%B8%EC%A0%9C-%ED%95%B4%EA%B2%B0%ED%95%98%EA%B8%B0) 참고해주세요~!
- 이 문제를 해결하면서 motionValue기반의 동작을 이해할 수 있었습니다. 그냥 css속성에 scrollYProgress같은 값을 바인딩한다고 해서 리렌더링이 트리거 되지는 않더라고요..

## 6. 마치며..
- framer-motion라이브러리의 훅들을 이해할 수 있었습니다
- 다른 분들은 gsap나 vanilajs로의 구현까지 함께 해보며 비교하신 것 같은데 거기까진 생각을 못했네요 😂 글 보면서 많이 배워간답니다
- 첫 미션에 다들 열심히 해주셔서 앞으로가 기대되네요 다음주도 화이팅~~🍀


