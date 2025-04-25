# 협업 가이드

- [협업 가이드](#협업-가이드)
  - [0. 용어 정리](#0-용어-정리)
    - [0.1 Git이란?](#01-git이란)
    - [0.2 GitHub이란?](#02-github이란)
  - [1. 기본 개념 이해하기](#1-기본-개념-이해하기)
    - [1.1 Repository (저장소)](#11-repository-저장소)
    - [1.2 Add](#12-add)
    - [1.3 Commit](#13-commit)
    - [1.4 Push](#14-push)
    - [1.5 Pull](#15-pull)
    - [1.6 Branch](#16-branch)
    - [1.7 Merge](#17-merge)
  - [2. 실제 협업 과정 설명](#2-실제-협업-과정-설명)
    - [2.1 Git Flow](#21-git-flow)
    - [2.2 Issue란?](#22-issue란)
      - [2.2.1 issue 생성 방법](#221-issue-생성-방법)
    - [2.3 Branch 활용에 대해서 알아보기](#23-branch-활용에-대해서-알아보기)
      - [2.3.1 issue 에서 브랜치 생성하기](#231-issue-에서-브랜치-생성하기)
    - [2.4 Add - Commit - Push - Pull Request 작업 흐름](#24-add---commit---push---pull-request-작업-흐름)
  - [3. Commit Convention](#3-commit-convention)
  - [4. Branch Convention](#4-branch-convention)


## 0. 용어 정리

Git과 GitHub을 처음 접하는 분들을 위해 기본 용어부터 알아봅시다.

### 0.1 Git이란?

Git은 버전 관리 시스템(Version Control System)입니다. 쉽게 말해서, 우리가 작업하는 파일의 변경 사항을 기록하고 관리해주는 도구입니다.

예를 들어볼게요. 여러분이 레포트를 작성한다고 생각해봅시다:

- 레포트_초안.docx
- 레포트_수정1.docx
- 레포트_수정2.docx
- 레포트_최종.docx
- 레포트_진짜최종.docx
- 레포트_진짜진짜최종.docx

이런 식으로 파일을 관리해본 경험이 있나요? Git은 이런 버전 관리를 자동으로, 그리고 훨씬 효율적으로 해줍니다. 

레포트 파일이 여러 개일 필요없이, 하나의 레포트 파일만으로 초안, 수정1,수정2, 최종, 진짜최종... 등등의 버전을 관리할 수 있게 도와줍니다.

### 0.2 GitHub이란?

GitHub은 Git을 기반으로 한 **원격 저장소 호스팅 서비스**입니다. 쉽게 말해서, 내 컴퓨터에 있는 레포트 파일을 인터넷 상의 저장소에 올려서 다른 사람들과 공유하고 함께 작업할 수 있게 해주는 서비스입니다. 

## 1. 기본 개념 이해하기

Git의 기본 개념을 하나씩 알아봅시다.

### 1.1 Repository (저장소)

Repository(줄여서 'repo'라고도 함)는 프로젝트의 모든 파일과 각 파일의 변경 이력이 저장되는 장소입니다. 두 종류가 있습니다:

1. **Local Repository**: 내 컴퓨터에 있는 저장소
2. **Remote Repository**: GitHub 같은 서비스에 있는 원격 저장소

### 1.2 Add

작업을 하다 보면 여러 파일을 수정하게 될 텐데, Git에게 "이 파일들의 변경사항을 기록해줘"라고 알려주는 과정이 필요합니다. 이 과정을 **Staging** 또는 **Add**라고 합니다.

예를 들어, 프로젝트에서 `index.html`과 `style.css` 파일을 수정했다고 해봅시다. Git에게 이 두 파일의 변경사항을 기록하라고 알려주려면:

```bash
git add index.html style.css
```

또는 모든 변경사항을 한번에 추가하려면:

```bash
git add .
```

### 1.3 Commit

<img width="500" alt="커밋 그림" src="https://github.com/user-attachments/assets/1c490adb-db13-4223-b646-ce8ebbf69ed6" />

Commit은 "변경사항을 저장"하는 행위입니다. Add로 선택한 파일들의 변경사항을 실제로 Git 저장소에 기록하는 작업입니다.

Commit은 일종의 "저장 포인트"라고 생각하면 됩니다. 나중에 이 저장 포인트로 돌아갈 수 있습니다.

```bash
git commit -m "로그인 기능 구현 완료"
```

여기서 `-m` 뒤에 오는 문자열은 "커밋 메시지"로, 이 변경사항이 무엇인지 설명하는 내용입니다.

예시 상황을 생각해봅시다:

1. 레포트 작성을 레포트_최종.docx 까지 작성을 하고 커밋을 했다면
2. 레포트_최종.docx의 많은 양을 수정해서 레포트_진짜최종.docx로 저장 했더라도,  이전 커밋 상태로 돌아가서 레포트_최종.docx 수 있습니다.

### 1.4 Push

Push는 내 Local Repository의 변경사항(커밋)을 Remote Repository(GitHub 등)에 업로드하는 것입니다.

```bash
git push origin main
```

이 명령어는 "origin"이라는 원격 저장소의 "main" 브랜치에 내 변경사항을 업로드하라는 의미입니다.

Push를 하면 다른 팀원들이 내가 작업한 내용을 볼 수 있고, 내 코드를 가져갈 수 있게 됩니다.

### 1.5 Pull

Pull은 Remote Repository의 변경사항을 내 Local Repository로 가져오는 것입니다.

```bash
git pull origin main
```

이 명령어는 "origin" 원격 저장소의 "main" 브랜치에 있는 최신 변경사항을 내 로컬 저장소로 가져오라는 의미입니다.

다른 팀원이 작업한 내용을 내 컴퓨터로 가져올 때 사용합니다.

### 1.6 Branch

<img width="500" alt="커밋 그림" src="https://github.com/user-attachments/assets/80a3f0a0-9cc9-4c6a-8a3c-36fb75c8f6a6" />

Branch(브랜치)는 독립적인 작업 공간이라고 생각하면 됩니다.

예를 들어 세 명이 동시에 같은 프로젝트를 작업한다고 생각해봅시다:
- 원지섭: 로그인 기능
- 최연수: 게시판 기능
- 최서진: 프로필 관리 기능

세 사람이 모두 같은 코드에서 시작하지만, 각자 다른 기능을 개발해야 합니다. 이때 각자의 브랜치를 만들어서 작업하면, 서로의 작업에 영향을 주지 않고 독립적으로 개발할 수 있습니다.

```bash
# 브랜치 생성 및 전환
git checkout -b feature/jiseob/#1
```

이렇게 하면 "feature/jiseob/#1"이라는 새 브랜치가 생성되고, 그 브랜치로 작업 공간이 전환됩니다.

### 1.7 Merge

각자의 브랜치에서 작업을 완료한 후에는, 이 변경사항을 메인 브랜치(보통 main이나 develop)에 합쳐야 합니다. 이 과정을 **Merge**라고 합니다.


실무에서는 보통 GitHub의 Pull Request 기능을 통해 Merge를 진행합니다. 이에 대해서는 뒤에서 더 자세히 설명하겠습니다.



## 2. 실제 협업 과정 설명

### 2.0 협업 전 필수 설정

작업 전에, 본인 프로젝트에서 팀 깃허브를 원격 저장소로 설정해야합니다!

다음 명령어를 본인 프로젝트 폴더에서 git bash를 연 뒤, 실행시켜 주세요.

```
# 깃 저장소 생성
git init

# 깃에서 사용자를 식별할 수 있게 세팅
git config --global user.name [본인 깃허브 username]

git config --global user.email [본인 깃허브 email]

# 잘 설정됐는지 확인
git config user.name

git config user.email

# 깃의 원격 저장소를 우리 팀 레포로 설정
git remote add origin https://github.com/pknu-wap/Trace_Backend.git

# 팀 레포 링크가 나오면 잘 설정된 것.
git remote -v
```

### 2.1 Git Flow

기본적으로 Git Flow 전략을 이용합니다. 작업 시작 시 선행되어야 할 작업은 다음과 같습니다.

```
1. Issue를 생성합니다.
2. feature Branch를 생성합니다.
3. Add - Commit - Push - Pull Request 의 과정을 거칩니다.
4. Pull Request가 작성되면 작성자 이외의 다른 팀원이 Code Review를 합니다.
5. Code Review가 완료되면 Pull Request 작성자가 develop Branch로 merge 합니다.
6. merge된 작업이 있을 경우, 다른 브랜치에서 작업을 진행 중이던 개발자는 본인의 브랜치로 merge된 작업을 Pull 받아옵니다.
7. 종료된 Issue와 Pull Request의 Label과 Project를 관리합니다.
```

### 2.2 Issue란?

이슈(Issue)란 프로젝트에서 작업해야할 단위라고 할 수 있습니다.

개발해야하는 기능 발생, 수정해야할 사항 버그 발생, 리팩터링 해야하는 코드 발생 등 프로젝트에서 발생되는 작업들을 이슈로 생성하여 관리합니다.

이슈를 생성하여 관리하면, 이슈에 대한 커밋 내역들을 하나의 이슈 페이지에서 관리가 가능하며 어떤 작업을 해야하는 지, 누가 해야하는 지, 얼마나 진행됐는 지 등에 대한 정보를 한 곳에 묶어서 관리할 수 있습니다.

또한 코멘트 기능을 통해 서로의 의견을 주고 받을 수 있어 작업을 단위로 구분하여 협업 및 관리하기 편하도록 도와줍니다.

추가적으로 이슈 생성 시, 이슈번호가 부여되는데 이를 통해 이슈 관리가 가능합니다.

#### 2.2.1 issue 생성 방법
<img width="700" alt="이슈 생성 1" src="https://github.com/user-attachments/assets/124ce255-77f8-4b15-a916-4b87eea156e0" /> <br>

new issue 버튼 클릭<br>
<br>
<img width="500" alt="이슈 생성 2" src="https://github.com/user-attachments/assets/7fbb1739-56c0-41a7-a943-6e8ddc10e180" /><br>
custom template 선택<br>
<br>
<img width="500" alt="이슈 생성 3" src="https://github.com/user-attachments/assets/883bc78a-7d26-46b0-8f57-d0b249881c2d" /><br>


[FEATURE/FIX/REFACTOR/CHORE]: 이슈 제목에서

기능 구현은 **FEATURE**  
버그 픽스는 **FIX**  
리팩터링은 **REFACTOR**  
그 외의 잡일은 **CHORE** 

### 2.3 Branch 활용에 대해서 알아보기

브랜치는 사용자가 독립적으로 작업을 진행할 수 있도록 돕는 작업 흐름입니다.

하나의 개발 프로젝트에 참여하는 개발자 A, B가 동시에 작업해야 하는 경우, 개발자 A가 먼저 작업을 완료한 뒤, 개발자 B가 이어서 순차적으로 작업할 만큼 현실에서는 넉넉한 시간을 주지 않습니다. 개발 기간 동안 개발자 A와 B가 담당할 기능을 미리 정하고 동시에 작업하는 경우가 대부분입니다.

깃에서 브랜치는 여러 작업을 각각 독립된 공간에서 진행할 수 있도록 하는 기능입니다. 하나의 브랜치는 독립된 워크스페이스, 인덱스, 로컬 레포지토리를 가집니다.

보통 main이라는 기본 브랜치 위에서 작업하며, 브랜치 위에 새로운 브랜치를 생성해 독립된 작업 공간을 만들 수 있습니다. 이처럼 브랜치를 이용하면 하나의 프로젝트에서 여러 사람이 동시에 본인의 작업을 진행할 수 있습니다.  

#### 2.3.1 issue 에서 브랜치 생성하기

<img width="500" alt="이슈에서 브랜치 생성" src="https://github.com/user-attachments/assets/6cb8294a-f226-48a1-80c9-4ef54c65a0fc" />

작업하고자 하는 이슈에 들어간 뒤, create a branch 글자 클릭

<img width="500" alt="브랜치 네이밍" src="https://github.com/user-attachments/assets/8030b983-3621-4992-8c2e-c516be44f315" />

branch name은 convention이 있으니 참고해주세요.

링크 : [4. Branch Convention](#4-branch-convention)

branch source는 develop



### 2.4 Add - Commit - Push - Pull Request 작업 흐름

기본적인 작업 흐름을 간단히 설명드릴게요.

1. **작업 시작하기**
```
User@DESKTOP-TG1RENQ MINGW64 ~/Desktop/test
$ git clone https://github.com/pknu-wap/Trace_Backend.git
Cloning into 'Trace_Backend'...
remote: Enumerating objects: 508, done.
remote: Counting objects: 100% (284/284), done.
remote: Compressing objects: 100% (151/151), done.
remote: Total 508 (delta 102), reused 226 (delta 65), pack-reused 224 (from 1)
Receiving objects: 100% (508/508), 110.52 KiB | 18.42 MiB/s, done.
Resolving deltas: 100% (171/171), done.

User@DESKTOP-TG1RENQ MINGW64 ~/Desktop/test
$ cd Trace_Backend

User@DESKTOP-TG1RENQ MINGW64 ~/Desktop/test/Trace_Backend (main)
$ git remote update

User@DESKTOP-TG1RENQ MINGW64 ~/Desktop/test/Trace_Backend (main)
$ git branch -a
* main
  remotes/origin/HEAD -> origin/main
  remotes/origin/develop
  remotes/origin/feature/jiseob/#15
  remotes/origin/feature/jiseob/#19
  remotes/origin/feature/jiseob/#21
  remotes/origin/main

User@DESKTOP-TG1RENQ MINGW64 ~/Desktop/test/Trace_Backend (main)
$ git checkout -t origin/feature/jiseob/#21
Switched to a new branch 'feature/jiseob/#21'
branch 'feature/jiseob/#21' set up to track 'origin/feature/jiseob/#21'.

User@DESKTOP-TG1RENQ MINGW64 ~/Desktop/test/Trace_Backend (feature/jiseob/#21)

```

    - 브랜치 이름에 대한 컨벤션은 다음을 확인해주세요 : [4. Branch Convention](#4-branch-convention)

2. **코드 작성 및 변경**
   - 이제 원하는 만큼 코드를 작성하고 변경합니다.
   - 즉, 이슈에서 할당한 작업을 시행합니다.

3. **변경사항 확인**
   ```bash
   git status
   ```
   - 이 명령어로 어떤 파일이 변경되었는지 확인할 수 있습니다.

4. **변경사항 스테이징(Add)**
   ```bash
   git add .  # 모든 변경사항 추가
   # 또는
   git add 파일명1 파일명2  # 특정 파일만 추가
   ```

5. **변경사항 커밋(Commit)**
   ```bash
   git commit -m "[FEATURE] 로그인 기능 구현"
   ```
   - 커밋 메시지에 대한 convention도 따로 있으니 참고해주세요.

6. **원격 저장소에 푸시(Push)**
   ```bash
   git push origin feature/jiseob/#1
   ```
   - 이렇게 하면 GitHub의 원격 저장소에 내 변경사항이 업로드됩니다.

7. **Pull Request 생성**
   - GitHub 웹사이트에서 "New Pull Request" 버튼을 클릭하여 PR을 생성합니다.
   - 보통 feature 브랜치를 develop 브랜치로 merge하도록 요청합니다.
   - PR 템플릿에 맞게 작성해주시면 됩니다!

8. **Code Review 및 Merge**
   - 다른 팀원들이 코드를 리뷰하고 피드백을 줍니다.
   - 모든 리뷰가 완료되면 "Merge" 버튼을 눌러 변경사항을 develop 브랜치에 병합합니다.

9. **작업 후 정리**
   - 병합이 완료되면 로컬에서 다음 명령어를 실행합니다: 
  
   <br>

   ```bash
   # develop 브랜치로 이동
   git checkout develop
   # 현재 develop 브랜치에 원격 develop 브랜치 내용 가져오기 
   git pull origin develop
   # 작업이 완료된 브랜치 삭제
   git branch -d feature/my-feature  
   ```

## 3. Commit Convention


- **[CHORE]**: 동작에 영향 없는 코드 or 변경 없는 변경사항(주석 추가 등) or 라이브러리 추가, 새로운 파일 생성
- **[FEATURE]**: 새로운 기능 구현
- **[FIX]**: 버그, 오류 해결
- **[DOCS]**: README나 WIKI 등의 문서 수정
- **[REFACTOR]**: 코드 구조 개선
- **[STYLE]**: 주로 문법의 오류나 타입의 변경, 이름 변경시
- **[MERGE]**: 다른 브랜치와 병합

commit 양식 :

```
git commit -m "#이슈번호 [위에서 선택] 세부 사항 입력"
```

예시:
```bash
git commit -m "#1 [FEATURE] 회원가입 기능 완료"
```
<br>

## 4. Branch Convention

어떤 **작업**을 하고 있는 브랜치인지, **누가** 작업하고 있는지, 

어떤 **이슈**에 대해서 작업하고 있는지 한눈에 확인하기 위해서

브랜치의 네이밍도 컨벤션으로 정해놓습니다. 

#### Branch Convention

```
- [develop] : 최종 배포
- [feature] : 기능 추가
- [fix] : 에러 수정, 버그 수정
- [docs] : README, 문서
- [refactor] : 코드 리펙토링 (기능 변경 없이 코드만 수정할 때)
- [chore] : gradle 세팅, 위의 것 이외에 거의 모든 것

```

ex) feature/jiseob/#6

-> 기능 추가하는 작업, 원지섭이 작업하고 있고, 6번 이슈에 대해서 작업하고 있다는 뜻