# Challenge 1: File Upload XSS
<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/836efa6e-14d9-46ef-bb2b-6b58094cba57" />
<br>
Created HTML code utilizing a javascript alert that will be uploaded to the test site. 
<hr>
<img width="850" height="600" alt="image" src="https://github.com/user-attachments/assets/c2b950ef-6884-4877-9eb4-a58e0c9bb457" />
<br>
The resulting "attack" from the code. 
<br>
<h2> Reflection </h2> 
<br>
This vulnerability would be placed under the A05:2025 Injection category, as I have injected a HTML/JS script that executes in a webpage. 
<br>
Data breaches, account theft, impersonation, and control of the hosting server are all possible consequences of a file upload XSS attack. 
<br>
This can be prevented by hosting the content on a separate domain so the script won't have access to any content from your domain.
<hr>
<h1> Challenge 2: Client-State Manipulation</h1>
<br>
<img width="846" height="23" alt="image" src="https://github.com/user-attachments/assets/7f5663a7-77bf-4c0c-bc6a-6a890f7bb505" />
<br>
Elevated account to admin privileges by following this link that the account editor used.
<hr>
<img width="1640" height="543" alt="Screenshot 2026-02-22 202103" src="https://github.com/user-attachments/assets/585bcf4f-7452-44e9-b3e1-bd95a6bccf1c" />
<br>
After signing out, then signing in again, I reset my cookies to now show that I held admin privileges.
<br>
<h2> Reflection </h2>
<br>
This exploit falls under the A01:2025 Broken Access Control category, since I am able to gain administrator privileges when I should not be able to. 
<br>
An error like this would allow any given user control over critical infrastructure, meaning they could alter the entire site's functions. 
<br> 
The bug can be fixed by checking for authorization on the server, at the time that the request is received.