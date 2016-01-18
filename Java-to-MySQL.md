Java Engine
- http://stackoverflow.com/questions/2839321/connect-java-to-a-mysql-database

Create an user for Java and grant it access. Simply because using root is a bad practice.

CREATE USER 'java'@'localhost' IDENTIFIED BY 'password';
GRANT ALL ON javabase.* TO 'java'@'localhost' IDENTIFIED BY 'password';
Yes, java is the username and password is the password here.

So the final URL should look like:

jdbc:mysql://localhost:3306/javabase