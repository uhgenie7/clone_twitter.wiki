# 20220425
1. 노드: 자바스크립트 런타임
 - 런타임: 자바스크립트 코드를 실행할 수 있게 해주는 것
 - 따로 설치 안 해도 http 라는 모듈을 제공함
 - http 가지고 코딩을 하면, app.js를 실행하는 순간 노드 런타임이 코드를 실행해서 http가 서버 역할을 해주는 것
 - 실행법: node app.js

2. swagger : API 문서 뽑는 툴

# 20220428
# 개요
MySQL과 시퀄라이즈 연결하기
# 내용
- 시퀄라이즈 설치 `npm i sequelize sequelize-cli`
  - mysql도 언어인데, 자바스크립트로 sql을 조작할 수 있게 해주는 라이브러리
- mysql 설치 `npm i mysql2`
  - node, mysql을 연결해주는 드라이버
- `npx sequelize init`
  - config, models, migrations
  - config : 환경변수가 development, test, production 일 때가 나뉘어져 있음. 보통 데이터베이스를 따로둔다.
  - password: mysql에서 정했던 그 비밀번호
  - host: '127.0.0.1' 디폴트
  - port: "3306"
  - models/index.js는 파일을 오래된 코드를 쓰고 있어서 다시 만드는 게 좋다.
```
const Sequelize = require("sequelize");
const env = process.env.NODE_ENV || "development";
const config = require("../config/config")[env];

Object.keys(db).forEach((modelName) => {
  if (db[modelName].associate) {
    db[modelName].associate(db);
  }
});

db.sequelize = sequelize;
db.Sequelize = Sequelize;

module.exports = db;
```
- `const env = process.env.NODE_ENV || "development";`
  - 아무것도 설정이 안 되어있으면 디벨롭, 즉  env = 'development' 
- `const config = require("../config/config")[env];`
  - config의 환경변수 디벨롭을 가져오고 있는 것

```
const db = {};

const sequelize = new Sequelize(
  config.database,
  config.username,
  config.password,
  config
);
```

- 이렇게 해주면 시퀄라이즈가 node와 mysql을 연결해준다.
- 시퀄라이즈는 내부적으로 mysql2를 사용한다.
- 연결이 성공적으로 되면 시퀄라이즈에 정보가 담긴다.

# 참고
- MySQL : https://dev.mysql.com/downloads/
- [MySQL Installer for Windows](https://dev.mysql.com/downloads/windows/)
- [MySQL Community Server](https://dev.mysql.com/downloads/mysql/)
- [MySQL Workbench](https://dev.mysql.com/downloads/workbench/)
- [더북](thebook.io)
- 