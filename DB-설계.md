# DB 설계
DB 테이블 구조와 관련 SQL문에 대해 명시한다.

## user
| column | type | requirement | comments |
|:----:|----|----|----|
| id | varchar(20) | NOT NULL, PK | 유저 ID |
| email | varchar(45) | NOT NULL | 이메일 |
| password | varchar(100) | NOT NULL | 비밀번호(암호화) |
| salt | varchar(100) | NOT NULL | salt값 |
| created_at | datetime | NOT NULL DEFAULT CURRENT_TIMESTAMP | 생성날짜 |
| updated_at | datetime | NULL | 수정날짜 |

```sql
CREATE TABLE `forteb`.`user` (
  `id` VARCHAR(20) NOT NULL COMMENT '유저 아이디',
  `email` VARCHAR(45) NOT NULL COMMENT '이메일',
  `password` VARCHAR(100) NOT NULL COMMENT '비밀번호(암호화)',
  `salt` VARCHAR(100) NOT NULL COMMENT 'salt값',
  `created_at` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '생성날짜',
  `updated_at` DATETIME NULL COMMENT '수정날짜',
  PRIMARY KEY (`id`))
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8
COMMENT = '유저 정보를 저장하는 테이블';
```

## music
| column | type | |
|:----:|----|----|
| id | int(11) | NOT NULL, AUTO_INCREMENT, PK |
| title | varchar(50) | NOT NULL |
| filename | varchar(50) | NOT NULL |
| user_id | int(11) | NOT NULL |
| update_at | datetime | DEFAULT CURRENT_TIMESTAMP |
```sql
CREATE TABLE `board` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `title` varchar(50) NOT NULL,
  `filename` varchar(50) NOT NULL,
  `user_id` int(11) NOT NULL,
  `update_at` datetime DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`)
  CONSTRAINT `music_ibfk_1` FOREIGN KEY (`user_id`) REFERENCES `user` (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=10000 DEFAULT CHARSET=utf8;
```