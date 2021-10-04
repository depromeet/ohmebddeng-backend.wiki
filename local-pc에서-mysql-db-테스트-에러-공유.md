개발 과정에서 local에 mysql 세팅해서 진행 하던 중 오류가 있어서 공유 해드립니다.
ormconfig파일에서 entities을 수정해 주시면 local에서 db 테스트가 가능합니다.
```
{
  "type": "mysql",
  "host": "localhost",
  "port": 3306,
  "username": "root",
  "password": "password",
  "database": "dpm_test",
  "entities": ["dist/**/*.entity.js"],
  "synchronize": true
}
```
또한 연결과정에서 `ER_NOT_SUPPORTED_AUTH_MODE` 에러가 발생하는 경우도 있습니다.
해당 에러는 local mysql에 접속하셔서 아래 명령어 입력 해주시면 정상 연결 되는 것을 확인 하실 수 있습니다.
```
ALTER USER 'root'@'%' IDENTIFIED WITH mysql_native_password BY 'db_password';
```
참고 자료 : https://1mini2.tistory.com/88 (편집됨) 