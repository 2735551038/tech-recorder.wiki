1.  Make sure system-wide limit **/proc/sys/fs/file-max** is big enough, ex. 80w, otherwise you can edit **/etc/sysctl.conf** file, then append below line:
```
# sudo vi /etc/sysctl.conf, 808448 is default value of Ubuntu 18.04 live server
fs.file-max = 808448
```

2. Edit /etc/security/limits.conf, change ubuntu to your user name.
```
# sudo vi /etc/security/limits.conf

*          soft    memlock         unlimited
*          hard    memlock         unlimited
*          soft    nofile          65536
*          hard    nofile          65536
*          soft    nproc           65536
*          hard    nproc           65536

root          soft    memlock         unlimited
root          hard    memlock         unlimited
root          soft    nofile          65536
root          hard    nofile          65536
root          soft    nproc           65536
root          hard    nproc           65536

ubuntu          soft    memlock         unlimited
ubuntu          hard    memlock         unlimited
ubuntu          soft    nofile          65536
ubuntu          hard    nofile          65536
ubuntu          soft    nproc           65536
ubuntu          hard    nproc           65536

```

3. Edit **/etc/pam.d/common-session** and **/etc/pam.d/common-session-noninteractive**
```
# sudo vi /etc/pam.d/common-session
# Add this to ensure pam_limits.so is loaded.
session required        pam_limits.so
```

```
# sudo vi /etc/pam.d/common-session-noninteractive
# Add this to ensure pam_limits.so is loaded.
session required        pam_limits.so
```

4. reboot