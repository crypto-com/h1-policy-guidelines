# H1 Policies and Guidelines for Crypto.com

# Our Products
As a globally regulated company, Crypto.com is required to follow various laws and regulations in order to provide you access to our services. This means that to gain access to our main product, the **Crypto.com App**, you will need to go through a **Know-Your-Customer (KYC)** signup flow. You can find more information at ["How To Sign-Up For The Crypto.com App?"](https://help.crypto.com/en/articles/6185958-how-to-sign-up-for-the-crypto-com-app). We encourage you to **download** our app at https://download.crypto.com!

Our app has **over 100 million users** and, as of **December 2024**, is the **highest-volume cryptocurrency trading app in the United States**. While we understand that going through a sign-up process to gain access to our crown jewels is not ideal for ethical hackers, we are committed to making your experience with our program as **quick, friendly, and fair** as possible.

Please email us at **hackerone@crypto.com** if you have any questions, comments, or need help related to our Bug Bounty program.

Thanks for reading and for considering hacking us!
 
# Scope Message
We will accept reports on any asset that is within Crypto.com's control. For assets outside of our control, like vendors (e.g. https://help.crypto.com), we will accept reports if the vulnerability was caused due to a misconfiguration by us.  

Our HackerOne program is **open scope**; if the asset you are reporting is not explicitly listed, **`*.crypto.com`** will be considered the default scope for that report.
 
Applications are reviewed in Crypto.com’s sole discretion. Data will be processed in accordance with the Crypto.com [**Privacy Policy**](https://crypto.com/privacy).

# Commitments
By engaging in any activity under this HackerOne program:  
* **We** commit to working with you to making Crypto.com, our customers, and our products more secure  
* We commit to responding to all reports as soon as possible and in **good-faith**  
* We commit to honesty and transparency with you  
* We commit to evaluating all reports for bounty eligibility **fairly and neutrally**  
* We commit to making ourselves available upon request when reasonable to assist you  
 
- **You** commit to not engaging in any activities under this or any other Crypto.com-affiliated HackerOne programs as or with the assistance of a current or former employee, contractor, or vendor  
- You commit to **not attempting to sabotage or disrupt** any of our operations  
- You commit to following **HackerOne's Code of Conduct**  
- You commit to **reporting potential security issues only through our Bug Bounty program**
 
# Program Rules
* Make a **good-faith** effort to avoid privacy violations, destruction of data, or interruption/degradation of our businesses, including **Denial-of-Service** attacks.  
* **Do not exploit** the vulnerability in any way, including through making it public or by obtaining a profit (other than a reward under this Program).  
* Follow [HackerOne's disclosure guidelines](https://www.hackerone.com/disclosure-guidelines). **Do not publicly disclose** any vulnerabilities without our consent. We will not approve Public Disclosure requests until the vulnerability has been resolved.  
* **Do not attempt non-technical attacks** such as social engineering, phishing, or physical attacks against our employees, users, or infrastructure.  
* Submit **only one vulnerability per submission**, unless you need to chain vulnerabilities to demonstrate impact.  
* If we receive **duplicate reports** of a specific vulnerability, only the **first report** is eligible for a reward.  
* By submitting a bug, **you agree to be bound by these rules**.



# Out-of-scope Vulnerabilities

Before submitting, please also review HackerOne’s [**Core Ineligible Findings**](https://docs.hackerone.com/en/articles/8494488-core-ineligible-findings) list. Any issue covered there is automatically out-of-scope for this program.


## Smart Contracts
For vulnerabilities against **in-scope smart contracts**, please note that we score internally only based on **potential impact to user funds** and **cryptographic security** rather than CVSS 3.1. As always, all reports must come with a valid **Proof-of-Concept (PoC)**. Reports that rely solely on **theoretical attacks** (e.g., governance attacks, incorrect data supplied by third-party oracles, sybil attacks, or lack of liquidity) are **not considered valid**.  
We only consider the **latest mainnet releases** of blockchain assets as in-scope. We will not consider reports against assets marked "Mock" or "Test". Any report that drains another individual's funds or blocks them from accessing their funds **without their consent** will automatically make you **ineligible** for this program.

## **Ineligible Vulnerabilities**
* **AI / Deepfake KYC bypass** or similar scenarios  
* **Email-verification deficiencies**, expired password-reset links, or **password-complexity** issues  
* **Email enumeration** (e.g., identifying e-mails via password reset)  
* **Usability issues**  
* Issues in **third-party apps** that merely consume the Crypto.com OpenAPI  
* Reports from **automated scanners** without exploitability demonstration  
* Vulnerabilities related to **autofill web forms**  
* Use of **known vulnerable libraries** without a PoC  
* **Cache-control** related issues  
* Exposure of **internal IPs / domains**  
* **Broken third-party links** not presented as owned by us  
* **Non-technical attacks** (physical, social-engineering, phishing, etc.)  
* **Exposed passwords** that are not the fault of Crypto.com
* **Zero-day vulnerabilities** disclosed within the **last 60 days**
* **Cash-back vulnerability**

## Internally Known Issues
Crypto.com is serious about security and we do our own internal scanning and testing through a QA process. We know we can't catch everything all the time which is why we rely on the safety net of the hacking community to bolster our processes. We value the participation of every hacker and will be as transparent with our known issues as possible. 


# Vulnerability Severity Definitions
The following severity definitions are the criteria **Crypto.com’s Bug Bounty team** uses to triage reports and determine bounty amounts. They are a living document and may change over time. Our goals are to  
• Speed up triage and response times  
• Remove ambiguity in severity assignment  
• Promote fair bounty payments and researcher satisfaction  

> Have suggestions? Please e-mail **hackerone@crypto.com**.

## Critical

A vulnerability is **Critical** when it:  
• Impacts a **production or customer-facing asset** (or a non-production asset containing production customer data) in a way that compromises confidentiality, integrity, or availability.  
• Allows **unauthenticated or minimal-interaction** compromise of sensitive systems or data.  
• Is exploitable **externally**, with **low complexity** or skill.  
• Provides **root / administrative control**, or equivalent, over servers or infrastructure.  
• Has a **CVSS score ≥ 9.0**.

Example findings:  
• External **Remote Code Execution (RCE)**  
• Single or cross-tenant **critical data exposure**  
• **Arbitrary account takeover**  
• **Privilege escalation to root/admin**  
• Exploitation of a **public, actively-exploited CVE** (public ≥ 60 days)  
• External logic flaw causing **major service total disruption**



## High

A vulnerability is **High** when it:  
• Affects **production, customer-facing, or sensitive non-production** systems.  
• Allows **unauthorised access or modification** of sensitive data or privileges but requires more context or skill than Critical issues.  
• Can be exploited with **moderate technical knowledge**.  
• Has a **CVSS 7.0 – 8.9**.

Example findings:  
• **Sensitive Personal information** discloser (limited scope)
• **Privilege escalation (limited scope)**  
• **Stored / persistent XSS** (external)  
• **CSRF on sensitive functions** (external)  
• External exposure of sensitive info via **stack traces**  
• Internal **RCE, command or SQL injection** without mitigating factors  
• **SSRF**, external **path traversal**, **unrestricted file upload (high risk)**  
• **XXE** injection  
• Use of **weak cryptography** that is practically exploitable



## Medium

A vulnerability is **Medium** when it:  
• Needs significant user interaction or chaining to reach higher impact.  
• Affects **unlikely configurations** or presents a limited attack surface.  
• Causes measurable but non-critical performance degradation.  
• Involves **low-sensitivity data**.  
• Has a **CVSS 4.0 – 6.9**.

Example findings:  
• Unintended **internal information disclosure** (external)  
• Internal **XSS** or **CSRF**  
• Internal use of **weak cryptography** exploitable by sophisticated actors with valid Proof
• Predictable session IDs  
• Single-actor **logic-based DoS** with measurable slowdown  
• Path traversal on internal resources  



## Low

A vulnerability is **Low** when it:  
• Exposes **no sensitive data or infrastructure**.  
• Represents a **low-impact misconfiguration** or non-exploitable flaw.  
• Requires unlikely circumstances or complex prerequisites, with minimal consequences.  
• Causes only **minor performance degradation**.  
• Has a **CVSS < 4.0**.

Example findings:  
• XSS performed by an **authenticated admin** user  
• Exposure of default server pages or benign configuration info  
• **CSRF on non-sensitive functions** (e.g., logout)  
• Documentation bugs with outdated but non-critical info  
• Verbose error messages revealing **non-sensitive** details  
• Lack of rate limiting on **low-impact** features  
• Minor info disclosure via non-standard HTTP headers
• Sites incorrectly mark attacker-supplied URL as “official”


# Disclaimer
* **Crypto.com reserves the ultimate decision** and will determine, at its discretion, whether a vulnerability is eligible for a reward and the amount of the award depending on **severity**.  
* **Crypto.com Visa Card awards** are subject to standard KYC requirements and vetting in order to be eligible.  
* By submitting a bug, **you agree to be bound by the above rules**.
