# Case Study 3: Decision Memo on Archetype and Decision Rights

**Context:** A fictional regional government (City Government of Suka Bahagia) has funding for only one IT governance initiative this year. Two proposals are on the table. This memo recommends one of them and defines who should hold the final decision, using COBIT 2019 and IT governance archetypes.

---

## Situation

Two proposals were submitted for the single available budget:

**Proposal A (Head of Health Agency):** Focus on security this year. Implement encryption, SIEM, multi-factor authentication, and an audit of compliance with personal data protection law. The agency's position is that another data leak would expose the government to legal claims.

**Proposal B (Head of Regional Development Planning Agency, Bappeda):** Freeze the procurement of new applications across all regional agencies (OPD) for one year. Use the budget to build an application catalog and a single population data source. Every future application procurement would require approval from the SPBE Coordination Team.

**Relevant facts:**
- The Health Agency runs the largest number of applications among OPDs (9), three of which are integration mandates from the national Ministry of Health.
- The system that leaked was purchased directly by the Health Agency without involving Diskominfo.

---

## Recommendation: Proposal B

**Choice:** Proposal B.

**Reasoning:** Proposal A is aligned with the COBIT 2019 security domains (APO13 and DSS05), but it treats the symptom. The leak happened because applications were procured outside any common standard or oversight. Security controls added to each of those applications would be applied one by one and would be undone the next time another OPD buys a system independently.

Proposal B addresses the cause. Under the Goals Cascade, the mandate for a fast, transparent, and digital public service translates into governance objectives around architecture and budget discipline. The relevant objectives are:

- **APO03 (Managed Enterprise Architecture):** Establish one architecture so that applications and data are designed to fit together.
- **APO06 (Managed Budget and Costs):** Stop spending on duplicated applications.
- **DSS04 (Managed Continuity):** Stabilize shared services that citizens depend on.
- **MEA01 (Managed Performance and Conformance Monitoring):** Measure whether the new controls are working, using the SPBE index as one indicator.

Proposal A's security concerns are still valid, and they should be addressed through the approval gate in Proposal B. Any application procured under the new process must meet minimum security requirements before approval.

---

## Decision Rights: Who Should Decide, and Why

**Current archetype: Feudal.** Each OPD decides on its own applications, budgets, and vendors. Diskominfo has no effective control, which is why the same problem can occur in several places.

**Proposed archetype: Federal / IT Duopoly.** Architecture standards and procurement policy are controlled centrally, while business requirements are decided jointly with each OPD.

**Who makes the final decision:**

- **Mayor and Regional Secretary (Sekda):** Final approval of the decision and the budget. The decision carries organizational risk, so it belongs at the highest level, supported by the SPBE Coordination Team.
- **Diskominfo (application and infrastructure unit):** Owns architecture and technical standards, because it has the capacity and the cross-agency view.
- **Each OPD:** Defines business needs and has input into the requirements.

Different parties are appropriate for different decisions. Strategic and budget decisions carry risk for the whole organization and need top-level authority. Technical standards need specialized knowledge that a central unit can maintain. Business requirements belong to the agencies that serve citizens.

---

## Anticipated Objection and Response

**Objection from the Head of Health Agency:**
*"Why are we moving money into an application catalog when patient records have just leaked and we face legal action? This shows no urgency about protecting patient data."*

**Response:**
*"The leak happened because the application was bought outside central standards and oversight. Freezing independent procurement and centralizing architecture closes that gap for every agency, not only for Health. Security controls will be part of the approval gate, so future systems are protected before they go live."*

---

## Key Takeaway

Where a problem recurs across organizational units, the first question is who has the decision right, not which technical control to add. Treating the cause through archetype change and centralized architecture protects more than any single application patch.
