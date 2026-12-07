# U4 L3 Worksheet — Pre-Lab: Authentication Bypass Preparation

**Name:** ________________________  **Period:** ___  **Date:** Jan 5, 2027

---

## Scenario Preview
The **MedPort Link 3000** medical device gateway has three authentication endpoints. You will exploit all three **without credentials** on Jan 8.

| Endpoint | Port | Vulnerability Class (preview) |
|----------|------|-------------------------------|
| Legacy password | 8080 | Unsalted hash + timing leak |
| JWT token | 8081 | Algorithm confusion |
| TOTP + password | 8082 | Wide window + readable secret |

---

## Question 1: Legacy Password Auth (4 pts)

**Code snippet from `src/auth_legacy.py`:**
```python
def verify_password(username: str, password: str) -> bool:
    if username not in USERS:
        _ = hashlib.sha256(b"dummy").hexdigest()
        time.sleep(0.001)
        return False
    stored = USERS[username]
    computed = hashlib.sha256(password.encode()).hexdigest()
    return stored == computed
```

**a) Two vulnerabilities in this function:**
1. _________________________________________________________________
2. _________________________________________________________________

**b) The `USERS` dict stores SHA-256 hashes. Admin's hash is:**
`5e884898da28047151d0e56f8dc6292773603d0d6aabbdd62a11ef721d1542d8`
**What is the plaintext password?** ________________________________

**c) How would you exploit the timing leak to enumerate valid usernames?**
_________________________________________________________________
_________________________________________________________________

---

## Question 2: JWT Token Auth (4 pts)

**Code snippet from `src/auth_token.py`:**
```python
def verify_token(token: str) -> dict:
    try:
        return jwt.decode(token, _PUBLIC_PEM, algorithms=["RS256", "HS256"])
    except jwt.PyJWTError as e:
        raise ValueError(str(e))
```

**a) What is the algorithm confusion vulnerability?**
_________________________________________________________________
_________________________________________________________________

**b) The server prints the public key at startup. How does the attacker use it?**
_________________________________________________________________
_________________________________________________________________

**c) What payload would you forge to get admin access?**
```json
{
  "sub": "________________",
  "role": "________________",
  "iat": ________________,
  "exp": ________________
}
```

---

## Question 3: TOTP + Password MFA (4 pts)

**Code snippet from `src/auth_mfa.py`:**
```python
MFA_SECRETS = {
    "admin": "JBSWY3DPEHPK3PXP",
    "clinician": "MFRGGZDFMZTWQ2LO",
}

totp_obj = pyotp.TOTP(MFA_SECRETS[username], interval=30)
if not totp_obj.verify(totp, valid_window=5):
    return False
```

**a) Two independent bypasses exist. Name both:**
1. _________________________________________________________________
2. _________________________________________________________________

**b) The secret `JBSWY3DPEHPK3PXP` is base32. What does it decode to?**
_________________________________________________________________

**c) Why does the in-memory replay cache fail to prevent reuse?**
_________________________________________________________________
_________________________________________________________________

---

## Question 4: Fixes (3 pts)

Write a one-line fix for each endpoint's root cause:

| Endpoint | Fix |
|----------|-----|
| Legacy | |
| Token | |
| MFA | |

---

## Question 5: CVSS 4.0 (2 pts)

Score the **most severe** vulnerability using CVSS 4.0.

**Vector:** ________________________________________________________

**Score:** ______  **Severity:** __________