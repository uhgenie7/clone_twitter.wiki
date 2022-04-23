# 20220416

1. _app.js는 전체를 아우를 때 쓰인다. <Head> 등.
2. **디자인**을 공통으로 쓰고 싶다면 컴포넌트에서 AppLayout.js를 만들고 페이지에서 해당 컴포넌트를 불러와 감싸준다. _app.js보다는 조금 덜 범용적으로 쓴다.
3. 반응형으로 구현할 경우 '모바일 우선 반응형'으로 시작하는 게 좋다.
4. a 태그에 `target="_blank"`를 쓸 경우, 보안을 위해 반드시 `rel="noreferrer noopener"` 를 붙혀준다.
5. 컨텐츠 사이의 간격이라는 `gutter` 뜻은 프론트엔드에서 흔히 쓰이는 용어이다. 보통 padding을 부여한다.
6. 컴포넌트에 props로 넘겨주는 함수는 **useCallback**를 써야 함. 그래야 최적화가 됨!! - 함수를 캐싱한다!!!
7. useMemo는 값을 캐싱한다
8. inline으로 컴포넌트 안에 객체 style={{}}를 주면 {} === {} 는 false 이므로 리액트는 이것이 다르다고 판단(버츄얼 돔), div 부분이 계속 리렌더링 된다!

# 20220417

1. 앤트디자인에서, Button에 `htmlType="submit"`를 넣으면 form이 전송이 된다.
2. 앤트디자인에서, Form에 `onFinish={onSubmitForm}` 를 넣으면 submit 콜백 함수가 실행된다.
3. 앤트디자인에서, `onFinish`는 자동으로 e.preventDefault 적용이 되어있다.
4. 페이지를 개발할 때, `<div></div>`로 atomic하게 시작하기보다는 컴포넌트로(prop까지 예측해서) 대충 골격을 짜놓고 시작하면 좋다. 
```
   <AppLayout>
      <Head>
        <title>내 프로필 | 트위터</title>
      </Head>
      <NicknameEditForm />
      <FollowList
        header="팔로잉 목록"
        data={followingList}
      />
      <FollowList
        header="팔로워 목록"
        data={followerList}
      />
    </AppLayout>
```
5. 거의 비슷한 기능을 가졌지만 params가 살짝 다를 때 하나의 컴포넌트를 쓰는 게 나은가?   
   - 넘겨주는 prop이 너무 많으면 컴포넌트를 하나 더 만드는 게 좋다.
6. 중복되는 기능이 많다면 `커스텀 훅`을 만들자!
   - 훅을 쓸 수 있는 조건: 반복문이나 조건문, 함수 안에서는 안 된다. 컴포넌트 안에서만 된다. (단, 뎁스 한 단계)
   - 커스텀 훅은 예외이다. hooks 파일을 만들어서 관리한다.
   - 평소에 중복을 제거하는 것처럼 만든다.
```
import { useState, useCallback } from "react";

export default (initalValue = null) => {
  const [value, setValue] = useState(initalValue);
  const handler = useCallback((e) => {
    setValue(e.target.value);
  }, []);

  return [value, handler];
};
```

# 20220418
1. 컴포넌트는 가능한 화면만 그리면 좋다. prop으로 주고 받거나!
2. 데이터를 다루는 건 리덕스에게 맡긴다.
3. 리덕스의 구조
  - reducer
    - {} 새로운 객체
    - ...spread 로 얕은 복사.
      - 불변성을 지키기 위함
      - 액션 하나 실행할 때마다 새로운 객체가 생기므로 메모리 낭비가 심하다. 얕은 복사를 해두고 그것을 참조하여 바뀐 값만 새로 리턴하게 함. 즉, 바뀌지 않은 값은 ...spread로 재사용한다.
    - 바꾸고자 하는 key/value.  
4. 비구조화 할당은 새로 생성하는 게 아니다
```
const nest = {b : 'c'};
const prev = {a: nest};

const next = {...prev};

prev.a === next.a

이전상태, 다음상태 참조는 계속 유지되고 있다.
그러나 prev === next 는 false 이다. 
next는 새로운 객체를 만들어주었기 때문에 다르다. (당연함)
안에 들어있는 a는 같다!

```

# 20220419
1. 액션을 기록하게 만드는 법 : 리덕스에 미들웨어를 붙인다.
```
import {
 import { applyMiddleware, compose, createStore } from "redux";
} from "redux";
import { composeWithDevTools } from "redux-devtools-extension";

const configureStore = () => {
 const middlewares = [];
  const enhancer =
    process.env.NODE_ENV === "production"
      ? compose(applyMiddleware(...middlewares))
      : composeWithDevTools(applyMiddleware(...middlewares));
  const store = createStore(reducer, enhancer);
  return store;
};

```
- 히스토리가 쌓이면 메모리도 많이 잡아먹고 중앙 데이터가 어떻게 변하는지 보이기 때문에 보안에 취약하다.
- 따라서 배포용일 땐 데브툴을 연결하지 않는다.
- 사가나 썽크는 applyMiddleware 배열 안에 넣는다.

2. 포트를 바꾸고 싶을 때 package.json에서 바꾼다
```
  "scripts": {
    "dev": "next -p 3060",
    "build": "next build"
  },
```
 - p가 포트!

3. `combineReducers`는 리듀서를 합쳐준다. 리듀서는 기본적으로 함수이기 때문에 함수끼리 합치는 건 쉽지 않다. 이걸 도와주는 도구.
```
const rootReducer = combineReducers({
  index: (state = {}, action) => {
    switch (action.type) {
      case HYDRATE:
        console.log("HYDRATE", action);
        return { ...state, ...action.payload };
      default:
        return state;
    }
  },
  user,
  post,
});

```
- 리듀서를 합쳐주되, 처음은 index인 이유: 서버사이드 렌더링을 위한 HYDRATE 때문이다.
- combineReducers를 쓰면 user, post의 initailState를 알아서 합쳐준다.

#20220420
1.
```
pages/index.js

{mainPosts.map((post, index) => (
        <PostCard key={post.id} post={post} />
 ))} 
```
mainPost[]는 redux에 등록된 post의 초기 Post data.

2. `PostForm.js` 에서 '짹짹'을 누르면 dispatch(addPost); 가 실행되는데, 이때 mainPosts에 spread를 이용해 새로운 게시물을 덧붙혀준다.
`mainPosts: [dummyPost, ...state.mainPosts],`

3. 토글 만들기
```
  const onToggleLike = useCallback(() => {
    setLiked((prev) => !prev);
    // prev에는 이전 값이 들어있다. (ex: liked)
  }, []);
```

4. `role="presentation"` 해당 태그가 스크린리더에서 인식되지 않게 하는 role. 버튼이나 인풋이 아닌 태그를 클릭할 수 있지만, 굳이 클릭할 필요는 없다.


# 20220421
1. styled-component에서 createGlobalStyle을 쓰면, 이미 라이브러리에서 지정된 클래스명에 접근할 수 있다.
2. `/(#[^\s#]+)/g`
  - /g 여러 글자
  - [^\s#] 공백, #만 제외하고 모두
3. split(/#[^\s#]+/g) -> 공백이 배열에 담겨버림
4. split(/(#[^\s#]+)/g) -> 스플릿에 정규표현식을 쓰려면 괄호로 감싸주자
 

# 20220423
1. 미들웨어: 리덕스의 향상된 기능 추가
- 리덕스 성크: 리덕스가 비동기 액션을 디스패치 할 수 있도록 도와준다
  - 하나의 액션에서 디스패치를 여러 번 할 수 있다.
  - 하나의 비동기 액션 안에 여러 개의 동기 액션을 넣을 수 있다.
  - axios 요청을 보낼 때, request를 디스패치하고, 성공 액션을 디스패치한다.
  - 미들웨어는 항상 3단 고차 함수, 화살표 3개를 가진다.
  - 액션은 원래 객체이지만, 성크에서는 액션이 함수인 경우를 따로 리턴한다. 이때의 함수는 지연함수이므로 액션을 나중에 디스패치한다.

```
const consoleMiddleware =
  ({ dispatch, getState }) =>
  (next) =>
  (action) => {
    console.log(action);
    return next(action);
  };
const configureStore = () => {
  const middlewares = [thunkMiddleware, consoleMiddleware];
  const enhancer =
    process.env.NODE_ENV === "production"
      ? compose(applyMiddleware(...middlewares))
      : composeWithDevTools(applyMiddleware(...middlewares));
  const store = createStore(reducer, enhancer);
  return store;
};
```

  - 액션이 실행되기 전에 콘솔을 찍어주는 미들웨어. 미들웨어는 만들기 나름.
- 리덕스 사가: 딜레이 기능을 넣을 수 있음. 썽크는 setTimeout을 써야함.
  - 클릭을 두 번 할 경우 takeLatest 기능이 있어서 첫 번째 요청은 무시한다.
  - 쓰로틀, 디바운스 등 스크롤 이벤트에 요청 기능이 있는 경우에 유용하다.

2. 제너레이터 이해하기
```
const gen = function* () {
console.log(1);
yield;
console.log(2);
yield;
console.log(3);
yield 4;
}
const generator = gen();
generator.next(); 
// 1
generator.next(); 
// 2
generator.next(); 
// 3
// {value: 4}
generator.next();
// undefined
```
즉, 중단점이 있는 함수이다.
```
let i = 0;
const gen = function*() {
  while(true) {
   yield i++;  
 }
}

const g = gen();
g.next();
```
saga에서는 무한 반복되지 않고, 중간에 중단된다.
이벤트 리스너를 제너라이터를 활용할 수 있다.

3. redux-saga
- saga effect
```
import { all, fork, call, put } from "redux-saga/effects";

function logInAPI() {
  return axios.post("/api/login");
}

function* logIn() {
  const result = yield call(logInAPI);
}

function* watchLogin() {
  yield take("LOG_IN", logIn);
}

function* watchLogout() {
  yield take("LOG_OUT");
}

function* watchAddPost() {
  yield take("ADD_POST");
}

export default function* rootSaga() {
  yield all([fork(watchLogin), fork(watchLogout), fork(watchAddPost)]);
}

```
- 항상 이펙트 앞에는 yield를 붙혀준다.
- all: 배열을 받는다. 배열 안에 있는 것들을 한 번에 실행한다.
- fork: 비동기 함수를 호출한다.
- call: fork랑 조금 다름. 동기 함수 호출. fork는 지연함수를 받는데, call은 일반 함수를 받는 듯... 결과값이 나올 때까지 기다려준다.
  - yield call(logInAPI, action.data) : 첫 번째 매개변수: 함수, 두 번째 매개변수 부터는 그 함수의 매개변수.
- take: (로그인이라는) 액션이 실행될 때까지 기다리겠다. 액션이 실행되면 그 다음 제너레이터 함수가 실행된다. 즉, 이벤트 리스너 같은 역할을 한다.
- API는 지연함수가 아니라는 점에 주목한다.
- put: dispatch 이다.
- yield take 의 치명적인 단점: 1회용이다. 그러므로 `while(true)` 혹은 `takeEvery` 로 처리한다.
  - while take : 동기
  - takeEvery: 비동기
- takeLeading: 여러 번 요청된 API 중 첫 번째를 실행
- takeLatest: 여러 번 요청된 API 중 마지막 번째를 실행. 이미 완료된 것은 완료된 것으로 놔둠. 완료되지 않은 것(로딩 중) 기준임. 
요청이 두 번 갔다면, 응답 하나를 취소하는 것이지, 요청을 취소하진 않는다. 요청은 두 번 모두 간다.
그러므로 '서버'에 연달아 저장되었는지 확인해야 한다. 새로고침하면 똑같은 것 두 개가 노출될 수 있음.
이를 방지하기 위해 throttle을 쓴다.
- throttle: `yield throttle("ADD_POST_REQUEST", addPost, 2000);` 
2초 동안은 post request는 딱 한 번만 실행된다. 보통은 잘 안 쓰고 takeLatest를 사용하여 서버에서 검증한다.
디도스 같아질 땐 쓰로틀을 쓴다.
4. redux 와 saga의 흐름
- 아이디, 비밀번호 적고 `로그인` 클릭
- dispatch(loginRequestAction({id, password})); 실행
- reducer의 LOG_IN_REQUEST 리듀서 스위치 실행 
- 거의 동시에 saga의 로그인 리퀘스트도 액션이 걸림
```
function* watchLogin() {
  yield takeLatest("LOG_IN_REQUEST", logIn);
}
```
- saga의 logIn 함수 실행
- 성공하면 logIn 함수에서 'LOG_IN_SUCCESS' 실행
   -  data: action.data, 로그인 성공이 디스패치
- 리듀서에서 LOG_IN_SUCCESS 리듀서 스위치 실행
- 이때 me 에 데이터가 들어가게 되고, isLoggedIn = true 가 된다.