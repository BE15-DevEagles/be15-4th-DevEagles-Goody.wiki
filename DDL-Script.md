## ddl_v3_20250518
``` sql
DROP TABLE IF EXISTS `team_member`;
DROP TABLE IF EXISTS `user`;
DROP TABLE IF EXISTS `team`;
DROP TABLE IF EXISTS `user_mood_history`;
DROP TABLE IF EXISTS `TODO`;
DROP TABLE IF EXISTS `comment`;
DROP TABLE IF EXISTS `timecapsule`;
DROP TABLE IF EXISTS `WORKLOG`;

CREATE TABLE `user` (
    `user_id` BIGINT NOT NULL AUTO_INCREMENT,
    `email` VARCHAR(255) NOT NULL,
    `password` VARCHAR(255) NOT NULL,
    `user_name` VARCHAR(100) NOT NULL,
    `phone_number` VARCHAR(11) NOT NULL,
    `user_status` ENUM('PENDING', 'ENABLED') NOT NULL DEFAULT 'PENDING',
    `created_at` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    `modified_at` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    `deleted_at` TIMESTAMP NULL,
	`user_thumbnail_url` VARCHAR(255) NULL,
    PRIMARY KEY (`user_id`)
);


CREATE TABLE `team` (
    `team_id` BIGINT NOT NULL AUTO_INCREMENT,
    `user_id` BIGINT NOT NULL,
    `team_name` VARCHAR(255) NOT NULL,
    `URL` VARCHAR(2048) NULL,
    `introduction` VARCHAR(255) NOT NULL,
    `created_at` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    `modified_at` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    `deleted_at` TIMESTAMP NULL,
    PRIMARY KEY (`team_id`)
);


CREATE TABLE `team_member` (
    `user_id` BIGINT NOT NULL,
    `team_id` BIGINT NOT NULL,
    `created_at` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    `deleted_at` TIMESTAMP NULL,
    PRIMARY KEY (`user_id`, `team_id`),
    CONSTRAINT `FK_TEAM_MEMBER_USER` FOREIGN KEY (`user_id`) REFERENCES `user` (`user_id`),
    CONSTRAINT `FK_TEAM_MEMBER_TEAM` FOREIGN KEY (`team_id`) REFERENCES `team` (`team_id`)
);

CREATE TABLE `user_mood_history` (
    `mood_history_id` BIGINT NOT NULL AUTO_INCREMENT,
    `user_id` BIGINT NOT NULL,
    `mood_type` VARCHAR(10) NOT NULL,
    `intensity` FLOAT NOT NULL,
    `inquiry` VARCHAR(255) NOT NULL,
    `inquiry_id` VARCHAR(20) NOT NULL,
    `user_answer` VARCHAR(1048) NULL,
    `emotion_analysis` VARCHAR(255) NULL,
    `created_at` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    `answered_at` TIMESTAMP NOT NULL,
    PRIMARY KEY (`mood_history_id`)
);

CREATE TABLE `TODO` (
    `todo_id` BIGINT NOT NULL AUTO_INCREMENT,
    `user_id` BIGINT NOT NULL,
    `team_id` BIGINT NOT NULL,
    `content` VARCHAR(255) NOT NULL,
    `start_date` TIMESTAMP NOT NULL,
    `due_date` TIMESTAMP NOT NULL,
    `created_at` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    `modified_at` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    `completed_at` TIMESTAMP NULL,
    PRIMARY KEY (`todo_id`)
);

CREATE TABLE `comment` (
    `comment_id` BIGINT NOT NULL AUTO_INCREMENT,
    `worklog_id` BIGINT NOT NULL,
    `comment_content` VARCHAR(255) NOT NULL,
    `created_at` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    `updated_at` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    `deleted_at` TIMESTAMP NULL,
    `user_id` BIGINT NOT NULL,
    PRIMARY KEY (`comment_id`)
);

CREATE TABLE `timecapsule` (
    `timecapsule_id` BIGINT NOT NULL AUTO_INCREMENT,
    `timecapsule_content` VARCHAR(255) NOT NULL,
    `opened_at` TIMESTAMP NOT NULL,
    `timecapsule_status` ENUM('ACTIVE','INACTIVE') NOT NULL,
    `created_at` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    `user_id` BIGINT NOT NULL,
    `team_id` BIGINT NOT NULL,
    PRIMARY KEY (`timecapsule_id`)
);

CREATE TABLE `WORKLOG` (
    `worklog_id` BIGINT NOT NULL AUTO_INCREMENT,
    `summary` VARCHAR(255) NOT NULL,
    `work_content` TEXT NOT NULL,
    `note` TEXT NULL,
    `plan_content` TEXT NOT NULL,
    `created_at` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    `team_id` BIGINT NOT NULL,
    `user_id` BIGINT NOT NULL,
    PRIMARY KEY (`worklog_id`)
);

```