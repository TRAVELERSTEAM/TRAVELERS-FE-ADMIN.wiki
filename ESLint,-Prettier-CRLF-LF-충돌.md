# 1️⃣ 어쩌다 버그를 마주했는가

- git clone 후 .js파일 생성하다가 문제가 발생


# 2️⃣ 원인은 무엇인가

- MAC과 WINDOW의 개행문자 처리 차이


# 3️⃣ 어떤 시도를 해보았나

- git core.autocrlf 값을 true로 설정
- .eslintrc.js 파일 수정
- git clone 새로 하기
- .gitattributes 파일 내용 확인


# 4️⃣ 최종 해결 방법

- .eslintrc.js 파일 수정
```js
extends: [
    'react-app',
    'react-app/jest',
    'plugin:react/recommended',
    'plugin:prettier/recommended',
    'prettier'
  ],
  plugins: ['react', 'react-hooks', 'prettier'],
  rules: {
    'prettier/prettier': ['error', { endOfLine: 'auto' }],
  },
```

# 5️⃣ 도움을 준 참고자료

- https://velog.io/@realsong/VS-Delete-prettierprettier-%ED%95%B4%EA%B2%B0-%EB%B0%A9%EB%B2%95
- https://velog.io/@yeonnex/git-%EC%9C%88%EB%8F%84%EC%9A%B0%EC%99%80-%EB%A7%A5%EC%9D%98-%EA%B0%9C%ED%96%89%EB%AC%B8%EC%9E%90