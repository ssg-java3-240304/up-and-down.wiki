# git 커밋 컨벤션 정의

## 양식
```
<type>(<local>): <subject> <footer>
```

## type
커밋의 목적을 나타낸다. 타입은 아래와 같다.
* Init: 초기설정
* Feat: 새로운 기능 추가
* Update: 기능수정 (업그레이드)
* Fix: 버그 수정
* Test: 테스트 코드, 리팩토링 테스트 코드 추가
* Style: 코드 formatting, 세미콜론 누락, 코드 자체의 변경이 없는 경우
* Design: CSS 등 사용자 UI 디자인 변경
* Docs: 문서 수정
* Rename: 파일 또는 폴더 명을 수정하거나 옮기는 작업만인 경우
* Remove: 파일을 삭제하는 작업만 수행한 경우
* Refactor: 코드 리팩토링
* Comment: 필요한 주석 추가 및 변경
* Chore: 패키지 매니저 수정, 그 외 기타 수정
* !HOTFIX: 급하게 치명적인 버그를 고쳐야 하는 경우
* !BREAKING CHANGE: 커다란 API 변경의 경우

## local
작업한 디렉토리명을 작성한다.

## subject
커밋에 대한 간략한 설명을 작성한다.

## footer
관련 이슈 번호를 작성한다.