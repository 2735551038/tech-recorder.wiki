How to setup drupal local dev env in vagrant.

> If you already vagrant up, you need run below commands to remove the old box.
```
vagrant box list  ## to check whether there is drupal8box in your local boxes.

vagrant remove box drupal8box

```

1.  Copy files from xx\vagrant` 
2.  Modify `Vagrantfile` file, update the box location.
```
drupal8box.vm.box_url = "d:\\drupalbox\\drupal8.box"
```
>  Note. The vagrant will use ports in the `host` column as below:
```
    drupal8box.vm.network :forwarded_port, guest: 1180,    host: 1180     
    drupal8box.vm.network :forwarded_port, guest: 11443,   host: 11443    
    drupal8box.vm.network :forwarded_port, guest: 8080,  host: 8080   
    drupal8box.vm.network :forwarded_port, guest: 8090,  host: 8090
    drupal8box.vm.network :forwarded_port, guest: 80,  host: 80
    drupal8box.vm.network :forwarded_port, guest: 13306,  host: 13306
    drupal8box.vm.network :forwarded_port, guest: 19000,  host: 19000
    drupal8box.vm.network :forwarded_port, guest: 22,  host: 2222
```
Make sure these ports are not used in your pc. You can change these ports as you wish.

3. To enable xdebug, modify ./conf/docker-php-ext-xdebug.ini file and point the remote host to your local IP.
```
xdebug.remote_host=xxxx (change to your ip)
```
4. Copy your drupal source code to ./drupal folder
>  Note. The host of db in docker is `mysql`, not `localhost`. If you use existing code, you should modify `.\drupal\sites\default\setting.php` file to change the db host.
At the end of the file, you will find below code:
```
$databases['default']['default'] = array (
  'database' => 'drupal',
  'username' => 'drupal',
  'password' => 'drupal',
  'prefix' => '',
  'host' => 'mysql',
  'port' => '3306',
  'namespace' => 'Drupal\\Core\\Database\\Driver\\mysql',
  'driver' => 'mysql',
);
```
Change the host to `mysql`.
If you install a new drupal, please do remember modify the host in advance setting.

5. Run below command to run vagrant in cmd, this command will create a virtual machine(VM) in Virtualbox.
```
vagrant up
```
6. Log in vagrant VM, there are 2 ways to log in vagrant as below.
  * SSH Login
  ```
  vagrant ssh
  ```
  * Putty

  Set hostname and port to `localhost` and `2222` and connect to it, then use username/password: `vagrant/vagrant`.
  > Note. The password of `root` user is `vagrant`.
7. After log in vagrant, cd to `drupal8-docker` folder, start up the docker containers.
```
sudo docker-compose up -d
```
If you want to stop dockers, you can use below commands:
```
sudo docker-compose stop  ## this command will not remove docker containers
sudo docker-compose down  ## this command will remove the docker containers
sudo docker-compose down --rmi=all -v   ## this command will remove all containers and images, also partial volumes
```


8. Restore mysql to your database, connect to mysql in docker from MySql Workbench or other clients.
```
host: localhost
port: 13306
username: drupal
password: drupal
Root password: password
```
then drop the database `drupal`:
```
drop database drupal;
```
Create the new database `drupal`:
```
create schema drupal default character set utf8mb4 collate utf8mb4_general_ci;
```
Dump your local db to sql file.
```
mysqldump -uXXX -p databasename > xx.sql
```
Open this xx.sql to check whether the character set and collate are correct.
They should be `utf8mb4` and `utf8mb4_general_ci`
```
mysql -uXXX -p databasename < xx.sql
```

9. Add below to your hosts file in `C:\Windows\System32\drivers\etc\hosts`
```
   ## Drupal 8 Docker
   127.0.0.1 drupal8.com
   127.0.0.1 portainer.drupal8.com
```
>  You can change the domain name as you like.
10. Now you can access drupal from url `drupal8.com:8080`.
11. You can manage docker containers from url `portainer.drupal8.com:8080`.
12. Enable `drush`.
    *  Log in docker manager from url `http://portainer.drupal8.com:8080/#/containers`.
    *  Find the drupal container `drupal8_drupal`
    *  Click the `Exec Console` button in `Quick actions` column, then connect to it.
    *  Run `drush --version` in folder `/var/www/html` to check whether the drush is installed.
    *  If the console shows the version, that indicates the drush is installed, otherwise you need run below command to install drush.
```
composer require drush/drush
```
12. Enable `Drupal Console`, it is the same with `Drush`.
```
composer require drupal/console
```
13. If you want to debug in VSCode IDE, you need config the launch.json. Add below to the launch.json file:
```
"pathMappings": {
                "/var/www/html":"${workspaceRoot}"
            }
```
The whole file should like below:
```
"configurations": [
        {
            "name": "Listen for XDebug",
            "type": "php",
            "request": "launch",
            "port": 9000,
            "pathMappings": {
                "/var/www/html":"${workspaceRoot}"
            }
        }
```







