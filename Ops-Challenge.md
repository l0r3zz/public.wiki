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
