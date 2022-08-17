# 무료 도메인 받기

[http://내도메인.한국](http://내도메인.한국/) 사이트 (내도메인.한국)

aipowered.kro.kr 받음
IP연결 (A) : be.aipowered.kro.kr <-> Backend 서버 IP

# SSL 만들기

[참고사이트](https://www.lesstif.com/system-admin/openssl-root-ca-ssl-6979614.html)

## ROOT CA 인증서 생성

CA 가 사용할 RSA  key pair(public, private key) 생성
```
$ openssl genrsa -aes256 -out aipowered-rootca.key 2048
$ chmod 600 aipowered-rootca.key
$ openssl req -new -key aipowered-rootca.key -out aipowered-rootca.csr -config rootca_openssl.conf
$ openssl x509 -req -days 3650 -extensions v3_ca -set_serial 1 -in aipowered-rootca.csr -signkey aipowered-rootca.key -out aipowered-rootca.crt -extfile rootca_openssl.conf
$ openssl x509 -text -in aipowered-rootca.crt
```

## SSL 인증서 발급
위에서 생성한 root ca 서명키로 SSL 인증서를 발급
```
$ openssl genrsa -aes256 -out aipowered.kro.kr.key 2048
$ cp aipowered.kro.kr.key  aipowered.kro.kr.key.enc
$ openssl rsa -in aipowered.kro.kr.key.enc -out aipowered.kro.kr.key
$ chmod 600 aipowered.kro.kr.key*
$ openssl req -new -key aipowered.kro.kr.key -out aipowered.kro.kr.csr -config host_openssl.conf
$ openssl x509 -req -days 1825 -extensions v3_user -in aipowered.kro.kr.csr -CA aipowered-rootca.crt -CAcreateserial -CAkey aipowered-rootca.key -out aipowered.kro.kr.crt -extfile host_openssl.conf
```

# Certbot

[참고사이트](https://taewooblog.tistory.com/82)

## Certbot 인증

```
$ sudo apt-get update
$ sudo apt-get install software-properties-common
$ sudo add-apt-repository universe
$ sudo add-apt-repository ppa:certbot/certbot
$ sudo apt-get update

$ sudo apt-get install certbot python-certbot-nginx

$ sudo certbot --nginx
```

## 주기적인 업데이트

인증서의 유효기간이 3개월이기 때문에 3개월 안에 한번씩 갱신 필요

크론탭 활용한 자동 업데이트 등록
```
$ sudo crontab -e
```
아래 내용 추가
```
0 12 */89 * * sudo certbot renew --dry-run >> /var/log/crontab.log 2>&1
```




