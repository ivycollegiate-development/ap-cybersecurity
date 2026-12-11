# U4 L02 Quiz — Device Vulnerabilities (10 points)

**5 multiple-choice questions · 5 minutes · closed notes.** One point each. Name and date at the top; the key is on the second page and is not printed for students.

**Name:** ____________________________  **Score:** ______ / 5

---

**1.** Which of the following is part of a device's attack surface?

A. The mean time the vendor takes to release patches
B. An open USB port, a listening network service, and an installed application that accepts files
C. The number of users who share the device
D. The age of the device's warranty

**2.** A vulnerability is best described as:

A. A confirmed attack that has already happened
B. A vendor's product announcement
C. A missing firewall rule
D. Any behaviour an attacker can abuse to violate a security property — the weakness itself, independent of whether anyone has exploited it

**3.** A device is running the latest operating system patch level but its antivirus definitions are 90 days old. Which statement is correct?

A. Patching the OS and updating detection definitions are separate controls; the device is current on one and exposed on the other
B. The device is fully protected, because the OS is patched
C. The device is unprotected in every respect
D. Antivirus definitions do not matter once the OS is patched

**4.** Full-disk encryption protects which of the following?

A. Data in use by a logged-in user
B. Data at rest on a powered-off or stolen device, against someone who removes the disk
C. Data in transit over the network
D. Data that has been backed up to a network share

**5.** A student account on a lab machine can install software and edit system files. Which principle does this violate, and what is the consequence?

A. Separation of duties; nothing changes
B. Availability; the machine may slow down
C. Least privilege; anything the student runs, including a malicious document, inherits the ability to install and reconfigure the system
D. Confidentiality; grades may be visible

---

## Answer Key (teacher copy)

| # | Answer | Rationale |
|---|---|---|
| 1 | B | The surface is every point of interaction, not a metric about the vendor or the warranty |
| 2 | D | A weakness, not an event; exploitation is a separate question |
| 3 | A | Two independent control families; currency in one says nothing about the other |
| 4 | B | At-rest protection against physical removal; a running system decrypts transparently |
| 5 | C | Least privilege; inherited privilege is how a document becomes a foothold |

**Item notes.** Item 1 catches students who define the surface as a score. Item 3 is the most common real-world confusion — patched does not mean defended.
