#Create user table
CREATE TABLE user (
username VARCHAR(20) NOT NULL,
password VARCHAR(20) NOT NULL,
firstname VARCHAR(20) NOT NULL,
surname VARCHAR(20) NOT NULL,
course VARCHAR(40),
yearstarted DATETIME,
personal VARCHAR(200),
PRIMARY KEY (username)
)
