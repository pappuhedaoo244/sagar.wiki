1. what is maximum size of LV
ANS : 2 TB

For 64-bit CPUs on 2.6 kernels, the maximum LV size is 8EB. (Yes, that is a very large number.)

For 2.4 based kernels, the maximum LV size is 2TB. For some older kernels, however, the limit was 1TB due to signedness problems in the block layer. Red Hat Enterprise Linux 3 Update 5 has fixes to allow the full 2TB LVs. Consult your distribution for more information in this regard.

For 32-bit CPUs on 2.6 kernels, the maximum LV size is 16TB.

2. user complains the application running slow, how to trouble shoot
3. iscsi full form - Internet small computer 
4. commandhow to check samba user log in
5. how to patch linux server step by step
6. how to update particular package
7. do u used maximum memory and cpu size? if yes how much?
8. in rhel 6 whats is use of service command?
9. If user raise priority 1 ticket how to resolve? which question u will ask to him?
10.Any knowledge CM tool like Ansible?
11.which folder device details available?
12.How DNS work?
13.Why local user in linux server?
14.Why group permissions set?
15.uid,gid and stickey bit in linux
16.In physical server is running slow how to troubleshoot?
17.LV and raid difference?
18.why used LVM?
19.LV snapshot what is?
20.what is NTFS and how to give permission to thr folder in windows?
21.Samba port number
22.What is hard mount and soft mount?
23. how to add disk in lvm?


KVM vm is not starting what may be the reason. 
overprovisionined -- ram 
need to reboot based on the approval to take action. 

vmware issues
HW servers FW version check n-1
exsi version disk operaion version compatible
ESXI version upgrade and OS upgrade.
Patching activity.

physical server / full
check if app file is present then need to separate to different FS.
server will crash if root file system.


========================================================================================================================================

What the fields of /etc/passwd file?
How to create a user with specifying a primary/Secondary grp?
How can you create a user without useradd command? ---> Add an entry for the user in /etc/passwd file
What is the default permission on user's home directory? -> 755
What is the difference between .bash_profile and .bashrc?
What is the command to create a user with a pre defined uid, shell and home directory?
How to change primary group for any user? --> usermod -g ironsand ironsand
If I delete a user, does it's home directory gets deleted? If not then what is the command to delete the home directory of user along with the user --> userdel -r <username>
Name any 3 files which are automatically created inside any user's home directory when a user is added.
What is the command to view all the currently logged in users? --> w
What is the command to change and view the expiry date for any user? -> chage -l username, chage -E ..... username.
What are the details you get with finger command? - login name, directory, permission , home directory, shell.
How can you give a normal user all the root level privileges? add an entry in sudoers file.
Name any 3 groups of which root is a member by default? --> root, bin, daemon.
How can you give sudo access to any user without asking him to provide passord every time he runs a command? --> aaronkilik ALL=(ALL) NOPASSWD: ALL
Why should I use visudo command instead of directly editing the file with vi or any other editor?
Default permission of file and Directory ?
How to view the User's login and logout details ?
How to check Primary and Secondary Group of One User ?
How to lock & unlock the User Account ?
Interview Questions on topic permissions in Linux

What is the difference between SUID and SGID?
What is Sticky Bit permission?
What is umask?
What is the default umask value for useradd command and where is it defined?
Will you be able to cd into a directory with only read permission?
What is -R argument used for along with chmod command?
How can you restrict a normal as well as root user from making any changes as well as deleting any file?
What is the difference between small t and capital T when applying sticky bit permission?
List out few of the differences between Softlink and Hardlink?
What is the difference between umask and ulimit ?
Interview Questions on topic LVM in LINUX

How many volume groups can be created in Linux ?
Is it possible to increase the logical volume on fly ?
How to reduce the logical volume ? is it possible to reduce on fly ?
How to increase the logical volume?
How to do you scan the new LUN or disk for LVM  physical volume ?
How to scan disks for existing volume group ?
How to scan a logical volume from existing volume group?
How to stop the logical volume ? or deactivate the logical volume ?
How to activated the logical volume which in deactivated state ?
How to disable the volume group ? or Deactivate the volume group ?
How to enable the volume group ? or Activate the volume group ?
How do you find that what are the disks are used for  logical volume mirroring ?
How to list the imported volume groups ?
How to list the available logical volumes on the system?
How to list the available physical volumes in LVM?
How to see the detailed volume group information ?
Interview Questions on topic Linux Boot Process

Explain booting process ?
Define BIOS, MBR?
Explain GRUB and how it differs from latest GRUB2?
How would you define initramfs and what is its function in the Linux booting process?
What is the one new feature of RHEL 7?
What is systemd? And tell few features of systemd which makes it differs from other OS.
Overview of Systemd in RHEL 7?
List few features of Systemd? And tell few features of systemd which makes it differs from other OS.
Booting process of RHEL 7?
When it is required to boot the Linux box in to rescue mode and how we can boot it on rescue mode?
What is the command to change the runlevel in RHEL 7? and also to view what targets are available you can issue the list-units option with the type target?
Rescue mode in RHEL7 & how can we boot into Rescue mode?
What is basic difference between Rescue & Emergency Mode?
How can we recover MBR if it gets corrupted?
Suppose someone accidently deleted the mount binary i.e. (/bin/mount) and rebooted the Linux Box, then how would recover your box from this situation?
Interview Questions on topic SSH in LINUX

What is the default port & configuration file of SSH Server ?
How to change the default ssh port in linux ?
What is the configuration file of ssh client ?
How to disable the root login in linux server ?
How to allow only specific users to ssh your linux server ?
How to enable debugging in ssh command ?
What is the difference between ssh & Telnet ?
What is use of sshpass command in linux ?
What is the use of scp command ?
What is the use of blowfish options in scp command ?
How to limit the bandwidth used by scp command ?
How to enable passwordless ssh authentication in Linux ?
How to check SSH server’s Version ?
How to Copy the file “server.txt” from the local machine to a remote host using port 2751 in /opt folder.
Technical Interview QA on Process Management

What is a prcoess and whats the command to list all the process?
How to use custom properties while running a ps command?
What is PID & PPID ? Example with an example?
What is a nice value & how can we set it for a process?
What is 'D Uninterruptible sleep mode?
What is Z and paging Stat process stats?



reporttrack command-- with dependency
swapiness.






