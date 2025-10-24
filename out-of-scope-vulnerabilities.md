# Out-of-scope Vulnerabilities

This document definitively lists vulnerabilities that are **ineligible** for rewards in Crypto.com's HackerOne program. Reports of these issues will be closed as **Not Applicable** without further review.

## Ineligible Vulnerabilities

The following vulnerability types are **always out of scope** and will not be considered for bounty rewards under any circumstances:

* **AI / Deepfake KYC bypass** or similar identity verification circumvention scenarios
* **Non-compliance with industry best practices** that don't demonstrate actual exploitability, including but not limited to:
  * Weak password policies (minimum length, complexity, expiration, etc.)
  * Missing HTTP security headers (CSP, HSTS, X-Frame-Options, etc.)
  * Lack of multi-factor authentication on non-critical endpoints
  * SSL/TLS configuration weaknesses that don't lead to practical exploitation
* **General software bugs** without demonstrable security impact
* **Use of known vulnerable libraries** without a working Proof-of-Concept demonstrating exploitation
* **Non-sensitive information disclosure** including but not limited to:
  * Server information/version numbers
  * Internal IP addresses or domain names
  * Directory structure information
  * Technology stack identification
  * Server time/timezone information
  * Error messages without sensitive data
* **Broken third-party links** or third-party content
* **Non-technical attacks** including but not limited to:
  * Physical security issues
  * Social engineering scenarios
  * Phishing campaigns
  * MitM attacks requiring physical access
* **Credential exposure** not caused by Crypto.com systems
* **Recent zero-day vulnerabilities** disclosed within the last 14 days (to allow time for patching)
* **Credit-card cash-back exploitation** scenarios
* **Click-jacking** without demonstrated data theft or action execution
* **Self-XSS** requiring user interaction or direct code input
* **Rate limiting bypass** on non-critical functions, including but not limited to:
  * Newsletter subscriptions
  * Contact forms
  * Profile updates
  * Non-sensitive API endpoints
* **Brute force attacks** that are properly rate-limited
* **Open redirects** that cannot be used for phishing (clearly visible redirects)
* **CSRF** on non-sensitive actions or with proper protection mechanisms
* **Theoretical vulnerabilities** without practical exploitation
* **DoS vulnerabilities** requiring significant traffic or specialized tools, including but not limited to:
  * Network-level flooding attacks
  * Resource exhaustion requiring distributed systems
  * Long-running processes with minimal impact
  * Large body size in a single HTTP request

## Internally Known Issues

Crypto.com reserves the right to mark a report as "**Known Issue**" if the vulnerability is already identified and tracked internally. In such cases:

1. No bounty reward will be issued
2. Where possible, we will provide evidence that the issue was previously known
3. These decisions are final and not subject to appeal
