##Installation on AWS

1) Create instance
- Ubuntu Server 14.04 LTS (HVM), SSD Volume Type - ami-47a23a30 (64 bit)
- Change security group to "production front end" (! You can only change the security group at this stage !)
- server type: t2.micro

2) edit .ssh/config on local machine so you have access (via public key encryption)
The following steps will eventually be achieved by running the install config_frontend script [todo]

3)???? Copy all the files to (and create your) your public_html folder

4) At this point run:

    sudo apt-get update
    sudo apt-get install lamp-server^

4.5) Add modules and change doc root:
    cd /etc/apache2/mods-enabled
    sudo ln -s ../mods-available/userdir.conf userdir.conf
    sudo ln -s ../mods-available/userdir.load userdir.load
    sudo /etc/init.d/apache2 restart 

4.7)
    sudo nano /etc/apache2/sites-enabled/000-default.conf

substitute:
    DocumentRoot /var/www/html
with
    DocumentRoot /home/ubuntu/public_html

4.9) sudo nano /etc/apache2/mods-available/php5.conf
Comment out lines as directed in config file, to allow user directories to have php in.

5) Create public_html in your new 'ubuntu' home directory

6) Get the code:

6.1) Download git:

    sudo apt-get install git

6.2) Pull the git repo:
    (run in public_html)
    git clone https://github.com/lionfish0/traffic.git

7) Install mysql

    sudo apt-get install mysql-server

8) Connect to it (mysql)

    mysql -u root -p
(use the password you chose earlier)

a) Create a user:
    INSERT INTO mysql.user (User,Host,Password) VALUES('ubuntu','localhost',PASSWORD('password'));
    FLUSH PRIVILEGES;

b) Create a new database:
    CREATE DATABASE traffic;
    GRANT ALL PRIVILEGES ON traffic.* to ubuntu@localhost;

c) Log out of the root database interface, then run:
    mysql -p < setupdb.sql 
(sets up the database etc)

9) Finally:

    sudo service apache2 restart

as I wanted PHP, this might avoid some of the earlier steps, or mess them up.
