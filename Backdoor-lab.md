In this lab, I learned how adversaries set backdoor's to maintain access and infiltrate systems. The first of the lab is updating the VM and moving on to installing Auditd, which allows you to collect and write log audit log file records to the disk and can be viewed by ausearch. Command: sudo apt install auditd audispd-plugins. In  order to run auditd you have to go through the following commands: sudo systemctl enable auditd, sudo systemctl start auditd, sudo systemctl status.

Checking ausearch command: sudo ausearch -m USER_LOGIN -ts recent.

After that I inputted the audit rules in a separated file. 

Part three of the lab is 