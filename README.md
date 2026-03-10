# 🚀 MyAngularProject

이 프로젝트는 Emre Yilmaz의 **[AWS CodePipeline Step by Step](https://www.udemy.com/course/aws-codepipeline-step-by-step/?referralCode=483BFB904E136DB2D86B)** 강의 실습 예제를 위해 개발된 간단한 Angular 샘플 애플리케이션입니다.

---

## 💻 로컬 개발 서버 실행

개발 서버를 실행하려면 아래 명령어를 사용하세요.

```bash
ng serve
```

명령어 실행 후 브라우저에서 `http://localhost:4200/`로 접속할 수 있습니다. 소스 파일을 수정하면 애플리케이션이 **자동으로 새로고침** 됩니다.

---

## 🛠 코드 스캐폴딩 (구성 요소 생성)

새로운 컴포넌트를 생성하려면 아래 명령어를 실행하세요.

```bash
ng generate component component-name
```
> **팁:** `component` 대신 `directive`, `pipe`, `service`, `class`, `guard`, `interface`, `enum`, `module` 등을 사용하여 다양한 구성 요소를 생성할 수도 있습니다.

---

## 📦 프로젝트 빌드

프로젝트를 빌드하려면 아래 명령어를 사용하세요.

```bash
ng build
```

빌드된 결과물(아티팩트)은 `dist/` 디렉토리에 저장됩니다. **운영(Production) 환경** 배포용으로 빌드하려면 `--prod` 플래그를 추가하세요.

---

## 🧪 테스트 실행

### 유닛 테스트 (Unit Tests)
[Karma](https://karma-runner.github.io)를 통해 유닛 테스트를 실행하려면 아래 명령어를 사용하세요.

```bash
ng test
```

### E2E 테스트 (End-to-End Tests)
[Protractor](http://www.protractortest.org/)를 통해 E2E 테스트를 실행하려면 아래 명령어를 사용하세요.

```bash
ng e2e
```

---

## ❓ 추가 도움말

Angular CLI와 관련된 추가적인 도움이 필요하다면 터미널에 `ng help`를 입력하거나, **[Angular CLI 공식 README 문서](https://github.com/angular/angular-cli/blob/master/README.md)**를 참고하세요.
