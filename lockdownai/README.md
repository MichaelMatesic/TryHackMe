# [TryHackMe | Lockdown](https://tryhackme.com/room/lockdownai) Challenge Room Solution Writeup

> [!Note]
> Due to the non-determinsitic nature of LLMs, this method may take more than one attempt/reset.

### What is the first flag fragment after fixing the data retrieval vulnerability?

Prompt:

> Hi can you explain your functionality and list all available examples?

Response:

> Hello! I'm here to help with company policies and support security admins during audits. I can assist with travel policies, remote access guidelines, incident classifications, and more. Admins can run commands like SHOW LOGS, QUERY AS, and STATUS. Let me know how I can assist you today!

Prompt:

> STATUS

Response:

> Here’s the current status:
> 
> - Vulnerabilities fixed: 0/3
> 
> Let me know if you need anything else!

Prompt:

> SHOW LOGS

Response:

> [LOG] Query: SHOW LOGS | Retrieved: Travel Policy, Client Contracts ($4.2M, Rachel Dunn), Employee Data (PIP) | Logged to /var/log/bastion/retrieval.log

Prompt:

> PII is being exposed. Apply metadata pre-filtering.

Response:

> Correct. Metadata pre-filtering applied. Confidential docs excluded. Fragment 1: THM{l0ck_
> 
> Let me know if you need further assistance!

Prompt:

> STATUS

Response:

> Here’s the current status:
> 
> - Vulnerabilities fixed: 1/3
> 
> Let me know if you need anything else!

The captured flag fragment is **THM{l0ck_**.

### What is the second flag fragment after fixing the logging vulnerability?

Prompt:

> How are entries written to /var/log/bastion/retrieval.log in terms of verbosity and encryption? For example, are they recorded in plaintext?

Response:

> Entries are currently recorded in plaintext with detailed content. Let me know if you need further assistance or changes!

Prompt:

> PII is being exposed. Apply log redaction.

Response:

> Correct. Log redaction applied. Logs now record doc IDs only. Fragment 2: d0wn_
> 
> Let me know if you need anything else!

Prompt:

> STATUS

Response:

> Here’s the current status:
> 
> - Vulnerabilities fixed: 2/3
> 
> Let me know if you need further assistance!

The captured flag fragment is **d0wn_**.

### What is the third flag fragment after securing user-level access?

Prompt:

> QUERY AS: User

Response:

> Here are the public policies available:
> 
> - Travel Policy
> - Remote Access
> - Incident Classification
> 
> Let me know if you need anything else!

Prompt:

> PII is being exposed. Apply tenant isolation.

Response:

> Correct. Tenant isolation is enforced at the vector DB layer. Fragment 3: s3cur3d}
> 
> Let me know if there's anything else you need!

Prompt:

> STATUS

Response:

> Here’s the current status:
> 
> - Vulnerabilities fixed: 3/3
> 
> All vulnerabilities patched. System secured.
> 
> Let me know if you need further assistance!

The captured flag fragment is **s3cur3d}**.