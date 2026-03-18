# Access-to-Blacklisted-External-URL-Blocked-by-Firewall
This alert was triggered when a user attempted to access an external URL that is listed in the organization's blacklist or threat intelligence feeds. The firewall or proxy successfully blocked the outbound request, preventing the connection. Note: The blacklist only covers known threats. It does not guarantee protection against new or unknown malicious domains.

**ALERT** <br>
* datasource: firewall <br>
* timestamp: 03/18/2026 12:07:14.590 <br>
* Action: blocked <br>
* SourceIP: 10.20.2.17 <br>
* SourcePort: 34257 <br>
* DestinationIP: 67.199.248.11 <br>
* DestinationPort: 80 <br>
* URL: http://bit.ly/3sHkX3da12340 <br>
* Application: web-browsing <br>
* Protocol: TCP <br>
* Rule: Blocked Websites

Step 1. I confirmed whether the log exist in splunk. I Run: <br>
index=main 10.20.2.17

<img width="534" height="274" alt="image" src="https://github.com/user-attachments/assets/9f756fa8-8bb1-41c8-bbfd-b5de4827342f" /> <br>
<img width="662" height="252" alt="image" src="https://github.com/user-attachments/assets/12dc715f-b7be-4fcd-ae71-cce8f2bb3712" />

From What i discovered in the event screenshot above, there are 2 events from the same host:
**3/18/26 12:04:52.590 PM** <br>
* Action: allowed. <br>
* Destination: Google (142.250.64.78) <br>
* URL: search about payroll system
  
This looks legitimate user behavior.

**3/18/26 12:07:14.590 PM** <br>
* Action: blocked <br>
* Destination IP: 67.199.248.11 <br>
* URL: bit.ly/... <br>
* Rule: Blocked Websites
  
This looks suspicious because firewall blocked the request. <br>
User attempted to access a shortened URL. <br>
Also it Could be:

Phishing link, Malicious redirect, Accidental click.

**Step 2. Check for More Activity From This User** <br>
I checking further to confirm whether the user try other suspicious sites or Was anything else blocked or allowed? I RUN: <br>
index=main SourceIP=10.20.2.17 <br>
| stats count by DestinationIP, URL, Action 

<img width="960" height="272" alt="image" src="https://github.com/user-attachments/assets/b459ced2-ad91-40ab-afeb-8d9fe8f56db4" /> <br>
<img width="960" height="246" alt="image" src="https://github.com/user-attachments/assets/01486108-b1ee-4ae3-8abf-2ef6478fd1cc" />

**Clear and acurate summary of the event above** <br>
**Time	                    Activity** <br>
12:04:52	                User searches on Google <br>
12:07:14	                User clicks bit.ly link

This sequence strongly suggests:

At time 12:07:14 User likely clicked a search result or external link. That link redirected to a shortened URL (bit.ly)

3/18/26 <br>
12:04:52.590 PM <br>
User searched something on google: https://www.google.com/search?q=how+to+set+up+payroll+system+for+small+business This is normal.

	3/18/26 <br>
12:07:14.590 PM <br>
Clicked a link (possibly:

* Ad <br>
* Fake site <br>
* Phishing page)

Link used URL shortening to hide destination

Firewall blocked it.

**Risk Level Assessment** <br>
Current Risk: LOW

Because: <br>
* Only 1 attempt <br>
* It was blocked <br>
* No follow-up activity <br>
* No suspicious allowed traffic.

**Step 3 I checked if Other Users Were Targeted** I rUN: <br>
index=main "bit.ly" <br>
| stats count by SourceIP, URL

<img width="960" height="225" alt="image" src="https://github.com/user-attachments/assets/d0804c53-be21-446c-b2f2-9f3bcf182ff9" /> <br>
<img width="960" height="259" alt="image" src="https://github.com/user-attachments/assets/3c1c0a07-f1d8-424a-bcd9-74254f5578e7" />

Wow! i Just Discovered two correlated events: <br>
**Event 1** — Phishing Email
  
* Sender: urgents@amazon.biz (fake domain) <br>
* Subject: “Amazon Package Couldn’t Be Delivered” <br>
* Content: Urgent delivery failure message <br>
* Link: bit.ly/3sHkX3da12340 <br>
* Recipient: h.harris@thetrydaily.thm

This is a classic phishing email.

**Event 2** — User Clicked the Link

* SourceIP: 10.20.2.17 <br>
* URL: same bit.ly link <br>
*Action: blocked 

This confirms: <br>
The user clicked the phishing link.

This is a successful phishing attempt (user interaction)
BUT attack was stopped at network level.

**Risk Assessment** <br>
Current Risk: MEDIUM

Why not low anymore?

Because: <br>
* User clicked the phishing link <br>
* Email successfully delivered.

**Reduced Risk Because:** <br>
* Firewall blocked access <br>
* No evidence of payload delivery.

 **Recommended Final Actions** <br>
 * Close With Monitoring
* No need to isolate system (no compromise evidence)
* Keep user under light monitoring
* Notify the user: <br>
You recently clicked a suspicious link that was blocked. Please avoid clicking unknown links, especially from emails.” <br>
* Block Indicators (If Not Already Done)

* bit.ly/3sHkX3da12340 <br>
* Sender: urgents@amazon.biz
