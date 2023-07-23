##### Development
* [install Homestead](https://laravel.com/docs/9.x/homestead)
* [install Vagrant](https://developer.hashicorp.com/vagrant/downloads)
* [install VirtualBox](https://www.virtualbox.org/wiki/Downloads)

##### Configure of homestead.yaml
```yaml
---
ip: "192.168.56.56"
memory: 2048
cpus: 2
provider: virtualbox

authorize: ~/.ssh/id_rsa.pub

keys:
    - ~/.ssh/id_rsa

folders:
    - map: ~/code
      to: /home/vagrant/code

sites:
    - map: tnc_interview_project.test                 
      to: /home/vagrant/code/tnc-interview-project/public 
databases:
    - homestead

features:
    - mysql: true
    - mariadb: false
    - postgresql: false
    - ohmyzsh: false
    - webdriver: false

services:
    - enabled:
          - "mysql"
#    - disabled:
#        - "postgresql@11-main"

ports:
  - send: 33060 # MySQL/MariaDB
    to: 3306
#    - send: 4040
#      to: 4040
#    - send: 54320 # PostgreSQL
#      to: 5432
#    - send: 8025 # Mailhog
#      to: 8025
#    - send: 9600
#      to: 9600
#    - send: 27017
#      to: 27017

```
##### Add hosts
```
sudo vi /etc/hosts

192.168.56.56 tnc_interview_project.test // add this configure
```

##### Symfony
* [install Symfony](https://symfony.com/doc/current/setup.html#running-symfony-applications)
* [install Symfony Cli](https://symfony.com/download)


##### Begin your develop
```
cd Homestead 
vagrant up
vagrant ssh
cd /home/vagrant/code/tnc-interview-project
symfony server:start
```