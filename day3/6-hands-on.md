# GitLab
## Repository 생성

### Nginx Repository 생성
GitLab 접속 > Projects > New project
#### Create blank project
Project name : {hostname}-nginx-repo

Project URL : URL / Users 선택

Visibility Level  : Public

Create project

### Nginx Helm Chart Repository 생성
![gitlab](images/gitlab-1.png)

GitLab 접속 > Projects > New project

#### Create blank project
Project name : {hostname}-Helm-repo

Project URL : URL / Users 선택

Visibility Level  : Public

Create project




### Repository main Branch Protect 제거
![gitlab](images/gitlab-2.png)

좌측 상단 메뉴 > Settings > Pepository settings > Protected branches > main Unprotect

모든 Repository 적용



## Repository Token 생성
![gitlab](images/gitlab-3.png)

좌측 상단 메뉴 > Access tokens > Add new token

Token name : nginx-token

Expiration date : X

Select a role : Owner

Select scopes : api, read_api, read_repository, write_repository, read_registry, write_registry 

Create

Token Value 기록

Helm Chart Repository도 Token 생성


## Repository 원격 주소 연동
디렉토리 생성

$ mkdir -p ~/gitlab/nginx-repo
$ mkdir -p ~/gitlab/helm-repo


cd /gitlab/nginx-repo


## Repository 폴더 구조 생성






