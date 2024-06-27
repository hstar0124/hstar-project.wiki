```


USE hstar;USE hstar;

-- 유저 테이블 드롭 후 생성
DROP TABLE IF EXISTS `user`;
CREATE TABLE `user` (
  `id`          BIGINT        NOT NULL AUTO_INCREMENT COMMENT '유저 식별키',
  `userId`      VARCHAR(100)  NULL                    COMMENT '유저 아이디',
  `password`    VARCHAR(255)  NULL                    COMMENT '유저 패스워드',
  `userName`    VARCHAR(100)  NULL                    COMMENT '유저 이름',
  `email`       VARCHAR(255)  NULL                    COMMENT '유저 이메일',
  `isAlive`     VARCHAR(1)    NULL                    COMMENT '유저 삭제 유무',
  
  PRIMARY KEY (`id`)
) ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8mb4;

-- 친구 요청 테이블 드롭 후 생성
DROP TABLE IF EXISTS `friend_requests`;
CREATE TABLE `friend_requests` (
  `id`          BIGINT        NOT NULL AUTO_INCREMENT COMMENT '친구 요청 식별키',
  `sender_id`   BIGINT        NULL                    COMMENT '요청을 보낸 유저 식별키',
  `receiver_id` BIGINT        NULL                    COMMENT '요청을 받은 유저 식별키',
  `status`      VARCHAR(1)    NULL                    COMMENT 'P : Pending, A : Accepted, R : Rejected',
  
  PRIMARY KEY (`id`),
  
  INDEX `idx_sender_id` (`sender_id`),
  INDEX `idx_receiver_id` (`receiver_id`)
) ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8mb4
COMMENT = '친구 요청 테이블';

-- 친구 관계 테이블 드롭 후 생성
DROP TABLE IF EXISTS `friendships`;
CREATE TABLE `friendships` (
  `id`        BIGINT         NOT NULL  AUTO_INCREMENT  COMMENT '친구 관계 식별키',
  `user_id1`  BIGINT         NOT NULL                  COMMENT '첫 번째 유저 식별키',
  `user_id2`  BIGINT         NOT NULL                  COMMENT '두 번째 유저 식별키',  
  
  UNIQUE (`user_id1`, `user_id2`),
  CHECK (`user_id1` < `user_id2`),

  PRIMARY KEY (`id`),

  INDEX `idx_user_id1` (`user_id1`),
  INDEX `idx_user_id2` (`user_id2`)
) ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8mb4
COMMENT = '친구 관계 테이블';


```


