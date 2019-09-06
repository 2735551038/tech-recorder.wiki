1. install ubuntu and install GRUB
2. select nat and bridge network, nat is the first adapter

   add port mapping in virtualbox network nat advance
   `mapping 2222 to 22`
   
   log in vm by putty
   
3. create vagrant/vagrant user, add vagrant to sudoers
```
   sudo vi /etc/sudoers
   
   below %admin item
   vagrant ALL=(ALL) NOPASSWD: ALL
```     
4. change root password to vagrant
```
   sudo passwd
```   
5. sudo su
```   
chmod 777 /etc/hostname
```   
6. copy vagrant pub keypair to ubuntu
```   
   https://github.com/hashicorp/vagrant/tree/master/keys
   copy vagrant.pub content to authorized_keys file
 
   chmod 700 ~/.ssh
   chmod 600 ~/.ssh/autorized_keys
```   
7. sudo apt-get install linux-headers-$(uname -r) build-essential dkms -y (just for virtualbox)
8. install VirtualBox Guest Additions
```   
   wget http://download.virtualbox.org/virtualbox/5.2.8/VBoxGuestAdditions_5.2.8.iso (according virtualbox version)
   sudo mkdir /media/VBoxGuestAdditions
 
   sudo mount -o loop,ro VBoxGuestAdditions_5.2.8.iso /media/VBoxGuestAdditions
   sudo sh /media/VBoxGuestAdditions/VBoxLinuxAdditions.run
   sudo reboot
   sudo mount -o loop,ro VBoxGuestAdditions_5.2.8.iso /media/VBoxGuestAdditions
   sudo sh /media/VBoxGuestAdditions/VBoxLinuxAdditions.run
   sudo reboot
   rm VBoxGuestAdditions_5.2.8.iso
   ##sudo umount /media/VBoxGuestAdditions
   sudo rmdir /media/VBoxGuestAdditions
```

#########config.vm.synced_folder

9. vboxmanage list vms
10. vagrant package --base 54ba16dc-0dde-4b3e-a0c2-54bc03ddaf86 --output vagrant.box

11. install docker and compose

12. https://github.com/dalenguyen/drupal8-docker.git  drupal8 docker local development
13. install drupal
    database name : drupal
    username: drupal
    password: drupal
    host: mysql  (mysql docker container name)
    port: 3306
14. modify your pc, add below to your hosts
    127.0.0.1 drupal8.com
    127.0.0.1 portainer.drupal8.com
15. access drupal
    drupal8.com:8080
    
16. filezilla connect
    127.0.0.1 2222    
    
    user/passwd: admin/admin
    
    access portainer
    portainer.drupal8.com:8080
    
    mysql port: 13306:3306
    nginx 1180:80
    portainer 19000:9000
    
    apt-get update
    RUN apt-get install git -y
    RUN apt-get install unzip -y
    
    RUN curl -O https://getcomposer.org/composer.phar
    RUN mv composer.phar /usr/local/bin/composer
    RUN chmod +x composer
    
    RUN curl -OL https://github.com/drush-ops/drush-launcher/releases/download/0.6.0/drush.phar
    RUN chmod +x drush.phar
    RUN mv drush.phar /usr/local/bin/drush
    RUN composer require drush/drush
    

