# Challenge 1: Find a reflected XSS attack
### Created a link containing a Javascript alert: https://google-gruyere.appspot.com/599343422935542596637734818297942359402/<script>alert(1)</script>
<img width="871" height="339" alt="image" src="https://github.com/user-attachments/assets/235cda53-259f-478d-9e91-6ac32016c8ea" />

* This attack falls under the A05:2025 Injection category, since a (realistically) malicious file is being injected into a seemingly innocent webpage.
* A victim of an attack like this would generally face potential data loss, virus injection, or malware being present on their system.
* It can be fixed by hosting the content on a separate domain so the script won't have access to any content from your domain.
***
# Challenge 2: Stored XSS
### Butchered an alert code to eventually reach this solution: 
<img width="464" height="29" alt="image" src="https://github.com/user-attachments/assets/8586f3dd-40f6-45f7-9828-5251bbc1908a" />

***
### The result
<img width="732" height="552" alt="image" src="https://github.com/user-attachments/assets/bffa1fc4-af87-4aa4-bb35-b78353c90072" />

* This attack also falls under A05:2025 Injection category, due to an attacker injecting scripts into the database of a web application. 
* A victim of an attack like this would generally face potential data loss, virus injection, or malware being present on their system. They may also face session theft and account hijacking.
* Quoted from Gruyere: This can be fixed by
> 1. Parse the input into an intermediate DOM structure, then rebuild the body as well-formed output.
> 2. Use strict whitelists for allowed tags and attributes.
> 3. Apply strict sanitization of URL and CSS attributes if they are permitted.

***
# Challenge 3: Stored XSS via HTML Attribute
### I was able to place a onmouseover script into the html using the apostrophe.
<img width="1337" height="217" alt="image" src="https://github.com/user-attachments/assets/e3d968c1-73bb-489b-9891-321f056458a4" />

### I now get this alert whenever I hover over the textbox for colors
<img width="486" height="436" alt="image" src="https://github.com/user-attachments/assets/27ce8f39-960a-4435-af97-80b79d5addee" />

* Similar to the previous attack, it is a form of injection attack, and therefore falls into the A05:2025 Injection category. 
* A victim of an attack like this would generally face potential data loss, virus injection, or malware being present on their system. They may also face session theft and account hijacking.
* A solution to this particular method is to use a correct text escaper, and to sanitize the color as a color.
***
# Challenge 4: Elevation of Privilege
1. ### First, I inspected the .gtl file and found these lines of code relating to an admin, specifically regarding the values associated with it.
<img width="778" height="483" alt="image" src="https://github.com/user-attachments/assets/63dbc249-2db9-4b0c-af49-b01644ff98d9" />

2. ### Then, I realized that by putting "action=update&is_admin=True" in the save profile URL, I could elevate my privileges.
<img width="982" height="66" alt="image" src="https://github.com/user-attachments/assets/7a3fea37-ec87-4e3c-a979-a2625ac91915" />

* This bug would fall under the A01:2025 Broken Access Control, A06:2025 Insecure Design and A07:2025 Authentication Failures categories. Because a user is able to alter the link and gain administrator privileges, it showcases the weak design and failure to properly authenticate a user. 
* Since a user could easily gain admin privileges, the server could face data breaching and theft, loss of data integrity, user hijacking, and sabotage.
* This is fixed by checking for authorization on the server, at the time that the request is received.
***
# Challenge 5: Information disclosure via path traversal
1. ### First, I found a running gruyere server URL and tried using ../ which got autocorrected by my browser.
2. ### I then tried using the %2f to bypass this autocorrection, leading to a success.
<img width="777" height="114" alt="image" src="https://github.com/user-attachments/assets/a7407ba5-6686-479e-a81a-ed94a4a2f7f1" />

* Since a user is able to reach files that they normally should not be able to, it fits into the A01:2025 Broken Access Control category.
* If a user gained access to non-public files, they could find config files, source code, or even system files that are critical to the website.
* A fix for this is to prevent access to files outside the resources directory, which can be done through file path validation, and also by serving specific resource files.
***
# Challenge 6: Data Tampering by Path Traversal
1. ### After a bit of experimenting, I noticed that the file access link closely resembled a file path.
2. ### Upon further investigation I learned I could change my username to gabe/../ to mimic a file path, so I made a new account under that name. This led to a success.
<img width="1166" height="129" alt="image" src="https://github.com/user-attachments/assets/2dd83a46-0601-45fa-a299-361bd39ad3b3" />

* Like its counterpart, data tampering as a result of Path Traversal is also a form of broken access control. This makes it fall under the A01:2025 Broken Access Control category.
* Since the challenge still encompasses the general path traversal attack, the tampering of config files, critical system files and source code are at serious risk.
* As Gruyere suggests, never store user data in the same place as your application files. But further protection is likely necessary, so validating user input against a strict whitelist, avoiding the strings used for path traversal is very helpful. 



