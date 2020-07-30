*Nginx를 사용한 도란도란의 도란도란한 🥳배포🥳 실습*

<br/>

## 1. IntelliJ와 EC2 인스턴스를 연동한다.

꼭 필요한 작업은 아니지만 해두면 매우 매우 편하다!

![image](https://user-images.githubusercontent.com/19922698/88031573-bcf5e600-cb77-11ea-9fe6-521def43817c.png)

이렇게 오른쪽에서 서버에 올라간 파일들을 보고 바로 수정할 수 있다.

자료는 오구가 정리한 [요놈](https://github.com/woowacourse-teams/2020-doran-doran/wiki/IntelliJ-%EC%97%90%EC%84%9C-EC2-Instance-%EB%B3%B4%EB%8A%94%EB%B2%95)을 참고하자.

<br/>

## 2. data.sql을 추가한다.
현재 member가 없으므로 mock member를 만들어둔다.

`main/resources/data.sql` 을 추가한다.

```java
insert into member values (1, '오구');
insert into post values (1, '서울', '송파', '방이', 'ㅎㅇㅎㅇ', 37.51541522738717, 127.1029949171671, 1);
```



추가 후, 아래 버튼을 꾹 눌러서 수정한 파일을 서버로 올려주자. 안 하면 서버에 변경이 안 된다.

![image](https://user-images.githubusercontent.com/19922698/88032874-8d47dd80-cb79-11ea-85b7-4cd7e1ea98fe.png)

<br/>

## 3. 그러면 빌드가 깨질테다! 그러니 test에 application.properties에 datasource를 비워주자.

`test/resources/application.properties`

```
spring.h2.console.enabled=true
spring.h2.console.path=/h2-console
spring.datasource.url=jdbc:h2:mem:dorandb;IFEXISTS=FALSE;
spring.jpa.hibernate.ddl-auto=update
spring.jpa.properties.hibernate.show_sql=true
spring.jpa.properties.hibernate.format_sql=true
spring.datasource.data= //❗️요놈을 추가한다. 안 넣으면 디폴트가 data.sql을 찾아 넣어서 빌드가 깨진다.
```



<br/>

## 4. 다시 빌드하고 jar파일을 실행한다.

```
find ./* -name "*jar"
java -jar [jar파일] &
```

브라우저에서 `[EC2 인스턴스의 IPv4 퍼블릭 IP]:8080` 치고 들어갔을 때 **WhiteLabelError 페이지** 나오면 백엔드 준비는 끝!

<br/>

## 5. Nginx를 설치한다.

```java
sudo apt-get install nginx     //nginx 설치 명령어

nginx -v                      //설치된 nginx의 버전을 확인한다.

ps-ef | grep nginx            //현재 실행 중인 nginx를 찾는다.
```

설치하자마자 nginx가 실행 중인 상태이다.

```java
sudo service nginx start      //nginx 시작

sudo service nginx restart    //nginx 재시작 (config 파일 수정 후 필요하다)
```

이제 설치가 끝났다. `[EC2 인스턴스의 IPv4 퍼블릭 IP]`만 치고 들어가도

![image](https://user-images.githubusercontent.com/19922698/88032519-04c93d00-cb79-11ea-82d4-5dfe516a37c3.png)## 

이런 화면을 볼 수 있다!



<br/>

## 6. Node 버전을 12로 맞춘다.

Node 버전 관리를 위해 NVM(Node Version Manager)을 설치한다.

```
curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.31.4/install.sh | bash
```

이제 쉘 설정 파일에 nvm 명령어 스크립트가 추가된다.

```
export NVM_DIR="/Users/Chris/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh"  # This loads nvm
```

~/.nvm 폴더가 생성된다. 이 폴더에 NVM을 이용해 설치한 노드가 버전 별로 다운로드되는데, versions 폴더에 각 버전을 확인 할 수 있다. 아직은 어떤 버전의 노드도 설치하지 않았기 때문에 비어있을 것이다.



이제 Node 버전을 올린다.

```
nvm install v12                //버전 12의 노드를 설치한다.
```



<br/>

## appkey.js 추가하고 

front/src/secure/appkey.js를 추가한다.

appkey.js의 내용은 다 알죠? 🤐



준비가 끝났다. 뷰를 빌드해보자.

```
npm run build
```

![image](https://user-images.githubusercontent.com/19922698/88034829-31cb1f00-cb7c-11ea-8e27-eb3034372096.png)

<br/>

## Nginx 환경 설정

위의 빌드된 파일이 있는 경로를 기억해두자.

```
/home/ubuntu/2020-doran-doran/front
```



```
cd /                               //루트로 이동 후,
cd etc/nginx/sites-available/      //설정 파일이 있는 곳에 간다.
sudo vi default                    //default파일을 연다.
```



![image](https://user-images.githubusercontent.com/19922698/88035499-36dc9e00-cb7d-11ea-9574-c4cd6550d620.png)



이제, nginx를 다시 시작한다.

```
sudo service nginx restart
```



<br/>

그럼 브라우저에서  `[EC2 인스턴스의 IPv4 퍼블릭 IP]` 접속 시 정상적으로 보여진다.