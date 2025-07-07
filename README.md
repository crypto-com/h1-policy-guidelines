# H1 Policies and Guidelines for Crypto.com

# Our Products
As a globally regulated company, Crypto.com is required to follow various laws and regulations in order to provide you access to our services. This means that to gain access to our main product, the **Crypto.com App**, you will need to go through a **Know-Your-Customer (KYC)** signup flow. You can find more information at ["How To Sign-Up For The Crypto.com App?"](https://help.crypto.com/en/articles/6185958-how-to-sign-up-for-the-crypto-com-app). We encourage you to **download** our app at https://download.crypto.com!

Our app has **over 100 million users** and, as of **December 2024**, is the **highest-volume cryptocurrency trading app in the United States**. While we understand that going through a sign-up process to gain access to our crown jewels is not ideal for ethical hackers, we are committed to making your experience with our program as **quick, friendly, and fair** as possible.

Please email us at **hackerone@crypto.com** if you have any questions, comments, or need help related to our Bug Bounty program.

Thanks for reading and for considering hacking us!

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
* Researchers must **limit the amount** of data accessed or **exfiltrated strictly** to what is required to demonstrate the vulnerability.
  * Example: For a SQL-injection finding, extracting a **single, non-sensitive row or schema details** is generally sufficient; dumping the entire database is **unnecessary and prohibited**.
  * Example: To prove exposure of personally identifiable information (PII), **redact or mask any sensitive values** (e.g., replace names, e-mails, or IDs with `REDACTED`) before sharing PoC material.
* Any exploit or data extraction must **stop immediately once the vulnerability is proven**, including obtaining a profit with the PoC (other than a reward under this Program).  
* Follow [HackerOne's disclosure guidelines](https://www.hackerone.com/disclosure-guidelines). **Do not publicly disclose** any vulnerabilities without our consent. We will not approve Public Disclosure requests until the vulnerability has been resolved.  
* **Do not attempt non-technical attacks** such as social engineering, phishing, or physical attacks against our employees, users, or infrastructure.  
* Submit **only one vulnerability per submission**, unless you need to chain vulnerabilities to demonstrate impact.  
* If we receive **duplicate reports** of a specific vulnerability, only the **first report** is eligible for a reward.  
* By submitting a bug, **you agree to be bound by these rules**.


### Scope Message
We will accept reports on any asset that is within Crypto.com's control. For assets outside of our control, like vendors (e.g. https://help.crypto.com), we will accept reports if the vulnerability was caused due to a misconfiguration by us.  

Our HackerOne program is **open scope**; if the asset you are reporting is not explicitly listed, **`*.crypto.com`** will be considered the default scope for that report.
 
Applications are reviewed in Crypto.com’s sole discretion. Data will be processed in accordance with the Crypto.com [**Privacy Policy**](https://crypto.com/privacy).


# Out-of-scope Vulnerabilities

Before submitting, please also review HackerOne’s [**Core Ineligible Findings**](https://docs.hackerone.com/en/articles/8494488-core-ineligible-findings) list. Any issue covered there is automatically out-of-scope for this program.

For more details, please refer to [Out-of-scope Vulnerabilities](out-of-scope-vulnerabilities.md)

# Vulnerability Severity Definitions
The following severity definitions are the criteria **Crypto.com’s Bug Bounty team** uses to triage reports and determine bounty amounts. They are a living document and may change over time. Our goals are to  
- Speed up triage and response times  
- Remove ambiguity in severity assignment  
- Promote fair bounty payments and researcher satisfaction  

For more details, please refer to [Vulnerability Severity Definitions](vulnerability-severity-definitions.md)

# Disclaimer
* **Crypto.com reserves the ultimate decision** and will determine, at its discretion, whether a vulnerability is eligible for a reward and the amount of the award depending on **severity**.  
* **Crypto.com Visa Card awards** are subject to standard KYC requirements and vetting in order to be eligible.  
* By submitting a bug, **you agree to be bound by the above rules**.
