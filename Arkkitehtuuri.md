# MySQL
![MySQL tietokanta](https://github.com/H9574/IIO13200-HTYO-H9574/blob/master/MySQL_UML.png)
### USER_TB
ei likes

### USER_GAME_COMMENT_TB
likes lisätään

## tietokannan luonti
### käyttäjä
CREATE TABLE USER_TB(

ID INT NOT NULL AUTO_INCREMENT,

name VARCHAR(20) NOT NULL UNIQUE,

password VARCHAR(45) NOT NULL,

PRIMARY KEY ( ID ));


### pelit
CREATE TABLE GAME_TB(

ID INT NOT NULL AUTO_INCREMENT,

game VARCHAR(45) NOT NULL,

likes int NULL,

PRIMARY KEY ( ID ));


### kommentit
CREATE TABLE COMMENT_TB(

ID INT NOT NULL AUTO_INCREMENT,

user_comment VARCHAR(450) NOT NULL,

PRIMARY KEY ( ID ));


### välitaulu
CREATE TABLE USER_GAME_COMMENT_TB(

ID INT NOT NULL AUTO_INCREMENT,

user_fk INT,

game_fk INT,

comment_fk INT,

PRIMARY KEY ( ID ),

FOREIGN KEY ( user_fk ) REFERENCES USER_TB( user_fk ),

FOREIGN KEY ( game_fk ) REFERENCES GAME_TB( game_fk ),

FOREIGN KEY ( comment_fk ) REFERENCES COMMENT_TB( comment_fk ))