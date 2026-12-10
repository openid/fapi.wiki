# FAPI Working Group — Atlantic Call

**Date:** 2026-12-09

**Time:** 14:00 UTC

**Location:** Zoom

**Chair:** Nat Sakimura (NAT.Consulting / Authlete)

**Co-Chair:** Dave Tonge (Moneyhub)

---

## Attendees

| Name | Affiliation |
|---|---|
| Nat Sakimura | NAT.Consulting / Authlete |
| Dave Tonge | Moneyhub (Co-Chair) |
| Joseph Heenan | OIDF / Authlete |
| Mike Leszcz | OpenID Foundation (OIDF) |
| Peter Stanley | Open Banking Limited |
| Christopher Robbertse | Open Banking Limited |
| Annette Foster | Open Banking |
| Bjorn Hjelm | Yubico |
| Kosuke Koiwai | KDDI |
| Robert Gallagher | Mastercard |
| Ashmita Chakraborty | Individual contributor |
| Jonathan Lema | Minsait |
| Rodrigo Escapa | Minsait |
| Craig Borysowich | *(affiliation not stated — see Editorial Flag 1)* |

---

## Agenda

1. Roll Call (Dave/Nat)
2. Adoption of Agenda (Dave/Nat)
3. Events (Mike L.)
4. External Orgs & Liaisons (Mike L.)
5. PRs (Dave)
6. Issues (Dave)
7. AOB (Nat)

**Added at adoption:** Post-quantum cryptography — recent NSA and NCSC communications and their impact on FAPI (Peter Stanley). Taken up at the end of the call, after Issues.

---

## 1. Roll Call and Policies

Mike Leszcz displayed the OpenID Foundation Note Well (Code of Conduct) and Note Really Well (antitrust policy). He noted that a signed contribution agreement is required to contribute to OIDF working groups, and a signed participation agreement is required to participate in OIDF community groups. All policies are at openid.net/policies.

Attendees recorded their names in the chat.

---

## 2. Adoption of Agenda

Peter Stanley asked to add a discussion of the recent NSA and UK NCSC (National Cyber Security Centre) communications on post-quantum cryptography and their possible impact on FAPI. FAPI currently specifies PS256, which is not post-quantum safe. He said this is not his own area of expertise and asked the WG to help him understand the impact. The item was added to the agenda. Peter offered to let it move later so the new Minsait participants could be heard first, and Nat placed it after Issues.

Dave Tonge suggested the Chile-related items be covered today, since Minsait representatives were on the call.

The agenda was adopted with this addition.

---

## 3. External Introductions — Minsait

Mike Leszcz introduced Jonathan Lema and Rodrigo Escapa of **Minsait**. Minsait is the implementation partner for the open finance ecosystems in both **Chile** and **Peru**. Minsait has signed the OIDF contribution agreement, with Jonathan and Rodrigo listed. OIDF encouraged Minsait to bring their Grant Management issues to the WG to help get that specification to Final.

Jonathan said Minsait helps the regulators in both countries implement the FAPI security profile: CMF in Chile (about 18 months) and the Peruvian regulator (about 6 months; see Editorial Flag 2). Their use cases include legal entities, and in the process they found gaps in the Grant Management specification. They raised two issues the previous week. Rodrigo is Minsait's technical lead. The issues were taken up under Agenda Item 6.

---

## 4. Events

Mike Leszcz posted the events list in the chat. He highlighted that Gail Hodges and OIDF colleagues are at Gartner IAM in Las Vegas this week, where a large interop event concludes today. He also highlighted the upcoming 2027 OIDF Global Conference in London in the first week of February.

- **2026-12-07 – 12-09** — Gartner IAM US, Las Vegas
- **2027-02-02 – 02-04** — 2027 OIDF Global Conference, London — <https://openid.net/conference/>
    - Call for Proposals: <https://openid.net/oidf2027conference_call-for-proposals/>
    - Sponsorship available — inquire if interested
    - WGs can meet alongside the conference for WG meetings, interops and/or demos. Co-chairs should confirm with Elizabeth Garber (elizabeth.garber@oidf.org) as soon as possible
- **2027-02-03 – 02-04** — OIDF WG Meetings & Community Collaboration, London
- **2027-03-01 – 03-05** — TIIME Unconference, Karlsruhe, Germany
- **2027-03-06 – 03-12** — IETF 128, Kuala Lumpur
- **2027-03-08 – 03-09** — Gartner Identity & Access Management Summit 2027, London
- **2027-03-15 – 03-17** — FDX Global Summit 2027, National Harbor, MD
- **2027-04-05 – 04-08** — RSA Conference 2027, San Francisco
- **2027-04-26** — OIDF Workshop prior to IIW, Mountain View area
- **2027-04-27 – 04-29** — IIW Spring 2027, Mountain View
- **2027-05-11 – 05-14** — European Identity and Cloud Conference 2027, Berlin
- **2027-06-08 – 06-10** — DICE 2027, Copenhagen
- **2027-06-15 – 06-16** — Identity Week Europe 2027, Amsterdam
- **2027-06-15 – 06-18** — ID4Africa 2027, Cape Town
- **2027-06-28 – 07-01** — Identiverse, Las Vegas

Please send 2027 events for the calendar to mike.leszcz@oidf.org. 2027 events are being added to the web and Google calendars.

No other events updates were raised.

---

## 5. External Orgs & Liaisons; Member Reminders

Other than the Minsait introduction (Section 3), there were no external org updates.

Mike Leszcz gave two member reminders:

- **2027 Board elections.** Nominations opened 2026-12-08 and close 2026-12-24 at 12:00 PT. Voting runs 2026-12-28 to 2027-01-11. The new board term starts 2027-01-21 at the annual OIDF board meeting. There are two elections:
    - Community Representatives: all members may nominate themselves and vote
    - Corporate Representatives: only corporate members in good standing vote
    - Announcement: <https://openid.net/announcing-the-2027-openid-foundation-community-representatives-election/>
- **Public review period** for the proposed Implementer's Draft of *OpenID Federation for Wallet Architectures*: 2026-12-03 to 2027-01-17 — <https://openid.net/public-review-period-for-proposed-implementers-draft-of-openid-federation-for-wallet-architectures/>

---

## 6. Pull Requests (Dave Tonge)

### PR #893 — Editorial: re-create the stacked implementation-advice PRs against `main`

Several implementation-advice PRs had been raised as a stacked set, and merging them did not go cleanly. PR #893 brings the already-merged commits into a new PR against the main branch. It is editorial only and needs no WG discussion. Dave will handle it with Joseph and Nat.

### PR #879 — Confirming the same end user

Following WG discussion a few weeks earlier, Dave added `id_token_hint` to the implementation advice text. It now reads, in substance:

> Where a client needs to confirm that the same end user is authorizing again (for example, to extend an existing grant), it can use OpenID Connect and either send an ID Token hint or request the expected `sub` value using the `claims` parameter.

The point is that FAPI 2.0 does not itself handle end-user identity but works well with OpenID Connect.

**Feedback** (see Editorial Flag 3 on the speaker): the note does not make clear whether it is guidance for the client or for the authorization server. The intent is probably guidance for clients. The note could also say that authorization servers that want to let clients identify users **should support `id_token_hint` and should accept expired ID Tokens** in this case, even though they are not required to. Dave agreed and will reword the note.

### PR #877 — PKCE downgrade

This PR adds a short section on PKCE downgrade that refers to RFC 9700 instead of repeating its content. Unrelated CIBA / native-application text was pulled into the PR by mistake during the earlier merges. **Not ready to merge.** Dave will rework it. No comments were raised on the PKCE wording itself.

### Publishing the draft to openid.net/specs

Nat suggested publishing the draft to openid.net/specs soon (see Editorial Flag 4 on which document). This would give an official openid.net URL instead of only the GitHub-rendered copy. Revisions can follow as needed. Since no `-00` has been published yet, the first published version will be **`-00`**. Dave agreed.

---

## 7. Issues

### 7.1 Grant Management — Issues #890 and #891 (Minsait)

- **#890** — Grant Management: multi-party authorization (joint signing)
- **#891** — Grant Management: user-authenticated revocation of a single grant

#### Ecosystem context (Jonathan Lema, with slides)

**Chile (CMF)**

- In implementation. The directory and the other components are in place, and production is targeted for mid-2027. Minsait has built a sandbox, where these gaps were found.
- Uses FAPI 2.0 with PAR, with more features planned for later phases.
- The first phase covers **legal entities**, which have specific signing rules. Representatives act **jointly or separately** under each bank's own signing rules. This makes **joint signing** necessary, and an interoperable standard is needed.
- Chile also has accounts with more than one holder, but this is not specified in current regulation.

**Peru**

- Implementing FAPI 2.0 with PAR, JARM and Grant Management, redirect flow only (see Editorial Flag 5).
- Needs joint actions for legal entities and for **accounts with more than one holder**.
- Needs **revocation with user authentication, one grant at a time**, chosen by the user. This differs from Chile.
- Peru is writing its specification now.

#### Gaps identified

| Topic | Chile | Peru |
|---|---|---|
| Pending state | AS keeps the request pending, with no code and no tokens until the quorum is reached | No grant exists and no tokens are issued; "pending" is not a grant state |
| Signing window | Same order as Peru, separate from token collection | 24 hours to collect signatures, against ~20 minutes for a regular request |
| Revocation | Same flow as granting consent, with strong authentication at the data holder | User authentication every time; one grant selected by the user. Reported as blocked by §5.4 (Editorial Flag 6) |
| Who can revoke | The holder, or any currently authorized representative, without the quorum | Any authorized signer, without the quorum (relates to an existing issue — Editorial Flag 7) |
| Notification | Mandatory: data holder notifies the client by webhook within 5 minutes | Mandatory: revocation event to other participants within 5 minutes |

Chile solved these with its own ecosystem-specific approach. Peru wants them addressed in Grant Management for FAPI.

#### Detailed gaps in #890 (Rodrigo Escapa)

1. **Pending status.** No way to represent a request that is pending before the grant and tokens are created, while signatures are still being collected.
2. **Resuming the flow.** If the first signer starts the PAR flow, signs, and closes the window, the process waits until all other signers have signed. Once the quorum is reached, the first signer (or client) must be able to resume the authorization and get the grant and access token.
3. **Two windows not visible to the client.** The signing window (e.g. 24 hours) and the PAR request lifetime are separate, and neither is visible to the client.
4. **Joint signing with `merge` / `replace`.** When a multi-party grant is updated through the `merge` or `replace` actions, a quorum is needed again. This calls for a **pending identifier** for the change.
5. **Grant query response has no status.** The response to a grant query does not include the grant's status. A status field is needed.
6. **Authenticated user vs. holder.** The relationship between the authenticated user and the grant holder is not supported (links to an existing issue — Editorial Flag 7).
7. **Signer information.** There is no information about the signers of a grant.
8. **Outcome reasons not expressible.** Ecosystems apply different rules. In Chile, one rejection closes the request, and the request lapses if a signer loses authority or the window ends. The spec cannot express these outcomes, and it is open how far it should prescribe these rules.
9. **No notification of the outcome.** There is no mechanism to notify the outcome.

#### Discussion

- **Joseph Heenan** pointed to **draft-ietf-oauth-deferred-token-response** (adopted by the IETF OAuth WG earlier in 2026) as relevant to the first gap (pending status). Minsait had not seen it and will review it. Joseph thought the FAPI WG need not formally recommend the draft. However, the WG may need to say how it **interacts with Grant Management**. For example, there is an argument for returning the `grant_management_id` in the pending status before the tokens are issued.
- **Jonathan** said both ecosystems want Grant Management to reach **Final**. Because the spec was still a draft, CMF had difficulties, and parts of the ecosystem wanted to move to API-consent approaches like Brazil's or the UK's. Minsait instead recommended RAR plus Grant Management as the better-evolved, standards-based approach. He asked whether these issues would help get the spec to Final.
- **Nat** explained that Grant Management was not taken to Final mainly because the WG lacked implementation experience and ecosystem feedback to show the spec is sensible. Minsait's experience is a good basis for moving to Final. Changes to the spec itself can be discussed, and if the WG agrees, Minsait or someone else can raise a PR against the Grant Management spec. **Process:** a Working Group Last Call (~2 weeks) and then a 60-day public review period, about 3 months in total.
- **Jonathan** said the normal timeline is acceptable. Chile already runs on the current draft, and the conformance tests work with it. A clear signal that the spec is heading to Final, likely around Q1 2027, would help both CMF and the Peruvian ecosystem. Minsait will:
    - review draft-ietf-oauth-deferred-token-response against the gaps
    - bring questions and proposals to the WG for discussion over the coming weeks, then prepare a PR
    - attend the weekly calls as needed
- **Jonathan** also offered WG members access to the Chilean sandbox, which implements the Chilean profile including HTTP message signing (see Editorial Flag 8). Requests go by email to Minsait, who will arrange a test user. The Peruvian profile will be very similar.
- **Joseph Heenan** welcomed the issues. Other ecosystems have raised these Grant Management needs before and will hit them again, so they are worth solving. The Chilean work on **HTTP message signing** also offers answers to several issues already open in the WG. Both are good progress towards getting the two specs to Final.

**Outcome:** WG members will read #890 and #891. The WG will return to them next week and decide whether to include the changes before Grant Management goes to Final. Dave will work on this.

### 7.2 Post-quantum cryptography and FAPI — Issue #736

Peter Stanley shared issue #736 (*FAPI & Post-quantum cryptography*).

**Peter's concerns**

- The **NSA** communication was in effect "you urgently need to do something about this". The **NCSC** communication was "start looking at this quite soon".
- #736 talks about FAPI 2.0. However, the JWS changes it discusses should, in his view, also be reflected in **FAPI 1.0 Advanced**. The issue carries a FAPI 1 Advanced component label, but its text only mentions FAPI 2.
- **FAPI 1.0 Advanced §8.6** names **PS256 or ES256**. PS256 is not post-quantum secure. Ecosystems can use stronger algorithms, but the spec names specific ones.
- He does not expect the whole UK ecosystem to move to FAPI 2.0 within a year. FAPI 2.0 has its own post-quantum challenges, and there is speculation about whether a "FAPI 3" is needed.
- Open Banking has already received questions about what is being done about PS256. The UK target date is 2031, but he would not be surprised to see it brought forward or earlier adoption encouraged by regulators.
- He asked for a robust conversation on #736 covering: what in today's specs is a problem (such as hard-coded algorithms), the approach to fixing it, the time scale, and other areas of ambiguity in a post-quantum world. He asked for a dedicated session with experts. He again said he is not an expert and is relaying questions the ecosystem is asking.

**Nat's comments**

- **Short term — certificates:** Nat said Chrome will start blocking root and intermediate certificates issued on the **P-256** curve from **March** (see Editorial Flag 9). Ecosystems using such certificates, for example for MTLS and certificate-bound tokens, should start looking at this now.
- **Classical attacks (conjecture):** Nat said it was speculation only, but the recent announcements might suggest that a new classical (non-quantum) algorithm has been found that weakens P-256. "Broken" has a lot of nuance in cryptography. P-256 is meant to give 128-bit security, and a new attack might bring it to around 80 bits. That is still strong: cracking a single key would take a cluster of thousands of GPUs hundreds of years. But anyone who needs 128-bit security might start planning a move.
- **What the NSA document allows:** P-384, P-521 (Editorial Flag 10), RSA-3072, and RSA-2048 for compatibility. These are still pre-quantum and worth watching.
- **FAPI 1.0 errata:** The WG had planned that the FAPI 1.0 errata would **point to the IANA registry instead of hard-coding algorithms**. The text was agreed but has not yet been published in an errata version, and needs publishing to openid.net/specs.
- **Implementation impact:** The WG must be careful about what moving to post-quantum algorithms implies. Signatures are much larger, and these algorithms are less proven, which is why hybrid schemes are discussed, and hybrids grow sizes further. All of this has significant infrastructure implications. Peter added that some post-quantum signature outputs he had looked at were around 8,000 bytes.

**Clarification in chat (Joseph Heenan):** To his knowledge, the status of PS256 has not changed in the last month. It is still not post-quantum safe, but no one has so far announced any improved non-quantum attacks. PS256 therefore remains at "migrate off it within 3 years" status.

**Outcome:** Post-quantum algorithms (#736) will be a main agenda item next week, alongside Grant Management. Peter noted next week may be difficult because of the holidays, but asked that the topic be taken up soon, as questions will only increase.

---

## 8. AOB

None. The call closed at the top of the hour. Some participants moved on to the eKYC & IDA WG call.

**Next week's agenda (proposed):**

1. Grant Management — Issues #890 and #891
2. Post-quantum algorithms — Issue #736

---

## Action Items

| # | Action | Owner |
|---|---|---|
| 1 | Reword the note in PR #879: say it is guidance for clients, and recommend that ASes wanting to support user confirmation accept `id_token_hint` (including expired ID Tokens) | Dave Tonge |
| 2 | Rework PR #877 (PKCE downgrade) to remove the unrelated CIBA / native-application content picked up in merges | Dave Tonge |
| 3 | Complete editorial PR #893 (re-create the stacked implementation-advice PRs against `main`) | Dave Tonge, with Joseph Heenan / Nat Sakimura |
| 4 | Publish the draft to openid.net/specs as `-00` | Nat Sakimura / Dave Tonge |
| 5 | Review draft-ietf-oauth-deferred-token-response against the gaps in #890 and #891; bring questions and proposals to the WG, then a PR | Jonathan Lema, Rodrigo Escapa (Minsait) |
| 6 | Read #890 and #891 and come ready to decide whether to include the changes before Grant Management goes to Final | All WG members; Dave Tonge to lead |
| 7 | Consider how deferred token response interacts with Grant Management (e.g. returning `grant_management_id` while pending) | WG (raised by Joseph Heenan) |
| 8 | Email Minsait to request Chilean sandbox access, if interested | Interested WG members |
| 9 | Publish the agreed FAPI 1.0 errata text (pointing to the IANA registry instead of hard-coded algorithms) to openid.net/specs | Nat Sakimura / editors |
| 10 | Prepare a post-quantum discussion on #736 for next week, covering FAPI 1.0 Advanced and FAPI 2.0 | Peter Stanley, Nat Sakimura, Joseph Heenan |
| 11 | Co-chairs to confirm with Elizabeth Garber whether the WG will meet alongside the 2027 OIDF Global Conference in London | Nat Sakimura / Dave Tonge |

---

## References

| Item | Link |
|---|---|
| PR #893 — Editorial (stacked implementation-advice PRs against `main`) | <https://github.com/openid/fapi/pull/893> |
| PR #879 — Confirming the same end user | <https://github.com/openid/fapi/pull/879> |
| PR #877 — PKCE downgrade | <https://github.com/openid/fapi/pull/877> |
| Issue #890 — Grant Management: multi-party authorization (joint signing) | <https://github.com/openid/fapi/issues/890> |
| Issue #891 — Grant Management: user-authenticated revocation of a single grant | <https://github.com/openid/fapi/issues/891> |
| Issue #736 — FAPI & Post-quantum cryptography | <https://github.com/openid/fapi/issues/736> |
| draft-ietf-oauth-deferred-token-response | <https://datatracker.ietf.org/doc/draft-ietf-oauth-deferred-token-response/> |
| RFC 9700 — OAuth 2.0 Security Best Current Practice | <https://www.rfc-editor.org/rfc/rfc9700> |
| 2027 OIDF Global Conference | <https://openid.net/conference/> |
| 2027 Board election announcement | <https://openid.net/announcing-the-2027-openid-foundation-community-representatives-election/> |
| Public review — OpenID Federation for Wallet Architectures | <https://openid.net/public-review-period-for-proposed-implementers-draft-of-openid-federation-for-wallet-architectures/> |
| OIDF policies | <https://openid.net/policies> |

---

## Editorial Flags

1. **Craig Borysowich — affiliation.** He joined (and left at ~00:57) without his affiliation shown in chat. Please supply it.
2. **Peruvian regulator.** The transcript reads "CMF in Chile and **SVS** in Peru". This is most likely the **SBS** (Superintendencia de Banca, Seguros y AFP), but please confirm.
3. **Speaker of the PR #879 feedback.** The transcript reads "both of you, Steve". The comments (unclear whether the note targets the client or the AS; ASes should accept `id_token_hint` and expired ID Tokens) are most likely from Joseph Heenan. Please confirm.
4. **Which draft goes to openid.net/specs as `-00`.** The transcript is garbled here. Given the context (the implementation-advice PRs), it is probably the FAPI 2.0 implementation advice document. Please confirm.
5. **Peru — "only with radial flow".** Rendered as "redirect flow only". Please confirm.
6. **"Blocked by the 5.4 in the RFEC".** Taken to mean §5.4 of the Grant Management specification (revocation). Please confirm the document and section.
7. **"Issue 45".** Cited twice (who can revoke; authenticated user vs. holder). The issue number may be wrong, or it may be an older issue carried over from Bitbucket. Please confirm and link.
8. **Sandbox offer — "Also with HTTP… TPP saying not true".** Rendered as the Chilean sandbox implementing HTTP message signing. Please confirm.
9. **Chrome blocking P-256 certificates from March.** Recorded as stated by Nat, without verification. Please check the wording, scope (root/intermediate, which trust store) and date before publication.
10. **"p.5 12".** Rendered as P-521, the NIST curve; the transcript says "512". Please confirm.
