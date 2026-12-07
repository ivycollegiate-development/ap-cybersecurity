# 4.1 Device Vulnerabilities — What Counts as a Computing Device (Jan 4, Mon — return day, TECH DAY)

**First day back.** Sixteen days off — the longest gap of the year. Expect a warm-up period; use it deliberately rather than pretending the break did not happen. This is also **the 4.1 lesson**, not a flex day: the Winter Break audit was built as its pre-read (CED 4.1–4.2, Part 3), so today consolidates homework the room has already done.

**Learning Objectives:**
- 4.1.A Identify attack surface on a personally owned device and name the vulnerability class it creates
- 4.2.C Compare authentication factors and explain what each one contributes to a login decision
- 4.4.C State what a host-based detection tool observes that a network-based tool cannot

**Materials:** Printed return-day tracker (running list of outstanding submissions), device audit packet for collection, the Stuxnet case study deck from Dec 16 queued for re-entry, the 4.1 What Counts deck, laptops for resubmission

---

## Activities

1. **Attendance and check-in (3 min):** Confirm who is back. Write your name against the item on the printed tracker. If you have no idea what you owe, say so — that is a conversation, not a penalty. Collect the device audits **on paper, at the door**, before anyone sits down.

2. **Graded HW quiz on the break audit (15 min):** Paper quiz. 5 questions built directly from the audit packet: one on identifying attack surface versus device inventory, one on a malware type and the control that blocks it, one on authentication (reuse, MFA, which factor is doing the work), one on hardening and residual risk, one on a Taiwan addendum. **Answers are the student's own audit, read back.** This is why the audit was hand-written and brought in — a photo on a phone does not get graded today.

   Then go over it while it is still in their hands. Mark the packet against the four-line standard — **describe, assess, treat, evidence** — and point at the specific line that earned or lost each point. Most lost points are a missing evidence line or a treatment with no reasoning sentence.

3. **4.1 Direct instruction — what counts as a computing device (18 min):** Pick up straight from Dec 16. Stuxnet already gave them one answer — a centrifuge controller is a computing device — so start by asking for the general test, then give it: anything with a processor executing code it was not physically built only to do, which brings in phones, routers, smart TVs, cars, medical implants, and the building's own card readers. Guided notes cover the device attack surface (what is exposed, what an attacker can reach without credentials, what is physically reachable) and name the vulnerability classes the audit already made them write down. **Every concept here is one they met in their own audit — point back at it explicitly rather than teaching it cold.**

4. **Close the loop on Stuxnet (5 min):** One prompt, answered cold from memory, no notes: *what made Stuxnet different from every piece of malware before it?* Then map the answer onto today's taxonomy — which device, which surface, which vulnerability class, which control would have caught it. The misses tell you what Wednesday's vocabulary drill has to re-cover; note them on the tracker rather than re-teaching the room.

5. **Close-out (4 min):** Anything still open goes on the tracker and gets first claim tomorrow. Remind the room that the **Unit 4 test is Friday, Jan 29** — so 4.2 authentication, 4.3 hardening, and 4.4 detection all have to be picked up in the two weeks after midterms, not the week before.

**Midterms are Jan 18–21 and there is no class those days.** Classes resume Friday, Jan 22 with the Host IDS lab, then Unit 4 continues through 4.2 authentication (4.2.A–4.2.D), 4.3 hardening and patching and encryption, and 4.4 antivirus, EDR, and HIDS, with the test on Jan 29. The Saturday CTF sessions (Jan 16 and Jan 23) sit inside that stretch. There is no second break between here and then.

**Homework (due Mon Jan 11, 23:59):** Read CED 4.2–4.3 and bring two written examples: one authentication scheme you consider strong and one you consider weak, each with a sentence on what changes if the attacker has the password anyway. Finish any outstanding tracker item.

**Differentiation / ELL support:** The tracker is a checklist, so students can see exactly what is outstanding without having to track it themselves. The quiz is answerable in prose rather than MCQ, and every question can be answered with two or three sentences — say so, so nobody spirals about a 5-question paper. Students who lost the packet can reproduce their own findings from a blank template during the silent catch-up block and submit it by the end of the day, though it will be scored without the evidence lines. The re-entry prompts are recall, not assessment — do not grade them.
