
Agenda

------------------

1.   Roll Call

2.   Adoption of Agenda

3.   Events

4.   External Orgs & Liaisons

5.   PRs

6.   Issues

7.   AOB


The FAPI Working Group addressed critical updates regarding post-quantum readiness, certification tests for verifiable credentials, and technical alignment for the Australian Consumer Data Right (CDR).

Post-Quantum Readiness & JWKS Issues

A significant interoperability risk has been identified concerning how OAuth clients handle unknown key types (KTY) in a server’s JSON Web Key Set (JWKS).
* The Problem: As servers begin publishing post-quantum compatible keys, many existing clients are aborting processes rather than ignoring the unknown keys as required by the RFC.
* Proposed Mitigation: Joseph suggested introducing a new certification test that includes unknown keys in the JWKS to ensure clients do not fail.
* Working Group Stance: There is a lean towards making this a "fail" test rather than a warning, as a client aborting the process is a hard failure. A formal ticket will be raised in the FAPI repository to seek a working group mandate.
* Ecosystem Impact: While the UK ecosystem is currently minimally impacted (as most JWKS are hosted centrally without post-quantum certificates), individual banks self-hosting their JWKS introduce immediate risk.

Certification & Standards Updates
* OpenID4VC: The foundation is launching certification tests for the High Assurance Interoperability Profile (HAIP). Notably, HAIP mandates the FAPI 2.0 Security Profile, marking the first time another working group has adopted a FAPI specification.
* MTLS Endpoint Aliases (CDR): Philip presented proposed wording for the Australian CDR standards to clarify the use of MTLS endpoint aliases. The consensus is that these should only be used when there is a dual need for MTLS and non-MTLS endpoints. Duplicating endpoints in both fields is considered "pointless duplication" but does not break conformance.
