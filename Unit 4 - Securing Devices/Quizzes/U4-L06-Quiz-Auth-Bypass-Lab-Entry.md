# U4 L06 Quiz — Entering the Auth Bypass Lab

**3 multiple-choice questions · 5 minutes · closed notes.** Gate for the lab period; a student who misses two or more should pair up for the first task.

**Name:** ____________________________  **Score:** ______ / 3

---

**1.** Which set correctly lists the three authentication factor categories?

A. Something you know, something you have, something you are
B. Password, PIN, pattern
C. Username, password, email
D. Something you type, something you click, something you remember

**2.** A login system compares the submitted password against a stored value in 40 milliseconds and stores that value as an unsalted SHA-256 digest. Which two weaknesses are present?

A. The digest is too short, and the comparison is too fast
B. The system stores plaintext, and the session does not expire
C. No per-user salt, so identical passwords collide; and a fast general-purpose hash, so an offline attack runs at billions of guesses per second
D. The system uses TLS, and the password is sent twice

**3.** Which MFA bypass is most likely against a factor that is a 6-digit code regenerated every 30 seconds?

A. Decrypting the code with the user's password
B. Brute-forcing the code space in real time, unless the server rate-limits and locks after a small number of failures
C. Reading the code from the server's database
D. Reusing a code that expired two minutes ago

---

## Answer Key (teacher copy)

| # | Answer | Rationale |
|---|---|---|
| 1 | A | The canonical triad; B is three instances of one category |
| 2 | C | Salt absence plus hash speed — the lab's first two findings |
| 3 | B | 10^6 space, so rate limiting is the control; expiry stops D, not A |

**Item notes.** Item 2 foreshadows the lab's `INCIDENT_BRIEF` without revealing it. Item 3 establishes that rate limiting is a code-level control, which the lab tests directly.
