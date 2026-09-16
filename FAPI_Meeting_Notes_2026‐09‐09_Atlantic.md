# FAPI Working Group — Atlantic Call

**Date:** 2026-09-09

**Time:** 14:00 UTC

**Location:** Zoom

**Chair:** Nat Sakimura (NAT.Consulting / Authlete)

**Co-Chair present:** Dave Tonge (Moneyhub)

---

## Attendees

| Name | Affiliation |
| :---- | :---- |
| Nat Sakimura (Chair) | NAT.Consulting / Authlete |
| Dave Tonge (Co-Chair) | Moneyhub |
| Joseph Heenan | OpenID Foundation / Authlete |
| Filip Skokan | Okta |
| Brian Campbell | Ping |
| Peter Stanley | Open Banking Limited |
| Christopher Robbertse | Open Banking Limited |
| Elizabeth Garber | OpenID Foundation |
| Bjorn Hjelm | Yubico |
| Kosuke Koiwai | KDDI |
| Hideki Ikeda | Authlete |
| George Fletcher | Practical Identity |
| Ashmita Chakraborty | Individual contributor |
| Robert Gallagher | Mastercard |
| Matthew Murphy | Mastercard |

&nbsp;

---

## Agenda

The agenda was posted to chat by the Chair and adopted without change. Elizabeth Garber asked in chat to use part of the Events slot for the OpenID conference, which was accommodated within item 3\.

1. Roll Call  
2. Adoption of Agenda  
3. Events  
4. External Orgs & Liaisons  
5. PRs  
6. Issues  
   1. Issue \#848 — Handling of FAPI1 `private_key_jwt` `aud` changes in certification tools  
   2. Other issues  
7. AOB

---

## Anti-trust policy, IPR and code of conduct

The Chair opened with the standard OpenID Foundation notices: the code of conduct and community expectations, the requirement that speakers have executed the contribution agreement, and the anti-trust policy. All policies are published at `https://openid.net/policies`.

---

## 1\. Roll call and adoption of the agenda

Attendees were asked to enter their names in chat; the resulting list is reproduced in section 1\. No additions to the agenda were proposed, and the Chair recorded the agenda as adopted as circulated.

---

## 2\. Events

### 2.1 Certification team meeting @ GDC (Joseph Heenan)

Joseph Heenan reported that there was nothing specific to this working group out of last week's meetings, but gave a general certification update:

- The certification team continues routine maintenance of the FAPI tests.  
- Profiles in development include Chile and Brazil. The Brazil FAPI CIBA profile is close to complete; the remaining work is adding DCR testing.  
- A KSA FAPI 2.0 profile may now be finished; Joseph was not able to confirm from memory (see Flag 3).  
- Brazil is discussing launching FAPI CIBA in its ecosystem, with go-live expected around November 2026\.  
- The new certification suite UI is close to rollout. One remaining issue needs attention, after which notifications will be sent to the various ecosystems so that banks and other participants are not surprised by the UI change.  
- The change covering keys that implementers need to ignore in the JWKS set will ship, at least in a first version, in the next release, expected within the next few weeks.

### 2.2 OpenID Foundation conference, London (Elizabeth Garber)

Elizabeth Garber reported that the call for proposals for the OpenID conference has launched. The conference takes place **2027-02-02 to 2027-02-04 in London**. She asked the working group to consider:

- what working group meetings FAPI might want to hold in London, and  
- what agenda items the working group would like to request.

She would particularly like to see representation from the most successful FAPI ecosystem implementations on the conference main stage, as well as FAPI visibly doing work and engaging with the community on site.

Nat confirmed the group is aware of the conference — Mike Leszcz has reported on it several times — but that the working group has not yet discussed its own participation. He proposed taking it up in the coming weeks. Elizabeth will rejoin a call next week and asked to keep the item standing until resolved.

Nat suggested that, given the London venue, a speaker from Open Banking UK would be appropriate, along with potentially Brazil. Peter Stanley confirmed that OBL has an internal process for this kind of request and offered to start it with OBL's development team.

## 3\. External Orgs & Liaisons

### 3.1 ITU-T recognition of FAPI 2.0 (Bjorn Hjelm)

Bjorn Hjelm reported that, as of 2026-09-08, both the FAPI 2.0 Security Profile and the FAPI 2.0 Attacker Model were approved as ITU-T Recommendations. The official recommendation numbers were not yet available to him.

The Chair congratulated Bjorn and thanked him for the negotiation work and for adapting the specifications so that they could be approved at ITU-T.

In chat, Kosuke Koiwai asked for the ITU-T specification numbers or links. Nat replied that they will be provided once available. Elizabeth Garber added that the Foundation will hold the announcement of the ITU-T recognition until the links are available, and that Serj from her team will contact Bjorn to draft a blog post.

## 4\. Pull Requests

The only outstanding PRs are leftovers from the Bitbucket-to-GitHub migration. They are waiting on approval. The Chair asked that one of the other participants — ideally a co-chair, which he considered more appropriate than approving them himself — review and approve them.

## 5\. Issues

### 5.1 Issue \#848 — Handling of FAPI1 `private_key_jwt` `aud` changes in certification tools

**References circulated in chat:**

- Issue: `https://github.com/openid/fapi/issues/848`  
- Related conformance suite work item: `https://gitlab.com/openid/conformance-suite/-/work_items/1499`  
- Root cause document: `https://datatracker.ietf.org/doc/draft-ietf-oauth-rfc7523bis/`

**Framing (Peter Stanley).** Peter set out what he needed from the discussion: an understanding of what the test suite does today, what the updated specification requires, and then the process and options for implementing that change in the test suite.

**What the updated specification requires (Filip Skokan).** Filip clarified that the earlier proposal to restrict `aud` to a bare string was walked back: `aud` may be a string or an array, but the sole value must be the issuer identifier. A single string, or a single string inside an array, are both acceptable; two values in the array are not.

Nat pasted the operative text from draft-ietf-oauth-rfc7523bis into chat, which requires that the `aud` claim value indicate only the issuer identifier of the intended authorization server, that the token endpoint URL must not be used as an audience value, and that the authorization server must reject any JWT that does not contain its issuer identifier as its sole audience value.

**What the test suite does today (Joseph Heenan).** The suite currently sends the token endpoint. Joseph believed it is sent as a single string, and that the suite may also try sending it as an array; Peter noted this matched test results he had seen.

**Is this a security fix? (Filip Skokan).** Filip stated his position as:

- The overall topic is a genuine security issue, but a convoluted one, and whether an ecosystem is affected depends on factors such as whether it uses PAR and what other authenticated endpoints it exposes.  
- The Foundation has issued a notice covering this, with ample detail available.  
- The only real fix is in the client. Enforcing at the authorization server that the received value is a single issuer identifier does not by itself fix the problem — if it did, that would be the preferred route, since there are fewer servers than clients.  
- The authorization server does need to *accept* the issuer value, which Filip argued it arguably should already: any AS implementing PAR, or any of the extension specifications introduced in the last few years, should already do so. Some may not, and the conformance suite has not been checking it.

Joseph noted the conformance suite may check this on the PAR endpoint, since the PAR specification contains text that could be tested against — but that path does not apply to FAPI 1.0 deployments that do not use PAR, which includes the UK.

**Impact on FAPI 1.0 (Nat Sakimura).** Nat explained the dependency chain: FAPI 1.0 refers to Section 9 of OpenID Connect Core, which carries the rules on `aud` values. The change is settled at the IETF first, then needs to be taken into OpenID Connect, and only at that point does FAPI 1.0 become affected. He expects a fair amount of time for that sequence to play out, and understands the issue is not security-critical in the current FAPI 1.0 deployments, so there is no need to rush.

**Does FAPI 1.0 need a new version? (Peter Stanley / Nat Sakimura).** Peter asked the group to confirm the line he has been taking with his ecosystem: that this is a change to an underlying, referenced specification rather than a change to the FAPI specification, and therefore that no erratum or new issuance of FAPI 1.0 Advanced should be expected. Nat confirmed this aligns with his thinking, adding that he was speaking as a working group member rather than as chair and was open to the group taking a different view. No one dissented.

**Consequence for authorization servers (Joseph Heenan).** Reading the quoted text from the amended RFC draft, Joseph observed that full compliance does after all require every authorization server to update, since the rejection requirement falls on the AS — whereas the audience-construction requirement falls on the client only.

**Migration sequencing (Filip Skokan, Joseph Heenan).** Filip set out the natural sequence: the IDP first ensures it accepts the new values; clients then begin updating; once the IDP no longer sees clients sending the old format, it can begin enforcing the new rules. Joseph agreed the conformance suite needs an equivalent staged approach.

**Ecosystem constraints (Peter Stanley, OBL).** Peter put on his OBL hat:

- The CMA9 core banks are required to complete a yearly attestation against the FAPI security profile. They have been moved from FAPI 1.0 ID2 to FAPI 1.0 Advanced, and regular test suite changes have caught some of them unawares.  
- Funding and project slots are typically secured a year in advance, so lead time is the critical variable.  
- He supports updating the test suite to send a single string containing the issuer value, provided it lands as a **warning for approximately 12 months** before being enforced as a failure.  
- His secondary concern is the wider UK ecosystem beyond the CMA9: participants still on FAPI 1.0 ID2 who do not run conformance tests, which creates pressure on TPPs to know what to send to which bank.

**Notification expectations (Peter Stanley, Joseph Heenan).** Peter asked whether OIDF would issue a communication or blog post, or whether such changes normally appear only in the conformance tool changelog. Joseph was not aware of a strict policy, but expects that once the group has agreed a rough timeline for switching the test to a failure, OIDF staff would be asked to notify the ecosystem contacts for ecosystems operating under a regulatory mandate. Peter noted it is materially easier for OBL to reference an OIDF notification than to be the sole voice announcing an OIDF-side change.

**Timing (all).** The emerging position:

- The change is implemented in the test suite, raised as a warning, and converted to a failure after approximately 12 months. Joseph suggested slipping the enforcement point to roughly 15 months in practice so that it does not land exactly on an annual certification cycle; Peter welcomed that.  
- There is no need to wait for the RFC editor process on draft-ietf-oauth-rfc7523bis, which is expected to be entirely editorial, at least for the warning stage.  
- Joseph estimated the implementation as a small piece of work needing scheduling, possibly a few weeks out. Peter asked that it not ship before the end of September so that he can brief the CMA9 first — October would suit him. Nat stated he does not expect the test to change before October in any case, particularly for FAPI 1.0, since OpenID Connect itself needs to change first.  
- Peter noted that UK certification dates are not on a fixed annual schedule; Joseph recalled a slight clustering around the date on which participants were required to move to FAPI 1.0 Final, but that several have since drifted.

**Open question.** Nat asked whether the current test suite already accepts a client that sends the issuer identifier as the `aud` value. Joseph confirmed that the current suite is fine so long as the authorization server does not reject the token endpoint value, but could not confirm the client-side question without checking, and asked Nat to leave a note on the GitHub issue and tag him.

**Impact on the OpenID certification suite.** Joseph reported that within the OpenID (non-FAPI) certification suites, only the dynamic profile has any requirements around `private_key_jwt`; the others use client secret authentication. An update will be made at some point, but the number of certifications against that profile is small, so it is not a priority concern.

**Peter's follow-up plan.** Peter will speak to the CMA9 in about a week's time to give them advance warning, and will email Joseph the same day with his understanding of the discussion for confirmation. The message to the banks will be that the change is in plan with no fixed delivery date, that it will land first as a warning and later as a failure, and that they are expected to accept the issuer value, reject the token endpoint value, and handle a single string either on its own or within an array. Any significant pushback or concerns will be brought back to the working group.

### 5.2 FAPI CIBA publication status (Peter Stanley, Joseph Heenan, Dave Tonge)

Peter Stanley asked whether the proposal to publish a new version of FAPI CIBA — either a new draft or a final version — had progressed. Joseph believed a GitHub ticket is tracking it but that some issues need to be resolved first, and was not aware of any PRs raised against them; he was away from his computer and could not verify. Nat Sakimura checked the PR list during the call and confirmed there are no open CIBA-related PRs, while several issues around FAPI CIBA remain open — some of which concern new implementation-guide documents rather than the specification text itself. Dave Tonge recalled a dedicated call a couple of months ago at which a short list of required changes was identified.

The Chair suggested a further dedicated call might be warranted.&nbsp;

Peter Stanley asked that FAPI CIBA be reopened at a future call — not urgently. The UK specifications link out to that profile, which is still a draft, so any changes there need to be reflected in OBL documentation, and OBL has a general interest in seeing specifications finalised. He was explicit that this is not a burning priority but that he would like to see incremental movement.

Dave Tonge still holds the notes from the last dedicated discussion and will take this as a prompt to send an email to the working group by the end of the week setting out the state of each outstanding issue. Items either need to be closed out or need PRs raised, and he asked whether anyone else is able to help with PRs. Once he has reviewed them, he will propose either another dedicated call or handling them on the regular FAPI call.

Nat noted that the most recent FAPI CIBA text dates from 2019 (see Flag 5), and Dave believed only one item remains outstanding.

---

## 6\. AOB

None. The Chair closed the call and noted the next call is next week.

---

## 7\. Action items

| \# | Action | Owner | Due / timing |
| :---- | :---- | :---- | :---- |
| 1 | Provide the ITU-T Recommendation numbers and links for the FAPI 2.0 Security Profile and Attacker Model to the WG | Bjorn Hjelm | When published |
| 2 | Hold the ITU-T announcement until links are available; Serj to contact Bjorn to draft a blog post | Elizabeth Garber / OIDF | Ongoing |
| 3 | Bring FAPI participation at the OpenID conference (2027-02-02/04, London) back as a standing agenda item | Nat Sakimura / Elizabeth Garber | Next call |
| 4 | Start OBL's internal process for proposing an Open Banking UK speaker for the conference | Peter Stanley | Ongoing |
| 5 | Approve the outstanding Bitbucket-migration leftover PRs | Co-chair (Dave Tonge / Dima Postnikov) | Next call |
| 6 | Leave a note on GitHub issue \#848 asking whether the current suite accepts a client sending the issuer identifier as `aud`, tagging Joseph | Nat Sakimura | This week |
| 7 | Check the above and respond on issue \#848 | Joseph Heenan | On receipt |
| 8 | Schedule the `aud` change in the conformance suite: warning first, not before October 2026 | Joseph Heenan | October 2026 |
| 9 | Notify ecosystem contacts under regulatory mandate once the enforcement timeline is agreed | OIDF staff (via Joseph Heenan) | Before enforcement |
| 10 | Brief the CMA9 on the forthcoming `aud` change and report any pushback to the WG | Peter Stanley | \~1 week |
| 11 | Email Joseph with a written summary of the `aud` discussion for confirmation | Peter Stanley | 2026-09-09 |
| 12 | Email the WG with the status of outstanding FAPI CIBA issues and propose a call format | Dave Tonge | End of week (2026-09-11) |

---

## 8\. Decisions and positions recorded

1. The agenda was adopted as circulated.  
2. The `aud` change is a change to an underlying referenced specification, not to FAPI 1.0; no erratum or new issuance of FAPI 1.0 Advanced is expected on this basis. (Recorded as the Chair's view as a WG member, unopposed.)  
3. The conformance suite change should land as a warning first and convert to a failure after approximately 12 months, with implementation targeted for October 2026 at the earliest, and the enforcement point likely slipped to \~15 months to avoid coinciding with the annual certification cycle.  
4. Implementation of the warning need not wait for the RFC editor process on draft-ietf-oauth-rfc7523bis.

---

## 12\. References

| Item | Location |
| :---- | :---- |
| Issue \#848 — FAPI1 `private_key_jwt` `aud` in certification tools | `https://github.com/openid/fapi/issues/848` |
| Conformance suite work item 1499 | `https://gitlab.com/openid/conformance-suite/-/work_items/1499` |
| draft-ietf-oauth-rfc7523bis | `https://datatracker.ietf.org/doc/draft-ietf-oauth-rfc7523bis/` |
| OpenID Foundation policies (IPR, anti-trust, code of conduct) | `https://openid.net/policies` |

---
