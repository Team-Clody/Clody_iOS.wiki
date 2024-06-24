

## 1️⃣ Branch

> **default 브랜치 : develop**
> 

### Branch 전략

1. 각자 작업할 브랜치를 `develop`에서 생성합니다. (**최신화 필수**)
- 작업이 길어질 경우, 1) develop checkout 2) Merge develop into `내 브랜치`
- 내 브랜치에 develop에 머지된 사항들이 업데이트 된다고 생각하면 됩니다!
1. 커밋은 최대한 쪼개서 작성합니다.
2. 작업이 끝난 후 Pull Request를 통해  2개의 Approve를 받은 브랜치를 `develop`에 merge합니다.
3. Release Version을 업데이트할 때 `main` 브랜치를 사용합니다. 

![gitbranch.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/917bb671-6caf-4011-a54a-062412661cfd/5863e3e5-d690-4a44-b7a2-68d966cacdaf/gitbranch.png)

### Branch Role

- main : release 관리, 버전 관리를 위한 브랜치
- develop(**default**) : feature 작업을 합치는 브랜치, 다음 출시 버전을 개발하는 브랜치
- feature : 단위 기능을 개발하는 브랜치, 완료되면 develop에 머지됨

### Branch Naming Role

`prefix` /`#issueNumber`/ `작업한 view`

- 폴더링
    - feat : 기능 구현
    - network : 네트워크
    - fix : 간단한 수정
    - set : 플젝 세팅과 같은 세팅
- 이슈번호
- 작업 요약
- 예시
    - feat/#13-homeSearchbarUI
    - network/#42-homeGetTag

```swift
feat/#1-calendarView
```

## 2️⃣ Issue

- **`필수` : Assignees(본인), Labels, Project, MileStone 설정 필수**
- **이슈 생성 후 Project의 status, priority, Size를 설정해주세요!**

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/917bb671-6caf-4011-a54a-062412661cfd/bddec37e-2c39-4536-ac6e-1e5f26db2a9e/Untitled.png)

`Labels` : Prefix와 동일합니다. 주요 역할을 prefix로 작성하고 부가적인 폴더링을 위해 추가 가능합니다. 

`Priority`

- AppJam🍎
- 1st Sprint
- 2nd Sprint

`Size` : 이슈의 크기를 대략적으로 나타냅니다. 

- XS, S: 작은 오류 수정, 적은양의 코드 변화만 있을 때
- M : 오류 수정, 코드 변화가 있는 경우
- L, XL : 하나의 Feature를 구현할 때

`Milestone` : 1차 스프린트로 설정 

### Prefix

- [Feat] → 기능 구현
- [Style] → 커스텀 뷰 짜기
- [Fix] → 오류 고치는 것 / 수정용
- [Set] → 세팅할 시
- [Network] → api 붙일때

### issue Template

```bash
---
name: "🩷 issue template"
about: Zoe의 새로운 이슈 추가
title: "[Feat] description"
labels: [🩷 지희]
assignees: Zoe929

---

## 💡 About
<!--무엇에 관한 이슈인지 소개해주세요.-->
```

## 3️⃣ Pull Request

### PR 규칙

- Feat [#이슈번호] 작업 설명
    1. `Assignee`에는 자기 자신 태그
    2. `Reviewers`에 iOS 팀원 모두 태그
    3. `PR 폼 양식` 맞춰서 설명 올리기
    4. **스크린샷 필수!**
- 2개의 Approve를 받을 경우 merge (본인이 직접 merge)

**PR 예시**

[[Feat [#4] 커스텀 네비게이션 바 구현 by Zoe0929 · Pull Request #5 · DO-SOPT-APP3-Airbnb/Airbnb-iOS](https://github.com/DO-SOPT-APP3-Airbnb/Airbnb-iOS/pull/5)](https://github.com/DO-SOPT-APP3-Airbnb/Airbnb-iOS/pull/5)

### PR Template

```bash
## 작업 내용
작업한 내용 쓰기

## PR Point
설명이 필요한 코드나 논의가 필요한 부분을 작성합니다.
코드 넣을 때는 permaLink 사용해보기 

## 스크린샷
Gif나 스크린샷 필수로 넣어주세요.

## 이슈넘버
issue: #이슈넘버 
```

## 4️⃣ Commit

```swift
[prefix/#이슈넘버] 뷰 이름 - 작업 설명
ex. [Feat/#12] Home - 서치바 레이아웃
```

- prefix와 함께 이슈 넘버를 기재해주세요.
- 프리픽 뒤에 정확히 내가 무엇을 했는지 작성해주세요.
    - Home(어디서) - 서치바 레이아웃(무엇을)
    - UI 작업할 때 뷰컨 이름 ViewController 빼고 쓰기
- Merge develop into `내 브랜치` 시에는

```
[Merge] #issueNumber - pull develop 
```

- PR develop merge : 기본 머지 메시지

### Prefix

- Set
- Feat
- Chore
- Add
- Delete
- Fix
- Refactor

## 5️⃣ Code Review

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/917bb671-6caf-4011-a54a-062412661cfd/8b6b09df-b126-47f1-9dde-abd4d91164fe/Untitled.png)

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/917bb671-6caf-4011-a54a-062412661cfd/e8723fcb-fd87-4457-a72b-fe7bc1deff98/Untitled.png)