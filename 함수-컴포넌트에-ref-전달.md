# 1️⃣ 어쩌다 버그를 마주했는가

- 부모 컴포넌트에서 자식 컴포넌트로 `ref`를 넘겨주고 사용하는 과정에서 발생.


# 2️⃣ 원인은 무엇인가

- 함수 컴포넌트에는 인스턴스가 없어 `ref`어트리뷰트를 사용할 수 없음.


# 3️⃣ 어떤 시도를 해보았나

- `createRef()`를 사용하여 보았지만 해결되지 않음.
- 구글링을 통하여 하위 컴포넌트에 `ref`를 넘겨줄 수 있는 방법을 탐색.


# 4️⃣ 최종 해결 방법

- `forwardRef`를 활용하여 부모로부터 받은 `ref`를 HTML 요소의 속성으로 넘겨줌으로써 함수 컴포넌트를 제어 함.
```js
import React from 'react'
import ReactQuill from 'react-quill'
import 'react-quill/dist/quill.snow.css'

const TextEditor = (prop, ref) => {
  const { value, setValue, placeHolder } = prop
  /*
    생략...
  */
  return (
    <div>
      <ReactQuill
        ref={ref}  // 부모 컴포넌트에서 넘겨받은 ref
        theme="snow"
        modules={modules}
        formats={formats}
        value={value}
        onChange={textHandler}
        placeholder={placeHolder}
      ></ReactQuill>
    </div>
  )
}

const forwardedTextEditor = React.forwardRef(TextEditor) // forwardRef를 활용한 해결 방안
export default forwardedTextEditor

```


# 5️⃣ 도움을 준 참고자료

- https://merrily-code.tistory.com/121