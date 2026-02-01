<div align="center">
<!-- 배너: 협업/워크플로우 느낌의 블루-시안 그라데이션 -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:87CEEB,50:6BB6FF,100:4A9FE8&width=1280&height=200&section=header&text=PR%20Stack%20Guide&fontSize=70&fontColor=2A4A6A&animation=twinkling&fontAlignY=40&desc=Stacked%20PR%20Workflow&descColor=3A5A8A&descAlignY=70&descAlign=60">
</div>

<div align="center">

> 이 문서는 Locus 팀의 PR 스택 쌓기(Stacked PR) 협업 방식을 설명하는 가이드입니다.  
> 관련된 작업을 작은 단위로 나누어 병렬로 리뷰하고 머지하는 워크플로우를 다룹니다.

</div>

---

## 목차

- [개요](#-개요)
- [왜 Stacked PR을 사용하는가](#-왜-stacked-pr을-사용하는가)
- [기존 방식 vs Stacked PR](#-기존-방식-vs-stacked-pr)
- [Stacked PR 사용 방법](#️-stacked-pr-사용-방법)
- [충돌 해결](#-충돌-해결)
- [GitHub 설정](#️-github-설정)
- [참고 자료](#-참고-자료)

---

## 개요

`Stacked PR(Stacked Diffs)`은 관련된 작업을 여러 개의 작은 PR로 나누어 순차적으로 쌓아 올리는 협업 방식입니다. 

- 같은 맥락의 작업을 기능 단위로 분리
- 각 PR은 이전 PR 브랜치를 base로 설정
- 리뷰 병목을 줄이고 작업을 지속적으로 진행 가능

> **Diffs**는 코드의 변경 사항을 의미하면서도 동시에 커밋을 나타내는 용어이며,  
> 코드 리뷰의 대상인 PR(Pull Request)를 나타내기도 합니다.  
> 코드의 변경 사항을 쌓아 올린다는 의미에서 Stacked Diffs(또는 Stacked PR)라고 부르고,  
> 커밋(Diff)을 만드는 과정을 **Stacking**이라고 합니다.

---

## 왜 Stacked PR을 사용하는가

### 📌 관련 Discussions

- [Git workflow, PR 쌓기(Stacked PR / PR Stack) 방식 제안](https://github.com/boostcampwm2025/web06-locus/discussions/77)

### 문제 상황

작업 A가 작업 B의 기반이 되는 경우, 기존 방식에서는 다음과 같은 문제가 발생합니다.

1. **PR 병목 현상**: 작업 A의 PR이 머지되기 전까지 작업 B에서 A의 기능을 사용할 수 없음
2. **불필요한 대기 시간**: 리뷰와 머지가 완료될 때까지 다음 작업을 진행할 수 없음
3. **거대한 PR**: 대기 시간을 피하기 위해 맥락 단위로 큰 PR을 올리게 됨

<img width="500" height="500" alt="image" src="https://substackcdn.com/image/fetch/$s_!Dm-T!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F4bed09e3-2271-4524-8326-6d4cd0cece12_1126x1142.png" />

### Stacked PR의 해결책

> 비슷한 맥락의 작업이라면 PR을 생성할 때 매번 현재 Feature Branch를 기준으로 생성

- 기능 단위로 PR을 올리고, 리뷰가 진행되는 동안 다음 작업을 계속 진행
- 코드 리뷰 병목 상황을 피하면서도 작업을 지속적으로 이어갈 수 있음

<img width="600" height="600" alt="image" src="https://substackcdn.com/image/fetch/$s_!FEju!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe0e8d764-7b89-49df-8393-d3fad8383167_1600x1347.png" />

---

## 기존 방식 vs Stacked PR

### 기존 방식

```
main
  └── feature-a (큰 PR, 5000줄)
       ├── 작업 A
       ├── 작업 B
       └── 작업 C
```

**문제점**
- 하나의 거대한 PR
- 리뷰가 완료될 때까지 다음 작업 대기
- 변경 사항이 많아 리뷰가 어려움

### Stacked PR 방식

```
main
  └── feature-a-1 (작은 PR 1)
       └── feature-a-2 (작은 PR 2, base: feature-a-1)
            └── feature-a-3 (작은 PR 3, base: feature-a-2)
```

**장점**
- 작은 단위의 PR로 리뷰 부담 감소
- 리뷰가 진행되는 동안 다음 작업 계속 진행 가능
- 각 PR이 독립적으로 머지 가능

<img width="400" height="300" alt="image" src="https://substackcdn.com/image/fetch/$s_!9sjB!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F4fe7a095-0821-4d63-9ecd-0c4ce78f2f96_1600x953.png" /> <img width="300" height="300" alt="image" src="https://substackcdn.com/image/fetch/$s_!wKv0!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe214926c-c8a6-49a7-b67d-4880a3af5ce1_1464x1124.png" />

---

## Stacked PR 사용 방법

### 1. 첫 번째 PR 생성

```bash
# main 브랜치에서 작업 시작
$ git switch main
$ git pull origin main

# 첫 번째 기능 브랜치 생성
$ git switch -c feature-a-1
$ git commit -m "feat: 작업 A-1 구현"
$ git commit -m "feat: 작업 A-1 추가 기능"

# PR 생성 (base: main)
$ git push origin feature-a-1
```

### 2. 두 번째 PR 생성 (첫 번째 PR이 머지되기 전)

```bash
# 첫 번째 브랜치에서 두 번째 브랜치 분기
$ git switch feature-a-1
$ git switch -c feature-a-2
$ git commit -m "feat: 작업 A-2 구현"
$ git commit -m "feat: 작업 A-2 추가 기능"

# PR 생성 시 base 브랜치를 feature-a-1로 설정
$ git push origin feature-a-2
```

> [!IMPORTANT]
> 두 번째 PR을 생성할 때 **base 브랜치를 `main`이 아닌 `feature-a-1`로 설정**해야 합니다.   
> GitHub에서 PR 생성 시 "base" 드롭다운에서 이전 브랜치를 선택하세요.

### 3. PR Base 수정하기

기본적으로 GitHub는 `main` 브랜치를 base로 설정합니다.  
Stacked PR을 사용할 때는 **반드시 이전 PR 브랜치를 base로 설정**해야 합니다.

<img width="883" height="673" alt="image" src="https://github.com/user-attachments/assets/dd14c97c-8c9e-4875-834a-e7f3251f749b" />

**잘못된 예시 (base: main)**
- diff1의 변경사항까지 함께 보임
- 실제 변경사항을 파악하기 어려움

**올바른 예시 (base: feature-a-1)**
- diff2의 변경사항만 명확하게 보임
- 리뷰가 용이함

<img width="879" height="643" alt="image" src="https://github.com/user-attachments/assets/7f3b8e5b-f114-411d-ae9d-a5234d37dca0" />

---

## 충돌 해결

이미 여러 diff로 분기한 상태에서 이전 diff가 리뷰 과정에서 변경되었다면, 이후 diff들에서 충돌이 발생할 수 있습니다.

### Interactive Rebase 사용

충돌 해결에는 **Interactive Rebase** 방식을 사용합니다.

> **Merge vs Rebase**  
> - **Merge**: 서로 다른 두 브랜치를 합치는 개념  
> - **Rebase**: "네 뿌리는 이거야"처럼 새로운 곳에 뿌리를 내리게 하는 개념  
>   
> Stacked PR의 맥락에서는 rebase가 더 적합합니다.

### 충돌 해결 예시

```bash
# 작업 흐름
$ git switch -c a-1
$ git commit  # 작업 A-1
$ git commit
$ git commit

$ git switch -c a-2  # a-1에서 분기
$ git commit  # 작업 A-2
$ git commit
$ git commit

# a-1이 리뷰 과정에서 수정되고 main에 머지된 상태
$ git switch a-2
$ git rebase a-1  # 또는 git rebase main
```

**충돌 발생 시**

```bash
$ git rebase -i a-1  # Interactive Rebase로 충돌 지점 확인
# 충돌 해결 후
$ git rebase --continue
```

### 시각적 예시

<img width="500" height="650" alt="image" src="https://github.com/user-attachments/assets/87ceb85d-9cf7-4574-b2a3-bfb6ed023892" />

위 이미지는 다음 과정을 거쳤습니다.

```
$ git switch -c a-1
$ git commit
$ git commit
$ git commit

$ git switch -c a-2
$ git commit
$ git commit
$ git commit

$ git switch main
$ git commit

$ git switch a-1
$ git commit

$ git switch main
$ git merge a-1

$ git switch a-2
$ git rebase a-1
```

- `a-1`을 완료 후 PR을 올리고
- `a-2`를 진행 중
- `a-1` 리뷰 과정에서 수정이 있었고
- `a-1`이 `main`에 머지된 상태에서
- `a-2`를 `a-1`로 rebase한 상태

> [!TIP] 
> `a-2`를 `main`으로 rebase할 수도 있지만,  
> 기능의 맥락(`a-2`는 `a-1`에 의존)에 따른다면 `a-1`로 rebase하는 것이 더 적합합니다.

---

## GitHub 설정

### 1. Automatically delete head branches

PR이 머지되었을 때 자동으로 브랜치를 삭제하도록 설정합니다.

> **설정 위치**: Repository Settings → General → Pull Requests

<img width="881" height="153" alt="image" src="https://github.com/user-attachments/assets/bd56311f-37cc-4768-a72c-f04c47c92bcc" />

**이유**  
처음 생성했던 diff가 머지되었을 때, 두 번째 diff가 diff1을 base로 하지 않도록 하기 위함입니다.  
머지 후 헤드 브랜치가 삭제되면 자동으로 `main`을 base로 변경됩니다.

### 2. Default commit message

머지되었을 때 어떤 내용인지 `commit message`로 더 쉽게 파악하기 위해 `merge default message`를 PR 제목으로 수정합니다.

> **설정 위치**: Repository Settings → General → Pull Requests

<img width="880" height="579" alt="image" src="https://github.com/user-attachments/assets/82d26da0-32ca-4d28-b919-bf6d48ab6618" />

---

## 참고 자료

- [Jeremy's Blog : Stacked Diffs(Stacked PR)](https://sungjk.github.io/2024/03/17/stacked-diffs.html)
- [Stacked Diffs (and why you should know about them)](https://newsletter.pragmaticengineer.com/p/stacked-diffs)
- [Interactive Rebase - Git 공식 문서](https://git-scm.com/book/en/v2/Git-Tools-Rewriting-History)
- [Learn Git Branching](https://learngitbranching.js.org/)

---

Made with 🐥 by **Team Haping**