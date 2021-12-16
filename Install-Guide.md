# 프로그램 설치 방법

참고 동영상: [유튜브 - 소고기 프로젝트 채널](https://youtu.be/htLnj7X3ZLA)

## 도커 설치
```
$ sudo apt install docker.io
$ sudo usermod -aG docker $USER

( docker-compose 설치 )
$ sudo apt install python3-pip
$ pip3 install docker-compose

( Raspbian 에서 Collecting docker[ssh]>=5 (from docker-compose) 관련 에러 날 경우 )
$ pip3 install "docker-compose<1.28"
```

## docker-compose.yml 파일 준비

Raspberry Pi 4 (2GB) 이상이면 MySQL 과 MongoDB 를 같이 설치해도 괜찮습니다.

이 [docker-compose.yml](https://github.com/beefproj/beefproj.github.io/raw/main/sample/docker-compose.yml) 파일을 다운로드 한 후에 
그 디렉토리에서 (필요시 비밀번호 등 내용 수정)
```
$ docker-compose up -d

( docker-compose 실행파일에 PATH가 안걸려 있을 경우 )
$ ~/.local/bin/docker-compose up -d
```
를 실행시켜서 에러가 없으면 라즈베리파이 셋팅은 끝입니다.

### Raspberry Pi 2 또는 3 의 경우

램이 1GB 라서 MongoDB 까지 설치하기엔 버거우므로 무료 MongoDB Atlas를 쓰기로 하고, (Atlas가 처음이신 분은 아래 참고)

이 [docker-compose_1gb.yml](https://github.com/beefproj/beefproj.github.io/raw/main/sample/docker-compose_1gb.yml) 파일을 다운로드 한 후, DSN_MONGO를 수정합니다. 형식은 다음과 같습니다:

```
mongodb+srv://<몽고DB유저명>:<몽고DB암호>@cluster0.av11u.mongodb.net/myFirstDatabase?retryWrites=true&w=majority
```
_(Atlas 화면에서 Connect 눌러서 나오는 여러 접속스트링 중 "mongodb+srv" 로 된 것을 복사해 ID/PW 만 고치면 됩니다. DB이름은 크게 중요하지 않습니다.)_

DSN_MONGO 부분을 수정/저장 후 docker-compose.yml 로 rename 하고, 위와 같이 docker-compose up -d 를 실행시킵니다.


***

## MongoDB Atlas 셋업

1. https://www.mongodb.com/try 에서 회원 가입을 하고 Atlas 페이지로 가서 Build a Database 버튼을 클릭합니다. 

![Mongo1](https://raw.githubusercontent.com/beefproj/beefproj.github.io/main/img/mongo_atlas1.webp?raw=true)

2. FREE 서비스를 선택합니다.

![Mongo2](https://raw.githubusercontent.com/beefproj/beefproj.github.io/main/img/mongo_atlas2.webp?raw=true)

3. 구글클라우드 및 서울을 선택하고 Create Cluster 버튼을 클릭합니다. (현재는 GCP만 서울 리전이 지원됩니다.)

![Mongo3](https://raw.githubusercontent.com/beefproj/beefproj.github.io/main/img/mongo_atlas3.webp?raw=true)

4. 데이터베이스 사용자 ID/PW 를 입력하고 생성합니다. (사이트 가입할때 사용된 ID/PW 와 다른 것입니다.)

![Mongo4](https://raw.githubusercontent.com/beefproj/beefproj.github.io/main/img/mongo_atlas4.webp?raw=true)

5. 아까 초기 Atlas 화면으로 오면 Connect 버튼이 생겼습니다. 클릭합니다.

![Mongo5](https://raw.githubusercontent.com/beefproj/beefproj.github.io/main/img/mongo_atlas5.webp?raw=true)

6. 접근 IP주소를 설정합니다. 고정IP를 쓰는 분이 아니라면 세번째 Allow Access from Anywhere 를 선택합니다.

![Mongo6](https://raw.githubusercontent.com/beefproj/beefproj.github.io/main/img/mongo_atlas6.webp?raw=true)

7. IP 주소 범위를 지정할 수 있는데, 잘 모르면 그냥 놔두고 Add IP Address 버튼을 클릭합니다.

![Mongo7](https://raw.githubusercontent.com/beefproj/beefproj.github.io/main/img/mongo_atlas7.webp?raw=true)

8. Choose a connection method 버튼을 누릅니다. (위 IP 대역 설정을 마친 후엔 5번 단계후 바로 9번 화면으로 가게 됩니다.)

![Mongo8](https://raw.githubusercontent.com/beefproj/beefproj.github.io/main/img/mongo_atlas8.webp?raw=true)

9. 가운데 Connect your application 을 선택합니다.

![Mongo9](https://raw.githubusercontent.com/beefproj/beefproj.github.io/main/img/mongo_atlas9.webp?raw=true)

10. driver와 version 무엇을 고르던 상관은 없고 "mongodb+srv" 로 시작하는 것이면 됩니다.

![Mongo10](https://raw.githubusercontent.com/beefproj/beefproj.github.io/main/img/mongo_atlas10.webp?raw=true)

복사 버튼을 누르고 위 docker-compose.yml 파일에 붙여넣고 비밀번호 <password> 부분을 편집합니다. myFirstDatabase 부분을 수정해도 되는데 안해도 상관없습니다.

## 이베스트증권 모의투자 설정

1. 이베스트 증권사 홈페이지는 ActiveX를 몇개 설치하고 Internet Explorer 로 봐야만 모든 기능에 접근 가능합니다. 일단 가입을 했으면 모의투자 신청은 핸드폰 인터넷으로도 가능합니다.
 
2. https://m.ebestsec.co.kr 을 방문하여 로그인한 후, 우측 상단 메뉴 버튼을 누르면 아래와 같이 나옵니다. 모의투자 메뉴를 선택합니다.

![Ebestsec1](https://github.com/beefproj/beefproj.github.io/blob/main/img/ebestsec1.webp?raw=true)
 
3. 다음 화면에서 모의투자 참가 신청/취소 메뉴를 선택합니다.

![Ebestsec2](https://github.com/beefproj/beefproj.github.io/blob/main/img/ebestsec2.webp?raw=true)

4. 모의투자 ID는 이베스트 증권 가입할때 사용한 ID와 같습니다. 비밀번호는 초기 투자원금을 설정하며 새로 만들어야 합니다. 이 ID/PW 를 API Proxy 설정에서 모의투자서버란에 입력합니다.

![ApiProxy1](https://github.com/beefproj/beefproj.github.io/blob/main/img/apiproxy1.webp?raw=true)


## 슬랙 연동

1. 슬랙 무료 서비스에 가입 후 좌측 상단의 제목을 클릭하여 Manage apps 메뉴를 선택합니다.

![Slack1](https://github.com/beefproj/beefproj.github.io/blob/main/img/slack_webhook1.png?raw=true)

2. 다음 화면에서 Build 링크를 클릭합니다.

![Slack2](https://github.com/beefproj/beefproj.github.io/blob/main/img/slack_webhook2.png?raw=true)

3. Create an App 버튼을 클릭합니다.

![Slack3](https://github.com/beefproj/beefproj.github.io/blob/main/img/slack_webhook3.png?raw=true)

4. From scratch 를 선택합니다.

![Slack4](https://github.com/beefproj/beefproj.github.io/blob/main/img/slack_webhook4.png?raw=true)

5. App Name 을 입력하고 workspace 를 선택합니다.

![Slack5](https://github.com/beefproj/beefproj.github.io/blob/main/img/slack_webhook5.png?raw=true)

```
App Name 에 띄워쓰기가 적용된 한글 이름은 잘 안된적이 있습니다. 그럴 경우 Back 해서 영어로 다시 입력하세요.
여러 슬랙에 로그인되어 있다면 workspace가 여러개 나올 수 있습니다. 만들때 입력한 이름을 잘 확인하세요.
```

6. Incoming Webhooks 를 선택합니다.

![Slack6](https://github.com/beefproj/beefproj.github.io/blob/main/img/slack_webhook6.png?raw=true)

7. 우측 상단 토글 버튼을 클릭해서 ON 으로 만들면 아래 버튼이 나옵니다. Add New Webhook to Workspace 버튼을 누릅니다.
 
![Slack7](https://github.com/beefproj/beefproj.github.io/blob/main/img/slack_webhook7.png?raw=true)

8. 메세지가 전달될 채널을 선택합니다.

![Slack8](https://github.com/beefproj/beefproj.github.io/blob/main/img/slack_webhook8.png?raw=true)

9. 다 끝났습니다. Copy 버튼을 누른 후 소고기프로젝트 서버 정보 화면에서 Hook URL 을 입력하세요.

![Slack9](https://github.com/beefproj/beefproj.github.io/blob/main/img/slack_webhook9.png?raw=true)

## 텔레그램 연동
1. 핸드폰에 텔레그램을 설치하고 대화 상대 찾기 버튼을 누릅니다.

![Telegram1](https://github.com/beefproj/beefproj.github.io/blob/main/img/telegram_bot1.webp?raw=true)

2. BotFather 를 검색합니다.

![Telegram2](https://github.com/beefproj/beefproj.github.io/blob/main/img/telegram_bot2.webp?raw=true)

3. BotFather 와 채팅을 시작합니다.

![Telegram3](https://github.com/beefproj/beefproj.github.io/blob/main/img/telegram_bot3.webp?raw=true)
```
* /newbot 을 입력하여 봇 만들기를 시작합니다.
* 봇 name 을 입력합니다.
* 봇 username 을 입력합니다 (반드시 bot으로 끝나야 합니다.)
* 봇이 생성되고 BotFather가 HTTP API 키를 알려줍니다. 서버 정보 화면에서 HTTP API 키 등록합니다.
```
4. 좀전에 등록한 bot을 찾아 대화를 시작합니다. 서버 셋업중 입력한 프록시앱 로그인 아이디를 입력합니다.

![Telegram4](https://github.com/beefproj/beefproj.github.io/blob/main/img/telegram_bot4.webp?raw=true)
```
/register <프록시앱 로그인 아이디>
```
5. 소고기 서버가 등록 완료 메세지를 보낼 것입니다.

6. 소고기 서버와 API Proxy 통신에 문제가 있을 경우 텔레그램으로 메세지가 경고 3분 간격으로 전송됩니다. (오전 8시부터 오후 4시 사이에만 전송됨)
집 밖에 있거나 하여 안드로이드 폰을 보고 조치를 취해줄 수 없는 경우에 해당 메세지를 더이상 보내지 않도록 해야 할 필요가 있는데요,
**/suppress** 나 **/roger** 를 입력하면 됩니다.

![Telegram5](https://github.com/beefproj/beefproj.github.io/blob/main/img/telegram_bot5.webp?raw=true)
