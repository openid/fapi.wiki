# FAPI Working Group Meeting Notes - October 2, 2024
* Date&Time: 2024-10-02 14:00 UTC
* Location: Zoom

## Attendees

- Dave Tonge (Chair)
- Elizabeth Garber (OIDF)
- Filip Skokan
- Brian Campbell
- Peter Wallach (Mastercard)
- Bjorn Hjelm
- Robert Gallagher (Mastercard)
- Hideki Ikeda

Apologies: Nat, Mike, Les, Joseph

## Agenda

1. Roll Call 
2. Adoption of Agenda
3. Events
4. External Orgs & Liaisons
5. PRs
6. Issues
7. AOB

## Events and External Org Updates

### Chile Open Finance Workshop
- Mike, Les, and Joseph are currently meeting with the Chilean team for an outreach workshop on open finance.

### US Regulatory Developments (Elizabeth Garber)
- Ongoing conversations with FDX and CFPB in the US.
- OIDF published an open letter in May calling on CFPB to include high security and communications protocol in their upcoming rulemaking.
- Positive conversations with CFPB about the potential role of OIDF and FAPI in a US open banking ecosystem.
- FDX has applied to CFPB to be a standard-setting body for data formats.
- OIDF is exploring partnership with FDX and potentially making a direct application to CFPB.
- A subgroup of the OIDF board is looking at different ways to progress this.

## PRs and Specification Updates

- One outstanding PR for separating the HTTP signing part from the message signing spec. Email sent to the mailing list for feedback.
- FAPI 1 errata announcement sent to the mailing list. Review requested (Issue #712).
- FAPI 2 final spec is nearly complete, with final editorial bits being addressed.

## Issues Discussed

### [Issue #719](https://bitbucket.org/openid/fapi/issues/719/error-codes-for-http-message-signatures): Error Codes for HTTP Message Signatures

- New issue raised by Tack suggesting dedicated error codes for HTTP message signatures.
- Discussion concluded that adding OAuth error codes for HTTP message signing is not appropriate, especially within FAPI.
- Brian and Filip pointed out that the layering is incorrect, and such error codes don't belong in FAPI.
- Agreed that guidance on HTTP status codes might be worth discussing, but not as OAuth error codes.
- Dave will capture the discussion in the issue but leave it open for further consideration.

### [Issue #425](https://bitbucket.org/openid/fapi/issues/425/fapi-20-purpose-and-fapi-wg-scope): FAPI 2.0 Purpose and FAPI WG Scope

- Nat posted confirmation of previous discussion.
- Agreed to wait for the adoption of new OpenID processes (expected this month) which will clarify the rechartering process.

## Action Items

1. Review FAPI 1 errata (Issue #712) - All members
2. Complete final editorial updates for FAPI 2 spec - Dave and Mark
3. Address remaining HTTP signature and CIBA issues - Dave (or volunteers)

## AOB

- No additional items discussed.

The meeting concluded earlier than scheduled due to fewer items to discuss.

Next meeting: TBA