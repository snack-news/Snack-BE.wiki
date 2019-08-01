### [SSH 접근 방법](https://jojoldu.tistory.com/259)
- `snack-news.pem`을 받는다.
- `cp snack-news.pem ~/.ssh`
- `chmod 600 ~/.ssh/snack-news.pem`
- `~./ssh`에 vim으로 config파일 작성

- config 내용
```
############################
###### snack-news
Host snack-news
      HostName IP 주소
      User ec2-user
      IdentityFile ~/.ssh/snack-news.pem
```

- `ssh snack-news` -> OK🙋‍♂️


### OS
- OS 확인
	- `cat /etc/*-release`
- 타임존 확인
	- `date`
- 타임존 변경
	- [Amazon EC2](https://docs.aws.amazon.com/ko_kr/AWSEC2/latest/UserGuide/set-time.html)
- SeLinux 확인
	- `sestatus`
- SeLinux 변경
	- `vim /etc/selinux/config`
	- `disabled`
	- `sudo reboot`
- hostName 확인
	- `hostname`
- hostName 변경
	- `vi /etc/sysconfig/network`
- ulimit 확인
	- `ulimit -aS`
- ulimit 변경
	- `vim /etc/security/limits.conf`
	- open file : 8192


### Java
- Java 1.8 설치
	- `sudo yum install -y java-1.8.0-openjdk-devel.x86_64`
- Java 1.7 -> 1.8로 변경
	- `sudo /usr/sbin/alternatives --config java`
- Java version 확인
	- `java -version`


### Git
- Git 설치
	- `sudo yum install git`
- Git version 확인
	- `git --version`
- Backend API
	- `git clone https://github.com/snack-news/Snack-BE.git`
	- `./gradlew test`

### Nginx
- [Reverse Proxy 개념](https://www.joinc.co.kr/w/man/12/proxy)
- [Nginx HTTP Server - 1. 작업환경 준비하기](https://ohgyun.com/477)


### NPM
- <https://docs.aws.amazon.com/ko_kr/sdk-for-javascript/v2/developer-guide/setting-up-node-on-ec2-instance.html>

### PM2
- node deploy

### htop
- top GUI 버젼