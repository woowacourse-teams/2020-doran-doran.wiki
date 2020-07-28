현재 우리 팀은 2개의 EC2 인스턴스를 사용하고 있다.

![image](https://user-images.githubusercontent.com/19922698/88683116-6e73b900-d12e-11ea-86c4-618922dc4b02.png)



그래서 Github과 배포용 서버, 배포용 서버와 서비스용 서버를 연결할 Github Webhook과 Publish Over SSH 설정을 해보자.

<br/>

❗️ [젠킨스 설치](https://github.com/woowacourse-teams/2020-doran-doran/wiki/EC2에-Jenkins-설치하기)가 되어 있어야 한다!

<br/>

## Publish Over SSH 플러그인 설치

먼저, Publish Over SSH 플러그인을 설치하자.

<br/>

![image](https://user-images.githubusercontent.com/19922698/88555655-0b692000-d063-11ea-8779-0f01cbe0d83d.png)

<br/>

Publish Over SSH 플러그인을 추가로 설치해야 하니 **Select plugins to install**을 선택하자.

![image](https://user-images.githubusercontent.com/19922698/88555819-3eabaf00-d063-11ea-97ad-00b08db64ec8.png)

<br/>

### 젠킨스에서 새로운 Item을 만들자.

1. 왼쪽 탭의 `새로운 Item` 클릭

2. `Freestyle Project` 클릭

   ![image](https://user-images.githubusercontent.com/19922698/88685276-c01d4300-d130-11ea-92de-3f268bfcb66c.png)


해당 프로젝트에 들어가서 왼쪽 탭의 **구성**을 눌러

1. **General 탭** - Github Project 에 레포지토리 주소

2. **소스 코드 관리 탭** - Git 선택 후 레포지토리 주소와 Credentials 입력

   ![image](https://user-images.githubusercontent.com/19922698/88562083-36f00880-d06b-11ea-827d-f3bcafe0aa0d.png)

   ![image](https://user-images.githubusercontent.com/19922698/88561321-360aa700-d06a-11ea-9ea5-7adf2c3d25a2.png)

이렇게 만든 후, Credentials - 방금 만든 credential 선택.



저장한다.



<br/>

## Publish Over SSH 설정

**Jenkins 홈 - Jenkins 관리 - 시스템 설정** 에 들어가면 아래쪽에 Publish over SSH 탭이 생겨 있다.

![image](https://user-images.githubusercontent.com/19922698/88559150-6d2b8900-d067-11ea-912a-1aa403407369.png)



저장하고, 등록한 아이템으로 들어가 왼쪽 탭의 **구성**을 눌러 



1. **빌드 유발 탭** - `GitHub hook trigger for GITScm polling`

![image](https://user-images.githubusercontent.com/19922698/88562224-5e46d580-d06b-11ea-88b2-1ae0a06426ce.png)

2. **Build 탭** - `Invoke Gradle Script`와 `Send filds or execute commands over SSH` 선택

Gradle Wrapper를 사용하면 Gradle의 설치 없이도 진행할 수 있다.

![image](https://user-images.githubusercontent.com/19922698/88685520-fa86e000-d130-11ea-8a93-7b709da45802.png)

![image](https://user-images.githubusercontent.com/19922698/88562678-f47afb80-d06b-11ea-9b6e-b11956649046.png)

<br/>

❗️ init_server.sh의 내용은 

```sh
echo "> 현재 8080 포트의 pid 확인"
CURRENT_PID=`lsof -t -i :8080`

if [ -z $CURRENT_PID ]; then
	echo "> 현재 구동중인 애플리케이션이 없으므로 종료하지 않습니다."
else
	echo "> kill -9 $CURRENT_PID"
	kill -9 $CURRENT_PID
	sleep 10
fi

echo "> 배포를 시작합니다!"
nohup java -jar /home/ubuntu/deploy/[생성된 .jar 파일] &
```

다음과 같이 **8080 포트를 사용 중인 프로세스를 죽이고** (테스트 시 매번 수동으로 kill하는 과정을 없애기 위해 다음과 같은 방법을 사용했다.) **새로운 .jar 파일을 실행**한다.

<br/>

## Github Webhook

위에서 등록한 레포지토리의 Settings - Webhook 탭에서 `Add webhook`을 클릭한다.

![image](https://user-images.githubusercontent.com/19922698/88684057-6b2cfd00-d12f-11ea-9f0c-77794fe9920f.png)



설정이 모두 끝났다.

