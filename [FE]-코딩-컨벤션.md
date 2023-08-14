## 1. Component

### 1.1 선언 방식

- arrow function component

### 1.2 Props

- 컴포넌트 내에 존재, interface

```tsx
interface ComponentsProps {
  ... 
}
```

### 1.3 Component with Children / Component without Children

- `PropsWithChildren` 으로 사용한다.
- 사용처에서 선언한다.

```tsx
const Component = ({ ... }:ComponentProps & PropsWithChildren) => {
}
```

## 2. Event

- React 를 빼고 Type만 import 해온다.(코드가 짧아짐)

```tsx
const registerCoupon = (event: ChangeEvent<HTMLInputElement>) => { /*...*/ };
```

## 3. Hooks

### 3.1 기본 훅

- 기본적으로 타입을 선언한다.
- 원시값은 자동으로 추론하므로, 객체 타입에 관해서만 한다.

```tsx
const [user, setUser] = useState<User>({});
```

## 4. Ref

```tsx
const someRef = useRef<HTMLInputElement>(null);
```

## 5.type 관리 방식

- 컴포넌트에서 사용하는 Props는 접미사 `Props`사용

```tsx
interface ComponentProps {}
```

- 용도에 따라 type 안 다른 파일에서 관리(ex. 통신 관련 타입)

### 5.1 type import/export

- 일반 import 사용

### 5.2 API Request / Response Type

**Request Type**

- 제네릭을 통해 요청에 필요한 body 타입을 Request Type으로 사용

**Response Type**

- 요청/응답에 따라 접미사 `Req`, `Res` 사용
- 사용처에서 유틸리티 타입으로 사용

## 6. ESLint

- 리액트 훅 규칙을 지키고, useEffect 등의 Hook에 올바른 의존성을 전달해주기 위해 [eslint-plugin-react-hooks](https://www.npmjs.com/package/eslint-plugin-react-hooks)을 사용한다.

