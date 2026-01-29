Using the **XfreeRDP** to access desktop remotely
<img width="1354" height="275" alt="Screenshot 2026-01-30 024712" src="https://github.com/user-attachments/assets/9b47296a-a97e-4fe7-93ea-f01608b1fc37" />

Given the trafic, what cathced my attention instatntly was the **unusual request** in http login.php and forgot_password.php. That's where i applied a display filter of **http and tcp.port == 80** to show traffic specificaly based on the filter.
<img width="1022" height="640" alt="Screenshot 2026-01-30 024335" src="https://github.com/user-attachments/assets/d83cf6cb-a549-45fd-b6de-f2f7b32ecf4e" />

after analyzing the suspicious activity on that traffic, I exported the file and saved it on the documents.
<img width="1023" height="638" alt="Screenshot 2026-01-30 024401" src="https://github.com/user-attachments/assets/58ca877b-7c12-48ad-99f9-297b8dcd9cab" />
<img width="1019" height="640" alt="Screenshot 2026-01-30 024518" src="https://github.com/user-attachments/assets/82315ed7-8a6e-4127-b1c2-3efb5ee6755f" />

once saved, i accessed the login.php to see who the user is, that is initiating the suspicious activty
(forgot to take screeenshoot for this one) T_T
