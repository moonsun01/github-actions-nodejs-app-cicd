# GitHub Actions · Node.js 실습

HTTP 요청에 `Hello, World!`를 응답하는 Node.js 예제로 GitHub Actions에서 테스트하는 방법을 연습했습니다.

## 로컬 실행과 테스트

```bash
npm ci
npm test
npm start
```

서버는 포트 3000에서 실행됩니다. 테스트는 Mocha, Chai, Chai HTTP를 사용합니다.

## GitHub Actions

[워크플로](.github/workflows/main.yml)는 `master` 브랜치에 푸시하거나 수동 실행할 때 동작하며, self-hosted runner에서 Node.js 22로 의존성을 설치하고 테스트합니다.

기반 예제는 [stelladream/github-actions-nodejs](https://github.com/stelladream/github-actions-nodejs)입니다.
