## 버전 업데이트 방법:
docker-compose.yml 이 있는 디렉토리로 가서
```
$ docker pull beefproj/beefproj:latest
$ docker-compose up -d
```
처럼 두 라인을 입력하면
```
bf-mysql is up-to-date
Recreating beefproj ... done
```
같은 메시지를 출력하며 beefproj 컨테이너만 업데이트를 합니다.


## 버전 업데이트 주요 정보

### v0.3.4
* 당일매도 유효기간 지정 가능
* 진입조건에 고정가격 지정 가능