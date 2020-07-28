EC2 인스턴스에 터미널로 접속해서 인스턴스 위에 젠킨스를 설치해보자.

<br/>
젠킨스를 설치하기 위해서는 우선 Java 8 버전이 깔려 있어야 한다. 

```
java -version 또는
java --version
```

으로 Java 버전을 확인한다.

이미 깔려 있다면 Java 설치 과정을 건너 뛰어도 된다!

<br/>

필자는 Java 11이 깔려 있어, 아래 명령어로 Java 11을 날려버렸다.

```
sudo update-alternatives --config java

cd /usr/lib
sudo rm -r ./jvm
```


<br/>
아래 명령어로 Java 8을 설치한다.

```
sudo apt install openjdk-8-jre
sudo apt install openjdk-8-jdk
```

---


<br/>
이제 젠킨스를 설치해보자.



```
 wget -q -O - https://pkg.jenkins.io/debian/jenkins-ci.org.key | sudo apt-key add -
 
 sudo sh -c 'echo deb http://pkg.jenkins.io/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'
 
 sudo apt-get update
 
 sudo apt-get install jenkins
```



```java
sudo vim /etc/default/jenkins 
```

로 열어서 `HTTP_PORT`를 `8080`에서 `8000`으로 바꾼다.



![image](https://user-images.githubusercontent.com/19922698/88555151-61899380-d062-11ea-9be0-c58e5e2e01d3.png)


<br/>

**🤔 왜 8000 포트로 바꾸지요?**

우리들의 인스턴스 인바운드 규칙을 보면,

![image](https://user-images.githubusercontent.com/19922698/88555417-c47b2a80-d062-11ea-9342-71e552e79137.png)

이렇게 젠킨스를 위한 8000 포트가 열려 있다.



이제 젠킨스를 시작해보자.

```java
sudo service jenkins start
```
<br/>

[EC2 인스턴스 퍼블릭 IP]:8000 으로 접속하면



키를 입력하라는 창이 뜬다.

```java
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

위의 명령어를 통해 키를 입력하자.



