## 1. 들어가며

안녕하세요. 이번 글에서는 React + TypeScript + Vite 환경에서 Jest를 사용하여 given-when-then 방식의 회원가입 로직에 대한 E2E 테스트 작성하는 방법을 알아보겠습니다.

---

## 2. 구현 전 설계

구현에 앞서 설계를 해보겠습니다.

1. 이메일, 비밀번호, 비밀번호 확인 인풋 3가지가 있고 회원 가입 버튼이 있는 페이지(SignupPage)가 있을 때
2. 이메일과 비밀번호, 비밀번호 확인을 입력한다.
3. 비밀번호와 비밀번호 확인 값이 일치하지 않으면 에러메세지가 표시된다.
4. 그렇지 않을 때는 회원가입 버튼이 회원가입 버튼이 활성화된다.

우선 비밀번호와 비밀번호 확인의 값이 다를 때 어떻게 되는지를 테스트하기 위해
먼저 given-when-then 구조로 작성해보겠습니다.

---

given 부터 작성해보면 테스트를 위한 회원가입 페이지를 렌더링 해야 하는데, 이 때 render(<SignupPage />)를 작성하면 사용할 수 없다는 에러가 발생합니다. (useNavigate는 <Router /> 안에서만 쓸 수 있다는 에러)

이유는 SignupPage에서 react-router-dom과 react-query를 사용하고 있기 때문으로, 아래 코드와 같이 실제 페이지를 라우팅 할 때처럼 랩핑해주는 작업이 필요합니다.

```tsx
const queryClient = new QueryClient();

    const routes = [
      {
        path: '/signup',
        element: <SignupPage />,
      },
    ];

    const router = createMemoryRouter(routes, {
      initialEntries: ['/signup'],
    });

    render(
      <QueryClientProvider client={queryClient}>
        <RouterProvider router={router} />
      </QueryClientProvider>
    );
}
```

공식문서에 따르면 createMemoryRouter는 브라우저의 히스토리를 사용하는 대신 메모리에서 자체 히스토리 스택을 관리합니다.

routes 배열을 라우터의 설정으로 사용하며 initialEntries는 초기 경로를 설정하는데, 여기서는 ['/signup']로 설정되어 있어 테스트가 시작될 때 /signup 경로로 이동하게 됩니다.

마찬가지로 initialIndex는 초기 경로의 인덱스를 설정하며, 여기서는 0으로 설정되어 있어 initialEntries 배열의 첫 번째 경로로 이동합니다.

---

## 3. 비밀번호와 비밀번호 확인 값이 일치하지 않는 경우 (실패 케이스)

이제 when과 then을 작성해보겠습니다.
when은 비밀번호와 비밀번호 확인이 다르게 입력되었을 때를 의미합니다.

아래와 같이 SignupPage 컴포넌트의 비밀번호와 비밀번호 확인 필드를 placeholder 속성을 기준으로 선택해서 불러옵니다.

```tsx
passwordInput = screen.getByPlaceholderText("비밀번호를 입력해주세요");
confirmPasswordInput = screen.getByPlaceholderText("비밀번호를 한 번 더 입력해주세요");
```

screen.getByPlaceholderText는 @testing-library/react에서 제공하는 쿼리 함수 중 하나로, placeholder 속성을 기준으로 HTML 요소를 선택할 수 있습니다. 
제가 제공하는 테스팅 함수를 잘 알지 못하고 사용하였는데, 글을 작성하며 찾아보니 screen.getLabelText를 사용하는 것이 시각장애인을 위한 접근성 대응에도 더 좋고, HTML 구조 변경에도 더 안정적인 테스트가 됩니다. 

비밀번호와 비밀번호 확인 필드를 불러왔다면 다음으로 비밀번호와 비밀번호 확인 값이 변경되는 이벤트를 시뮬레이션 해보겠습니다.

```tsx
   fireEvent.change(passwordInput, { target: { value: "password123" } });
    fireEvent.change(confirmPasswordInput, { target: { value: "hello" } });
```

fireEvent도 @testing-library/react에서 제공하는 유틸리티로 사용자 이벤트를 시뮬레이션하는데 사용됩니다. 이 유틸리티를 사용해서 클릭, 입력, 폼 제출 같은 유저 상호 작용을 테스트 할 수 있습니다.

저는 지금 해당 필드의 값이 변경되는 이벤트를 시뮬레이션 하고자 하기 때문에 fireEvent.change로 작성해주었습니다.

즉 fireEvent.change로 첫 번째 인자를 선택하고 타겟의 value를 "password123", "hello"로 바꾸면 불일치한 경우를 테스트하게 됩니다.

이제 일치하지 않는 상황을 시뮬레이션 했고, 이 경우에 에러 메세지가 뜨는 then을 작성해보겠습니다.

```tsx
    const errorMessage = await screen.findByTestId("error-message");
    expect(errorMessage).toHaveTextContent("비밀번호가 일치하지 않습니다");
```

screen.findByTestId도 @testing-library/react에서 제공하는 메서드로, 주어진 data-testid 속성을 가진 요소를 비동기적으로 찾습니다. 이 메서드는 요소를 찾을 때까지 기다렸다가(내부적으로 waitFor가 적용되어 있어 일정 시간 동안 폴링됩니다.) 요소를 반환하고 지정된 시간 내 요소를 찾지 못하면 에러를 던집니다.

비밀번호 불일치 확인 테스트 같은 경우, API 요청 후 비밀번호 불일치나 서버 검증이 이루어지면, 그 결과를 기다렸다가 화면에 메시지를 표시합니다. 
즉, 에러 메세지를 찾을 때까지 기다려야 하기 때문에 await가 필요합니다.

결과적으로 위 코드는 비밀번호와 비밀번호 확인이 다르게 입력되었을 때, 에러 메시지가 화면에 렌더링되며, 그 내용이 정확히 비밀번호가 일치하지 않습니다인지 확인합니다.

---

## 4. 이메일을 입력하고, 비밀번호와 비밀번호 확인이 일치하면 회원가입 버튼이 활성화되는 경우 (성공 케이스)

실패 케이스의 given(회원가입 페이지를 렌더링)는 동일하고, when과 then만 수정해주면 됩니다.

when은 이메일을 입력하고, 비밀번호와 비밀번호 확인이 동일하게 입력되었을 때로, then은 회원가입 버튼이 활성화되어야 합니다.

이 때 beforeEach를 사용하면 코드의 가독성이 좋아집니다.
beforeEach는 각 describe의 it 또는 test가 동작하기 전에 동작하는 함수로
아래와 같이 given을 beforeEach로 감싸주고 각 test만 진행하면 된다.

```tsx
describe('회원가입 테스트', () => {
  beforeEach(() => {
    const queryClient = new QueryClient();

    const routes = [
      {
        path: '/signup',
        element: <SignupPage />,
      },
    ];

    const router = createMemoryRouter(routes, {
      initialEntries: ['/signup'], 
    });

    render(
      <QueryClientProvider client={queryClient}>
        <RouterProvider router={router} />
      </QueryClientProvider>
    );
  });

  test('회원가입 페이지가 렌더링된다', () => {
    const emailInput = screen.getByPlaceholderText('이메일을 입력해주세요');
    expect(emailInput).toBeInTheDocument(); 
  });
});
```

더불어 비밀번호와 비밀번호 확인의 값이 '일치'하면 회원가입 버튼이 활성화 되는 것이기 때문에, 그 전에 '불일치'라면 회원가입 버튼이 비활성화 되어 있다는 것을 아래와 같이 검증합니다.

```tsx
  signupButton = screen.getByRole("button", { name: /회원가입/i });
  expect(signupButton).toBeDisabled();
```
button 요소를 찾고 button의 텍스트 또는 aria-label 속성이 회원가입인 요소를 찾습니다.
이 요소는 회원가입 페이지가 그려질 때 toBeDisabled, 즉 비활성화 상태인지 검사합니다.

이제 회원가입이 진행되려면 이메일, 비밀번호, 비밀번호 확인이 모두 작성되어야 하고 비밀번호와 비밀번호 확인의 값이 같아야 합니다. 

```tsx
  // when : 이메일을 입력하고, 비밀번호와 비밀번호 확인이 동일하게 입력되었을 때
  fireEvent.change(emailInput, { target: { value: "test@example.com" } });
  fireEvent.change(passwordInput, { target: { value: "password123" } });
  fireEvent.change(confirmPasswordInput, { target: { value: "password123" } });
```
이제 email을 작성했고, passwordInput과 confirmPasswordInput의 값이 일치하는 상황이 되었습니다. 

```tsx
  // then: 회원가입 버튼이 활성화되어야 한다
  expect(signupButton).toBeEnabled();
```
그렇다면 given에서 disabled한지 검증한 부분이 위 조건에서는 활성화 되도록 toBeEnabled 해줍니다.
 
---

## 5. 고려해볼 점

테스트를 작성할 때는 단순히 성공/실패 여부만 확인하는 것에서 그치지 않고, 사용자의 행동 흐름을 얼마나 자연스럽게 시뮬레이션하고 있는지, UI의 상태 변화가 적절히 반영되고 있는지, 접근성과 사용자 경험 측면에서도 의미 있는 테스트인지를 함께 고려해야 합니다.

---

## 6. 마치며

이번 글에서는 React + TypeScript + Vite 환경에서 Jest를 활용해 E2E 테스트를 구성하는 방법을 알아보았습니다. 특히, given-when-then 패턴을 활용하여 가독성과 구조를 개선하고, beforeEach로 중복을 줄여 더 유지보수하기 좋은 테스트 코드를 만들 수 있었습니다. 읽어주셔서 감사합니다.


