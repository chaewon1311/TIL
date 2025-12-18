# 원격 저장소 이용하기

## 1. git clone
- 원격 저장소의 커밋 내역을 모두 가져와서, 로컬 저장소를 생성하는 명령어

- `git clone <원격 저장소 주소>`의 형태로 작성한다.
```bash
$ git clone https://github.com/edukyle/TIL.git
Cloning into 'TIL'...
remote: Enumerating objects: 3, done.
remote: Counting objects: 100% (3/3), done.
remote: Total 3 (delta 0), reused 3 (delta 0), pack-reused 0
Receiving objects: 100% (3/3), done.
```   
- git clone을 통해 생성된 로컬 저장소는 git init과 git remote add가 이미 수행되어 있습니다.

## 2. git pull

- 원격 저장소의 변경 사항을 가져와서, 로컬 저장소를 업데이트하는 명령어
- `git pull <저장소 이름> <브랜치 이름>`의 형태로 작성합니다.

```bash
$ git pull origin main
From https://github.com/edukyle/git-practice
 * branch            main     -> FETCH_HEAD
Updating 6570ecb..56809a9
Fast-forward
 README.md | 1 +
 1 file changed, 1 insertion(+)


[풀이]
git 명령어를 사용할건데, origin이라는 원격 저장소의 main 브랜치의 내용을 가져온다(pull).
```   

# Branch

`브랜치`란 나뭇가지처럼 여러 갈래로 작업 공간을 나누어 독립적으로 작업할 수 있도록 도와주는 Git의 도구다.

## 1. git branch

```bash
# 브랜치 목록 확인
$ git branch

# 원격 저장소의 브랜치 목록 확인
$ git branch -r

# 새로운 브랜치 생성
$ git branch <브랜치 이름>

# 특정 커밋 기준으로 브랜치 생성
$ git branch <브랜치 이름> <커밋 ID>

# 특정 브랜치 삭제
$ git branch -d <브랜치 이름> # 병합된 브랜치만 삭제 가능
$ git branch -D <브랜치 이름> # (주의) 강제 삭제 (병합되지 않은 브랜치도 삭제 가능)
```   

## 2. git switch

```bsah
# 다른 브랜치로 이동
$ git switch <다른 브랜치 이름>

# 브랜치를 새로 생성과 동시에 이동
$ git switch -c <브랜치 이름>

# 특정 커밋 기준으로 브랜치 생성과 동시에 이동
$ git switch -c <브랜치 이름> <커밋 ID>
```   

## 3. git merge

- 분기된 브랜치들을 하나로 합치는 명령어
- `git merge <합칠 브랜치 이름>`의 형태로 사용한다.
- Merge하기 전에 일단 다른 브랜치를 합치려는 메인 브랜치로 switch 해야한다.
  
```bash
# 1. 현재 branch1과 branch2가 있고, HEAD가 가리키는 곳은 branch1 입니다.
$ git branch
* branch1
  branch2

# 2. branch2를 branch1에 합치려면?
$ git merge branch2

# 3. branch1을 branch2에 합치려면?
$ git switch branch2
$ git merge branch1
```   

# Git workflow

- 분할하여 진행하는 작업에 적합하다.
- 원본 레지스토리(Github)에서 `clone` 으로 받아오거나 folk 기능으로 가져와 작업한다.
- 기능 구현이 완료되면, 원격 저장소에 해당 브랜치를 `push` 합니다.
- folk를 사용하는 경우, 본인의 레지스토리에 push한 다음, Pull Request를 요청한다.
- 병합이 완료되면 원격 저장소에서 병합이 완료된 브랜치는 삭제한다.