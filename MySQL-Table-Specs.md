The name of the database tables for which I have stored each of this information is called, "account", "item_record", and "check _out". Here are code snippets for creating each table:


1) account

```sql
...
CREATE TABLE `account` (
  `username` varchar(25) NOT NULL,
  `password` varchar(15) NOT NULL,
  `payment` double DEFAULT '0',
  PRIMARY KEY (`username`)
) 
...
```

2) checkout

```sql 
...
CREATE TABLE `check_out` (
  `username` varchar(25) NOT NULL,
  `book_title` varchar(45) NOT NULL,
  `author` varchar(45) NOT NULL,
  `price` double DEFAULT '0',
  KEY `username_fk_idx` (`username`),
  KEY `book_title_fk_idx` (`book_title`),
  CONSTRAINT `book_title_fk` FOREIGN KEY (`book_title`) REFERENCES `item_record` (`book_title`) ON DELETE NO ACTION ON UPDATE NO ACTION,
  CONSTRAINT `username_fk` FOREIGN KEY (`username`) REFERENCES `account` (`username`) ON DELETE NO ACTION ON UPDATE NO ACTION
) 
...
```

3) item record

```sql
...
CREATE TABLE `item_record` (
  `book_id` int(2) NOT NULL,
  `book_category` varchar(15) NOT NULL,
  `book_title` varchar(45) NOT NULL,
  `author` varchar(45) NOT NULL,
  `price` double DEFAULT NULL,
  PRIMARY KEY (`book_title`)
) 
...
```



