Welcome to the open-ripple wiki!

This repository is created to collect all the information about installing and configuring latest ripple server.

This guide is based on old ripple guides (https://github.com/osuripple/ripple/wiki) and my personal experience of creating a server.
1. GNU/Linux  
I don’t know is it possible to setup a server on Windows (you can try) but I use Linux and it works well.

2. Dependencies
* git
* Mysql/mariadb
* Redis
* Php-fpm
* Go
* python
* nginx

3. Ripple code
* https://zxq.co/ripple/pep.py
* https://zxq.co/ripple/lets
* https://zxq.co/ripple/rippleapi
* https://zxq.co/ripple/hanayo
* https://zxq.co/ripple/old-frontend (admin panel here)
* https://github.com/osuripple/ripple/tree/master/a.ppy.sh (avatar server)

4. Certificate  
Edit openssl.cnf and run gencert.sh to generate certificates. Use cert.pem and key.pem in your nginx configuration and cert.pem in your switcher.

5. Proxy  
Edit and include ripple.conf in your nginx.conf

6. Database  
Use database.sql

