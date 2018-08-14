# Mac

* 参考: https://www.d-wood.com/blog/2017/02/23_8835.html

```
$ brew install mysql
```

start mysql

```
$ mysql.server start
```

change mysql root password (e.g. when forgot mysql password)


# Common

connect

```
$ mysql -u root
```

create user

```
-- create
CREATE USER 'lux'@'localhost' IDENTIFIED WITH mysql_native_password BY 'finalspark';

-- check
select User,Host from mysql.user;

-- change privilege
GRANT ALL PRIVILEGES ON demacia.* TO 'lux'@'localhost';
GRANT ALL PRIVILEGES ON noxus.* TO 'lux'@'localhost';
```

create database

```
create database demacia;
```

check

```
mysql -u lux -p
use demacia
```

to change password

```
SET PASSWORD FOR 'lux'@'localhost' = PASSWORD('finalspark');
```

for mysql 8

```
ALTER USER 'lux'@'localhost' IDENTIFIED BY 'finalspark';
```

* https://dev.mysql.com/doc/refman/5.7/en/resetting-permissions.html

check

```
bundle exec rake db:create
```

# Rails

* https://qiita.com/itkrt2y/items/4ea5bfe90ca65e4a9ebd