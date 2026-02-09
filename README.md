📝 Overview
This repository documents the security analysis and solutions for the RTFM machine from Hacker101 CTF. The lab simulates a complex, multi-versioned API environment with multiple backend nodes (Neptune and Jupiter).

The primary focus of this research is the gap between automated scanning and manual verification, particularly when dealing with infrastructure-level security mechanisms like Load Balancers and path normalization.

🚩 Flag Summary & Key Exploits
1. SSRF (Server-Side Request Forgery)
Vulnerability: Unchecked URL input in the profile avatar update functionality.

Exploit: Injected the internal address http://localhost/api/v1/secrets into the avatar parameter.

Result: Forced the server to fetch sensitive internal data, exposing private keys and admin secrets.

2. Broken Authentication Logic
Vulnerability: Flawed token validation logic across different API versions.

Exploit: Reused a low-privileged X-Token from version 1 as an X-Session header in version 2.

Result: Successfully bypassed authorization to gain administrative privileges.

3. IDOR (Insecure Direct Object Reference)
Vulnerability: Version 1 of the API lacked proper ownership verification for object access.

Exploit: Manipulated the post ID in the URL (/user/posts/{id}) to view private content belonging to other users.

4. Advanced Path Traversal & Proxy Bypass
The Challenge: Automated tools (e.g., ffuf, Burp Intruder) failed to identify this vulnerability because the AWS Load Balancer (awselb/2.0) performs Path Normalization, stripping away standard traversal payloads like ../.

The Breakthrough: Identified a server-side discrepancy between the Neptune and Jupiter nodes. By using a backslash (..\) instead of a forward slash, I bypassed the proxy's normalization layer.

Result: Accessed the hidden /private directory on the backend node and retrieved the final flag.

🧠 Key Takeaways: Tools vs. Intuition
The most significant technical lesson from this lab was the inherent limitation of automated scanners in specific infrastructure contexts:

Normalization Bias: Most automated tools are programmed to follow RFC standards and will "clean" paths (e.g., converting ..\ to /) before sending a request.

Edge Case Vulnerabilities: Real-world vulnerabilities often reside in how a specific backend (like Jupiter) handles non-standard characters compared to the frontend proxy.

Manual Verification: When an automated tool returns a 404, but infrastructure headers (like Server-Name) change, manual probing of edge cases is the only way to uncover hidden vulnerabilities.

🛠️ Tools Used
Burp Suite Professional (Repeater, Intruder, Logger)

ffuf (Fuzzing for hidden endpoints)

CyberChef (Encoding/Decoding)

Disclaimer: This walkthrough is for educational purposes only. All testing was conducted within the authorized Hacker101 CTF environment.
