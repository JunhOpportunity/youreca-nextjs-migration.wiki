# Git flow Convention

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/c77b689e-2c1c-4a87-8551-170233e3494c/55cba592-7503-4ba4-bdfc-57bc06a09c5c/Untitled.png)

# 브랜치

## 메인 브랜치

### main(master)

> 실제 운영(배포)에 적용되어 출시되는 브랜치
> 

### develop

> 다음 출시 버전을 준비하며 개발하는 브랜치
> 

## 보조 브랜치

### feature

> 추가 기능들을 개발하는 브랜치
> 
- 이름 설정 : feature-*

### release

> 다음 출시 버전을 준비하며 QA를 진행하는 브랜치
> 
- 이름 설정 : release-*
- QA 이후에 main 브랜치로 병합한다.
- **★ 버전 태그(v1.0, v1.2)를 추가한다.**

### hotfix

> 실제 운영 중 발생한 버그를 수정하는 브랜치
> 
- 이름 설정 : hotfix-*

# 작업 순서

## 1. Issues 생성

> 개발하고자 하는 기능에 대한 이슈를 생성
> 
- 담당자
- 라벨

## 2. main 브랜치 최신화

```jsx
$ git switch main
$ (main) git fetch
$ (main) git pull origin main
```

## 3. 부모 feature 브랜치와 자식 feature 브랜치 생성

```jsx
// 부모 feature 브랜치 생성
develop]$ git checkout -b feature/10 -track develop
feature/10]$ git push origin feature/10

// 자식 feature 브랜치 생성
feature/10]$ () git  checkout -b feature/10-1 -track feature/10
```

## 4. 개발 진행 후 부모 feature 브랜치로 커밋 합치기

```jsx
$ git commit 

$ git hist // 또는 git log --pretty=oneline
$ git rebase -i HEAD~n // first squash 제외하고 나머지 다 `s` 상태로 만들기
$ git push -u origin [자식 브랜치명]
```

![Rebase 전](https://prod-files-secure.s3.us-west-2.amazonaws.com/c77b689e-2c1c-4a87-8551-170233e3494c/37b46d6b-9b19-4177-bbcb-138d61fc9f20/Untitled.png)

Rebase 전

![Rebase 후](https://prod-files-secure.s3.us-west-2.amazonaws.com/c77b689e-2c1c-4a87-8551-170233e3494c/c58a4d39-9d67-48b8-a457-d45955e3be3e/Untitled.png)

Rebase 후

## 5. 자식 브랜치 → 부모 브랜치 Merge를 위한 PR 생성

## 6. 위 과정 반복 후 부모 브랜치 작업 완료 시 부모 브랜치 → Develop 브랜치 Merge

```jsx
부모브랜치]$ git fetch develop
부모브랜치]$ git merge -no-ff develop
부모브랜치]$ git push [부모 브랜치명]
```

## 7. QA 진행하기

- Develop 브랜치 → Release 브랜치 생성 후 Release 브랜치 → Main 브랜치 Merge PR 생성

이때 Release 브랜치의 이름은 release-a.b.c 형태의 버전을 나타내야 한다.

```jsx
develop]$ git checkout -b release-a.b.c -track develop
release-a.b.c]$ git push origin release-a.b.c
```

z