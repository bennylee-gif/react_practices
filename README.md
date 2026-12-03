# React 기초 실습

JSX가 자바스크립트 값을 화면에 표시하는 방식과 React 컴포넌트를 정의하고 조합하는 방식을 비교하는 저장소입니다. 두 실습은 각각 자체 `package.json`과 Vite 설정을 갖습니다.

## 실습별 내용

| 폴더 | 실습 내용 | 시작 파일 |
| --- | --- | --- |
| [Learning_Jsx](Learning_Jsx/) | JSX 중괄호에 이름과 나이를 넣고, 산술·문자열 연결·템플릿 리터럴의 결과를 표시합니다. 불리언은 `String(isAdmin)`으로 변환해 화면에서 확인합니다. | [App.jsx](Learning_Jsx/src/App.jsx) |
| [first-project](first-project/) | `App`에서 `Hello`, 별도 파일의 `Child`, 클래스·일반 함수·화살표 함수 컴포넌트를 순서대로 조합합니다. | [App.jsx](first-project/src/App.jsx), [Components.jsx](first-project/src/assets/Components.jsx) |

## 실행 방법

두 실습은 React 19와 Vite 8을 사용합니다. Node.js 24와 npm을 준비하고, 저장소 루트에서 원하는 실습 폴더로 이동한 뒤 실행합니다.

```bash
cd Learning_Jsx
npm ci
npm run dev
```

다른 실습을 보려면 새 터미널에서 `cd first-project`로 이동해 같은 npm 명령을 실행합니다. 브라우저에서 Vite가 표시한 주소를 열면 결과를 확인할 수 있습니다. 각 폴더는 `npm run lint`, `npm run build`, `npm run preview`를 제공합니다.

`Learning_Jsx`에서는 예제 변수 값을 바꿔 어떤 JSX 출력이 함께 바뀌는지 확인할 수 있습니다. `first-project`에서는 컴포넌트 정의와 `App`의 렌더링 순서를 비교하면 파일 간 import와 화면 조합 방식을 따라갈 수 있습니다.
