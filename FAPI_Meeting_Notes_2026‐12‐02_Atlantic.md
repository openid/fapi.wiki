# FAPI Working Group — Atlantic Call

**Date:** 2026-12-02

**Time:** 14:00 UTC

**Location:** Zoom

**Chair:** Nat Sakimura (NAT.Consulting / Authlete)

**Host (acting):** Joseph Heenan (OIDF / Authlete), with Mike Leszcz (OIDF) covering the administrative items

---

## 1. Attendees

| Name | Affiliation |
|---|---|
| Nat Sakimura | NAT.Consulting / Authlete |
| Joseph Heenan | OpenID Foundation (OIDF) / Authlete |
| Mike Leszcz | OpenID Foundation (OIDF) |
| Hideki Ikeda | Authlete |
| Brian Campbell | Ping Identity |
| Peter Stanley | Open Banking Limited (OBL) |
| Christopher Robbertse | Open Banking Limited (OBL) |
| Matthew Murphy | Mastercard |
| Ashmita Chakraborty | Individual contributor |

Nat joined by mobile while in transit and had a poor connection. Joseph shared his screen and walked through the PRs and issues on Nat's behalf, and Mike presented the events, ecosystem and member updates.

---

## 2. Agenda

1. Note Well and attendance
2. Adoption of the agenda
3. Events
4. Ecosystem engagement (Chile, Peru)
5. Member reminders: 2027 Board elections
6. Pull requests: FAPI 2.0 Implementation Advice
7. External liaison: Australian CDR FAPI 2.0 profile public review
8. Issues
    - Grant Management: cross-client grant revocation
    - private_key_jwt audience changes and FAPI 1.0 conformance tests (Issue #848)
9. Any other business

---

## 3. Note Well and Attendance

Mike Leszcz presented the OpenID Foundation Note Well, which covers the Code of Conduct, and the "Note Really Well", which covers the antitrust policy and the requirements for taking part in OIDF working groups and community groups. All policies are at https://openid.net/policies. Attendees entered their names in the chat for attendance.

---

## 4. Adoption of the Agenda

Nat asked for additions to the standing agenda. Mike asked whether Joseph would raise the HTTP Signatures topic. Joseph said he would cover it during the Chile ecosystem update. The agenda was adopted with no other changes.

---

## 5. Events

Mike posted the events list in the chat. He highlighted the **OIDF 2027 Global Conference in London (2027-02-02 to 2027-02-04)**. The Call for Proposals and sponsorship are open. Working groups can meet next to the conference for WG meetings, interops or demos, and co-chairs should confirm their plans with Elizabeth Garber (elizabeth.garber@oidf.org) as soon as possible.

| Dates | Event | Location |
|---|---|---|
| 2026-12-07 to 2026-12-09 | Gartner IAM US | Las Vegas |
| 2027-02-02 to 2027-02-04 | OIDF 2027 Global Conference ([site](https://openid.net/conference/), [CFP](https://openid.net/oidf2027conference_call-for-proposals/)) | London |
| 2027-02-03 to 2027-02-04 | OIDF WG Meetings & Community Collaboration | London |
| 2027-03-01 to 2027-03-05 | TIIME Unconference | Karlsruhe, Germany |
| 2027-03-06 to 2027-03-12 | IETF 128 | Kuala Lumpur |
| 2027-03-08 to 2027-03-09 | Gartner Identity & Access Management Summit 2027 | London |
| 2027-03-15 to 2027-03-17 | FDX Global Summit 2027 | National Harbor, MD |
| 2027-04-05 to 2027-04-08 | RSA Conference 2027 | San Francisco |
| 2027-04-26 | OIDF Workshop prior to IIW | Mountain View area |
| 2027-04-27 to 2027-04-29 | IIW Spring 2027 | Mountain View |
| 2027-05-11 to 2027-05-14 | European Identity and Cloud Conference 2027 | Berlin |
| 2027-06-08 to 2027-06-10 | DICE 2027 | Copenhagen |
| 2027-06-15 to 2027-06-16 | Identity Week Europe 2027 | Amsterdam |
| 2027-06-15 to 2027-06-18 | ID4Africa 2027 | Cape Town |
| 2027-06-28 to 2027-07-01 | Identiverse | Las Vegas |

Events through Q2 2027 are being added to the OIDF website calendar and the Google Calendar. Please send other 2027 events to mike.leszcz@oidf.org. No further events were raised.

---

## 6. Ecosystem Engagement

### 6.1 Chile: Signing Profile Moves to RFC 9421 / FAPI 2.0 HTTP Signatures

Mike confirmed that the CMF (Comisión para el Mercado Financiero) will base the Chile signing profile on **RFC 9421 (HTTP Message Signatures)**, building on **FAPI 2.0 HTTP Signatures**. OIDF is coordinating the next steps.

Joseph added:

- Chile may have already submitted the update to its regulator, but he was not sure whether it has been published in the regulation yet.
- OIDF will develop **conformance tests for FAPI HTTP Signatures**. This should give a lot of overlap between the Chile and Peru ecosystems.
- The FAPI HTTP Signatures draft is **not finished** and still has open issues. The problems Chile hit when adopting it appear to be the same ones already tracked as open issues.
- Chile has reportedly drafted its own profile on top of the current FAPI draft. Joseph has not seen it yet. Chile needs a profile in any case, because the profile defines ecosystem details such as where signing keys come from. In Chile, keys will come from the ecosystem directory.
- The implementers working on the Chile profile have signed a Contribution Agreement. Joseph hopes they will join the next call and file their issues in GitHub, including some Grant Management questions they have raised informally.
- **Chile's timelines are aggressive.** They asked whether the WG, as a loosely knit group of volunteers, could resolve the open HTTP Signatures issues and move the spec to an **Implementer's Draft** as soon as possible. Joseph thinks only a few issues remain and that Chile's likely solutions will probably suit all ecosystems. The details will be discussed once the issues are logged.

Nat asked whether "HTTP signing" meant FAPI Message Signing. Joseph clarified that he meant the **FAPI HTTP Signatures specification that was split out of FAPI Message Signing**.

### 6.2 Chile and Peru: Minsait Systems Chile

Mike reported that **Minsait Systems Chile** has signed the Contribution Agreement. Minsait, which was spun off from Indra Systems, is an implementation partner working in **both Chile and Peru**. Mike expects Jonathan and Juan from Minsait to join an upcoming call and raise Grant Management issues. The co-chairs have been informed. Mike will work with Joseph to encourage them to join, ideally next week.

---

## 7. Member Reminders: 2027 OIDF Board Elections

| Milestone | Date |
|---|---|
| Nominations open | 2026-12-08 (Tuesday) |
| Nominations close | 2026-12-24 (Thursday) |
| Election begins | 2026-12-28 (Monday) |
| Election ends; results announced | 2027-01-11 (Monday) |
| New board term starts (annual OIDF board meeting) | 2027-01-21 (Thursday) |

A blog post with details will follow next week. Corporate members in good standing will receive an email about the corporate representative elections.

---

## 8. Pull Requests: FAPI 2.0 Implementation Advice

Joseph shared his screen. There are **eight open PRs**, all against the **FAPI 2.0 Implementation Advice** document. Nat noted that most of them are only waiting for a second approval.

| PR topic | Summary | Approval status after the call |
|---|---|---|
| Organization-level certificates | Adds a warning, discussed several times before and possibly present in FAPI 1.0, that certificates should be issued per client rather than per organization | Two approvals (Nat, Joseph): ready to merge |
| JARM downgrade (PR #876) | Guidance on JARM downgrade | Two approvals: may be ready to merge |
| PKCE downgrade (PR #877) | Guidance on PKCE downgrade | No approvals yet |
| Native applications | Advises using claimed HTTPS URIs, using app-to-app flows where possible, and not using CIBA when it is not needed | Two approvals: ready to merge |
| Errors | Adds text already used in certification: the server need not show the full error details, but must not show information that is factually incorrect | Two approvals (Joseph approved during the call) |
| Consent and authorization screens | Dave Tonge's PR. Says ecosystems must define these screens if they want good, consistent experiences, and references the UK OBL consent guidelines | Under review |
| Document history (admin) | Adds a document history to the Implementation Advice and adds the document to the README | One approval (Joseph): needs one more |

**Consent guidelines URL:** Peter Stanley (OBL) said OBL will probably change the URL of its consent guidelines at some point in 2027. He will ask internally to make sure the old URL redirects to the new location, and he will keep the WG informed. He would prefer the spec to link to the most accurate URL, but the new location is not ready yet.

**Publication plan:** Nat said the next target for this draft is publication under `/specs` on openid.net, as revision **-00** (or -01). The WG can publish the current version and revise it later. No 60-day review period is required for this type of document, so the WG can move quickly.

---

## 9. External Liaison: Australian CDR FAPI 2.0 Profile

Nat reported that the **public review of the Australian CDR FAPI 2.0 profile ends today (2026-12-02)**. The WG's comment document, circulated earlier, will be **submitted to the Australian Treasury later today**. Members with any last comments were asked to add them right away; otherwise the document will go out as it is. Nat repeated this request at the close of the call.

---

## 10. Issues

### 10.1 Grant Management: Cross-Client Grant Revocation (Issues #889, #890, #891)

The newest issue has been open for about two weeks. It asks for **one client to be able to revoke a grant issued to a different client** for the same user.

- Joseph had not read it before and said he did not fully understand the use case or the implications. He assumed the clients would need to be linked in some way.
- The use case described appears to concern **delegation to another client**, and it mentions **AI agents**.
- Nat asked whether any ecosystem has a real use case for this. He said Grant Management is moving toward finalization, and a feature that is not urgently needed could be left to an extension.
- No other opinions were raised.

**Outcome:** The WG will leave this to an **extension** rather than add it to the core Grant Management specification. Joseph added a comment to the issue saying so, noting that the WG was unsure how widely the feature applies.

### 10.2 private_key_jwt Audience Changes and FAPI 1.0 (Issue #848)

Issue: https://github.com/openid/fapi/issues/848

**Background.** Joseph has added more data to this ticket since the WG discussed it a few weeks ago. The RFC that changes `private_key_jwt` audience behaviour has now been **published as an RFC** [see Editorial Flag 1]. The final RFC goes beyond what FAPI 2.0 already required. It mainly adds SHOULD-level language on the JWT **`typ` header**.

**Is FAPI 1.0 affected by the vulnerability?**

- Nat asked whether FAPI 1.0 deployments are actually exposed, given that they use both MTLS and private_key_jwt.
- Joseph's recollection: a deployment is likely protected if it uses MTLS **and** checks that the MTLS certificate matches the client presenting the private_key_jwt assertion. To be vulnerable, a deployment also had to have more than one authenticated OAuth endpoint, PAR being by far the most common. The vulnerability may therefore not directly affect FAPI 1.0 deployments. However, clients and libraries will increasingly adopt the new behaviour by default, so there will still be an impact.
- Peter Stanley said the UK uses FAPI 1.0, has no near-term plans to move to FAPI 2.0, and is **not affected** by the vulnerability because it uses MTLS. For the UK, the real impact is the change to which `aud` values must be accepted or rejected from a given date. OBL has already told the CMA9 that, because the underlying specification is changing and the conformance suite will enforce it, they must **accept the issuer identifier** in `aud` and eventually **reject the token endpoint URL**. Peter suggested separating the two questions: whether the vulnerability applies, and how to stay aligned with a changed underlying specification. He also cautioned that keeping the current behaviour in FAPI 1.0 could cause more problems than it solves, because FAPI 1.0 would then be misaligned with the underlying specification.
- Joseph agreed that this misalignment will get very painful over the next year or two and is already causing difficulty.

**Data from the conformance suite.**

- In the UK, all of the CMA9 (the banks required to certify) already accept the issuer as an audience value, so nothing changes for them.
- Across recent conformance runs, **only 16 of almost 2,000 runs** had problems with the test that uses the issuer as the audience. Joseph later noted that these failures may not have come from certifications at all. They may have been ad hoc runs against uncertified systems, and OIDF only gets contact details when a certification is submitted.
- The existing warning, which flags servers that do not accept the issuer value, has been in place for 18 months to two years, and almost no one triggers it.

**Current interoperability problem.** The current FAPI 1.0 conformance suites send the **token endpoint URL** as the `aud` value in most tests, as was expected when they were written, and follow PAR's guidance for PAR. A server that strictly follows the new RFC and rejects non-issuer values therefore **cannot pass even the happy-flow test**. There have been bug reports asking for these servers to pass, perhaps with a warning that they reject the token endpoint value. Joseph recalled one such report from Filip Skokan (Okta), and he expects more now that the RFC is published.

**Request objects are out of scope.** Nat noted that FAPI 1.0 uses the OpenID Connect request object, not JAR, and that its audience is already the issuer identifier. Joseph believes the request object audience was already tightened in FAPI 1.0. **Brian Campbell** confirmed that the RFC update and the vulnerability **have nothing to do with signed request objects**, so no changes are needed there. Only private_key_jwt client authentication is affected.

**`typ` header.** Because the final RFC adds SHOULD-send language for `typ`, authorization servers would technically need to accept the new value. Joseph thinks many servers probably do not check `typ` at all, since earlier specifications had no rules about it, so it will likely just work. He asked implementers to share what they know. He suggested the suite should also check that the new `typ` value is not rejected. Nat recalled that he argued hard for strong typing of JWS at the time of OpenID Connect and met strong opposition; the WG now has to address it.

**Spec text.** FAPI 1.0 only says that private_key_jwt is used "as specified in Section 9 of OpenID Connect". Joseph believes the OpenID Connect errata will align with the RFC. Formally, the requirement to align only arrives with the Connect errata, but in practice the problems are arising now. Nat and Joseph agreed that **no change to the FAPI 1.0 specification text is needed**, except possibly a clarification. The impact falls on the **conformance tests**.

**Is the attack serious enough to act ahead of the Connect errata?** Nat asked whether the attack is real enough to move before OpenID Connect. Brian said it is **not real enough to justify any action** on that basis. Joseph agreed that the driver is **interoperability**: implementers are tightening their authorization servers to accept only the issuer value. Nat noted that in a controlled ecosystem such as FAPI, interoperability is managed more tightly than in a general ecosystem with an unknown number of implementations and libraries.

**Two-part plan for the conformance suite.** Joseph proposed splitting the change in two:

1. **Part 1 (brought forward):** Change the FAPI 1.0 conformance suite to send the **issuer identifier as `aud`** in most tests, including the happy flow, and add a check that the new `typ` value is not rejected. The only servers this breaks are those that do not accept the issuer value, and the data shows they are a very small minority.
2. **Part 2 (unchanged timeline):** Add tests that fully align with the RFC and **require servers to reject non-issuer audience values**. This keeps the previously agreed **12–15 month** horizon.

Nobody on the call objected to Part 1, and Joseph recorded that on Issue #848.

**Cutoff date.** Nat proposed announcing a clear **cutoff date** for the conformance suite change. Joseph suggested about three months, at the **start of February 2027**, which should fall after the peak of Brazil's FAPI 1.0 certifications. Joseph believes those peaked in November, December and January following Brazil's security profile cutoff, but he will double-check. If February turns out to be busy for Brazil, the date will move to **2027-03-01**.

**Clarification from OBL.** Peter Stanley asked to confirm what had been agreed. His understanding of the earlier plan was a warning period of at least 12 months followed by a failure. Joseph explained that the warning has been in place for at least 18 months. Under Part 1, rejecting the issuer value will become a **hard failure from the cutoff date**, because the happy flow will send the issuer as `aud`. Peter accepted this. He will revisit the timing with the CMA9, whom OBL had told to expect the change around October, and will follow up on the UK estate separately, outside the call. Joseph does not believe the 16 failing runs were from UK banks.

**Outcome:**

- Pending Joseph's check of the Brazil certification schedule, OIDF will **announce 2027-02-01** (or 2027-03-01 if needed) as the date from which the FAPI 1.0 conformance suite sends the issuer identifier as the private_key_jwt `aud` value. The old behaviour will be deprecated.
- The stricter tests that require rejecting non-issuer values stay on the 12–15 month timeline.
- No change to the FAPI 1.0 specification text is planned.

---

## 11. Any Other Business

None. Nat reminded members to send any final comments on the Australian CDR document right away, thanked Joseph for hosting, and closed the call.

---

## 12. Action Items

| # | Action | Owner | Due |
|---|---|---|---|
| 1 | Submit the WG comment document on the Australian CDR FAPI 2.0 profile to the Australian Treasury | Nat Sakimura | 2026-12-02 |
| 2 | Check Brazil's FAPI 1.0 certification schedule to confirm 2027-02-01 (or move to 2027-03-01) as the conformance suite cutoff | Joseph Heenan | Before next call |
| 3 | Announce the cutoff date from which the FAPI 1.0 conformance suite sends the issuer identifier as the private_key_jwt `aud`, and add the `typ` check | Joseph Heenan / OIDF Certification | After Action 2 |
| 4 | Record the WG discussion and the absence of objections on Issue #848 | Joseph Heenan | Done during the call |
| 5 | Revisit the audience-change timing with the CMA9 and follow up separately on the UK estate | Peter Stanley (OBL) | Open |
| 6 | Arrange a redirect from the current OBL consent guidelines URL when it changes in 2027, and inform the WG | Peter Stanley (OBL) | 2027 |
| 7 | Encourage Jonathan and Juan (Minsait) to join the next call and file their HTTP Signatures and Grant Management issues in GitHub | Mike Leszcz, Joseph Heenan | Next call |
| 8 | Progress the open FAPI HTTP Signatures issues toward an Implementer's Draft, to fit Chile's timeline | FAPI WG | Ongoing |
| 9 | Give second approvals on the remaining Implementation Advice PRs (PKCE downgrade #877, document history, consent screens), then merge the PRs that are ready, including JARM downgrade #876 | FAPI WG members | Next call |
| 10 | Publish the FAPI 2.0 Implementation Advice under `/specs` as -00 | Chairs / Editors | After PRs merge |
| 11 | Share what you know about authorization server handling of the JWT `typ` header in private_key_jwt assertions | Implementers | Next call |
| 12 | Confirm any WG meeting next to the London conference with Elizabeth Garber | Co-chairs | As soon as possible |
| 13 | Comment on the cross-client grant revocation issues (#889, #890, #891) if you have a use case that needs it in core Grant Management | FAPI WG members | Ongoing |

---

## 13. References

| Item | Link |
|---|---|
| OIDF policies | https://openid.net/policies |
| OIDF 2027 Global Conference | https://openid.net/conference/ |
| OIDF 2027 Conference Call for Proposals | https://openid.net/oidf2027conference_call-for-proposals/ |
| FAPI Issue #848: private_key_jwt audience changes (FAPI 1.0) | https://github.com/openid/fapi/issues/848 |
| RFC 9421: HTTP Message Signatures | https://www.rfc-editor.org/rfc/rfc9421 |

---

## 14. Editorial Flags

1. **The private_key_jwt audience RFC number.** The newly published RFC was not named on the call. The RFC number and link need to be checked and added (Section 10.2 and References).
