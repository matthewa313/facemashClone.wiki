Log into your SQL administrator and execute the following code:

> CREATE TABLE IF NOT EXISTS `contests` (
>  `contest_id` bigint(20) unsigned NOT NULL auto_increment,
>  `winner` bigint(20) unsigned NOT NULL,
>  `loser` bigint(20) unsigned NOT NULL,
>  PRIMARY KEY (`contest_id`),
>  KEY `winner` (`winner`)
>  ) ENGINE=MyISAM DEFAULT CHARSET=utf8 AUTO_INCREMENT=1 ;
>  
>  CREATE TABLE IF NOT EXISTS `images` (
>  `image_id` bigint(20) unsigned NOT NULL auto_increment,
>  `filename` varchar(255) NOT NULL,
>  `elo` int(10) unsigned NOT NULL default '1500',
>  PRIMARY KEY (`image_id`)
>  ) ENGINE=MyISAM DEFAULT CHARSET=utf8 AUTO_INCREMENT=1 ;

This will create two tables: contests and images.  The images table will hold data about the filenames of all of the images and their latest Elo.  The default Elo is 1500.  For every choice a player makes, a new row will be added to the contests table recording who won and lost; this data will allow you to adjust ratings later if you prefer to update your website with a different rating formula.  The contests table can get quite large if you have a lot of traffic to your website; it may be a good idea to set a program to run every couple of days, and save the data within the database as a compressed file and remove the data that is currently in the database.

The images database will not come preloaded with all of the image filenames in it.  You will need to add them manually or create a PHP script to do this for you (I had a working one, but it since has not been working).