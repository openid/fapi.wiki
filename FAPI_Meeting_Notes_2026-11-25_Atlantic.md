# FAPI Working Group — Atlantic Call

**Date:** 2026-11-25

**Time:** 14:00 UTC

**Location:** Zoom

**Chair:** Nat Sakimura (NAT.Consulting / Authlete)

**Co-Chair:** — (Dave Tonge (Moneyhub) not present)

---

## Attendees

| Name | Affiliation |
|---|---|
| Nat Sakimura | NAT.Consulting / Authlete |
| Peter Stanley | Open Banking Limited |
| Christopher Robbertse | Open Banking Limited |
| Łukasz Jaromin | Raidiam |
| Matthew Murphy | Mastercard |
| Hideki Ikeda | Authlete |

Attendance was low because of the US holiday period, so most US participants did not join.

---

## Agenda

1. Roll Call (Dave/Nat)
2. Adoption of Agenda (Dave/Nat)
3. Events (Mike L.)
4. External Orgs & Liaisons (Mike L.)
    - Canada: Consumer-Driven Banking Framework
    - Australia: CDR consultation
    - Other orgs / countries
5. PRs (Dave)
6. Issues (Dave)
7. AOB (Nat)
    - 7.1 Holiday calendar

---

## 1. Roll Call

Nat opened the call at about 14:03 UTC and showed the OIDF Note Well. Participants entered their names in the chat for the roll call.

## 2. Adoption of Agenda

Nobody asked to add anything, so the agenda was adopted as posted.

## 3. Events

Nothing new since last week. Nat asked participants to tell him about any new events.

## 4. External Orgs & Liaisons

### 4.1 Canada — Consumer-Driven Banking Framework

Nat reported that the Department of Finance Canada [announced the next steps for implementing the Consumer-Driven Banking Framework](https://www.canada.ca/en/department-finance/news/2026/11/canada-takes-next-steps-in-implementing-the-consumer-driven-banking-framework.html) on 2026-11-20. The announcement names Financial Data Exchange (FDX) as the technical standards body. Technical standards will be developed in an FDX body called the Canada Council, which is made up only of Canadian residents and companies, so that the standard is developed under Canadian sovereignty while staying interoperable. Participants had nothing to add.

### 4.2 Australia — CDR Formal Consultation (FAPI 2.0 Alignment)

Dima Postnikov sent an email to the mailing list a few hours before the call about the CDR formal consultation on FAPI 2.0 alignment. He also created a [Google Doc for collecting the WG's response](https://docs.google.com/document/d/1m3WnVy0IlxBxPSrFvPGY_6rvEJO1KKZO2fqDJjSSkBg/edit?tab=t.0#heading=h.1bjl0jdvh3nk). Participants without comment access should request it from Dima.

The consultation deadline has been extended from this week to **2026-12-03 (Australian time)**, which is 2026-12-02 in many other time zones. The WG wants to reach a conclusion within the next few days, so Nat asked participants to add comments to the [Google Doc](https://docs.google.com/document/d/1m3WnVy0IlxBxPSrFvPGY_6rvEJO1KKZO2fqDJjSSkBg/edit?tab=t.0#heading=h.1bjl0jdvh3nk). Discussion can also continue on the mailing list. The document was not reviewed during the call.

#### Draft recommendation: drop `x-fapi-end-user-present`

Nat pasted the draft recommendation in the chat. It is Dima's proposal, and Dima wanted to know whether there are working implementations of this kind of signal, for example in the UK or Brazil. The recommendation says:

- The `x-fapi-end-user-present` header is an unverifiable assertion by the client, just like the `x-fapi-customer-ip-address` and `x-fapi-auth-date` headers it replaces.
- A Data Holder cannot check whether the customer is actually present, so it cannot enforce anything based on the header.
- Experience shows that most participants have not implemented the earlier headers properly.
- The WG should therefore drop the new header rather than add it, and should not rely on any client-asserted presence signal for security or non-functional requirement purposes.

**UK perspective (Peter Stanley):**

- The UK has a hard regulatory requirement: the TPP must tell the ASPSP whether the customer is present when it makes an API call. A TPP may make only **four unattended calls in a 24-hour period**, so a fifth call needs some way to show that the customer is present.
- The UK ecosystem uses the (now deprecated) `x-fapi-customer-ip-address` header to carry this signal. Peter noted that after eight years he still has to explain that this header is how presence is conveyed. A clear end-user-present header would be easier to understand and use, and would meet the requirement directly. He would like to move to it.
- Being unverifiable is not a problem in the UK. TPPs are regulated entities. If an ASPSP doubts a TPP, it can take the matter up with the TPP and then with the regulator. A regulator asks for evidence, and the evidence is the records and logs showing the header and its value. The system is trust-based, but the header is still useful.
- Removing the header from the security profile does not remove the need. It only pushes the problem somewhere else, and the replacement would be just as unverifiable. If the replacement had to go into a jurisdiction's own API standard, the change would be slow: in the UK, publishing a standards uplift takes about a year, with heavy governance and ecosystem consultation.
- Peter recognised Dima's point about unverifiable assertions. If the header is removed, though, something verifiable should replace it. His guidance was not to make things too complex when the current approach already works. **His ask: do not remove the header.** He offered to discuss the UK use case and its regulatory driver further, including with Dima.

Nat asked whether an IP address might be better than a simple flag. Peter replied that the requirement is to know whether the customer is present, not where they are transacting from. An IP address puts the burden of validation on the ASPSP (for example, telling a residential address from a cloud-hosted one), and he suspects few ASPSPs actually do that validation. ASPSPs would likely prefer a plain yes/no presence indicator.

**Further discussion:**

- Łukasz Jaromin said the long-term solution is probably an agentic profile of FAPI, or something similar, in which this information is digitally verifiable. If the header is kept, the spec should at least add notes saying the mechanism is not ideal.
- Nat compared it to the User Verified (UV) flag in FIDO: something always has to be trusted, and the question is where the trust anchor sits. In a regulated ecosystem like the UK, the trust anchor could be the TPP. The TPP might verify the user (for example with FIDO) and pass the result to the bank in a header. Ideally that value would be signed, but it should also stay simple, so there is a trade-off.
- Nat said he would record this feedback in the meeting notes so Dima can read it before chairing the Pacific call the next day.

#### Agentic ecosystems and the WG's scope

Nat suggested that the WG start thinking about what it can do for agentic ecosystems. He noted:

- Interest in CIBA (Client-Initiated Backchannel Authentication) has returned, because people want user authentication and approvals while the user is not online, for example through push notifications.
- Some agentic ecosystems are moving towards mTLS-style mechanisms, which look somewhat like FAPI. They could reuse a lot of the FAPI conformance test suite, so there is some synergy.

Łukasz asked whether agentic work now belongs to the newly announced AAuth WG. For example, would a FAPI flavour of the MCP protocol be in scope for the FAPI WG or for the AAuth WG? He also asked whether the AAuth WG is the home only for Dick Hardt's draft or for all agentic work at OIDF, with the AAuth/OAuth resemblance being just a similarity in naming.

Nat said he thought such work would belong in the FAPI WG. The AAuth WG's charter is to create a new protocol that does not depend on OAuth. Groups can coordinate, and one group having a label does not stop other groups from working on the subject from their own point of view. Nat had not yet read Dick's draft. He compared the approach to GNAP, which started from OAuth but aimed to be independent of it, became an IETF RFC, and has not gained much traction.

Łukasz said it is really a philosophical question for the community: build something new, or assemble a protocol from existing standards that are already deployed and working. Both can legitimately coexist. Nat agreed, pointing to SAML and OpenID Connect coexisting for many years for many years, and said the market will decide. In "blue ocean" cases you can drop legacy baggage and possibly end up with something much simpler. In many real cases the baggage has to be carried, and then the assumption of simplicity no longer holds. Nat mentioned AIMS in the IETF WIMSE working group, which combines existing protocols and standards rather than creating a new one, to meet the current reality of the agentic internet. He said this approach makes sense to him, while he still needs to get his head around a completely new protocol.

If the WG wants to create a FAPI profile for MCP, ACP or similar protocols, it can do so and present it to the relevant groups (MCP, ACP, UCP) and see how it is received and adopted.

### 4.3 Other orgs / countries

No other updates.

## 5. PRs

Without Dave Tonge, the [open PRs](https://github.com/openid/fapi/pulls) were reviewed only briefly. Some are waiting for approvals and some are failing tests. Nat said the PRs should be merged and pushed to the specs repository soon, and he will talk with Dave about how to get this done in this round. Participants are welcome to add comments or request changes on the PRs.

## 6. Issues

No new [issues](https://github.com/openid/fapi/issues). Nat asked participants to comment on the open issues so that some of them can be closed next week.

### 6.1 Publication of the updated FAPI 1.0 Part 2 (Advanced) — TLS cipher suites

Peter Stanley raised the publication of the updated FAPI 1.0 Advanced (Part 2) specification:

- In the [GitHub copy, Section 8.5 (TLS considerations)](https://github.com/openid/fapi/blob/master/FAPI_1.0/openid-financial-api-part-2-1_0.md#85-tls-considerations) no longer has the explicit cipher suite list and refers only to BCP 195.
- The [final version published on openid.net](https://openid.net/specs/openid-financial-api-part-2-1_0-11.html) still has the old cipher list, which includes two deprecated suites. Implementers are still confused and keep asking which ciphers to use. Peter tells them to ignore the list in the spec and follow BCP 195.
- He asked when the updated text will be published, and whether it will be errata or a version 1.1.

Nat said it will be **errata**. An updated version from April 2026 has been published as **Draft 11** (status on the [OpenID specs dashboard](https://sakimura.github.io/openid-specs-dashboard/#wg=FAPI&spec=openid-financial-api-part-2-1_0)). Once the related issues are confirmed closed, the WG can move towards errata publication: a WG Last Call on the mailing list, then the final vote. Nat asked participants to review Draft 11 again to make sure it is acceptable.

Peter said there will be ecosystem questions about how publication is handled and what it means for conformance. He was not looking for answers today, only flagging that the ecosystem will need to be managed. He will raise Draft 11 with the UK ecosystem at his next session in about two weeks and ask participants to review it. They can send comments through him or attend the WG directly. He hopes to get at least an informal acknowledgement that they are happy if no issues are found (not a formal approval). Because of the holidays he does not expect feedback before the New Year. Nat said this is fine and there is no rush.

## 7. AOB

### 7.1 Holiday calendar

- The calls on **2026-12-30** and **2027-01-06** had already been cancelled.
- Nat proposed also cancelling **2026-12-23**. There was no pushback, and Peter said he would not attend that day anyway. Nat sent the cancellation notice during the call.

The call closed at about 14:43 UTC. The next Atlantic call is expected on 2026-12-02.

---

## Action Items

| # | Action | Owner |
|---|---|---|
| 1 | Add comments to the [CDR consultation response Google Doc](https://docs.google.com/document/d/1m3WnVy0IlxBxPSrFvPGY_6rvEJO1KKZO2fqDJjSSkBg/edit?tab=t.0#heading=h.1bjl0jdvh3nk) before the extended deadline (2026-12-03, Australian time); request comment access from Dima if needed | All participants |
| 2 | Relay the UK feedback on `x-fapi-end-user-present` (keep the header; regulatory use for customer presence) to Dima through these notes, ahead of the Pacific call | Nat Sakimura |
| 3 | Consider adding non-normative notes on the limitations of client-asserted presence signals if the header is kept | Dima Postnikov / WG |
| 4 | Discuss the UK customer-presence use case and regulatory driver with Dima (offered) | Peter Stanley |
| 5 | Talk with Dave Tonge about merging the [open PRs](https://github.com/openid/fapi/pulls) and pushing them to the specs repository | Nat Sakimura |
| 6 | Comment on [open GitHub issues](https://github.com/openid/fapi/issues) so some can be closed next week | All participants |
| 7 | Review FAPI 1.0 Part 2 Draft 11 (errata) | All participants |
| 8 | Raise Draft 11 with the UK ecosystem for review at the next session (in about two weeks); collect acknowledgement or feedback (likely after the New Year) | Peter Stanley |
| 9 | Once the related issues are closed, propose WG Last Call for the FAPI 1.0 Part 2 errata on the mailing list, then the final vote | Nat Sakimura |
| 10 | Cancel the 2026-12-23 call (done during the call) | Nat Sakimura |

---

## References

| Item | Link |
|---|---|
| Department of Finance Canada — next steps on the Consumer-Driven Banking Framework | https://www.canada.ca/en/department-finance/news/2026/11/canada-takes-next-steps-in-implementing-the-consumer-driven-banking-framework.html |
| WG response to CDR consultation (Google Doc) | https://docs.google.com/document/d/1m3WnVy0IlxBxPSrFvPGY_6rvEJO1KKZO2fqDJjSSkBg/edit?tab=t.0#heading=h.1bjl0jdvh3nk |
| FAPI pull requests | https://github.com/openid/fapi/pulls |
| FAPI issues | https://github.com/openid/fapi/issues |
| FAPI 1.0 Part 2, Section 8.5 TLS considerations (GitHub) | https://github.com/openid/fapi/blob/master/FAPI_1.0/openid-financial-api-part-2-1_0.md#85-tls-considerations |
| FAPI 1.0 Part 2: Advanced — Final (openid.net) | https://openid.net/specs/openid-financial-api-part-2-1_0-11.html |
| OpenID specs dashboard — FAPI 1.0 Part 2 | https://sakimura.github.io/openid-specs-dashboard/#wg=FAPI&spec=openid-financial-api-part-2-1_0 |

