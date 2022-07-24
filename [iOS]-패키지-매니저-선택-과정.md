<br>

## 🚀 사용하려는 패키지 매니저
- CocoaPods

<br>

## 📝 선택 이유
아래의 링크에서 확인하실 수 있듯, SPM는 패키지 매니저이지만 커멘드라인 명령어를 실행하기에 적합한 툴이 아닙니다.
아직 Linting 과 formatting 을 아직 지원하지 않기때문에, SwiftLint 를 만든 저자 중 한 명이 문서에 SPM 설치 방법이 없는 이유를 설명했습니다.

다른 방법으로는 `CocoaPods`, `Homebrew`, `Mint` 가 있습니다.
`Homebrew`와 `Mint` 는 비슷한 성격의 툴이나, `Homebrew`가 더 대중적이며 많은 라이브러리들도 `Homebrew`의 설치 방법을 지원하고 있습니다.
다만, `Homebrew`는 로컬 컴퓨터에 설치를 해야하는데 이때 개개인의 로컬 환경이 다를 수 있어 버전 등의 문제로 예기치 못한 에러가 발생할 수 있습니다.
때문에 라이브러리의 버전을 통일하고 통합 관리를 하기로 위해 `CocoaPods` 을 선택하였습니다.

<br>

## 🍬 참고 링크
[관련 이슈](https://github.com/realm/SwiftLint/issues/3856#issuecomment-1040344855)