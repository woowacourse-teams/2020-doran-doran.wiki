# 개요

shell 환경에 익숙치 않은 우리들을 위한 꿀팁!!

이 글을 읽고 적용 한다면

-  **빠른 EC2 인스턴스 터미널 접속**
-  **EC2 인스턴스(ubuntu) 디렉토리 정보를 한눈에 보기**
-  **로컬 파일을 EC2 특정 디렉토리에 추가하거나 특정파일 삭제하기**

가 쉽게 가능해진다.


# SSH Connection 만들기
> 설정에 ssh 검색

> tools → SSH Configurations

![image](https://user-images.githubusercontent.com/7259103/88478196-13e92a00-cf81-11ea-8b36-57a7f8c82e3a.png)

`Host` : EC2 인스턴스의 **퍼블릭DNS(IPv4)** 를 입력

> 만약 EC2 주소가 변경되어도 `Host` 부분만 수정해주면 된다.

`User name` : ubuntu

`Authentication type` : key pair

`Private key file` : KEY.pem 파일 경로 

***

![image](https://user-images.githubusercontent.com/7259103/88478211-3ed37e00-cf81-11ea-8713-3f462962920e.png)

> 상단바  → Tools → Deployment → Configuration...

![image](https://user-images.githubusercontent.com/7259103/88478221-61659700-cf81-11ea-8c06-fd2479a98c16.png)

왼쪽 위 `+`  그리고 `SFTP` 추가

`SSH configuration` :  아까전에 만든 ssh configuration 을 적용

`Web server URL` : 모름


***


![image](https://user-images.githubusercontent.com/7259103/88478227-6a566880-cf81-11ea-91bd-c33a0b55578c.png)

> 상단바 → Tools → Deployment → Browse Remote Host 클릭

## 완성!

![image](https://user-images.githubusercontent.com/7259103/88478290-0c765080-cf82-11ea-93c4-fdd841762379.png)

> 파일 수정후 Upload 버튼을 통해 적용가능

![image](https://user-images.githubusercontent.com/7259103/88478294-1304c800-cf82-11ea-9fa2-a3970ebee269.png)


***


# EC2 터미널 여는법

![image](https://user-images.githubusercontent.com/7259103/88478260-c620f180-cf81-11ea-9a80-124b9c6c6864.png)

> COMMAND + SHIFT + A

![image](https://user-images.githubusercontent.com/7259103/88478261-cc16d280-cf81-11ea-8292-1e15deb346d0.png)

> 아까 만든 ssh configuration 으로 console 실행