# 프로그램 설치 방법

## 도커 설치
```
$ sudo apt install docker.io
$ sudo usermod -aG docker $USER

# docker-compose 설치
$ sudo apt install python3-pip
$ pip3 install docker-compose

```

## 텔레그램 연동
1. BotFather 와 봇 만들기 시작: /newbot
2. 봇 name 등록
3. 봇 username 등록 (반드시 bot으로 끝나야 함)
4. 서버 정보 화면에서 HTTP API 키 등록
5. 좀전에 등록한 bot에 대화 시작
6. /register <프록시앱 로그인 아이디>