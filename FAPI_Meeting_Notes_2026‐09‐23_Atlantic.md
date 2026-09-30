# FAPI Working Group — Atlantic Call

**Date:** 2026-09-23

**Time:** 14:00 UTC

**Location:** Zoom

**Chair:** Nat Sakimura (NAT.Consulting / Authlete)

**Co-Chair:** Dave Tonge (Moneyhub) — not present

---

## 1. Roll Call

| Name | Affiliation |
|---|---|
| Nat Sakimura | NAT.Consulting / Authlete |
| Mike Leszcz | OpenID Foundation (OIDF) |
| Joseph Heenan | OIDF / Authlete |
| Hideki Ikeda | Authlete |
| Filip Skokan | Okta |
| Brian Campbell | Ping Identity  |
| Bjorn Hjelm | Yubico |
| Peter Stanley | Open Banking Limited |
| Imran Ulghar | Open Banking Limited |
| Christopher Robbertse | Open Banking Limited |
| Robert Gallagher | Mastercard |
| Ashmita Chakraborty | Individual contributor |
| Kin Lane |  |

Filip Skokan and Brian Campbell did not enter their names in the chat but participated in the discussion. Filip Skokan left the call at approximately 00:55.

## 2. Adoption of Agenda

The agenda as distributed was adopted without additions:

1. Roll Call (Dave/Nat)
2. Adoption of Agenda (Dave/Nat)
3. Events (Mike L.)
4. External Orgs & Liaisons (Mike L.)
5. PRs (Dave)
6. Issues (Dave)
7. AOB (Nat)

Nat Sakimura chaired the call in Dave Tonge's absence. The OIDF note well was displayed at the start of the call; all policies are available at openid.net/policies.

## 3. Events

Mike Leszcz posted the events list to the chat and highlighted the following:

- The OIDF Workshop prior to IIW Fall 2026 on 2026-11-02 now has a confirmed host: CrowdStrike, in Sunnyvale. Registration will open very soon.
- The Finance of Tomorrow event in Rio de Janeiro, previously scheduled for 2026-11-17/18 and flagged as a possible venue for adjacent meetings, has been moved to March 2027.
- The 2027 OIDF Global Conference will take place in London. The Call for Proposals is open and the content committee is actively meeting; anyone interested in presenting is encouraged to submit. 
- OIDF staff are preparing the 2027 events calendar. Events to be added should be sent to mike.leszcz@oidf.org.

Full events list as posted:

- 2026-10-19 to 2026-10-21 — FIDO Authenticate 2026 — Carlsbad, CA
- 2026-11-02 — OIDF Workshop prior to IIW Fall 2026 — CrowdStrike, Sunnyvale
- 2026-11-03 to 2026-11-05 — IIW Fall 2026 — Mountain View
- 2026-11-14 to 2026-11-20 — IETF 127 — San Francisco
- ~~2026-11-17 to 2026-11-18 — Finance of Tomorrow — Rio de Janeiro~~ — moved to March 2027
- 2026-12-07 to 2026-12-09 — Gartner IAM US — Las Vegas
- 2027-02-02 to 2027-02-04 — 2027 OIDF Global Conference — London (save the date)
    - Conference: https://openid.net/conference/
    - Call for Proposals: https://openid.net/oidf2027conference_call-for-proposals/

No other events were announced.

## 4. External Orgs & Liaisons

### 4.1 Peru

Mike Leszcz reported continued engagement with the Peruvian regulator, following earlier calls and a visit by John Bradley while he was in South America. A productive call with the regulator and its implementation partner took place on the morning of the meeting. Key points:

- OIDF will support the regulator by delivering an ecosystem outreach workshop, expected in October or the first half of November 2026. Mike will share details once available.
- Directed funding to support the Peruvian FAPI 2.0 profile was discussed.
- Per the chat, the Peruvian regulator was to publish its profile for feedback on 2026-09-24.
- Go-live is anticipated in 2027, with the first round of banks and financial institutions required to be certified by 2028-01-01.
- The regulator has selected an implementation partner that is also the implementation partner in Chile, with whom Domingos Creado, Mike, and other OIDF staff have been working closely. 

### 4.2 EMVCo — Agentic Payments

Nat Sakimura noted the liaison with EMVCo, which has issued a request for feedback on its framework for secure, interoperable, and scalable card-based agentic payments (link posted in chat). The feedback deadline is 2026-09-30. The OIDF board subcommittee is preparing a response. Participants may respond to EMVCo directly, or route input through the OIDF by contacting Nat or Dima Postnikov, who is leading the effort.

- https://www.businesswire.com/news/home/20260831704950/en/EMVCo-Requests-Feedback-on-Framework-for-Secure-Interoperable-and-Scalable-Card-Based-Agentic-Payments

### 4.3 Member Reminders and News

Mike Leszcz posted the following:

- **Specification vote:** The vote to approve the proposed OpenID Connect Ephemeral Subject Identifier 1.0 Final Specification is open through 2026-09-30. Members who have not yet voted are asked to do so to help reach quorum; abstain votes count towards quorum.
    - https://openid.net/foundation/members/polls/424
- **Technical Director:** The OIDF is recruiting a Technical Director. Interest has been strong, and Gail Hodges and Mike are scheduling first-round interviews. Referrals are welcome.
    - https://openid.net/openid-foundation-seeks-technical-director/

## 5. PRs

Nat Sakimura reviewed the open PR list (https://github.com/openid/fapi/pulls). Almost all open PRs relate to CIBA; these were deferred to the next call, when Dave Tonge is expected to attend.

### PR #870 — Grant Management 

- https://github.com/openid/fapi/pull/870

Dima Postnikov submitted a PR aligning timestamp value names to the `_at` suffix convention, e.g., `last_updated` → `last_updated_at`. This resolves an issue previously discussed by the WG. The substantive change is a single line; the other change is a minor housekeeping update.  Nat asked participants to review and approve the PR so that it can be merged.

## 6. Issues

Nat Sakimura reviewed the issue list (https://github.com/openid/fapi/issues). No new issues had been raised. The most recently updated issue was the OWASP-related issue, which Nat had updated during the previous call. 

### Issue #863 — Conformance suite: fetch and compare both metadata locations

- https://github.com/openid/fapi/issues/863

**Background.** Joseph Heenan explained that the issue arose from a question raised some weeks ago by the Australian Data Standards Body. Authorization server metadata can be published at two locations with different semantics when the issuer contains a path component:

- `/.well-known/openid-configuration`, defined by OpenID Connect Discovery, which the conformance tests generally look for; and
- `/.well-known/oauth-authorization-server`, defined by RFC 8414, which the conformance tests use by default for FAPI 2.0 without OpenID.

The proposal is for the conformance suite to fetch both locations and raise a **warning** if their contents differ. If one location returns an error (e.g., 404), the check would be skipped. The rationale is the WG's general view that metadata published in both places should be identical, since all OpenID-specific parameters are registered in the IANA OAuth Authorization Server Metadata registry.

**Initial discussion.** Nat Sakimura recalled prior discussion reaching broad agreement that both documents should have the same content, though the 404 handling had not been discussed. Filip Skokan agreed and raised an edge case he has seen in practice: one location redirecting to the other with an HTTP 302. As far as he recalls, only a 200 OK is an allowed successful response. Joseph noted that the conformance suite does not follow redirects, so such cases would be treated as returning no content to compare.

Nat asked whether the matter should be addressed in the specification or in implementation advice. Peter Stanley suggested the conformance warning itself serves as the advisory. As far as he could see, the specification does not require the two documents to match, but they should, so a warning is appropriate. He supported adding the warning as proposed in the issue.

**Relationship to #862.** Joseph noted that the underlying specification question is tracked separately in #862 (see below). Depending on how #862 lands, the suite could eventually apply something stronger than a warning in some cases, but the warning can proceed regardless. Joseph read the current FAPI 2.0 text ("shall distribute discovery metadata … via the metadata document as specified in [OIDD] and [RFC8414]") as expecting publication at both locations. Nat agreed this is the only correct reading. He observed that the specification is silent on content, and a mismatch could open the possibility of downgrade-style attacks. Because the underlying specifications are independent, neither says anything about the other.

Peter asked whether there is a risk of drift if both documents must be published but can be independently updated, and whether a failure would then be appropriate. Nat acknowledged that mismatches could technically emerge over time; for now, the proposal is a warning. Peter reiterated his support for a warning while noting that the text does not require the documents to be identical. Nat confirmed this, adding that OpenID Connect Discovery predates the OAuth metadata specification and therefore cannot address it.

**RFC 8414 compatibility text.** Joseph recalled that RFC 8414 refers to the OpenID mechanism in terms implying it was expected to be phased out. Nat read the relevant text from RFC 8414 Section 5 (Compatibility Notes). That section says that, in legacy environments where the OpenID Connect Discovery transformation is already in use, metadata for issuers with a path component may need to be published at both locations during a transition period. It also says clients should try the RFC 8414 location first and fall back to the OpenID location only on failure. Filip pointed out that this text concerns the path-transformation rule for issuers with a path component, not the choice of well-known suffix. Nat could not find text deprecating `openid-configuration` itself. Joseph agreed that the text effectively deprecates the OpenID path-building rule without deprecating another body's standard. He added that the conformance suite never looks for `openid-configuration` in the RFC 8414 form, which only matters when the issuer has a path.

**Tentative agreement.** Nat summarized that the WG appeared to agree that the contents should match and that the suite should warn if they do not. Joseph said a comment on the issue stating that the WG supports the proposed change would suffice for the conformance team.

**Objection — Brian Campbell.** Brian Campbell, who had been unable to speak earlier, questioned why the documents need to be the same. While it is reasonable to expect them to match in most deployments, nothing requires it. The specifications were not written with the conformance tests in mind. A deployment could reasonably place OpenID-specific content only in `openid-configuration`, or even use different endpoints for different functionality. Joseph replied that differing endpoints make it very difficult to determine what to test.

Filip described real deployments that did exactly this: OpenID-specific items, such as the UserInfo endpoint and ID Token algorithms, appeared only in `openid-configuration`, while a subset appeared only in the OAuth metadata. This proved an interoperability nightmare for clients that race to fetch whichever document returns first. Such clients intermittently fail when, for example, the UserInfo endpoint is absent from the document they happened to retrieve. Filip accepted that infrastructure may serve different content, but held that a single issuer's description of its authorization server should be the same. He noted that a deployment using RFC 8414 with OpenID on top draws metadata from the same IANA registry, so nothing prohibits OpenID metadata from appearing in the RFC 8414 document. Joseph added that the UserInfo endpoint appears in that registry.

Brian agreed nothing prohibits it, but argued that this is "a far cry" from requiring the documents to be identical. A client needing the UserInfo endpoint should use `openid-configuration`, and that value has no meaning in a pure OAuth deployment. He explained that OpenID parameters were defined before the IANA registry existed. Because the OIDF cannot establish IANA registries, those parameters were retroactively registered. He urged reasonableness in what the conformance suite chooses to enforce, noting there is no specification basis or authority for such a check, while acknowledging he appeared to be "in the rough."

Peter countered that the FAPI 2.0 text does require publication at both locations, so the conformance suite should examine both, and a user would want to know if they differ. This is not enforcement or a failure: a warning simply reports that the two documents differ, which may or may not be expected. Brian accepted the reasoning but noted that "warning" carries a particular connotation, from his experience of having to explain warnings. At Brian's request, Peter read out the #862 requirement. Brian agreed that, offhand, it reads as a requirement to publish both ways, likely intended to address periods when both were not available.

**Warning versus info.** Peter set out his view: a failure is too strong and info is not strong enough, so warning is the natural level. If he had published two differing documents by mistake, he would want to know. Brian found the reasoning sound but still did not think it justified the leap to a warning, since many things could be warned about on the basis of expectations rather than the specifications as written or deployed. Joseph confirmed that the conformance suite has no level between warning and info.

Bjorn Hjelm suggested the level should follow from the requirements: info for noting that values differ, and warning for a security concern. Joseph described the conformance suite's general practice: issues that could lead to interoperability problems are treated as warnings, and violations of SHOULD or RECOMMENDED requirements are generally reported as warnings. Bjorn agreed that this practice should guide the decision. Nat asked whether this is written down. Joseph did not believe so, though there may be something in the conformance suite source code, and the help text shown alongside warnings may explain it. Nat suggested that documenting the meaning of the result levels in the conformance suite would be useful.

Nat noted for the record that the UserInfo endpoint is registered in the IANA registry by OpenID Connect Discovery, not by RFC 8414. Brian concurred: OpenID requested the registrations via errata after the RFC established the registries. He clarified that his main point was to avoid overreach. On Bjorn's own classification, he saw no justification for a warning, as he was not aware of any SHOULD in the specification that would support one. Bjorn accepted that, if so, Brian had a fair point, and said he would re-check the specification.

Filip, returning to the discussion, said he had no strong opinion. His past experience suggests a warning, and he did not consider it an overreach, but he would defer to Brian's expertise. He also raised the open question of whether clients are implicitly expected to fetch and merge both documents to obtain a complete description of the authorization server, which would seem odd. Joseph noted that some values are defined only in the IANA registry and not in OpenID Connect Discovery itself, so a client may need the OAuth document for those. Filip added that OpenID Connect Discovery has as-yet-unpublished text, slated for the next errata, stating that other parameters registered in the IANA registry may appear in its response. This mirrors the RFC 8414 provision allowing registered parameters not defined in that document. Joseph said this implies both documents would be expected to carry the same parameters where both are available, though it is not the clearest rationale. Nat observed that differing values for items such as `jwks_uri` would be particularly concerning.

**Outcome.** No final decision was taken. The conformance team will check its current practice for classifying results as warning versus info and report back on the GitHub issue. In parallel, the WG will form a view on the related questions:

- whether the two documents must be identical;
- what to do when the same parameter has different values; and
- whether clients are expected to merge the two documents.

### Issue #862 — Interpretation of FAPI 2.0 metadata publication requirement

- https://github.com/openid/fapi/issues/862

Discussed jointly with #863. The issue concerns the FAPI 2.0 requirement to "distribute discovery metadata (such as the authorization endpoint) via the metadata document as specified in [OIDD] and [RFC8414]". The question is whether this requires two documents or one document conforming to both specifications, and what, if anything, the specification should say about their content. Nat noted that the ticket does not yet propose how it should be resolved and that #862 and #863 are essentially being solved together. Participants who expressed a view (Joseph, Nat, Brian) read the current text as requiring publication at both locations. The specification is currently silent on whether the contents must match.

With five minutes remaining, no further issues were opened.

## 7. AOB

None. The call closed at approximately 00:55.

---

## Action Items

| # | Action | Owner | Due |
|---|---|---|---|
| 1 | Review and approve PR #870 (Grant Management `_at` naming) | WG participants | Before next call |
| 2 | Merge PR #870 once approved | Nat Sakimura | On approval |
| 3 | Review CIBA-related PRs | Dave Tonge / WG | Next call (2026-09-30) |
| 4 | Document current conformance suite practice on warning vs info classification and add it to GitHub issue #863; locate any relevant source-code or help-text references | Joseph Heenan | Before next discussion |
| 5 | Consider documenting the meaning of conformance suite result levels (warning / info / failure) | Conformance team (Joseph Heenan) | TBD |
| 6 | Form a WG view on #862: whether both metadata documents must be identical, handling of same-name/different-value parameters, and whether clients should merge documents | WG participants | Ongoing |
| 7 | Re-check the specification for any SHOULD-level language supporting a warning | Bjorn Hjelm | Before next discussion |
| 8 | Share Peru ecosystem outreach workshop details once confirmed | Mike Leszcz | When available |
| 9 | Send any input on the EMVCo agentic payments framework via Nat Sakimura or Dima Postnikov (or directly to EMVCo) | WG participants | 2026-09-30 |
| 10 | Vote on the OpenID Connect Ephemeral Subject Identifier 1.0 Final Specification | OIDF members | 2026-09-30 |
| 11 | Send 2027 events for the OIDF calendar to mike.leszcz@oidf.org | All | Ongoing |

## References

| Reference | Link |
|---|---|
| FAPI open PRs | https://github.com/openid/fapi/pulls |
| PR #870 | https://github.com/openid/fapi/pull/870 |
| FAPI issues | https://github.com/openid/fapi/issues |
| Issue #862 | https://github.com/openid/fapi/issues/862 |
| Issue #863 | https://github.com/openid/fapi/issues/863 |
| EMVCo request for feedback on agentic payments framework | https://www.businesswire.com/news/home/20260831704950/en/EMVCo-Requests-Feedback-on-Framework-for-Secure-Interoperable-and-Scalable-Card-Based-Agentic-Payments |
| OpenID Connect Ephemeral Subject Identifier 1.0 Final vote | https://openid.net/foundation/members/polls/424 |
| OIDF Technical Director position | https://openid.net/openid-foundation-seeks-technical-director/ |
| 2027 OIDF Global Conference | https://openid.net/conference/ |
| 2027 Conference Call for Proposals | https://openid.net/oidf2027conference_call-for-proposals/ |
| OIDF policies | https://openid.net/policies |
| RFC 8414 — OAuth 2.0 Authorization Server Metadata | https://www.rfc-editor.org/rfc/rfc8414 |


