Hello World 프로젝트는 컴퓨터 프로그래밍의 오랜 전통입니다. 새로운 것을 배울 때 시작하는 간단한 연습입니다. 
GitHub를 시작하겠습니다!

다음 방법을 배우게됩니다.

* 리포지토리 생성 및 사용
* 새로운 브렌치 시작 및 관리
* 파일을 변경하고 커밋으로 GitHub에 푸시하십시오.
* 풀 요청 열기 및 병합

## What is GitHub?

***

GitHub는 버전 제어 및 협업을위한 코드 호스팅 플랫폼입니다. 이것은 당신과 다른 사람들이 어디서나 프로젝트에 협력 할 수 있습니다.

이 튜토리얼에서는 리포지토리, 브랜치, 커밋 및 풀 요청과 같은 GitHub 필수 사항에 대해 설명합니다. 자신 만의 Hello World 리포지토리를 만들고 코드를 만들고 검토하는 일반적인 방법인 GitHub의 "pull request" flow 를 배우게됩니다.

## 코딩은 없음

> 팁 : 이 안내서를 별도의 브라우저 창 (또는 탭)에서 열면 자습서의 단계를 완료하는 동안 볼 수 있습니다.

## Step 1. Create a Repository

***
repository는 일반적으로 단일 프로젝트를 구성하는 데 사용됩니다. repository에는 프로젝트에 필요한 모든 폴더와 파일, 이미지, 비디오, 스프레드 시트 및 데이터 세트가 포함될 수 있습니다. README 또는 프로젝트 정보가 포함 된 파일을 포함하는 것이 좋습니다. GitHub를 사용하면 new repository 만들 때 동시에 쉽게 추가 할 수 있습니다. 라이센스 파일과 같은 다른 일반적인 옵션도 제공합니다.

_hello-world_ Repository는 아이디어, 리소스를 저장하거나 다른 사람들과 공유하고 토론하는 장소가 될 수 있습니다.

### To create a new repository

1. 오른쪽 상단에서 아바타 나 ID 아이콘 옆에있는 + 를 클릭 한 다음 new repository를 선택하십시오.
2. Repository name에  hello-world로 지정하십시오.
3. Description에 간단한 설명을 작성하십시오.
4. Initialize this repository with a README 를 체크하세요.

![](https://guides.github.com/activities/hello-world/create-new-repo.png)

### Create repository를 클릭하세요.

## Step 2. Create a Branch

*** 
Branching은 한 번에 다른 버전의 repository에서 작업하는 방법입니다.

기본적으로 repository에는 master라는 하나의 분기가 있으며 이는 기본 repository 이다. 우리는  Master Branch에 commit 하기전에 연습하고 편집하기 위해 Branch를 사용합니다.

당신이 Master Branch 에 새로운 Branch 를 생생하면, 생성시점에 당신은 Master 를 복사 또는 스냅샷을 생성하는 것입니다.

당신이 당신의 branch 에서 작업하고 있는 동안에 누군가 Master Branch 에서 편집을 했다면, 당신은 누군가 편집한 것들을 끌어당길 수 있습니다.

아래 다이어그램는 다음과 같은 내용을 보여준다:
* The master branch
* "feature"라 불리는 A new branch (이 branch 에서 우리가 ‘feature work’를 하고 있는 중이기 때문에)
* "feature"가 "master"에 병합되기전의 진행과정이다.

![](https://guides.github.com/activities/hello-world/branching.png)

아래와 같이 다른 버전의 파일을 저장 한 적이 있습니까? 

* story.txt
* story-joe-edit.txt
* story-joe-edit-reviewed.txt

"branch" 들은 GitHub repository 에서 유사한 목적을 당성합니다.

여기 GitHub에서 우리의 개발자들, 작가들과 디자이너들은 "master"로부터 생성된 "branch"를 통해 버그 수정 및 기능 개선 작업을 한다. 작업이 완료되면, GitHub 직원들은 각자의 branch를  "master"에 병합한다.

## Step 3. Make and commit changes

축하합니다! 이제, 당신은 "master" 를 복사하여 편집가능한 당신의 "branch" 에서 "master"의 코드를 볼 수 있습니다.
몇 가지 수정을 해보겠습니다.

## Make and commit changes

1. "README.md" 파일을 클릭하십시오.
2. 편집을 하기 위해 "file view"의 오른쪽 상단에있는 연필 아이콘을 클릭하세요.
3. 편집기에서 약간의 수정을 하십시오.
4. 변경 사항을 설명하는 커밋 메시지를 작성하십시오.
5. "Commit changes" 버튼을 클릭하십시오.

![](https://guides.github.com/activities/hello-world/commit.png)

이러한 변경사항들은 당신의 "readme-edits" "brach"에 'README file'에만 적용될 것입니다.

## Step 4. Open a Pull Request

잘하셨습니다!
당신은 "master"에서 생성된 "branch"에 변경작업을 했기 때문에, 당신은 "pull request"를 할 수 있습니다.

"pull request" 는 GitHub에서 협업의 핵심입니다. 예를 들어 당신이 B에게 변경작업을 "pull request"하면, 당신은 B의 branch에 당신이 작업한 변경사항 병합시키고, B는 당신의 변경작업을 "pull in"해서 검토할 것입니다.  

"pull request"는 당신과 B의 "branch"의 내용의 차이점을 보여줍니다. 그리고 변경,추가,삭제 작업들은 녹색과 빨간색으로 보일 것입니다.

당신이 "commit"을 하자마자, 심지어 코드가 완성되기 전에  "pull request"와 토론을 시작할 수 있습니다.  
 
당신의 "pull request" 메세지에 "GitHub's @mention system" 을 이용하여, 당신은 언제든지 특정 사람 또는 팀으로부터 피드백을 요청할 수 있다. 

당신은 또한 당신의 repository 에서 "pull requests"를 하고, 스스로 변경작업들을 병합할 수 있다. 
큰 프로젝트에서 일하기 전에  GitHub flow를 배우는 최고의 방법이다.

## Open a Pull Request for changes to the README(추후 작업 예정)


## Step 5. Merge your Pull Request

마지막 단계에서 당신의 "readme-edits" branch 를 master branch로 병합시킬 시간입니다.

1. 녹색 "Merge pull request" 버튼을 클릭한다(마스터에 변경작업을 병합시키기 위함).
2. "Confirm merge"을 클릭하십시오.
3. 퍼플색 박스에서 "Delete branch" 를 클릭하세요(변경사항이 통합되었으므로, 당신의 branch는 삭제함).


## 축하합니다.

이 튜토리얼을 마치면서, 당신은 GitHub에 프로젝트를 생성하고 "pull request" 하는 것을 배웠습니다.

이 튜토리얼에서 수행한 작업은 다음과 같습니다.
* 오픈 소스 repository 생성
* 새로운 branch 시작 및 관리
* 파일을 변경하고 해당 변경 사항을 GitHub에 커밋
* "pull request" 작업 및 병합

GitHub profile을 살펴보시면, 당신의 새로운 공헌 광장을 볼 수 있을 것입니다!

"pull request"의 기능에 대해 더 배우기 위해 우리는 "GitHub flow Guide"를 읽는 것을 추천합니다.

당신은 또한 GitHub Explore 를 방문하여 Open Source 프로젝트에 참여할 수 있습니다.












