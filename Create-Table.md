CREATE TABLE `ta_temp_transaction` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `txn_id` varchar(100) NOT NULL,
  `service_type` varchar(45) NOT NULL,
  `sub_type` varchar(45) DEFAULT NULL,
  `duration` varchar(45) DEFAULT NULL,
  `country` varchar(50) DEFAULT NULL,
  `state` varchar(45) DEFAULT NULL,
  `category` varchar(45) DEFAULT NULL,
  `language` varchar(45) DEFAULT NULL,
  `start_date` datetime DEFAULT NULL,
  `mem_id` int(11) DEFAULT NULL,
  `status` int(11) DEFAULT '0',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=latin1;


CREATE TABLE `ta_user_services` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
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
  `status` int(11) DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=latin1;







