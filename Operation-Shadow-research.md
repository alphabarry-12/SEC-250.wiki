What version of Apache is this company using
Apache 2.4.49

What CVE is associated with Apache 2.4.49 that allows path traversal
CVE-2021-41773

What is the MITRE ATT&CK Technique ID?
MITRE ATT&CK: T1190

What ports are open and what services are running
Ports: 21/tcp, 22/tcp, 80/tcp, 139/tcp, 445/tcp
Services: ftp, ssh, http, netbios-ssn Samba smbd 4

Which service can used to start a remote session on the target VM
The service would be ssh. 

What is the decrypted password? 
Think-Collect-Practical-Best-Gift

Stage 7: I found ewatson@technova.local more personal information about this...

Reflection: 
1. Describe the complete attack path you took from initial reconnaissance to gaining SSH access. What were the critical steps?

I followed the code in the task to gain SSH access. Command: nmap -sV -sC -p- 10.0.17.5. From there I was able to see the ports and the services. 

2. If you were TechNova's security team, at which stage do you think you could you have detected this attack? How?

I think I could have detected this attack at stage 4, because I could see in my system if another is trying to scan my ports and services. 

3. Rate the severity of the Apache 2.4.49 vulnerability on a scale of 1-10. Justify your rating using CVSS scores and business context.

The severity of the Apache 2.4.49 vulnerability, I will say is a 8. This is because it, it discloses files.

4. After reading the risk acceptance form, explain WHY TechNova chose to  keep the vulnerable server running instead of patching immediately.

TechNova chose to keep the vulnerable server running instead of patching

5. Do you agree or disagree with TechNova's decision? Support your answer with specific reasoning about business vs. security trade-offs.

6. What compensating controls (safety measures) did TechNova put in place to reduce risk while keeping the vulnerable server running?

7. Are these compensating controls adequate? What additional controls would you recommend?

8. Is it ethical for a company to knowingly run vulnerable systems? 

9. Under what circumstances is this acceptable vs. negligent?

10. If TechNova were breached by a real attacker, should the leadership team face legal consequences? Why or why not?

