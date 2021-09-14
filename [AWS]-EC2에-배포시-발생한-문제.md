## 문제상황
### 0. application.properties 파일 권한이 없어 DB 정보를 쓰지 못함

ubuntu계정은 root 계정이 아니므로 파일을 삭제할 수도 쓸 수도 없는 문제가 발생함.

## 해결방법
### 0. application.properties 해결
root 계정으로 변경해주었다

(1) 비밀번호를 변경한다.  

![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=http%3A%2F%2Fcfile25.uf.tistory.com%2Fimage%2F992D61375A4AF8F935F4B1)

(2) su 명령어를 통해 root 계정으로 변환한다.


## ec2에 배포하기
```
(1) Git Clone
$ sudo git clone https://주소

(2) root 계정으로 로그인 
https://app-developer.tistory.com/94
application.properties에 DB 관련 정보를 넣기 위함.

(3) 권한 변경(./gradlew)
$ sudo chmod 777 ./gradlew

(4) 빌드
$ sudo ./gradlew build

(5) 실행
$ java -jar build/libs/생성된파일.jar
```
![](https://images.velog.io/images/eunseo2/post/b9f3961a-5796-4ade-af91-acfc69301b95/image.png)
 
## 참고자료
- [블로그_putty 설치](https://jul-liet.tistory.com/154)
- [블로그_자바 설치](https://all-record.tistory.com/181)
- [블로그_root 계정](https://app-developer.tistory.com/94)
- [블로그_[AWS] EC2에 Spring Boot 프로젝트 배포하기](https://velog.io/@dsunni/AWS-EC2%EC%97%90-Spring-Boot-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EB%B0%B0%ED%8F%AC%ED%95%98%EA%B8%B0)