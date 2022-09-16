# 1️⃣ 어쩌다 버그를 마주했는가

- 기존 "coreUI" logo를 기업의 logo로 바꾸는 작업이 필요했음.


# 2️⃣ 원인은 무엇인가

- 기존 "coreUI" logo는 `<CICON>` 이라는 컴포넌트를 사용 중.
- `<CICON>` 컴포넌트는 `svg` 값을 입력 받아 이미지를 출력한다는 것을 확인.
- 기업에서 제공해준 logo 이미지는 `png` 였기 때문에 문제 발생.


# 3️⃣ 어떤 시도를 해보았나

- "coreUI" 공식 문서를 읽어보았지만 현재 프로젝트에 쓰인 `<CICON>` 형식과 약간 달랐음.
- "coreUI-react" 공식 문서가 따로 있다는 것을 발견. (현 프로젝트에 쓰인 `<CICON>` 형식과 일치.)
- "coreUI-react" 공식 문서를 읽으며 `<CICON>` 컴포넌트가 어떤 값을 받는지 확인.
- "coreUI-react" 공식 문서를 읽으며 `<CIMAGE>`라는 `png` 파일을 읽을 수 있는 컴포넌트 확인.



# 4️⃣ 최종 해결 방법

- `<CICON>` 컴포넌트를 지우고 `<CIMAGE>` 컴포넌트로 대체하여 `png` 형식의 로고를 잘 출력해 냄.
```js
<CImage fluid src={logo} width={180} />
```


# 5️⃣ 도움을 준 참고자료

- https://coreui.io/react/docs/components/image/