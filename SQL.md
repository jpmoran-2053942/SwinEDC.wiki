#User Table

##Create user table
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

##List usernames in the user table
select username FROM user  

##List username and password combinations from the user table
select username, password FROM user

##Add a new user into the user table
insert into user (username, password, firstname, surname, course, yearstarted)  
values ('$username', '$password', '$fname', '$sname', '$course', '$yearstarted')

