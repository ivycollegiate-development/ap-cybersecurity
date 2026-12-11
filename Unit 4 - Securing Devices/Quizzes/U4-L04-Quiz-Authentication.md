# U4 L04 Quiz — Authentication: Passwords, MFA, Biometrics

**3 multiple-choice questions · 5 minutes · closed notes.** Carried over from U4 L02's material.

**Name:** ____________________________  **Score:** ______ / 3

---

**1.** A password database stores `SHA-256(password)` for each user. Two users choose the same password. What does an attacker who steals the database learn?

A. Nothing, because SHA-256 is a cryptographic hash
B. That both accounts share a password, and one cracking effort reveals both — because identical inputs produce identical digests with no per-user salt
C. The users' email addresses only
D. The length of the original passwords only

**2.** A salt and a pepper differ in which respect?

A. A salt is secret per user; a pepper is public and global
B. They are the same thing with different names
C. A pepper prevents identical passwords from producing identical hashes
D. A salt is unique per user and stored with the hash; a pepper is a secret applied to every hash and stored separately from the database

**3.** An attacker with a valid password tries the same password against 200 accounts, using one attempt per account. Which attack is this, and which control most directly limits it?

A. Password spraying; anomaly detection on breadth of failed logons, plus a second factor the attacker does not hold
B. Credential stuffing; a WAF signature
C. Brute force; a longer minimum password length
D. Rainbow tables; salting the stored hashes

---

## Answer Key (teacher copy)

| # | Ans | Rationale |
|---|---|---|
| 1 | B | Unsalted hashes group identical passwords |
| 2 | D | Salt is per user; pepper is secret and stored apart |
| 3 | A | One password, many accounts = spraying |

**Item notes.** Item 1 is the item students argue about; the argument itself is the lesson. Item 3's 'brute force, longer password' option is chosen by anyone who thinks length is the defence against spraying.
