# Glossary

Domain terms as used in this project. Swedish terms are kept where they have no exact English
equivalent.

| Term | Meaning | Source |
| --- | --- | --- |
| Hospital group | The customer: one private healthcare provider operating several hospitals. One per deployment. | D19, D20 |
| Care provider (*vårdgivare*) | The legal entity that runs healthcare and is accountable under PDL; GDPR data controller. The hospital group is one care provider. | [2026-10-02](sessions/2026-10-02-platform-scope-and-first-slice.md) D7, D8 |
| Hospital | A hospital of the group; one tenant with its own database. | D8, D20 |
| Care unit (*vårdenhet*) | A clinic or department within a hospital (e.g. ED, outpatient clinic). The level where PDL care relationships and blocking apply. | D8 |
| PDL (*Patientdatalagen*) | Swedish Patient Data Act (SFS 2008:355), governing patient records and access to them. Interpretation pending verification (Q-004). | session |
| Personnummer | Swedish personal identity number. | session |
| Samordningsnummer | Coordination number for people without a personnummer. | session |
| Reserve number (*reservnummer*) | Temporary local identity for a patient whose identity is unknown or who has no Swedish number. | session |
| Protected personal data (*skyddade personuppgifter*), also "protected identity" | Population-register marking for a small group of people, usually in danger, whose details, especially address, must not be disclosed. **Not** the same as the privacy every patient gets (encryption, access logging). | D13, G30 |
| Test personnummer | Personnummer published by Skatteverket for testing; used in the stubbed register. | D14 |
| Walk-in | A patient who arrives without an appointment. | D5, D10 |
| Group-level patient index (EMPI) | Central index of which hospitals of the group know a patient. Holds no copy of patient details; a hospital requests details from the hospital that holds them. | G20 |
| Consent (*samtycke*) | In this project, the patient's advance permission for one hospital of the group to access information held by another. Details open (Q-013). | G21 |
| NPÖ (*Nationell patientöversikt*) | National Patient Overview: national service through which care providers can read each other's records with the patient's consent. | G22 |
| National Medication List (*Nationella läkemedelslistan*) | National register of a patient's prescribed and dispensed medicines, shared across care providers. | G22 |
| Tilltalsnamn | The given name a person goes by, marked in the population register among their given names. Shown on the waiting list. | G24 |
| Orphaned registration | A patient created at a hospital but never checked in. Kept in S1; cleanup rule open (Q-015). | G26 |
| Queue number | Number given to every patient at check-in: a letter per clinic plus a number that restarts each day (A-001). Screens the public can see show only this number, never name or personnummer. | G27, G28, G36 |
| Safety-relevant | Label for work where a defect could harm a patient. Its PRs need the user's explicit approval with test evidence before merge. A development rule, not an app feature. | G35 |
| Referral (*remiss*) | A request for a patient to be seen at a clinic, from a GP, another hospital, an insurer or the patient. A way in, not a kind of visit: a doctor assesses it and it becomes a booked appointment. | B2, B8 |
| Self-referral (*egenremiss*) | A referral the patient writes themselves, for clinics that accept it. | B1 |
| New visit (*nybesök*) | A patient's first visit for a referral or new problem. | B2 |
| Follow-up (*återbesök*) | A later visit for the same problem, normally with the same clinician. | B2, B3 |
| Appointment letter (*kallelse*) | The notice telling a patient when and where their appointment is. | B8 |
| Booked patient | A patient with an appointment for a clinician at a set time. Waits for that clinician and time. | B4 |
| Drop-in | Walk-in at a clinic without a booking; seen by whoever is free, in arrival order. S1's waiting list is the drop-in list. | B4, A4 |
| Waiting-list mode | Clinic setting: one combined list, or two lists (booked by clinician and time, plus drop-in by arrival). | B4, B5 |
