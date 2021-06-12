# DB 설계
DB 테이블 구조와 관련 SQL문에 대해 명시한다.

## user
| column | type | requirement | comments |
|:----:|----|----|----|
| id | int(11) | NOT NULL, PK | 유저 ID. 고유 식별자 |
| name | varchar(30) | NOT NULL | 유저 이름 (별명) |
| email | varchar(50) | NOT NULL | 이메일 |
| oauth | enum | 'NAVER', 'GOGGLE' | oauth 방식 |
| created_at | datetime | DEFAULT CURRENT_TIMESTAMP | 생성 날짜 |

```sql
CREATE TABLE `forteb`.`user` (
  `id` INT(11) NOT NULL COMMENT '유저 ID. 고유 식별자',
  `name` VARCHAR(45) NOT NULL COMMENT '유저 이름 (별명)',
  `email` VARCHAR(50) NOT NULL COMMENT '이메일',
  `oauth` ENUM('NAVER', 'GOOGLE') NULL COMMENT 'oauth 방식',
  `created_at` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '생성 날짜',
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