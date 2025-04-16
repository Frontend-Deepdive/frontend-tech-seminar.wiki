# ✨ 들어가며
이번 미션 주제는 FE 테스트였습니다. 
프론트엔드에서 테스팅 대상은 사용자 이벤트처리, API서버 통신, 시각적 요소 이렇게 3가지라고 볼 수 있는데요. 이중 가장 기본이 되는 사용자 이벤트 처리를 테스트 해봤습니다.<br/>
테스팅 라이브러리는 react환경에서 크게 jest, cypress, vitest 중에 선택할 수 있는데요. jest는 Node.js에서 작동하는 반면, cypress는 브라우저 기반이라는 점에서 차이가 있습니다. 일반적으로 E2E 테스트에서는 cypress가 초기 설정이 더 단순해서 많이 사용하는 것 같은데요. <br/>
저희 미션은 회원가입 로직이라는 간단한 통합 테스트인 만큼 jest로도 충분할 것 같아 라이브러리로 선택했습니다. vitest는 vite로 react프로젝트를 관리할 경우 통합에 용이하다는 장점이 있는데, 아직 vite보다 cra를 사용하는 케이스가 있는 것 같아 후보에서 제외했습니다.

# 🎯 미션 목표
- 사용자가 회원가입을 시도할 때의 다양한 시나리오를 테스트
- 비밀번호 불일 치 시 에러메세지 표시 : 실패케이스
- 필수 값 입력 시 회원가입 버튼 활성화 여부 : 성공 케이스

# ⚙️ `beforeEach` - 테스트 환경 구성
테스트 환경 구성을 위해 createMemoryRouter로 가상 라우터를 구성했습니다<br/>
이를 통해 브라우저 처럼 페이지 이동하지 않고도 라우팅을 흉내내 처리할 수 있습니다
```tsx
const routes = [{ path: '/signup', element: <SignupPage /> }];
const router = createMemoryRouter(routes, {
  initialEntries: ['/signup'],
  initialIndex: 0,
});
```
또한 QueryClientProvider와 RouterProvider를 함께 설정해 react-query와 react-router를 사용할 수 있게 처리했습니다
```tsx
render(
  <QueryClientProvider client={queryClient}>
    <RouterProvider router={router} />
  </QueryClientProvider>,
);
```

# 실패 케이스
- 비밀번호와 비밀번호 확인 값이 일치하지 않으면 에러메시지가 표시된다
## when
`react-testing-library`의 screen객체를 활용합니다.<br/>
screen은 render()화면 전체를 기준으로 요소를 찾을 수 있게 해줍니다. <br/>
`getByLabelText`를 통해 `<label>`요소와 연관된 `<input>`을 찾을 때 사용합니다
```tsx
    const passwordInput = screen.getByLabelText('비밀번호');
    const confirmPasswordInput = screen.getByLabelText('비밀번호 확인');
```

즉, SignupPage가 아래와 같을 때 Label내 text가 '비밀번호'인 요소를 찾아낼 수 있습니다
```tsx
//SignupPage.tsx
<InputWrapper>
       <Label htmlFor="passwordInput">비밀번호</Label>
            <Input
              id="passwordInput"
              data-cy="passwordInput"
              type="password"
              placeholder="비밀번호를 입력해주세요"
              onChange={(e: React.ChangeEvent<HTMLInputElement>) => setPassword(e.target.value)}
            />
          </InputWrapper>
```
<br/>
다음으로 사용자가 비밀번호와 비밀번호 확인 입력칸에 각각 다른 값을 입력했다고 가정하고 가상으로 이벤트를 발생시키려고 합니다. <br/>
`fireEvent.chage()`를 통해 input값이 변경된 event를 발생시킬 수 있습니다

``` tsx
    fireEvent.change(passwordInput, { target: { value: 'password' } });
    fireEvent.change(confirmPasswordInput, { target: { value: 'wrongPassword' } });
```
## then
이제 when에서 한 동작에 대한 기대 동작입니다. <br/>
비밀번호가 일치하지 않으면 화면에서 에러메시지 DOM요소가 보여야 합니다. <br/>
즉, `data-testsid`로 에러메시지 요소를 감지해 해당 id가 `error-message`인 요소가 나타나야합니다. <br/>

아래 SignupPage에서 그 요소를 확인할 수 있습니다
```tsx
//SignupPage
</InputWrapper>
          {password != confirmPassword && (
            <ErrorMessage data-testid="error-message">비밀번호가 일치하지 않습니다</ErrorMessage>
          )}
        </InputSection>
``` 

findByTestId()를 통해 해당 요소를 비동기적으로 기다렸다가 toBeInTheDocument로 정말 요소가 있는지 검사합니다<br/>
여기서 비동기 처리를 하는 이유는 해당 DOM요소가 바로 존재하지 않을 수 있기 때문입니다. <br/>
즉, `fireEvent.change()`로 input이 바뀌면 그에 따라 state가 바뀌고 화면이 다시 렌더링 되는데 이 렌더링이 바로 동기적으로 일어나지 않아<br/>
에러메시지가 족므 뒤에 생기기 때문에 await없이 바로 찾는 다면 해당 요소를 못찾고 실패할 수 있습니다.

# 성공케이스
성공케이스의 로직은 위 실패케이스와 대부분 유사합니다. 다만 회원가입 버튼 활성화를 체크하는 부분에서만 차이가 있습니다. <br/>
초기 상태에서 버튼은 toBeDisabled()이지만, 입력값을 모두 채우면 toBeEnabled()로 상태전환됩니다.

`getByRole`은 HTML요소의 접근성 역할을 기준으로 요소를 찾습니다.즉 button이면 <button>요소를 찾고, name에 있는 버튼의 텍스트 내용을 기반으로 탐지합니다
```tsx
const signupButton = screen.getByRole("button", { name: "회원가입" });
expect(signupButton).toBeDisabled();
```

# 마무리 하며
이번 미션을 통해 테스트 코드가 단순한 코드 품질 보증을 넘어 기능명세서의 역할을 할 수 있다는 점을 느꼈고 <br/>
코드리뷰에서 피드백 시간을 단축해 생산성을 증가시킬 수 있다는 점을 알 수 있었습니다.

끝으로 공부하면서 도움이 된 자료를 공유합니다~<br/>
https://www.youtube.com/watch?v=Y7hQqBS2wK4<br/>
https://www.youtube.com/watch?v=pkYUcKWOqPs&t=16s