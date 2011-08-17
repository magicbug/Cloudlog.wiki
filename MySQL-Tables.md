## Contest Features

`CREATE TABLE IF NOT EXISTS `contests` (`
`  `id` int(11) NOT NULL AUTO_INCREMENT,`
`  `name` varchar(255) NOT NULL,`
`  `start` datetime NOT NULL,`
`  `end` datetime NOT NULL,`
`  `template` int(11) NOT NULL,`
`  `serial_num` tinyint(11) NOT NULL,`
`  PRIMARY KEY (`id`)`
`) ENGINE=InnoDB  DEFAULT CHARSET=latin1 AUTO_INCREMENT=0 ;`

`CREATE TABLE IF NOT EXISTS `contest_template` (`
`  `id` int(11) NOT NULL AUTO_INCREMENT,`
`  `name` varchar(255) NOT NULL,`
`  `band_160` varchar(20) NOT NULL,`
`  `band_80` varchar(20) NOT NULL,`
`  `band_40` varchar(20) NOT NULL,`
`  `band_20` varchar(20) NOT NULL,`
`  `band_15` varchar(20) NOT NULL,`
`  `band_10` varchar(20) NOT NULL,`
`  `band_6m` varchar(20) NOT NULL,`
`  `band_4m` varchar(20) NOT NULL,`
`  `band_2m` varchar(20) NOT NULL,`
`  `band_70cm` varchar(20) NOT NULL,`
`  `band_23cm` varchar(20) NOT NULL,`
`  `mode_ssb` varchar(20) NOT NULL,`
`  `mode_cw` varchar(20) NOT NULL,`
`  `serial` varchar(20) NOT NULL,`
`  `point_per_km` int(20) NOT NULL,`
`  `qra` varchar(20) NOT NULL,`
`  `other_exch` varchar(255) NOT NULL,`
`  `scoring` varchar(255) NOT NULL,`
`  PRIMARY KEY (`id`),`
`  KEY `name` (`name`)`
`) ENGINE=InnoDB  DEFAULT CHARSET=latin1 AUTO_INCREMENT=0 ;`

