# AP Cybersecurity — Unit 4 Test: Securing Devices

**Ivy Collegiate Academy · 45 minutes · 30 points**

**Name:** ____________________________  **Class:** __________  **Score:** ______ / 30

---

## Instructions

- **One-page handwritten study sheet allowed.** No phone, no printed notes, no smart watch. The study sheet must be in your own handwriting, one side of one sheet, and it is collected with the test.
- **Section I — 20 multiple-choice questions, 1 point each (20 points).** You have 30 minutes for this section. The answer grid is collected when time is called at 30 minutes, then Section II is handed out.
- **Section II — 1 free-response question (10 points).** 15 minutes. The rubric is printed at the start of the section.
- If a question seems to have two defensible answers, choose the one most **directly** supported by the CED objective named in the question.

---

## Section I — Multiple Choice (20 points)

**1.** Which statement best defines a device's attack surface?

A. The number of vulnerabilities currently listed for its operating system
B. The strength of the passwords used on the device
C. Every point where an attacker can attempt to interact with the device — network services, USB and peripheral ports, installed applications, user accounts, and physical access
D. The set of exploits that have been written for it

**2.** A vendor publishes a security advisory with a CVE identifier and a CVSS base score of 9.8. Which statement is correct?

A. The CVE identifier names the specific vulnerability; the CVSS score estimates its severity, and neither one by itself tells you whether it is being exploited
B. The CVE identifier is the severity rating and the CVSS score is the vulnerability's catalogue entry
C. A CVSS score of 9.8 means the vulnerability is being actively exploited
D. Both the CVE and the CVSS score prove the device is compromised

**3.** A company still runs point-of-sale terminals on an operating system the vendor stopped supporting 18 months ago. No patch for a newly disclosed flaw in that system will be released. Which statement describes the risk most accurately?

A. The devices are safe because the vendor has not published a vulnerability for them
B. The absence of patches means the flaw cannot be exploited
C. Antivirus on each terminal removes the risk entirely
D. The flaw has become a **permanent** exposure: there is no fix path, so the only remedies are compensating controls (segmentation, allowlisting, monitoring) or replacement

**4.** A server is fully patched, but its administrative console is reachable from the internet with the manufacturer's default credentials still in place. How is this best classified?

A. A zero-day vulnerability
B. A misconfiguration — the software has no defect; the deployment exposes it
C. A supply-chain compromise
D. A hardware failure

**5.** Full-disk encryption is enabled on a laptop, and the key is sealed in the TPM alone with no PIN or password. The laptop is stolen while powered off. Which statement about this configuration is correct?

A. The data is unrecoverable under all circumstances
B. Full-disk encryption protects data only while the machine is running
C. The TPM makes the disk readable by any other TPM-equipped machine
D. Because the key is released automatically at boot without a user secret, an attacker who can boot the machine — or can attack the TPM or the boot process — may reach the decrypted volume; a pre-boot PIN or password is what closes that gap

**6.** Two databases store the same 500,000 user passwords. Database A stores SHA-256 of each password; Database B stores a per-user random salt plus a slow hash (Argon2id). Both are stolen. Which statement is correct?

A. Both are equally exposed, because SHA-256 and Argon2id are both cryptographic hashes
B. B is more exposed, because the salts can be used as keys
C. A is far more exposed: identical passwords produce identical hashes, so one cracked hash reveals every matching account, and the hash is fast enough to attack at enormous rates; B defeats both advantages
D. Neither is exposed, because the passwords were hashed

**7.** An attacker takes a list of usernames from one breach and tries a small set of very common passwords — `Summer2026!`, `Password123!`, `Welcome1!` — against every account, staying under the lockout threshold on each. Which attack is this?

A. Password spraying
B. Credential stuffing
C. Brute force
D. Rainbow table attack

**8.** A bank adds SMS one-time codes to its login. A customer's number is ported to an attacker's SIM without the customer's knowledge, and the attacker then passes the second factor. Which conclusion is best supported?

A. SMS is not a factor, so this was single-factor authentication
B. The attack proves that MFA does not work
C. Time-based codes cannot be phished, so the code must have been guessed
D. The second factor was present but weak: SMS proves control of a phone number, not possession of a device, and number porting breaks that assumption

**9.** Which authentication method is **phishing-resistant** by design, and why?

A. TOTP codes, because they expire in 30 seconds
B. FIDO2/WebAuthn security keys with passkeys, because the credential is bound to the origin (domain) and the private key never leaves the authenticator — so a lookalike site cannot obtain a usable assertion
C. Push notifications, because the user must approve them
D. Long passwords with a password manager, because they cannot be guessed

**10.** A web application issues a JSON Web Token that is signed with `alg: HS256` but is not encrypted. A developer says the token keeps the user's role secret from the browser. Which statement is correct?

A. The signature encrypts the payload, so the role is hidden
B. HS256 tokens cannot be read without the signing key
C. The payload is only Base64URL-encoded and readable by anyone holding the token — the signature proves the token was issued by the server and was not altered, and confidentiality would require encryption
D. The role is hidden as long as the token is sent over TLS

**11.** A TOTP implementation accepts a code if it matches any of the three preceding 30-second steps, to allow for clock drift. The same code is accepted twice within its window. Which two problems does this create?

A. No problem, because the code expires
B. A denial-of-service risk only
C. It makes the second factor into a knowledge factor
D. Replay within the window, and a wider guessing surface — both are addressed by accepting a single step of drift and by recording each code as used

**12.** A fingerprint sensor is tuned to admit any match above a low similarity threshold. Which trade-off has the administrator chosen?

A. A higher false acceptance rate and a lower false rejection rate — convenience at the cost of admitting the wrong person, which is why the threshold is set by the sensitivity of what it protects
B. A lower false acceptance rate and a higher false rejection rate
C. Better liveness detection
D. Stronger encryption of the biometric template

**13.** A firm's median time from vendor patch release to deployment across its 400 workstations is 94 days. Which statement best describes the consequence?

A. The risk is unchanged, because the vendor has released the patch
B. Patching faster always costs less than any incident
C. The firm carries **patch debt**: for about three months of every disclosure it is exposed to flaws it could already have closed, and the exposure window is the thing to measure and shorten
D. Patch latency matters only for internet-facing servers

**14.** A hospital's imaging workstations are used only to view studies, yet every user is a local administrator, has a full office suite, and can install software. Which change reduces the attack surface most, and why?

A. Adding a second antivirus product
B. Removing local administrator rights and uninstalling software the task does not need, so an exploited document or browser session cannot install or reconfigure anything and fewer applications can be attacked at all
C. Lengthening password requirements to 16 characters
D. Encrypting the workstation's disk

**15.** Workstations in a control room may run only three approved applications, and everything else is blocked from executing even if it is copied onto the machine. Which control is this?

A. Host-based intrusion detection
B. Network segmentation
C. Full-disk encryption
D. Application allowlisting

**16.** Which statement correctly distinguishes EDR from traditional antivirus?

A. EDR is antivirus with a cloud console
B. EDR replaces the operating system's logging
C. Antivirus matches known signatures and blocks known-bad files; EDR records process, file, registry, and network activity on the endpoint and detects behaviour — including malicious activity that has no signature yet — with the telemetry to reconstruct what happened
D. Antivirus detects behaviour and EDR detects signatures

**17.** Ransomware encrypts files on a server over 40 minutes using a legitimate signed administrative tool. The signature is valid and the file hashes are unknown. Which detection approach is most likely to catch it?

A. Signature matching on the executable
B. Behavioural detection: one process touching thousands of files in minutes, mass renames to a new extension, and shadow-copy deletion — a pattern rather than a known file
C. A hash blocklist of the encrypted files
D. Antivirus quarantine of the tool

**18.** A host-based intrusion detection system is deployed on a file server. Which capability is it uniquely positioned to provide, compared with a network-based sensor?

A. It can monitor file integrity — hashes of critical files changing when no update was applied — and see process and logon activity that never crosses the network in readable form
B. It can block traffic at the network edge
C. It can decrypt TLS sessions
D. It can replace firewall rules

**19.** On a Windows server, which pair of event records most directly supports a conclusion of **credential misuse on that host**?

A. A single 4625 (failed logon) followed by nothing
B. A 4624 success during business hours
C. A service restart event
D. A burst of 4625 failures for one account from several workstations, followed by 4624 successes from one of those workstations outside the account's normal hours — the pattern, not either record alone

**20.** A SOC receives 1,400 alerts a day, of which the analysts investigate about 40. Which statement about that arrangement is correct?

A. The uninvestigated alerts prove the SOC is adequately staffed
B. Disabling the noisy rules is the correct first response
C. The queue is a symptom of untuned detection — rules that fire without a threshold or a baseline train analysts to ignore the console, so detection quality must be measured by what is acted on, not by alert volume
D. Alert volume is a reliable measure of detection coverage

---

## Section II — Free Response (10 points)

**Scenario.** A dental clinic in Taichung has four examination-room workstations, one reception workstation, a shared treatment room, and a network-attached backup appliance. Patient records are held in a practice-management system on a small server in the reception area.

- All five workstations share one local account, `clinic`, password `Dental2024`, because the dentists and assistants move between rooms. It has never been changed.
- The reception workstation runs the practice-management client with an unpatched version that was current when the system was installed, three years ago. The vendor released a security update that closes a flaw allowing a remote user to read patient records.
- On one examination-room workstation, a USB drive found in the parking area was inserted to identify its owner. Within minutes, files on that workstation were renamed with a new extension and a text file appeared demanding payment.
- The backup appliance is on the same flat network as the workstations and is reachable from every workstation with the same shared credential. Its most recent successful backup was 38 hours before the incident.
- The clinic has no endpoint protection beyond the built-in antivirus and no logging that anyone reads.

**(a) Vulnerability classification (2 points).** Identify the three most significant weaknesses in the scenario, and for each name whether it is a **configuration** weakness or a **design** weakness. Label each with the CED objective it belongs to (4.1, 4.2, or 4.3).

**(b) The authentication failure (2 points).** Explain precisely why the shared account defeats accountability and how it made the incident worse. Then state the specific replacement: what identity model, and what minimum you would add for the dentists who move between rooms.

**(c) Reducing the attack surface (2 points).** Name two hardening changes that would have reduced the impact of the USB device, and explain the mechanism by which each one works — not just the name of the control.

**(d) Encryption and backups (2 points).** The clinic asks whether encrypting the workstations would have prevented this incident. Answer honestly, and then state what the encrypted backups plus an offline copy would have changed about the clinic's recovery time.

**(e) Detection (2 points).** Name two log sources the clinic should have had, and for each give the specific indicator in this scenario that would have produced an alert.

---

### Scoring Rubric — Section II (10 points, 2 per part)

| Part | Points | Full-credit criteria |
|---|---|---|
| (a) | 2 | Three weaknesses, each classified configuration or design and tagged to a CED objective — e.g. shared `clinic` account with a never-changed default-style password (4.2, configuration); unpatched reception client with a known remote-read flaw (4.1 or 4.3, configuration); backup appliance reachable from every workstation with the same credential (4.3, design). ⅔ point per weakness with all three labels present; 2 requires the classification to be defensible for each |
| (b) | 2 | Explains that one account for five people means no action can be attributed to a person, so the intrusion cannot be scoped to a workstation or a time, and one leaked credential grants everything (1 point). Names the replacement — individual named accounts with role-based permissions — plus a second factor, and for mobile staff a credential that travels with the person rather than the room (1 point) |
| (c) | 2 | Two controls with mechanism: disabling or blocking removable-media autorun and applying allowlisting so an unknown binary cannot execute (1 point); removing local administrator rights so the payload cannot install or disable protection (1 point). Answers naming a control with no mechanism earn at most half of the part |
| (d) | 2 | States correctly that workstation encryption does **not** prevent ransomware — it protects data at rest from physical theft, and the running system decrypts everything for the malware (1 point). Explains that a verified, offline or immutable backup copy would convert recovery from "38 hours of lost records with unknown integrity" to a restore to a known-good point without paying, and that a reachable backup appliance is itself a target (1 point) |
| (e) | 2 | Two log sources with a specific indicator each: endpoint telemetry showing one process renaming thousands of files and deleting shadow copies; USB device-insertion records; the backup appliance's access log showing the workstation account authenticating; or authentication logs showing the shared account active on two workstations at once. 1 point per source with a matching indicator. A source with no indicator, or "install a SIEM", scores 0 for that half |

**Partial credit.** Parts (b) and (e) discriminate most sharply. "Use better passwords" without naming the identity model, or a log source without a specific indicator, earns at most half of that part.

---

## Answer Grid — Section I

| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|
|   |   |   |   |   |   |   |   |   |    |

| 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 |
|---|---|---|---|---|---|---|---|---|---|
|   |   |   |   |   |   |   |   |   |    |

**Score:** Section I ______ / 20 + Section II ______ / 10 = **______ / 30**
