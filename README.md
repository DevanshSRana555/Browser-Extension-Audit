# Task 7: Browser Extension Security Audit

## Objective
To identify, review, and remove potentially harmful or unnecessary browser extensions to improve security, privacy, and browser performance.

## Steps Taken
1. **Access:** Opened the browser extension manager (`chrome://extensions/`).
2. **Audit:** Reviewed permissions, developer reputation, and last-use date for each extension.
3. **Research:** Investigated the risks associated with free VPNs and broad data permissions.
4. **Action:** Uninstalled extensions identified as high-risk or unnecessary.
5. **Verification:** Restarted the browser to confirm stability and performance improvements.

## Findings & Actions


| Extension Name | Status | Reason for Action |
| :--- | :--- | :--- |
| **Google Docs Offline** | **Kept** | Verified official extension by Google; necessary for offline productivity. |
| **QuillBot** | **Kept** | Reputable AI tool with clear privacy policies; used daily for writing. |
| **Urban VPN Proxy** | **Removed** | **High Risk.** Free P2P VPNs often sell user data or use your bandwidth as a proxy for others. |
| **Video Speed Controller** | **Kept** | Single-purpose utility; limited permissions and high user trust. |
| **Zotero Connector** | **Kept** | Trusted open-source research tool; safe data handling. |

## Research: How Malicious Extensions Harm Users
Based on my research, malicious or "grayware" extensions can cause the following harm:
* **Data Exfiltration:** Stealing sensitive information like login credentials, cookies, or credit card numbers by "scraping" the webpage.
* **Ad Injection & Hijacking:** Inserting unauthorized ads into websites or redirecting search queries to malicious search engines.
* **Resource Exhaustion (Cryptojacking):** Using the computer's CPU in the background to mine cryptocurrency, leading to lag and battery drain.
* **Privacy Loss:** Tracking browsing history across all websites and selling that data to third-party brokers.

## Conclusion
By removing **Urban VPN Proxy**, I reduced the risk of my personal browsing data being harvested. The browser feels more responsive, and the "attack surface" of my web browser has been significantly minimized.

## Audit Screenshots

### Before Cleanup (All Extensions)
![All Extensions List](All_Extensions.png)

### After Cleanup (Updated Extensions)
![Updated Extensions List](Updated_Extensions.png)

