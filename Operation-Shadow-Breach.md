# Steps taken to complete the assignment:
1. Began by using OSINT to scan three different websites to find the Apache version.
2. Researched the Apache version to find vulnerabilities. (Path Traversal)
3. Did research on path traversal to find ways that it could be utilized. (CVE) 
4. Committed an Nmap scan to find open ports and their running services. (OpenSSH)
5. Found a privileged user account (arodriguez) to use in coordination with. (OpenSSH)
6. Used the ssh format to access the root web directory.
7. Browsed the directory to find the hidden file. (risk_acceptance_form.txt)

# My Reflection

From the steps taken to gain SSH access, I believe the critical steps were discovering and researching the vulnerabilities of the Apache server, so that we could then use SSH to infiltrate the server. 

If I were in TechNova's security team, this attack could have been detected all the way back in the OSINT stage. The security team could see a suspicious user following the staff members, most likely for a malicious purpose, and act to resolve potential threats. 

Using a CVSS calculator, the path traversal exploit was rated to be 8.4, or a high risk threat. In the context of a business, it is likely catastrophic to have servers run with such a vulnerability. 

In terms of ethics, running systems with such a severe risk of attack is very unethical, mainly in part to the likely breach of confidential files and user data. 
4-7 need risk acceptance form
If the systems were used for educational purposes, solely to teach others how the exploit works, and to inform, then this would be an acceptable case. When it is used for more valuable purposes, like storing data that requires security, it becomes negligible to not fix. 

An event like this, if it were to happen in real life, would lead to a severe data breach. Many users would have their data exposed and exploited, and even worse usage of the data is possible. Because of this, the leadership team of the company should most definitely receive legal consequences, as their negligence led to the breach. 