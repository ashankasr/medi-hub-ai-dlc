# Discovery: Bookings, referrals and waiting lists

- **Date:** 2026-12-21
- **Participants:** Ashanka Randeniya, Claude
- **Intent section served:** §4 Platform Scope (patient administration, outpatient scheduling); §5 First
  Slice, later slice S5 (booked check-in)
- **Depth:** quick pass
- **Resolves questions:** none (raises Q-016 to Q-019)

## Scope

Triggered by reviewing the S1 check-in screens on the UI design canvas. The user noticed that the waiting
list assumes everyone is served first in, first out, and ignores patients who booked online or by phone.
The user also noted that patients are directed to a clinic rather than picking a specialist. The session
mapped how patients reach a clinic and in what order they are seen. It did not cover how bookings are
made, the booking screens or the detailed referral rules.

The user said they are not a domain expert and asked for the standard practice. For each point, Claude
described the usual Swedish practice as domain knowledge, and the user confirmed or changed it. Decision
ids use the prefix **B** so they don't clash with D# (2026-10-02) and G# (2026-10-06).

## Decisions

**How patients reach a clinic**

- **B1.** Hospitals support the **six standard ways in**: a referral from another doctor, a self-referral
  (*egenremiss*), a referral from a health insurer, online booking, phone booking and drop-in. Online
  self-booking covers only the visit types a clinic opens for it. The user: "Do as the standard", then
  confirmed the summary.
- **B2.** **A referral is a way in, not a kind of visit.** A doctor at the clinic assesses it, and it
  becomes an ordinary booked appointment: a new visit (*nybesök*), then follow-ups (*återbesök*). On the day,
  a referred patient is a booked patient like any other. Confirmed.
- **B3.** **The patient does not choose a specialist.** For a referral, the assessing doctor decides
  urgency and the kind of clinician needed, and booking staff pick a free slot with a suitable clinician.
  The patient may ask for someone in particular, but it isn't guaranteed. A follow-up normally stays with
  the same clinician. A drop-in patient is seen by whoever is free. The user: "What is the standard
  process. If you agree with that process let's go for it", then confirmed the summary.

**Waiting lists on the day**

- **B4.** **The waiting list has two modes, set by configuration.** It is either one list, or two:
  booked patients for each clinician by appointment time, plus drop-in patients for each clinic by
  arrival. The user: "I would like to have one list or two list based on the hospital configurations."
- **B5.** The mode is a **clinic-level setting**, so one hospital can mix modes across its clinics. The
  user: "It could be a clinic level settings".
- **B6.** In one-list mode, **booked time has the highest priority, but staff manage the order.** The user:
  "Booked time is the highest priority. But staff member manages the order". *Claude's reading, not yet
  confirmed:* the system proposes an order with booked patients placed at their appointment time ahead
  of drop-ins, and staff can change it. The details are open in Q-016.
- **B7.** **One clinic can take both booked and drop-in patients.** Not every hospital runs separate
  clinics for them. The user: "Some hospitals may be not that advance to maintain 2 clinics."

**Referrals**

- **B8.** The **referral lifecycle** is:
  1. received (from a GP, another hospital, an insurer or the patient; electronically or on paper)
  2. registered against the patient
  3. assessed by a doctor, who accepts it with an urgency, asks the sender for more information,
     redirects it to another clinic, or rejects it with a reason sent back
  4. booked as a new visit, and the patient is notified (*kallelse*)
  5. closed when the patient has been seen or declines

  The user: "Looks good".
- **B9.** Referral handling belongs with **patient administration and booking**. The user: "I think this
  should be part patient administration and booking". Which of the two owns which step was left open
  (Q-017).

## Assumptions accepted

- **A4.** S1 stays as built. Its waiting list (G15, arrival order) is the **drop-in list** of B4. The
  booked list and one-list mode arrive with S5. Revisit if S5 grooming changes what the drop-in list
  shows.

## Open questions

- **Q-016** In one-list mode, how do staff manage the order (B6)? Can they move anyone freely, or only pick
  who is next? Does a change need a reason, and is it logged? What happens to a booked patient who
  arrives late, or very early? — matters because it shapes the S5 desk screen and the audit design.
- **Q-017** Where does the referral live: split between patient administration (receive and register) and
  outpatient scheduling (book), or one combined area? — *deferred by the user ("Ignore")*. Matters
  because modules share data only through integration events, so one module must own the referral.
- **Q-018** Through which channels do referrals arrive? Which electronic sources and formats (other care
  providers, insurers, 1177 self-referral forms)? How is a paper referral entered? — matters for the
  Interoperability module and for what "received" means in B8.
- **Q-019** Do waiting-time rules apply to referrals, and must they be reported? *Claude's domain
  knowledge, to verify:* the Swedish care guarantee (*vårdgaranti*) promises a first specialist visit
  within 90 days of a referral, but it binds region-funded care, and D19/D20 dropped the region model. —
  matters for referral assessment, booking priority and management reporting (Epic #15).

Related: insurer referrals (B1) touch funding and payers, which stay deferred (Q-005).

## Candidate requirements

- A clinic has a waiting-list setting, one list or two (booked by clinician and time, plus drop-in by
  arrival) — verified by configuring two clinics differently and seeing the desk show each — traces to
  B4, B5, B7.
- In one-list mode, booked patients are placed at their appointment time ahead of drop-ins, and staff
  can change the order — verified with a booked patient and an earlier drop-in arrival, then a manual
  reorder — traces to B6 (details Q-016).
- Checking in a booked patient marks the appointment as arrived on the clinician's day list — verified
  in S5 — traces to B2, B3, B4.
- A referral moves through received → registered → assessed → booked → closed, with the four assessment
  outcomes — verified with one referral per outcome — traces to B8.
- An accepted referral is booked as a new visit at the urgency set in the assessment — traces to B2, B3,
  B8.
- Patients can book online only the visit types a clinic opens for self-booking — traces to B1.

## Suggestions not adopted

- One list in pure arrival order, ignoring appointment times — the user chose booked time first (B6).
- A hospital-wide waiting-list setting — the user chose a clinic-level setting (B5).
- Making referral handling its own area in §4 — not chosen; the user placed it with patient
  administration and booking (B9), and the split is open (Q-017).

## Intent impact

| Section | Change | Status transition | Applied? |
| --- | --- | --- | --- |
| §4 Platform Scope | Name referral management with patient administration and outpatient scheduling (B8, B9) | emerging -> emerging | yes, commit 1e6f855 (#39) |
| §5 First Slice | None. S1 is the drop-in list of B4 (A4); booked check-in remains slice S5. | — | — |
