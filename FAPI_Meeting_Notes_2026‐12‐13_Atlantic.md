# FAPI Working Group — Atlantic Call

**Date:** 2026-12-16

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
| Hideki Ikeda | Authlete |
| Filip Skokan | Okta |
| Bjorn Hjelm | Yubico |
| Brian Campbell | Ping Identity |
| John Bradley | Yubico *(joined at about 14:53 UTC)* |
| Peter Stanley | Open Banking Limited |
| Christopher Robbertse | Open Banking Limited |
| Robert Gallagher | Mastercard |
| Matthew Murphy | Mastercard |
| Jonathan Lema | MBC (formerly Minsait) |
| Rodrigo Escapa | MBC (formerly Minsait) |

**Regrets:** Mike Leszcz (OIDF)

---

## Agenda

1. Roll Call (Dave/Nat)
2. Adoption of Agenda (Dave/Nat)
3. Events (Mike L.)
4. External Orgs & Liaisons (Mike L.)
5. PRs (Dave)
6. Issues (Dave/Nat)
    - 6.1 Cryptoagility (esp. around P-256) and PQC Discussion (#736, #844, #892)
    - 6.2 Grant Management (#889, #890, #891)
    - 6.3 FAPI1 private_key_jwt aud changes in certification tools (#848)
    - 6.4 Other issues
7. AOB (Nat)

---

## Summary of Outcomes

- **Blog post on P-256 and PQC.** The WG agreed to publish a short post on openid.net. Its message: do not panic, the WG is aware of the issues and is working on them. Nat will draft it with Joseph and circulate it for comment.
- **ES256.** There was support for allowing larger curves and for treating ES256 as deprecated rather than prohibited. No spec text was agreed.
- **Hard-coded algorithms.** Several participants want to move away from them, but how to do so remains open and needs a further call.
- **Grant Management.** MBC will add the choices made in its sandbox to the issues. Discussion continues on the tickets and the mailing list.
- **PRs #879 and #877.** Both need reviews before the implementation advice document can go to Implementer's Draft.
- **Next call.** The 2026-12-23 call is cancelled unless members ask on the mailing list for it to be reinstated.

---

## 1. Roll Call

Attendees recorded their names in the chat.

---

## 2. Adoption of Agenda

Nat said there would probably be no time for additional topics. Bjorn Hjelm asked for WG feedback on issue [#892](https://github.com/openid/fapi/issues/892), which was already listed under item 6.1. The agenda was adopted without changes.

---

## 3. Events

No updates. Mike Leszcz had sent regrets, and no one else raised an event.

---

## 4. External Orgs & Liaisons

No updates.

---

## 5. Pull Requests (Dave Tonge)

| PR | Subject | Status |
|---|---|---|
| [#893](https://github.com/openid/fapi/pull/893) | Editorial: re-creates already-approved implementation-advice PRs against `main` | Approved by Joseph. Dave will merge it after the call. |
| [#879](https://github.com/openid/fapi/pull/879) | Confirming the same end user | Reworded after last week's discussion to clarify what is asked of clients and of authorization servers. **Review needed.** |
| [#877](https://github.com/openid/fapi/pull/877) | PKCE downgrade | **Review needed.** |

No comments on #879 or #877 were raised on the call.

Dave would like both merged before the first Implementer's Draft of the document, since none has been published yet. Nat confirmed the next steps: publish the document to openid.net/specs, then hold a Working Group Last Call.

---

## 6. Issues

### 6.1 Cryptoagility and Post-Quantum Cryptography — Issues [#736](https://github.com/openid/fapi/issues/736), [#844](https://github.com/openid/fapi/issues/844), [#892](https://github.com/openid/fapi/issues/892)

#### Two separate Chrome changes

Nat opened with what he considers the most urgent check for ecosystems: whether their **root or intermediate** certificates (not leaf certificates) use P-256. Chrome and others will start blocking these from 2027-03-15.

Peter Stanley clarified that #892 is a different matter. It concerns the removal of the **client authentication EKU** (`clientAuth`), not P-256. Nat agreed that they are separate topics.

> **Editor's note (not discussed on the call).** Published sources confirm both changes, with the same date of 2027-03-15. Chrome intends to stop trusting P-256 CA keys in chains that lead to the Chrome Root Store; locally trusted private PKIs are not affected ([Google](https://blog.google/security/keeping-https-connections-safe-in-chrome/)). Separately, newly issued publicly trusted TLS certificates must assert `serverAuth` only ([DigiCert](https://knowledge.digicert.com/alerts/sunsetting-client-authentication-eku-from-digicert-public-tls-certificates)).

#### #892 — Removal of the client authentication EKU

Bjorn explained that the issue was first raised in the iGov WG and then reposted to FAPI by Tom Clancy (MITRE). The iGov OAuth 2.0 profile uses many FAPI design principles, so iGov would like FAPI's guidance on how to replace the affected certificates.

- **UK (Peter Stanley).** The UK uses a private CA and intends to continue using this EKU as it does today. Peter stressed that he is not the certificate expert. He will ask Annette Foster, who could not attend, to record the UK position in the issue.
- **Chile and Peru (Jonathan Lema).** Both discussed the issue and plan to stay with the current specification unless the WG advises otherwise. They are still building their ecosystems, and any change would have to be justified to participants. Bjorn invited Jonathan to add this to the issue.
- **Bjorn** observed that migration effort matters as much as the technology, and that iGov has heard similar concerns about moving away from P-256.

The issue stays open for further comments.

#### Client behaviour and conformance testing

Specifications say clients should ignore algorithms they do not know, but some clients break when they meet one. The WG has already discussed the need to test for this. Joseph Heenan confirmed that the conformance suite now covers it with a warning. He suggested also including **P-384 keys**, since many will probably appear soon. He knows of no client that fails on an ES384 key, but the test should be complete. Nat agreed.

#### ES256 in the FAPI specifications

Nat said the specs currently require ES256 and that the WG should stop doing so. A short-term step would be to move to ES384 and ES512 (P-384 and P-521). Keys and signatures would not grow much, and this would buy time for more fundamental work.

Peter confirmed that the text in question includes **FAPI 1.0 Advanced §8.6**, which requires PS256 or ES256. Joseph noted that only ES256 is being considered for replacement; **PS256 would stay**.

**Hard-coded values or an external reference?**

- **Peter** noted that hard-coded algorithms force a spec update whenever one is broken or superseded. He asked whether the spec could point elsewhere, as it now does with BCP 195 for TLS.
- **Joseph** said the obvious target, the IANA registry, has not yet deprecated ES256, and he does not think it recommends ES384 either. Changing it needs an RFC, which he believes takes at least six months. Mike Jones has started a draft on ES256 deprecation. The FAPI WG could publish an update in roughly three months, or slightly longer given the holidays.
- **Nat** would like to use a registry but noted that registries list many algorithms. That suits an allow list. Mandatory-to-implement requirements may need a narrower set.

**UK impact and scope of an update.** Peter does not expect a move to larger curves to affect the UK significantly, subject to internal validation, and is broadly supportive. He asked that any FAPI 1.0 update, whether an erratum or a "FAPI 1.1", also include the other outstanding changes, such as replacing the TLS details with a reference to BCP 195, so that this is done once.

**How urgent is it for JWTs?**

- **Dave** asked whether JWT algorithms need to change at all now. FAPI's JWTs are mostly short-lived and used for authentication, so they carry no "harvest now, decrypt later" risk, unlike TLS traffic. He sees post-quantum algorithms for JWTs as the better long-term solution and asked that any communication make this distinction clear.
- **Nat** does not see a real risk at this point. A classical attack is rumoured to reduce P-256 from 128-bit security to about 80–85 bits. Even so, an attack would not be economical within the required period if keys are rotated fast enough. Attacks may improve, however.
- **Filip Skokan** pointed out that the JWT is short-lived but the key is not.
- **Nat** added that some signed objects may be kept as evidence, such as pushed authorization requests, RAR data, or HTTP signatures used for non-repudiation. These need a longer-term view. Time-stamping is one option, and future implementation guidance could cover the topic.

**Deprecate rather than prohibit.** Joseph suggested deprecating ES256 instead of making it a "must not". New ecosystems should probably deploy ES384, while existing ones should not be pushed out of compliance and could tighten key rotation as an alternative mitigation. He added that at least two ecosystems plan to roll out FAPI 2.0 soon, and that the current text limits those choosing elliptic curves to P-256. It would be perverse not to allow them larger keys.

Jonathan said Chile and Peru see no need to change in the short term. They follow the FAPI WG and would change if it did; otherwise they depend on their governments' cybersecurity rules.

#### Post-quantum algorithms

- **Joseph** said the WG still needs to discuss whether to use hybrid algorithms or go straight to ML-DSA.
- **Nat** cautioned that the cryptanalysis of ML-DSA is less mature than that of classical algorithms. Larger keys and signatures could also exceed infrastructure limits, such as the 8K limit he cited for AWS CloudFront.
- **Filip** argued that the WG should not constrain itself to limits designed for pre-quantum signatures. The whole internet faces this problem, and infrastructure providers will have to adapt. He expects it to be a concern today but not in half a year. Nat agreed that it is a matter of timing.
- **Filip** also opposed another hard-coded algorithm list. Regulators differ: some will want composites and others pure ML-DSA. Because FAPI serves a wide audience, it will have to allow nearly everything.

#### Communication to ecosystems

Peter said people want clarity, not necessarily action, and the worst option is to tell them nothing. Joseph proposed a blog post on openid.net or a document in the Git repository. Peter, Bjorn and Nat preferred the blog post as more authoritative and easier to circulate.

**Outcome:** Consensus on a short blog post. Nat will draft it with Joseph and circulate it to the WG. The discussion resumed in Section 8 after John Bradley joined.

### 6.2 Grant Management — Issues [#889](https://github.com/openid/fapi/issues/889), [#890](https://github.com/openid/fapi/issues/890), [#891](https://github.com/openid/fapi/issues/891)

Jonathan said MBC (formerly Minsait) had sent Mike an updated presentation two days earlier. It shows the flows, with comments at each point where the specification has a gap. It had not reached the mailing list, so Rodrigo Escapa shared it in the chat and Nat will distribute it to the list. MBC has also answered a question raised in one of the issues.

Nat considers the issue real. He has some leanings among the options proposed in #891 (A to E) but wanted to hear from the WG first. No comments were raised.

Jonathan explained that MBC has already implemented Grant Management in its sandbox and made choices on some of these points. Nat asked for those choices to be added to the issues as guidance for the WG. MBC will do so and can also give a live demo.

**Outcome:** Discussion continues on the issues and the mailing list until calls resume in the new year.

### 6.3 FAPI 1.0 `private_key_jwt` audience changes in certification tools — Issue [#848](https://github.com/openid/fapi/issues/848)

Not discussed for lack of time.

### 6.4 Other issues

None discussed.

---

## 7. AOB

None.

---

## 8. Continued Discussion on P-256 and PQC

John Bradley joined at Nat's invitation shortly before the scheduled end. The discussion ran about 25 minutes over, and some participants may have left by then.

### Threat landscape (John Bradley)

John stressed that parts of what follows are hypothetical, and that he has no access to the classified findings said to lie behind recent announcements.

- **Signing and encryption differ.** Data encrypted only with pre-quantum cryptography will eventually be compromised; it is a matter of time and money. Fast key rotation does not help there, but it does help for signed objects with a fixed lifetime.
- **Pre-computation.** One theoretical classical attack on elliptic curves involves a very expensive one-time computation for the whole curve, after which each individual key is much cheaper to break. Brian Campbell questioned the details. John compared the idea to rainbow tables and said he does not know whether anyone has done it.
- **P-256 is not known to be broken.** John was not claiming that it is, only that large organizations are reacting as if it were. Several large vendors are reducing their use of P-256 and speeding up post-quantum deployment. Brian questioned how far this applies to some of them.
- **RSA** does not appear to be as immediately affected.
- **NIST** is updating its post-quantum transition guidance. John does not know the details and will inform people when he can.
- **Pace of change.** AI is accelerating both cryptanalysis and quantum error correction. No algorithm should be expected to last a decade, and ML-DSA will not be sufficient forever.

### Implications for specifications

- **Brian** suggested that the FAPI WG start by no longer writing specific algorithms directly into its specs, and that it reconsider the requirements to use ES256 or PS256, although he sees PS256 itself as fine.
- **John** agreed. Specifications should focus on algorithm agility: key lifetimes, key strength, migration paths, and greasing so that implementations do not fail on unknown values. Switching to P-384 alone is not a lasting answer. Anyone with good reason not to use P-256 should not be forced to use it.
- **Related work elsewhere.** John has raised with the IETF chairs and area director whether new registrations based on 256-bit curves are advisable now. He said that, among the composites, only those using P-384 moved ahead to pre-registration in the JOSE and COSE registries. He is also working on adding Brainpool curves to FIDO, and with NIST on a fixed-point version of FN-DSA.

### Blog post revisited

- **Brian** found a calming message hard to reconcile with what John had described and urged caution. He does not think the WG can claim to know what is going on. He also advised coordinating with the OIDF Executive Director's messaging on the subject.
- **Nat** still sees value in the post. Its message would be: do not panic, but be appropriately concerned and prepare. The sky is not falling, yet moving to PQC is not easy and depends on infrastructure changes. He suggested also saying that the WG is moving away from hard-coding algorithms in its specs.
- **Peter** objected to that last point, as the WG had not agreed to it. He had understood that keeping algorithms in the spec might be the better short-term choice, because no external reference can be updated quickly enough. Hard-coding does not feel right, but neither does depending on a body that takes a year to make a change. A middle ground needs a separate call. The post should be close to a **holding statement**: the issues are acknowledged, things are not broken yet, the WG is working on them, and these are the impacts being considered. It should not commit OIDF to anything further.
- **Nat** accepted this as fair. The post will be short, under about 70 lines. He will circulate a first draft and ask Brian and John in particular to review it.

---

## 9. Next Call

The 2026-12-23 call is cancelled, and calls are expected to resume in the new year. Anyone who wants the 2026-12-23 call reinstated should say so on the mailing list.

**Carried forward:**

1. Algorithm requirements: hard-coded values or an external reference, and the status of ES256 (#736, #844)
2. Hybrid algorithms or pure ML-DSA (#736)
3. Grant Management (#889, #890, #891)
4. `private_key_jwt` audience changes in certification tools (#848)

The meeting was adjourned at about 15:25 UTC.

---

## Action Items

| # | Action | Owner |
|---|---|---|
| 1 | Draft a short blog post on P-256 and PQC, and circulate it to the WG | Nat Sakimura, Joseph Heenan |
| 2 | Review the blog post draft promptly | All WG members; Brian Campbell and John Bradley in particular |
| 3 | Coordinate the blog post with the OIDF Executive Director's messaging (suggested by Brian) | Nat Sakimura |
| 4 | Merge PR [#893](https://github.com/openid/fapi/pull/893) | Dave Tonge |
| 5 | Review PRs [#879](https://github.com/openid/fapi/pull/879) and [#877](https://github.com/openid/fapi/pull/877) | All WG members |
| 6 | Once those PRs are merged, publish the document to openid.net/specs and start a WG Last Call for the first Implementer's Draft | Dave Tonge, Nat Sakimura |
| 7 | Ask Annette Foster to add the UK position on the client authentication EKU to [#892](https://github.com/openid/fapi/issues/892) | Peter Stanley |
| 8 | Add the Chile and Peru position to [#892](https://github.com/openid/fapi/issues/892) (invited by Bjorn) | Jonathan Lema |
| 9 | Consider adding P-384 keys to the conformance suite's unknown-algorithm test | Joseph Heenan |
| 10 | Add the choices made in the sandbox to the Grant Management issues | Jonathan Lema, Rodrigo Escapa |
| 11 | Distribute MBC's presentation to the mailing list | Nat Sakimura |
| 12 | Comment on [#889](https://github.com/openid/fapi/issues/889), [#890](https://github.com/openid/fapi/issues/890) and [#891](https://github.com/openid/fapi/issues/891), including the options in #891 | All WG members |

---

## References

| Item | Link |
|---|---|
| Issue #736 — FAPI & Post-quantum cryptography | <https://github.com/openid/fapi/issues/736> |
| Issue #844 — discussed with #736 under cryptoagility | <https://github.com/openid/fapi/issues/844> |
| Issue #848 — FAPI 1.0 `private_key_jwt` audience changes in certification tools | <https://github.com/openid/fapi/issues/848> |
| Issue #889 — Grant Management | <https://github.com/openid/fapi/issues/889> |
| Issue #890 — Grant Management: multi-party authorization (joint signing) | <https://github.com/openid/fapi/issues/890> |
| Issue #891 — Grant Management: user-authenticated revocation of a single grant | <https://github.com/openid/fapi/issues/891> |
| Issue #892 — Removal of the client authentication EKU | <https://github.com/openid/fapi/issues/892> |
| PR #877 — PKCE downgrade | <https://github.com/openid/fapi/pull/877> |
| PR #879 — Confirming the same end user | <https://github.com/openid/fapi/pull/879> |
| PR #893 — Editorial | <https://github.com/openid/fapi/pull/893> |
