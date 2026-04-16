### AWS Lab

**Deliverable 1**: 

<img width="616" height="138" alt="image" src="https://github.com/user-attachments/assets/438a1bec-4378-41cb-b962-d7f1f7129f32" />

**Deliverable 2**:

<img width="563" height="116" alt="image" src="https://github.com/user-attachments/assets/e560e507-387a-4114-805d-d6872e529121" />

**Deliverable 3**:

<img width="537" height="466" alt="image" src="https://github.com/user-attachments/assets/1c4a1152-130f-4b85-a80d-ef20d654b814" />

**Deliverable 4**:

<img width="533" height="152" alt="image" src="https://github.com/user-attachments/assets/0fa01232-4e5c-4167-8102-9648a0a02085" />

**Deliverable 5**:

<img width="614" height="137" alt="image" src="https://github.com/user-attachments/assets/e1a7a075-b36a-4e36-a00d-cccfb8060176" />

**Deliverable 6**:

<img width="536" height="164" alt="image" src="https://github.com/user-attachments/assets/d64ddd76-b4e3-4286-83ef-f4cb3747814a" />


**Deliverable 7**:

<img width="1004" height="66" alt="image" src="https://github.com/user-attachments/assets/88d41673-2566-4575-aab1-1c0b071357c0" />

<img width="1007" height="298" alt="image" src="https://github.com/user-attachments/assets/8a32dff8-a772-4006-9e11-3ecfe9152e3b" />

**Deliverable 8**:
the commands are essentially a `ctrl` + `F` but for logs. it is using a regular expression to find the 304 or 404 that im asking it to look for and returning any entry that contains those values as well as highlighting it.

**Deliverable 9**:

<img width="1002" height="600" alt="image" src="https://github.com/user-attachments/assets/c0c2313b-ccf2-4037-88b9-92da28d33ab9" />

<img width="1004" height="618" alt="image" src="https://github.com/user-attachments/assets/e721ae0d-97b5-44e9-b2b8-e0b8283e984b" />

<img width="1012" height="399" alt="image" src="https://github.com/user-attachments/assets/4c33c725-2b94-4fee-b7a9-ffc556b7bf12" />

**Deliverable 10**: 
<table>
 <thead>
  <tr>
   <th>Timestamp (UTC)</th>
   <th>Source IP</th>
   <th>Request URI</th>
   <th>HTTP Status</th>
   <th>ModSec Rule ID(s)</th>
   <th>Attack Type / Notes</th>
  </tr>
 </thead>
 <tbody>
  <tr>
   <td>17:46:26</td>
   <td>34.72.179.167</td>
   <td>`/.git/HEAD`, `/.aws/credentials`, `/phpinfo.php`, etc.</td>
   <td>404</td>
   <td>— (no ModSec block)</td>
   <td>Recon scan — Probing for exposed secrets &amp; dev files. Returned 404s, not blocked by WAF.</td>
  </tr>
  <tr>
   <td>17:57:51</td>
   <td>216.93.146.180</td>
   <td>`/?id=1' OR '1'='1`</td>
   <td>200</td>
   <td>920350, 980170</td>
   <td>SQL injection (not blocked) — Score=3, threshold=5. WAF warned but did not block; request passed through.</td>
  </tr>
  <tr>
   <td>18:00:01</td>
   <td>216.93.146.180</td>
   <td>`/?search=&lt;script&gt;alert('xss')&lt;/script&gt;`</td>
   <td>403</td>
   <td>941100, 941110, 941160, 941390, 949110</td>
   <td>XSS — BLOCKED — Score=23 (XSS=20). Script tag vector + libinjection detection. Retried 3×, all blocked.</td>
  </tr>
  <tr>
   <td>18:01:43</td>
   <td>216.93.146.180</td>
   <td>`/?id=1' OR '1'='1`</td>
   <td>200</td>
   <td>920350, 980170</td>
   <td>SQL injection 2nd attempt (not blocked) — Same payload, same result. Score below threshold, passed again.</td>
  </tr>
  <tr>
   <td>18:03:00</td>
   <td>216.93.146.180</td>    
   <td>`/?file=../../etc/passwd`</td>
   <td>403</td>
   <td>930100, 930110, 930120, 932160, 949110</td>
   <td>LFI / Path traversal — BLOCKED — Score=43 (LFI=35, RCE=5). Also triggered RCE rule 932160 due to etc/passwd match.</td>
  </tr>
 </tbody>
</table>

**Deliverable 11**:

What is the difference between a WAF and a traditional firewall? What layer of the network model does each operate at?
* A Web Application Firewall is better for protecting web applications by filtering HTTP/S traffic against threats like SQL injection and cross-site scripting. 
* A traditional firewall operates at lower network layers filtering traffic based on IP addresses and ports to protect the overall network perimeter
ModSecurity uses signature-based detection. What are the limitations to this approach? What kind of attacks might slip through?
* modsec is effective against known threats but since it is reactive it can be vulnerable to zero-day attacks and obfuscation techniques.
* It also needs constant updates, generates false positives, and cannot detect encrypted traffic.
How does what you saw in the modsec_audit.log compare to what you’ve seen in previous labs?
* this connects to previous labs since it is just a different kind of log we are auditing. other logs have been for the system while these logs are for different http requests and attempts at attacks on a web server/page