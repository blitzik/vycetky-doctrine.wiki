`-- Adminer 4.2.2fx MySQL dump

SET NAMES utf8;
SET time_zone = '+00:00';
SET foreign_key_checks = 0;
SET sql_mode = 'NO_AUTO_VALUE_ON_ZERO';

DROP TABLE IF EXISTS `invitation`;
CREATE TABLE `invitation` (
  `email` varchar(70) COLLATE utf8_czech_ci NOT NULL,
  `sender` int(11) DEFAULT NULL,
  `last_sending` date NOT NULL,
  `token` char(8) COLLATE utf8_czech_ci NOT NULL,
  `validity` date NOT NULL,
  PRIMARY KEY (`email`),
  KEY `sender_validity` (`sender`,`validity`),
  CONSTRAINT `FK_F11D61A25F004ACF` FOREIGN KEY (`sender`) REFERENCES `user` (`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_czech_ci;


DROP TABLE IF EXISTS `listing`;
CREATE TABLE `listing` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `user_id` int(11) NOT NULL,
  `description` varchar(40) COLLATE utf8_czech_ci DEFAULT NULL,
  `year` smallint(5) unsigned NOT NULL,
  `month` smallint(5) unsigned NOT NULL,
  `hourly_wage` smallint(5) unsigned DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `userID_year_month_listingID` (`user_id`,`year`,`month`,`id`),
  CONSTRAINT `FK_CB0048D4A76ED395` FOREIGN KEY (`user_id`) REFERENCES `user` (`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_czech_ci;


DROP TABLE IF EXISTS `listing_item`;
CREATE TABLE `listing_item` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `listing_id` int(11) NOT NULL,
  `locality_id` int(11) NOT NULL,
  `worked_hours_id` int(11) NOT NULL,
  `day` smallint(5) unsigned NOT NULL,
  `description` varchar(30) COLLATE utf8_czech_ci DEFAULT NULL,
  `desc_other_hours` varchar(30) COLLATE utf8_czech_ci DEFAULT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `listingID_day` (`listing_id`,`day`),
  KEY `IDX_48E5F2CB14C471F` (`worked_hours_id`),
  KEY `IDX_48E5F2CB88823A92` (`locality_id`),
  CONSTRAINT `FK_48E5F2CB14C471F` FOREIGN KEY (`worked_hours_id`) REFERENCES `worked_hours` (`id`),
  CONSTRAINT `FK_48E5F2CBD4619D1A` FOREIGN KEY (`listing_id`) REFERENCES `listing` (`id`) ON DELETE CASCADE,
  CONSTRAINT `listing_item_ibfk_1` FOREIGN KEY (`locality_id`) REFERENCES `locality` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_czech_ci;


DROP TABLE IF EXISTS `locality`;
CREATE TABLE `locality` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `user` int(11) NOT NULL,
  `name` varchar(40) CHARACTER SET utf8 COLLATE utf8_bin NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `user_name` (`user`,`name`),
  CONSTRAINT `FK_E1D6B8E68D93D649` FOREIGN KEY (`user`) REFERENCES `user` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_czech_ci;


DROP TABLE IF EXISTS `received_message`;
CREATE TABLE `received_message` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `recipient` int(11) NOT NULL,
  `message` int(11) NOT NULL,
  `read` tinyint(1) NOT NULL DEFAULT '0',
  `deleted` tinyint(1) NOT NULL DEFAULT '0',
  PRIMARY KEY (`id`),
  KEY `recipient_deleted_read` (`recipient`,`deleted`,`read`),
  KEY `message_recipient` (`message`,`recipient`),
  CONSTRAINT `FK_145E3A266804FB49` FOREIGN KEY (`recipient`) REFERENCES `user` (`id`) ON DELETE CASCADE,
  CONSTRAINT `FK_145E3A26B6BD307F` FOREIGN KEY (`message`) REFERENCES `sent_message` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_czech_ci;


DROP TABLE IF EXISTS `sent_message`;
CREATE TABLE `sent_message` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `author` int(11) DEFAULT NULL,
  `sent` datetime NOT NULL,
  `subject` varchar(80) COLLATE utf8_czech_ci NOT NULL,
  `text` varchar(3000) COLLATE utf8_czech_ci NOT NULL,
  `deleted` tinyint(1) NOT NULL DEFAULT '0',
  `is_system_message` tinyint(1) NOT NULL DEFAULT '0',
  `sent_by_author_role` tinyint(1) NOT NULL DEFAULT '0',
  PRIMARY KEY (`id`),
  KEY `author_deleted_system` (`author`,`deleted`,`is_system_message`),
  CONSTRAINT `FK_CC340760BDAFD8C8` FOREIGN KEY (`author`) REFERENCES `user` (`id`) ON DELETE SET NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_czech_ci;


DROP TABLE IF EXISTS `user`;
CREATE TABLE `user` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `host` int(11) DEFAULT NULL,
  `username` varchar(25) COLLATE utf8_czech_ci NOT NULL,
  `password` char(60) COLLATE utf8_czech_ci NOT NULL,
  `email` varchar(70) COLLATE utf8_czech_ci NOT NULL,
  `name` varchar(70) COLLATE utf8_czech_ci DEFAULT NULL,
  `role` varchar(20) COLLATE utf8_czech_ci NOT NULL,
  `ip` varchar(39) COLLATE utf8_czech_ci NOT NULL,
  `last_login` datetime NOT NULL,
  `last_ip` varchar(39) COLLATE utf8_czech_ci NOT NULL,
  `token` varchar(32) COLLATE utf8_czech_ci DEFAULT NULL,
  `token_validity` datetime DEFAULT NULL,
  `is_closed` tinyint(1) NOT NULL DEFAULT '0',
  PRIMARY KEY (`id`),
  UNIQUE KEY `UNIQ_8D93D649F85E0677` (`username`),
  UNIQUE KEY `UNIQ_8D93D649E7927C74` (`email`),
  KEY `IDX_8D93D649CF2713FD` (`host`),
  KEY `role_username` (`role`,`username`),
  KEY `is_closed` (`is_closed`),
  CONSTRAINT `FK_8D93D649CF2713FD` FOREIGN KEY (`host`) REFERENCES `user` (`id`) ON DELETE SET NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_czech_ci;


DROP TABLE IF EXISTS `user_relationship_restriction`;
CREATE TABLE `user_relationship_restriction` (
  `user_id` int(11) NOT NULL,
  `blocked_user_id` int(11) NOT NULL,
  PRIMARY KEY (`user_id`,`blocked_user_id`),
  KEY `IDX_AD8C65571EBCBB63` (`blocked_user_id`),
  CONSTRAINT `FK_AD8C65571EBCBB63` FOREIGN KEY (`blocked_user_id`) REFERENCES `user` (`id`) ON DELETE CASCADE,
  CONSTRAINT `FK_AD8C6557A76ED395` FOREIGN KEY (`user_id`) REFERENCES `user` (`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;


DROP TABLE IF EXISTS `worked_hours`;
CREATE TABLE `worked_hours` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `work_start` time NOT NULL COMMENT '(DC2Type:invoicetime)',
  `work_end` time NOT NULL COMMENT '(DC2Type:invoicetime)',
  `lunch` time NOT NULL COMMENT '(DC2Type:invoicetime)',
  `other_hours` time DEFAULT '00:00:00' COMMENT '(DC2Type:invoicetime)',
  PRIMARY KEY (`id`),
  UNIQUE KEY `workStart_workEnd_lunch_otherHours` (`work_start`,`work_end`,`lunch`,`other_hours`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_czech_ci;


-- 2015-10-12 19:20:54`