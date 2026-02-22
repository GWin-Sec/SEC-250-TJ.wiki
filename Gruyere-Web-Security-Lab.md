# Challenge 1: File Upload XSS
<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/836efa6e-14d9-46ef-bb2b-6b58094cba57" />
<br>
Created HTML code utilizing a javascript alert that will be uploaded to the test site. 
<hr>
<img width="850" height="600" alt="image" src="https://github.com/user-attachments/assets/c2b950ef-6884-4877-9eb4-a58e0c9bb457" />
<br>
The resulting "attack" from the code. 
<br>
<hr>
<h2> Reflection </h2> 
<br>
This vulnerability would be placed under the A05:2025 Injection category, as I have injected a HTML/JS script that executes in a webpage. 
<br>
Data breaches, account theft, impersonation, and control of the hosting server are all possible consequences of a file upload XSS attack. 
<br>
This can be prevented by hosting the content on a separate domain so the script won't have access to any content from your domain.