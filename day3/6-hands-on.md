# GitLab
## Repository 생성

### Nginx Repository 생성
GitLab 접속 > Projects > New project
#### Create blank project
Project name : {hostname}-nginx-repo
Project URL : URL(고정) / Users 선택
Visibility Level  : Public
Create project

### Nginx Helm Chart Repository 생성
GitLab 접속 > Projects > New project
#### Create blank project
Project name : {hostname}-Helm-repo
Project URL : URL(고정) / Users 선택
Visibility Level  : Public
Create project

### 1번 이미지 


### Repository main Branch Protect 제거
좌측 상단 메뉴 > Settings > Pepository settings > Protected branches > main Unprotect
Repository 2대 모두 적용
### 2번 이미지


## Repository Token 생성
좌측 상단 메뉴 > Access tokens > Add new token
Token name : nginx-token
Expiration date : X
Select a role : Owner
Select scopes : api, read_api, read_repository, write_repository, read_registry, write_registry 
Create

### Repository 2대 적




