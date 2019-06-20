## Install Guide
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

### Java
`sudo yum install -y java-1.8.0-openjdk-devel.x86_64`