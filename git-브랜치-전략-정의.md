# git 브랜치 전략 정의

## 브랜치 유형

### develop
배포 가능한 상태의 코드를 유지하는 브랜치이다.

### feature/*
새로운 기능을 개발하는 브랜치이다.

## 브랜치 protected

### all
1. develop 브랜치에 직접 merge할 수 없다. pullrequest를 통해서만 브랜치를 merge할 수 있다.

### develop
1. pullrequest 승인시 1명 이상의 reviewer가 필요하다.