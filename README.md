# CS 305 Portfolio — Artemis Financial

### 1. Client and software requirements

Artemis Financial is a financial consulting company that helps clients with savings, retirement, investments, and insurance. The company wanted to protect sensitive information sent through its web application and add a checksum so users could check whether data had changed during a transfer.

### 2. What I did well and why secure coding matters

I did well at using both a manual code review and OWASP Dependency-Check. The manual review helped me look at the code itself, while the scan showed me risks in the libraries the application used. Secure coding helps protect client information, reduces the risk of disruptions and costly fixes, and helps a company maintain its customers’ trust.

### 3. What I found challenging or helpful

The most challenging part was reading the Dependency-Check report and figuring out what the findings meant for this application. It was helpful to trace a finding back to the dependency and version it came from. That made the report easier to understand and helped me see where I would start fixing problems.

### 4. How I added layers of security

I configured HTTPS for local testing with a self-signed certificate and added a SHA-256 checksum to help verify data integrity. HTTPS protects the connection, and the checksum gives users a way to check whether the data has changed. In future projects, I would combine manual review with dependency scanning, then prioritize findings based on severity and whether they affect how the application is used.

### 5. How I tested the application

I ran the refactored application in Eclipse and opened the `/hash` endpoint over HTTPS to confirm that it displayed my test string and checksum. I also ran OWASP Dependency-Check after refactoring to look for known vulnerabilities in the project’s dependencies. The scan still reported findings. To determine which findings, if any, were introduced by my changes, I would compare the results with a baseline scan of the same project.

### 6. Tools and practices I would use again

I would use Eclipse to run and test the application, Java Keytool to generate a certificate for local testing, and Maven with OWASP Dependency-Check to review dependencies. I would also keep using manual code reviews and testing after changes so I can check both how the code works and how it handles security.

### 7. What I would show an employer

I would show my Practices for Secure Software Report, especially the screenshots of the checksum and HTTPS endpoint. I could walk an employer through what I changed, how I verified it worked, and how I used the dependency scan to identify risks that still needed attention.
