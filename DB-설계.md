# DB 설계
DB 테이블 구조와 관련 SQL문에 대해 명시한다.

## user
| column | type | |
|:----:|----|----|
| id | int(11) | NOT NULL, AUTO_INCREMENT, PK |
| name | varchar(30) | NOT NULL |
| email | varchar(50) | NOT NULL |
| oauth | enum | Allow NULL, 'NAVER', 'GOGGLE' |
| created_at | datetime | DEFAULT CURRENT_TIMESTAMP |

```sql
CREATE TABLE `userlist` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `name` varchar(30) NOT NULL,
  `email` varchar(50) NOT NULL,
  `oauth` enum ('NAVER', 'GOOGLE'),
  `created_at` datetime DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=10000 DEFAULT CHARSET=utf8;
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