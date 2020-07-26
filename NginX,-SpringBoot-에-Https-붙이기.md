# HTTPS 붙여보자

## 개요

모바일웹에서 위치 정보를 받기위해 사용되는 메소드인 navigator.geolocation 은 [HTTPS 보안](https://ko.wikipedia.org/wiki/HTTPS)이 필요했다.  
SSL 프로토콜을 사용하여 세션을 데이터를 암호화 할 필요가 있다.

## Before Start

1. nginx 에서 http로 호스팅(80포트)하는 상태이며,  
2. nginx 서버가 Amazon EC2 위에서 돌고 있어야한다.  
3. [도메인등록기관](https://www.google.com/search?newwindow=1&biw=1745&bih=881&sxsrf=ALeKk02BnVIIAgSahGbbzuY71Z83sx7fZQ%3A1595765434141&ei=unIdX9uXCMPg-AbYq5ewDg&q=%EB%8F%84%EB%A9%94%EC%9D%B8+%EB%93%B1%EB%A1%9D%EA%B8%B0%EA%B4%80&oq=%EB%8F%84%EB%A9%94%EC%9D%B8+%EB%93%B1%EB%A1%9D%EA%B8%B0%EA%B4%80&gs_lcp=CgZwc3ktYWIQAzICCAAyBAgAEB46BAgAEEc6BAgAEEM6CAgAELEDEIMBOgUIABCxAzoFCAAQiwM6BwgAEEMQiwNQ9aABWIqtAWCHrgFoA3ABeAOAAbIBiAHeE5IBBDAuMTmYAQCgAQGqAQdnd3Mtd2l6uAECwAEB&sclient=psy-ab&ved=0ahUKEwjb3OK-8erqAhVDMN4KHdjVBeYQ4dUDCAw&uact=5) 에게서 도메인을 발급 받은 상태여야 한다.
4. [도메인과 EC2 IP가 연동](https://www.google.com/search?newwindow=1&sxsrf=ALeKk00-Tn7yHDjMzr62lpSPSSypm_jeDg%3A1595765631332&ei=f3MdX9T3E4KC-QaxhIvIAQ&q=connect+domain+ec2+ip&oq=connect+domain+ec2+ip&gs_lcp=CgZwc3ktYWIQAzoICAAQsQMQiwM6CwgAELEDEIMBEIsDOgUIABCLAzoHCAAQQxCLAzoECAAQQzoKCAAQsQMQQxCLAzoFCAAQsQM6AggAOgcIABAKEIsDOgQIABAKOgYIABAKEB46CAgAEAUQChAeOgQIABANOgcIABANEIsDOgYIABANEB46CAgAEA0QChAeOgQIABATOggIABANEB4QEzoKCAAQCBANEB4QEzoICAAQDRAFEB46CAgAEAgQDRAeOgYIABAFEB46BggAEAgQHlDoLFjWbmChcWgAcAB4AIABggGIAbgSkgEEMC4yMZgBAKABAaoBB2d3cy13aXq4AQLAAQE&sclient=psy-ab&ved=0ahUKEwiUs-ac8urqAhUCQd4KHTHCAhkQ4dUDCAw&uact=5)이 되어야한다.
5. 현재 nginx가 돌아가는 EC2 터미널에 접속된 상태이며, root 권한이 있어야한다.

<br>

***

## 1. SSL 인증서발급 + nginx 설정

[인증서 발급법](https://certbot.eff.org/lets-encrypt/ubuntubionic-nginx) 을 따라해도 좋다. CertBot 이라는 프로그램을 이용한다.

<br>

> 레포등록  

`sudo add-apt-repository ppa:certbot/certbot`

> certbot Package 설치

`sudo apt-get install certbot python-certbot-nginx`

> 인증서 발급과 동시에 nginx 설정도 같이 하는 명령어

`sudo certbot --nginx`

<br>

**발급시 입력했던 정보들은 잘 외워두길 바란다.**

여기까지하면 nginx(front)단 까지의 https 설정은 끝난다.

<br>

## 2. SSL 인증서를 변환

앞 내용을 잘 따라왔다면

`/etc/letsencrypt/live/당신의_DOMAIN_NAME` 경로에 파일 4개가 생긴다

`/etc/letsencrypt/live/당신의_DOMAIN_NAME/cert.pem`  
`/etc/letsencrypt/live/당신의_DOMAIN_NAME/chain.pem`  
`/etc/letsencrypt/live/당신의_DOMAIN_NAME/fullchain.pem`  
`/etc/letsencrypt/live/당신의_DOMAIN_NAME/privkey.pem`  

<br>

위 파일들을 이용해 SpringBoot(Backend)에서 사용할   
SSL인증서 형식인 [PKCS](https://ko.wikipedia.org/wiki/%EA%B3%B5%EA%B0%9C_%ED%82%A4_%EC%95%94%ED%98%B8_%ED%91%9C%EC%A4%80) 파일로 변환작업이 필요하다.

> Open SSL을 통해 작업을 한다.  

`sudo openssl pkcs12 -export -in /etc/letsencrypt/live/당신의_DOMAIN_NAME/fullchain.pem -inkey /etc/letsencrypt/live/당신의_DOMAIN_NAME/privkey.pem -out keystore.p12 -name doran -CAfile /etc/letsencrypt/live/당신의_DOMAIN_NAME/chain.pem -caname root`

- 명령어 한줄이다.
- 명령어 실행중 필요한 정보들은, 이전 certbot SSL인증서 발급시 작성했던 정보들을 기억해내서 적는다.

<br>

## 3. PKCS12 인증서를 SpringBoot에 적용

이전 명령어가 잘 수행 되었다면  
명령어를 수행한 경로에 `ketstore.p12` 파일이 하나 생성 되어 있을 것이다.  
그 파일을 SpringBoot project내 적당한 위치에 옮겨둔다.

application.properties 내에 다음을 추가한다.

```
server.ssl.enabled=true
server.ssl.key-store=*************
server.ssl.key-store-type=PKCS12
server.ssl.key-store-password=********
```

> `server.ssl.key-store` 에는 `keystore.p12` 파일의 경로와 파일명 까지 적는다. 예시) `classpath:keystore.p12`  
> `server.ssl.key-store-password` 에는 인증서 생성시 작성했던 비밀번호를 적는다.  


프로젝트 다시 빌드후 실행, nginx를 restart 시킨후 https로 도메인에 접속한다.

# 끝