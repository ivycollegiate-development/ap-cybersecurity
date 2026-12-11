# AP Cybersecurity — Unit 4 Practice Test (Mock MCQ Sprint)

**For U4 L16. Timed, closed-notes, 20 questions in 30 minutes.** One and a half minutes per question is the exam's rate. This is a stress test, not a verdict: the useful output is which topic you missed, not the total.

**Name:** ____________________________  **Score:** ______ / 20

---

**1.** A workstation runs a remote-desktop service that no one uses. Which statement about that service is correct?

A. It enlarges the attack surface by adding a listening service and an authentication path that must both be maintained, whether or not anyone connects
B. It reduces the attack surface because it is unused
C. It is only a risk if it is misconfigured
D. It is safe as long as the password is strong

**2.** A vendor advisory lists a CVE with a CVSS score of 7.5 affecting a service your devices run. Which is the correct next step?

A. Patch immediately, because 7.5 is above 7.0
B. Ignore it, because 7.5 is not critical
C. Wait for a second advisory with more detail
D. Determine whether the service is exposed on your devices and whether the flaw is exploitable in your configuration, then schedule the fix by measured risk rather than by score alone

**3.** The only practical remedy for a flaw in an end-of-life operating system is:

A. A third-party antivirus product
B. A compensating control or replacement of the device — segmentation, allowlisting, and monitoring reduce exposure but do not close the flaw
C. A longer password policy
D. Reinstalling the same operating system

**4.** A network device ships with a default SNMP community string of `public`, and it was never changed. Which classification is correct?

A. A zero-day
B. A firmware vulnerability
C. A misconfiguration — the software is behaving as designed and the deployment exposes it
D. A design flaw in SNMP

**5.** A pre-boot PIN is added to a laptop that already uses TPM-sealed full-disk encryption. What does the PIN actually add?

A. A second encryption layer on the disk
B. A stronger key length
C. Protection against malware running inside the logged-in session
D. A user secret that must be supplied before the key is released, so a stolen powered-off machine cannot decrypt simply by booting

**6.** Which problem does a per-user salt solve that a global pepper does not?

A. It makes the hash algorithm slower
B. It prevents identical passwords from producing identical stored hashes, so a single cracked hash does not reveal every matching account
C. It encrypts the password column
D. It removes the need for a slow hash

**7.** Where must a pepper be stored, and why?

A. Outside the database — in the application configuration or a key management service — so a stolen database alone does not include it
B. In the same database row as the hash, so it travels with the record
C. In the application code, so every instance has a copy
D. In the user's browser, so it is never stored on the server

**8.** An authentication log shows 60 failed logons across 40 different accounts, each with one or two attempts, from three workstations, over ten minutes. Which attack does this pattern indicate?

A. Brute force against one account
B. Credential stuffing with known pairs
C. A misconfigured service account
D. Password spraying — a few common passwords tried against many accounts to stay under per-account lockout

**9.** Users report dozens of unexpected MFA push notifications in a row, then one they did not request is approved. What happened, and what stops it?

A. A SIM swap — a hardware token stops it
B. A replay attack — a shorter code lifetime stops it
C. MFA fatigue (push bombing) — the attacker has a valid password and is waiting for a tired approval; number matching or a phishing-resistant factor stops it
D. A keylogger — full-disk encryption stops it

**10.** An attacker registers `bank-secure-login.example` and mirrors the real bank's page. The customer has a FIDO2 security key. Why does the attack fail?

A. The key stores a password that the fake site cannot guess
B. The key's credential is bound to the legitimate origin, so the browser produces no assertion for the lookalike domain
C. The key requires the customer to compare certificates manually
D. The key only works on the bank's internal network

**11.** A JWT is accepted with `alg: none` because the verifier trusts the algorithm named in the token header. What is the flaw?

A. The token is encrypted with a null cipher
B. The signature key is too short
C. The token's expiry was not checked
D. The verifier lets the client choose the algorithm, so an attacker can strip the signature requirement; the verifier must pin the expected algorithm and reject anything else

**12.** Which statement correctly distinguishes TOTP from HOTP?

A. TOTP is phishing-resistant and HOTP is not
B. HOTP codes expire in 30 seconds
C. TOTP derives the code from the current time step; HOTP derives it from an incrementing counter — both are something-you-have factors and neither resists a real-time relay by itself
D. TOTP does not require a shared secret

**13.** A biometric system is tuned for maximum convenience, and legitimate users are regularly rejected and must use a backup PIN. Which error rate has been made high?

A. The false rejection rate — the mirror of the security trade-off
B. The false acceptance rate
C. The encryption error rate
D. The liveness detection rate

**14.** Which measure best expresses a firm's patch management performance over a year?

A. The number of patches released by its vendors
B. The median time from vendor release to deployment on each affected device, and the count of devices past a stated deadline
C. The percentage of devices with automatic updates enabled
D. The number of vulnerabilities with a CVSS score above 7.0

**15.** A database service runs as a domain administrator because "it needed to read a share once." Which principle is violated, and what is the fix?

A. Separation of duties — two administrators should share the account
B. Defence in depth — add a firewall rule
C. Availability — the service should run on more hosts
D. Least privilege — the service should run under a dedicated account granted only the rights its function requires

**16.** Which statement correctly compares allowlisting and blocklisting for application control?

A. They are equivalent in strength
B. Blocklisting is stronger because it needs no maintenance
C. Allowlisting permits only named programs to execute; blocklisting permits everything except named programs — allowlisting is stronger because an unknown program is denied by default
D. Allowlisting requires no inventory of approved software

**17.** Which data does an EDR agent record that a signature-based antivirus does not?

A. Process creation with parent-child relationships, command lines, file and registry writes, network connections, and user context — enough to reconstruct an intrusion timeline
B. Only the verdict on each scanned file
C. Firewall rule changes on the perimeter device
D. Email server logs

**18.** A file-integrity monitor reports that `/etc/ssh/sshd_config` changed, and no administrator made the change. What does this indicate, and what makes the alert useful?

A. A routine update, which should be suppressed
B. A network intrusion, because the file is on a server
C. Nothing, because configuration files change constantly
D. A baseline deviation — the file's hash no longer matches the approved state, and the alert is useful because the file's normal state was recorded beforehand

**19.** A SIEM alert fires: 25 failed logons for one account from five workstations in 3 minutes, then one success. What is the correct next investigative step?

A. Close the alert as noise from a forgotten password
B. Identify the source workstations, check whether the successful session created new processes or accessed unusual shares, and determine whether the success came from a workstation that should never use that account
C. Disable the account and stop investigating
D. Increase the alert threshold so it stops firing

**20.** A detection rule fires 300 times a day, and analysts ignore it. Which action improves detection quality most?

A. Disable the rule
B. Lower the threshold so it fires more often
C. Add context and a threshold — exclude the known-benign source or time window, alert only above a baseline — until the rule's output is small enough that every alert is investigated
D. Replace the rule with a monthly report

---

## Answer Grid

| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|
|   |   |   |   |   |   |   |   |   |    |

| 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 |
|---|---|---|---|---|---|---|---|---|---|
|   |   |   |   |   |   |   |   |   |    |
