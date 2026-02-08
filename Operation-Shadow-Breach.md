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

Using a CVSS calculator, the path traversal exploit was rated to be 7.5, or a high risk threat. In the context of a business, it is likely catastrophic to have servers run with such a vulnerability. 

In terms of ethics, running systems with such a severe risk of attack is very unethical, mainly in part to the likely breach of confidential files and user data. 

After reviewing the risk acceptance form, it would seem that TechNova decided to keep the server running due to a risk of losing the contract they had with a client. 

I personally do not agree with their decision, since it shows that they cared more about the loss of money than the loss of trust from their client. Although the compatibility would have been broken if they chose to upgrade, the data the client held on the servers was still at risk, and should have been prioritized. 

To try and mitigate the risks associated with keeping the server running, Technova chose to isolate it an a test subnet, and to make access internal only. In addition, their security team reviews the logs weekly. 

Despite the controls being decent in protection, accessing the server was still possible through OSINT and openSSH. This shows that these controls weren't able to stop the attack, and security controls focused towards openSSH would be necessary. One way this could be accomplished could be through SSH key-based authentication, where a public/private key pair is used in place of passwords. The public key would be stored in the server, and the private key would be stored on the client machine for authentication. 

If the systems were used for educational purposes, solely to teach others how the exploit works, and to inform, then this would be an acceptable case. When it is used for more valuable purposes, like storing data that requires security, it becomes negligible to not fix. 

An event like this, if it were to happen in real life, would lead to a severe data breach. Many users would have their data exposed and exploited, and even worse usage of the data is possible. Because of this, the leadership team of the company should most definitely receive legal consequences, as their negligence led to the breach. 