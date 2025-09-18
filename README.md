Portfolio Entry #1  

Basic Networking Protocols & Packet Capture Analysis: HTTP vs HTTPS

---

🔹 Introduction

In this exercise, I used "Wireshark" to capture and analyze packets from HTTP and HTTPS traffic.  
The goal was to understand how encryption protects data in transit.

---

🔹 What I Did

- Captured "HTTP traffic" by visiting 'http://httpforever.com'.  
- Captured "HTTPS traffic" by visiting 'https://google.com'.  
- Compared packet details in Wireshark.  

---

🔹 What I Saw

- "HTTP packets" contained readable details such as:  
  - GET requests  
  - Host header  
  - User-Agent  
  - Other metadata in plain text  

- "HTTPS packets" only showed encrypted content inside the 'Transport Layer Security (TLS)' protocol.  
  - No sensitive details were visible.  
  - Only cipher suites, keys, and encrypted payload were displayed.  

---

🔹 Why It Matters

This experiment demonstrates why "HTTPS is more secure than HTTP".  
- HTTP exposes sensitive data (like login info or browsing activity).  
- HTTPS encrypts traffic, making it unreadable to attackers.  

Encryption ensures "confidentiality, integrity, and security" of communication.  

---

🔹 Screenshots
📸 Example captures from Wireshark:  

"1. HTTP – Readable GET Request"  
![HTTP Screenshot](screenshots/https-packet.png)  


"2. HTTPS – Encrypted TLS Data"
![HTTPS Screenshot](screenshots/https-packet.png)  

---

🔹 Conclusion
This hands-on task highlighted the difference between "encrypted and unencrypted communication".  
It gave me practical experience in "packet analysis with Wireshark", and reinforced the importance of "encryption in modern cybersecurity".
