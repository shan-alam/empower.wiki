CREATE TABLE `ta_user_services_history` (
  `id` int(11) NOT NULL,
  `mem_id` int(11) DEFAULT NULL,
  `email` varchar(45) DEFAULT NULL,
  `service_type` varchar(45) DEFAULT NULL,
  `sub_type` varchar(45) DEFAULT NULL,
  `duration` varchar(45) DEFAULT NULL,
  `country` varchar(45) DEFAULT NULL,
  `state` varchar(45) DEFAULT NULL,
  `category` varchar(45) DEFAULT NULL,
  `language` varchar(45) DEFAULT NULL,
  `start_date` datetime DEFAULT NULL,
  `end_date` datetime DEFAULT NULL,
  `extend_days` int(10) DEFAULT '0',
  `status` int(11) DEFAULT NULL,
  `created_date` datetime DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=latin1;


// for trigger

USE `translators`;
DELIMITER $$
CREATE DEFINER=`root`@`localhost` TRIGGER `ta_user_services_BUPD` BEFORE UPDATE ON `ta_user_services` FOR EACH ROW
BEGIN
INSERT INTO `ta_user_services_history`
(`id`,`mem_id`,`email`,`service_type`,`sub_type`,`duration`,`country`,`state`,`category`,`language`,`start_date`,`end_date`,`extend_days`,`status`)
VALUES(old.id,old.mem_id,old.email,old.service_type,old.sub_type,old.duration,old.country,old.state,old.category,old.`language`,old.start_date,old.end_date,old.extend_days,old.`status`);
END