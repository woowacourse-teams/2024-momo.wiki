2024-momo FE 팀의 코드 컨벤션을 소개해요 :) 😊

## 프론트엔드 코드 컨벤션

## 컴포넌트

### 1) 컴포넌트 생성 & export

- 컴포넌트의 경우 `export default function`을 수행해요.
- 컴포넌트를 만듦과 동시에 export 할 수 있도록 해요.  

```jsx
export default function Component(){
  return <JSX />
}
```

### 2) 컴포넌트 props

컴포넌트가 받는 props의 타입을 정의할 때는

```ts
interface 컴포넌트이름Props {
  //..
}
```
으로 정의해요.  
그리고, 하나의 파일에서만 사용되는 타입 또는 인터페이스(TS 인터페이스)는 해당 파일에 작성해야함을 유의해요! 

### 3) 컴포넌트 내부 이벤트 (onClick, etc...)

1) Event
Event Handler에 타입을 명시하고, react에서 import하는 방식을 사용한다.

```tsx
import type { ChangeEventHandler, FormEventHandler } from 'react';

const handleChange: ChangeEventHandler<HTMLInputElement> = (e) => { /* ... */ }

const handleSubmit: FormEventHandler<HTMLFormElement> = (e) => { /* ... */ }
```

Event Handler

컴포넌트의 prop으로 넘기는 이벤트 핸들러는 on 접두사를 붙여주세요.
이벤트를 직접 처리하는 함수는 handle + 명사 + 동사를 사용해주세요.
같은 파일이면 handle을, 다른 파일에 내려주는거면 on 접두사를 사용해주세요.

```tsx

// BAD
<Harry
  //...
  handleSomething={onSomething}
/>

```

```tsx

// GOOD
<Harry
  //...
  onSomething={handleSomething}
/>

```
// handle + 명사 + 동사
const handleTitleChange = () => {}

## 훅

- 원시 타입의 경우 타입 추론을 활용해요.

```tsx
const [count, setCount] = useState(0);
```

- 커스텀 타입의 경우 타입과 초기값을 명시해요.

```tsx
const [harry, setHarry] = useState<Harry>({
  name: 'harry',
  age: '26',
  address: 'busan',
});
```

- 레벨 2에서 학습한 경험을 살려, 최대한 컴포넌트 UI 로직 & 이벤트로 인한 상태 변경 로직을 분리해요 ^^
