### This page contains the Documentation for the Slack Ops Challenge

First I **sshed** in a> > > > s root, set my prompt to display a **timestamp** for my commands and had a look around:

    l0r3zz@triambika:[2018-04-07 07:55:36]-$ssh root@52.90.0.128
    The authenticity of host '52.90.0.128 (52.90.0.128)' can't be established.
    ECDSA key fingerprint is SHA256:NEdlqYvzUv4zb2uOLxJQ5yY+dwSd+MxRJm4It3RbY8s.
    Are you sure you want to continue connecting (yes/no)? yes
    Warning: Permanently added '52.90.0.128' (ECDSA) to the list of known hosts.
    root@52.90.0.128's password: 
    Welcome to Ubuntu 14.04.4 LTS (GNU/Linux 3.13.0-91-generic x86_64)

     * Documentation:  https://help.ubuntu.com/
    
     System information disabled due to load higher than 1.0

      Get cloud support with Ubuntu Advantage Cloud Guest:
        http://www.ubuntu.com/business/services/cloud
    
    0 packages can be updated.
    0 updates are security updates.
    
    New release '16.04.4 LTS' available.
    Run 'do-release-upgrade' to upgrade to it.



    The programs included with the Ubuntu system are free software;
    the exact distribution terms for each program are described in the
    individual files in /usr/share/doc/*/copyright.

    Ubuntu comes with ABSOLUTELY NO WARRANTY, to the extent permitted by
    applicable law.

    /usr/bin/xauth:  file /root/.Xauthority does not exist
    root@ip-172-31-255-24:~# vi .bashrc
    root@ip-172-31-255-24:~# source .bashrc 
    root@ip-172-31-255-24:[2018-04-07 14:59:29]-#uname -r
    3.13.0-91-generic
    root@ip-172-31-255-24:[2018-04-07 14:59:34]-#top

    top - 14:59:55 up 2 days, 16:35,  1 user,  load average: 0.02, 0.03, 0.05
    Tasks:  99 total,   2 running,  96 sleeping,   1 stopped,   0 zombie
    %Cpu(s):  0.7 us,  0.0 sy,  0.0 ni, 99.3 id,  0.0 wa,  0.0 hi,  0.0 si,  0.0 st
    KiB Mem:    500228 total,   479900 used,    20328 free,   162072 buffers
    KiB Swap:        0 total,        0 used,        0 free.   251112 cached Mem

      PID USER      PR  NI    VIRT    RES    SHR S %CPU %MEM     TIME+ COMMAND      
    16821 root      20   0  104424   3936   2872 S  0.3  0.8   0:00.01 sshd         
        1 root      20   0   33496   2824   1468 S  0.0  0.6   0:01.86 init         
        2 root      20   0       0      0      0 S  0.0  0.0   0:00.00 kthreadd     
        3 root      20   0       0      0      0 S  0.0  0.0   0:00.01 ksoftirqd/0  
        4 root      20   0       0      0      0 S  0.0  0.0   0:00.00 kworker/0:0  
        5 root       0 -20       0      0      0 S  0.0  0.0   0:00.00 kworker/0:0H 
        6 root      20   0       0      0      0 S  0.0  0.0   0:01.33 kworker/u30+ 
        7 root      20   0       0      0      0 S  0.0  0.0   0:00.98 rcu_sched    
        8 root      20   0       0      0      0 R  0.0  0.0   0:03.99 rcuos/0      
        9 root      20   0       0      0      0 S  0.0  0.0   0:00.00 rcuos/1      
       10 root      20   0       0      0      0 S  0.0  0.0   0:00.00 rcuos/2      
       11 root      20   0       0      0      0 S  0.0  0.0   0:00.00 rcuos/3      
       12 root      20   0       0      0      0 S  0.0  0.0   0:00.00 rcuos/4      
       13 root      20   0       0      0      0 S  0.0  0.0   0:00.00 rcuos/5      
       14 root      20   0       0      0      0 S  0.0  0.0   0:00.00 rcuos/6      
       15 root      20   0       0      0      0 S  0.0  0.0   0:00.00 rcuos/7      
       16 root      20   0       0      0      0 S  0.0  0.0   0:00.00 rcuos/8      
    root@ip-172-31-255-24:[2018-04-07 14:59:57]-#cat /etc/resolv
    resolvconf/  resolv.conf  
    root@ip-172-31-255-24:[2018-04-07 14:59:57]-#cat /etc/resolv
    resolvconf/  resolv.conf  

So we are dealing with an Ubuntu image 16.04,
try to do an **apt-get upgrade** ... whoops...

    root@ip-172-31-255-24:[2018-04-07 15:00:58]-#apt-get update
    Err http://security.ubuntu.com trusty-security InRelease
  
    Err http://security.ubuntu.com trusty-security Release.gpg
      Could not resolve 'security.ubuntu.com'
    Err http://us-east-1.ec2.archive.ubuntu.com trusty InRelease
  
    Err http://us-east-1.ec2.archive.ubuntu.com trusty-updates InRelease
  
    Err http://us-east-1.ec2.archive.ubuntu.com trusty-backports InRelease
  
    Err http://us-east-1.ec2.archive.ubuntu.com trusty Release.gpg
      Could not resolve 'us-east-1.ec2.archive.ubuntu.com'
    Err http://us-east-1.ec2.archive.ubuntu.com trusty-updates Release.gpg
      Could not resolve 'us-east-1.ec2.archive.ubuntu.com'
    Err http://us-east-1.ec2.archive.ubuntu.com trusty-backports Release.gpg
      Could not resolve 'us-east-1.ec2.archive.ubuntu.com'
    Reading package lists... Error!
    W: Failed to fetch http://us-east-1.ec2.archive.ubuntu.com/ubuntu/dists/trusty/InRelease  

    W: Failed to fetch http://us-east-1.ec2.archive.ubuntu.com/ubuntu/dists/trusty-updates/InRelease  

    W: Failed to fetch http://us-east-1.ec2.archive.ubuntu.com/ubuntu/dists/trusty-backports/InRelease  

    W: Failed to fetch http://security.ubuntu.com/ubuntu/dists/trusty-security/InRelease  

    W: Failed to fetch http://security.ubuntu.com/ubuntu/dists/trusty-security/Release.gpg  Could not resolve 
    'security.ubuntu.com'

    W: Failed to fetch http://us-east-1.ec2.archive.ubuntu.com/ubuntu/dists/trusty/Release.gpg  Could not 
    resolve 'us-east-1.ec2.archive.ubuntu.com'

    W: Failed to fetch http://us-east-1.ec2.archive.ubuntu.com/ubuntu/dists/trusty-updates/Release.gpg  Could 
    not resolve 'us-east-1.ec2.archive.ubuntu.com'

    W: Failed to fetch http://us-east-1.ec2.archive.ubuntu.com/ubuntu/dists/trusty-backports/Release.gpg  Could 
    not resolve 'us-east-1.ec2.archive.ubuntu.com'

    W: Some index files failed to download. They have been ignored, or old ones used instead.
    E: Write error - write (28: No space left on device)
    E: IO Error saving source cache
    E: The package lists or status file could not be parsed or opened.

Looks like no DNS resolution...

    root@ip-172-31-255-24:[2018-04-07 15:03:39]-#ping www.google.com
    ping: unknown host www.google.com

We can fix that:
 
    root@ip-172-31-255-24:[2018-04-07 15:03:59]-#vi /etc/resolv.conf
    # add 8.8.8.8 to the nameserver line in /etc/resolve.conf
    root@ip-172-31-255-24:[2018-04-07 15:04:32]-#ping www.google.com
    PING www.google.com (216.58.217.164) 56(84) bytes of data.
    64 bytes from iad23s44-in-f4.1e100.net (216.58.217.164): icmp_seq=1 ttl=48 time=1.08 ms
    64 bytes from iad23s44-in-f4.1e100.net (216.58.217.164): icmp_seq=2 ttl=48 time=0.889 ms
    64 bytes from iad23s44-in-f4.1e100.net (216.58.217.164): icmp_seq=3 ttl=48 time=0.855 ms
    64 bytes from iad23s44-in-f4.1e100.net (216.58.217.164): icmp_seq=4 ttl=48 time=0.832 ms
    64 bytes from iad23s44-in-f4.1e100.net (216.58.217.164): icmp_seq=5 ttl=48 time=0.862 ms
    ^C
Ist good now.
So try apt-get update again...

    root@ip-172-31-255-24:[2018-04-07 15:04:45]-#apt-get update
    Ign http://us-east-1.ec2.archive.ubuntu.com trusty InRelease
    Get:1 http://us-east-1.ec2.archive.ubuntu.com trusty-updates InRelease [65.9 kB]
    Ign http://us-east-1.ec2.archive.ubuntu.com trusty-updates InRelease
    Ign http://us-east-1.ec2.archive.ubuntu.com trusty-backports InRelease
    Get:2 http://security.ubuntu.com trusty-security InRelease [65.9 kB]
    Ign http://security.ubuntu.com trusty-security InRelease
    Ign http://security.ubuntu.com trusty-security Release.gpg
    Ign http://security.ubuntu.com trusty-security Release
    Ign http://us-east-1.ec2.archive.ubuntu.com trusty Release.gpg
    Get:3 http://us-east-1.ec2.archive.ubuntu.com trusty-updates Release.gpg [916 B]
    Get:4 http://us-east-1.ec2.archive.ubuntu.com trusty-backports Release.gpg [916 B]
    Err http://us-east-1.ec2.archive.ubuntu.com trusty-backports Release.gpg       
      Error writing to output file - write (28: No space left on device) [IP: 52.73.36.184 80]
    Ign http://us-east-1.ec2.archive.ubuntu.com trusty Release                     
    Get:5 http://security.ubuntu.com trusty-security/universe Sources [71.3 kB]    
    Ign http://security.ubuntu.com trusty-security/main amd64 Packages/DiffIndex   
    Ign http://security.ubuntu.com trusty-security/universe amd64 Packages/DiffIndex
    0% [Waiting for headers] [Waiting for headers]^C  

Did a bunch of googling around "waiting for headers" Found a solution revolving around clearing the apt cache:
https://askubuntu.com/questions/156650/apt-get-update-very-slow-stuck-at-waiting-for-headers
the key element that I was going to iterate on more or less for the rest of the debugging was the block:

    sudo apt-get clean
    cd /var/lib/apt
    sudo mv lists lists.old
    sudo mkdir -p lists/partial
    sudo apt-get clean
    sudo apt-get update 
                  
So performing this, I got further, but it was now apparent that I had no more space on /, need to free up some space...
Spent a while tring to reclain space hear and there, but (you can look at the attached session, but in the end, I uninstalled the linux-headers package as I knew I didn't need it for operation and I should get 77MB of space...

    root@ip-172-31-255-24:[2018-04-07 16:04:32]-#apt remove linux-headers-3.13.0-91
    Reading package lists... Done
    Building dependency tree       
    Reading state information... Done
    The following packages will be REMOVED:
      linux-headers-3.13.0-91 linux-headers-3.13.0-91-generic
      linux-headers-generic linux-headers-virtual linux-virtual
    0 upgraded, 0 newly installed, 5 to remove and 0 not upgraded.
    After this operation, 77.0 MB disk space will be freed.
    Do you want to continue? [Y/n] y
    (Reading database ... 51060 files and directories currently installed.)
    Removing linux-virtual (3.13.0.91.97) ...
    Removing linux-headers-virtual (3.13.0.91.97) ...
    Removing linux-headers-generic (3.13.0.91.97) ...
    Removing linux-headers-3.13.0-91-generic (3.13.0-91.138) ...
    Removing linux-headers-3.13.0-91 (3.13.0-91.138) ...
    root@ip-172-31-255-24:[2018-04-07 16:06:09]-#
    root@ip-172-31-255-24:[2018-04-07 16:06:11]-#
    root@ip-172-31-255-24:[2018-04-07 16:06:11]-#
    root@ip-172-31-255-24:[2018-04-07 16:06:12]-#
    root@ip-172-31-255-24:[2018-04-07 16:06:12]-#
    root@ip-172-31-255-24:[2018-04-07 16:06:12]-#df
    Filesystem     1K-blocks    Used Available Use% Mounted on
    udev              245164      12    245152   1% /dev
    tmpfs              50024     340     49684   1% /run
    /dev/xvda1       8115168 7816796         0 100% /
    none                   4       0         4   0% /sys/fs/cgroup
    none                5120       0      5120   0% /run/lock
    none              250112       0    250112   0% /run/shm
    none              102400       0    102400   0% /run/user
    root@ip-172-31-255-24:[2018-04-07 16:06:13]-#

But df still shows 100% full... damn.
At this point, I surmise that there were files deleted but are still open by some processes. Since this is a new system. I took the easy way out and just rebooted...

    root@ip-172-31-255-24:[2018-04-07 16:06:15]-#sync
    root@ip-172-31-255-24:[2018-04-07 16:06:39]-#reboot
    root@ip-172-31-255-24:[2018-04-07 16:06:44]-#
    Broadcast message from root@ip-172-31-255-24
    	(/dev/pts/0) at 16:06 ...
    
    The system is going down for reboot NOW!
    Connection to 52.90.0.128 closed by remote host.
    Connection to 52.90.0.128 closed.
    l0r3zz@triambika:[2018-04-07 09:06:49]-$ssh root@52.90.0.128
    root@52.90.0.128's password: 
    Welcome to Ubuntu 14.04.4 LTS (GNU/Linux 3.13.0-91-generic x86_64)

     * Documentation:  https://help.ubuntu.com/

      System information as of Sat Apr  7 16:07:11 UTC 2018

      System load: 0.0              Memory usage: 9%   Processes:       81
      Usage of /:  6.5% of 7.74GB   Swap usage:   0%   Users logged in: 0

      Graph this data and manage this system at:
        https://landscape.canonical.com/
      Get cloud support with Ubuntu Advantage Cloud Guest:
        http://www.ubuntu.com/business/services/cloud


    root@ip-172-31-255-24:[2018-04-07 16:07:31]-#df
    Filesystem     1K-blocks   Used Available Use% Mounted on
    udev              245164     12    245152   1% /dev
    tmpfs              50024    332     49692   1% /run
    /dev/xvda1       8115168 531024   7148868   7% /
    none                   4      0         4   0% /sys/fs/cgroup
    none                5120      4      5116   1% /run/lock
    none              250112      0    250112   0% /run/shm
    none              102400      0    102400   0% /run/user

Plenty of space on / now and the apt update proceeds without error...


    root@ip-172-31-255-24:[2018-04-07 16:07:33]-#sudo apt-get clean
    root@ip-172-31-255-24:[2018-04-07 16:08:15]-#apt-get update
    Ign http://us-east-1.ec2.archive.ubuntu.com trusty InRelease
    Get:1 http://us-east-1.ec2.archive.ubuntu.com trusty-updates InRelease [65.9 kB]
    Get:2 http://us-east-1.ec2.archive.ubuntu.com trusty-backports InRelease [65.9 kB]
    Get:3 http://us-east-1.ec2.archive.ubuntu.com trusty Release.gpg [933 B]       
    Get:4 http://us-east-1.ec2.archive.ubuntu.com trusty Release [58.5 kB]         
    Get:5 http://us-east-1.ec2.archive.ubuntu.com trusty-updates/main Sources [414 kB]
    Get:6 http://us-east-1.ec2.archive.ubuntu.com trusty-updates/restricted Sources [6,322 B]
    Get:7 http://us-east-1.ec2.archive.ubuntu.com trusty-updates/universe Sources [199 kB]
    Get:8 http://us-east-1.ec2.archive.ubuntu.com trusty-updates/multiverse Sources [7,368 B]
    Get:9 http://us-east-1.ec2.archive.ubuntu.com trusty-updates/main amd64 Packages [1,068 kB]
    Get:10 http://us-east-1.ec2.archive.ubuntu.com trusty-updates/restricted amd64 Packages [17.2 kB]
    Get:11 http://us-east-1.ec2.archive.ubuntu.com trusty-updates/universe amd64 Packages [450 kB]
    Get:12 http://us-east-1.ec2.archive.ubuntu.com trusty-updates/multiverse amd64 Packages [14.6 kB]
    Get:13 http://us-east-1.ec2.archive.ubuntu.com trusty-updates/main Translation-en [527 kB]
    Get:14 http://security.ubuntu.com trusty-security InRelease [65.9 kB]          
    Get:15 http://us-east-1.ec2.archive.ubuntu.com trusty-updates/multiverse Translation-en [7,616 B]
    Get:16 http://us-east-1.ec2.archive.ubuntu.com trusty-updates/restricted Translation-en [4,024 B]
    Get:17 http://us-east-1.ec2.archive.ubuntu.com trusty-updates/universe Translation-en [243 kB]
    Get:18 http://us-east-1.ec2.archive.ubuntu.com trusty-backports/main Sources [9,709 B]
    Get:19 http://us-east-1.ec2.archive.ubuntu.com trusty-backports/restricted Sources [28 B]
    Get:20 http://us-east-1.ec2.archive.ubuntu.com trusty-backports/universe Sources [35.4 kB]
    Get:21 http://us-east-1.ec2.archive.ubuntu.com trusty-backports/multiverse Sources [1,896 B]
    Get:22 http://us-east-1.ec2.archive.ubuntu.com trusty-backports/main amd64 Packages [13.3 kB]
    Get:23 http://us-east-1.ec2.archive.ubuntu.com trusty-backports/restricted amd64 Packages [28 B]
    Get:24 http://us-east-1.ec2.archive.ubuntu.com trusty-backports/universe amd64 Packages [43.1 kB]
    Get:25 http://us-east-1.ec2.archive.ubuntu.com trusty-backports/multiverse amd64 Packages [1,567 B]
    Get:26 http://us-east-1.ec2.archive.ubuntu.com trusty-backports/main Translation-en [7,503 B]
    Get:27 http://us-east-1.ec2.archive.ubuntu.com trusty-backports/multiverse Translation-en [1,215 B]
    Get:28 http://us-east-1.ec2.archive.ubuntu.com trusty-backports/restricted Translation-en [28 B]
    Get:29 http://us-east-1.ec2.archive.ubuntu.com trusty-backports/universe Translation-en [36.8 kB]
    Get:30 http://us-east-1.ec2.archive.ubuntu.com trusty/main Sources [1,064 kB]  
    Get:31 http://us-east-1.ec2.archive.ubuntu.com trusty/restricted Sources [5,433 B]
    Get:32 http://us-east-1.ec2.archive.ubuntu.com trusty/universe Sources [6,399 kB]
    Get:33 http://security.ubuntu.com trusty-security/main Sources [153 kB]        
    Get:34 http://us-east-1.ec2.archive.ubuntu.com trusty/multiverse Sources [174 kB]
    Get:35 http://us-east-1.ec2.archive.ubuntu.com trusty/main amd64 Packages [1,350 kB]
    Get:36 http://us-east-1.ec2.archive.ubuntu.com trusty/restricted amd64 Packages [13.0 kB]
    Get:37 http://us-east-1.ec2.archive.ubuntu.com trusty/universe amd64 Packages [5,859 kB]
    Get:38 http://security.ubuntu.com trusty-security/universe Sources [71.3 kB]   
    Get:39 http://security.ubuntu.com trusty-security/main amd64 Packages [725 kB] 
    Get:40 http://us-east-1.ec2.archive.ubuntu.com trusty/multiverse amd64 Packages [132 kB]
    Get:41 http://us-east-1.ec2.archive.ubuntu.com trusty/main Translation-en [762 kB]
    Get:42 http://us-east-1.ec2.archive.ubuntu.com trusty/multiverse Translation-en [102 kB]
    Get:43 http://us-east-1.ec2.archive.ubuntu.com trusty/restricted Translation-en [3,457 B]
    Get:44 http://us-east-1.ec2.archive.ubuntu.com trusty/universe Translation-en [4,089 kB]
    Get:45 http://security.ubuntu.com trusty-security/universe amd64 Packages [224 kB]
    Ign http://us-east-1.ec2.archive.ubuntu.com trusty/main Translation-en_US      
    Ign http://us-east-1.ec2.archive.ubuntu.com trusty/multiverse Translation-en_US
    Ign http://us-east-1.ec2.archive.ubuntu.com trusty/restricted Translation-en_US
    Ign http://us-east-1.ec2.archive.ubuntu.com trusty/universe Translation-en_US
    Get:46 http://security.ubuntu.com trusty-security/main Translation-en [393 kB]
    Get:47 http://security.ubuntu.com trusty-security/universe Translation-en [123 kB]
    Fetched 25.0 MB in 7s (3,518 kB/s)                                             
    Reading package lists... Done
    root@ip-172-31-255-24:[2018-04-07 16:08:36]-#df
    Filesystem     1K-blocks   Used Available Use% Mounted on
    udev              245164     12    245152   1% /dev
    tmpfs              50024    332     49692   1% /run
    /dev/xvda1       8115168 720908   6958984  10% /
    none                   4      0         4   0% /sys/fs/cgroup
    none                5120      0      5120   0% /run/lock
    none              250112      0    250112   0% /run/shm
    none              102400      0    102400   0% /run/user

I reinstall the packages that I removed before:

    root@ip-172-31-255-24:[2018-04-07 16:08:41]-#apt-get install linux-headers-3.13.0-91
    Reading package lists... Done
    Building dependency tree       
    Reading state information... Done
    The following NEW packages will be installed:
      linux-headers-3.13.0-91
    0 upgraded, 1 newly installed, 0 to remove and 150 not upgraded.
    Need to get 8,872 kB of archives.
    After this operation, 63.5 MB of additional disk space will be used.
    Get:1 http://us-east-1.ec2.archive.ubuntu.com/ubuntu/ trusty-updates/main linux-headers-3.13.0-91 all 
    3.13.0-91.138 [8,872 kB]
    Fetched 8,872 kB in 0s (13.6 MB/s)                   
    Selecting previously unselected package linux-headers-3.13.0-91.
    (Reading database ... 26229 files and directories currently installed.)
    Preparing to unpack .../linux-headers-3.13.0-91_3.13.0-91.138_all.deb ...
    Unpacking linux-headers-3.13.0-91 (3.13.0-91.138) ...
    Setting up linux-headers-3.13.0-91 (3.13.0-91.138) ...
    root@ip-172-31-255-24:[2018-04-07 16:09:38]-#df
    Filesystem     1K-blocks   Used Available Use% Mounted on
    udev              245164     12    245152   1% /dev
    tmpfs              50024    332     49692   1% /run
    /dev/xvda1       8115168 828620   6851272  11% /
    none                   4      0         4   0% /sys/fs/cgroup
    none                5120      0      5120   0% /run/lock
    none              250112      0    250112   0% /run/shm
    none              102400      0    102400   0% /run/user
    root@ip-172-31-255-24:[2018-04-07 16:09:40]-#apt-get install libicu52
    Reading package lists... Done
    Building dependency tree       
    Reading state information... Done
    The following NEW packages will be installed:
      libicu52
    0 upgraded, 1 newly installed, 0 to remove and 150 not upgraded.
    Need to get 6,751 kB of archives.
    After this operation, 27.9 MB of additional disk space will be used.
    Get:1 http://us-east-1.ec2.archive.ubuntu.com/ubuntu/ trusty-updates/main libicu52 amd64 52.1-3ubuntu0.8 
    [6,751 kB]
    Fetched 6,751 kB in 0s (45.4 MB/s)
    Selecting previously unselected package libicu52:amd64.
    (Reading database ... 41486 files and directories currently installed.)
    Preparing to unpack .../libicu52_52.1-3ubuntu0.8_amd64.deb ...
    Unpacking libicu52:amd64 (52.1-3ubuntu0.8) ...
    Setting up libicu52:amd64 (52.1-3ubuntu0.8) ...
    Processing triggers for libc-bin (2.19-0ubuntu6.9) ...

And still have plenty of space left for the Apache2 install:


    root@ip-172-31-255-24:[2018-04-07 16:10:13]-#df
    Filesystem     1K-blocks   Used Available Use% Mounted on
    udev              245164     12    245152   1% /dev
    tmpfs              50024    332     49692   1% /run
    /dev/xvda1       8115168 862496   6817396  12% /
    none                   4      0         4   0% /sys/fs/cgroup
    none                5120      0      5120   0% /run/lock
    none              250112      0    250112   0% /run/shm
    none              102400      0    102400   0% /run/user

So, let's do this:

    root@ip-172-31-255-24:[2018-04-07 16:10:16]-#apt-get install apache2
    Reading package lists... Done
    Building dependency tree       
    Reading state information... Done
    The following extra packages will be installed:
      apache2-bin apache2-data libapr1 libaprutil1 libaprutil1-dbd-sqlite3
      libaprutil1-ldap ssl-cert
    Suggested packages:
      apache2-doc apache2-suexec-pristine apache2-suexec-custom apache2-utils
      openssl-blacklist
    The following NEW packages will be installed:
      apache2 apache2-bin apache2-data libapr1 libaprutil1 libaprutil1-dbd-sqlite3
      libaprutil1-ldap ssl-cert
    0 upgraded, 8 newly installed, 0 to remove and 150 not upgraded.
    Need to get 1,289 kB of archives.
    After this operation, 5,367 kB of additional disk space will be used.
    Do you want to continue? [Y/n] y
    Get:1 http://us-east-1.ec2.archive.ubuntu.com/ubuntu/ trusty/main libapr1 amd64 1.5.0-1 [85.1 kB]
    Get:2 http://us-east-1.ec2.archive.ubuntu.com/ubuntu/ trusty/main libaprutil1 amd64 1.5.3-1 [76.4 kB]
    Get:3 http://us-east-1.ec2.archive.ubuntu.com/ubuntu/ trusty/main libaprutil1-dbd-sqlite3 amd64 1.5.3-1         [10.5 kB]
    Get:4 http://us-east-1.ec2.archive.ubuntu.com/ubuntu/ trusty/main libaprutil1-ldap amd64 1.5.3-1 [8,634 B]
    Get:5 http://us-east-1.ec2.archive.ubuntu.com/ubuntu/ trusty-updates/main apache2-bin amd64 2.4.7-1ubuntu4.18 [844 kB]
    Get:6 http://us-east-1.ec2.archive.ubuntu.com/ubuntu/ trusty-updates/main apache2-data all 2.4.7-1ubuntu4.18 [160 kB]
    Get:7 http://us-east-1.ec2.archive.ubuntu.com/ubuntu/ trusty-updates/main apache2 amd64 2.4.7-1ubuntu4.18 [87.5 kB]
    Get:8 http://us-east-1.ec2.archive.ubuntu.com/ubuntu/ trusty/main ssl-cert all 1.0.33 [16.6 kB]
    Fetched 1,289 kB in 0s (20.5 MB/s)
    Preconfiguring packages ...
    Selecting previously unselected package libapr1:amd64.
    (Reading database ... 41507 files and directories currently installed.)
    Preparing to unpack .../libapr1_1.5.0-1_amd64.deb ...
    Unpacking libapr1:amd64 (1.5.0-1) ...
    Selecting previously unselected package libaprutil1:amd64.
    Preparing to unpack .../libaprutil1_1.5.3-1_amd64.deb ...
    Unpacking libaprutil1:amd64 (1.5.3-1) ...
    Selecting previously unselected package libaprutil1-dbd-sqlite3:amd64.
    Preparing to unpack .../libaprutil1-dbd-sqlite3_1.5.3-1_amd64.deb ...
    Unpacking libaprutil1-dbd-sqlite3:amd64 (1.5.3-1) ...
    Selecting previously unselected package libaprutil1-ldap:amd64.
    Preparing to unpack .../libaprutil1-ldap_1.5.3-1_amd64.deb ...
    Unpacking libaprutil1-ldap:amd64 (1.5.3-1) ...
    Selecting previously unselected package apache2-bin.
    Preparing to unpack .../apache2-bin_2.4.7-1ubuntu4.18_amd64.deb ...
    Unpacking apache2-bin (2.4.7-1ubuntu4.18) ...
    Selecting previously unselected package apache2-data.
    Preparing to unpack .../apache2-data_2.4.7-1ubuntu4.18_all.deb ...
    Unpacking apache2-data (2.4.7-1ubuntu4.18) ...
    Selecting previously unselected package apache2.
    Preparing to unpack .../apache2_2.4.7-1ubuntu4.18_amd64.deb ...
    Unpacking apache2 (2.4.7-1ubuntu4.18) ...
    Selecting previously unselected package ssl-cert.
    Preparing to unpack .../ssl-cert_1.0.33_all.deb ...
    Unpacking ssl-cert (1.0.33) ...
    Processing triggers for man-db (2.6.7.1-1ubuntu1) ...
    Processing triggers for ureadahead (0.100.0-16) ...
    Processing triggers for ufw (0.34~rc-0ubuntu2) ...
    Setting up libapr1:amd64 (1.5.0-1) ...
    Setting up libaprutil1:amd64 (1.5.3-1) ...
    Setting up libaprutil1-dbd-sqlite3:amd64 (1.5.3-1) ...
    Setting up libaprutil1-ldap:amd64 (1.5.3-1) ...
    Setting up apache2-bin (2.4.7-1ubuntu4.18) ...
    Setting up apache2-data (2.4.7-1ubuntu4.18) ...
    Setting up apache2 (2.4.7-1ubuntu4.18) ...
    Enabling module mpm_event.
    Enabling module authz_core.
    Enabling module authz_host.
    Enabling module authn_core.
    Enabling module auth_basic.
    Enabling module access_compat.
    Enabling module authn_file.
    Enabling module authz_user.
    Enabling module alias.
    Enabling module dir.
    Enabling module autoindex.
    Enabling module env.
    Enabling module mime.
    Enabling module negotiation.
    Enabling module setenvif.
    Enabling module filter.
    Enabling module deflate.
    Enabling module status.
    Enabling conf charset.
    Enabling conf localized-error-pages.
    Enabling conf other-vhosts-access-log.
    Enabling conf security.
    Enabling conf serve-cgi-bin.
    Enabling site 000-default.
     * Starting web server apache2                                                                                                                                         * 
    Setting up ssl-cert (1.0.33) ...
    Processing triggers for libc-bin (2.19-0ubuntu6.9) ...
    Processing triggers for ureadahead (0.100.0-16) ...
    Processing triggers for ufw (0.34~rc-0ubuntu2) ...
    root@ip-172-31-255-24:[2018-04-07 16:10:58]-#


And, voilà!  http://http://52.90.0.128/

