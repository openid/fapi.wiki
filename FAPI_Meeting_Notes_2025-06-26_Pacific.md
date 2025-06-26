# FAPI WG Agenda & Meeting Notes (2025-06-26)  
## Date & Time: 2025-06-27 01:00 UTC
## Location: https://zoom.us/j/97456084642?pwd=bTRFVzk4ZmlRK1M3bEprRlN5c3JFZz09 


### Attendees
- Anoop (Chair)
- 
- 
- 

### Note:


## 1. Meeting Opening & Policies

The new OpenID Foundation Note Well policy adopted by the Board on June 12th, replacing the previous antitrust policy. Key points:
- First page addresses conduct within meetings and events, references code of conduct policy
- Second page covers:
    - Antitrust policy reference
    - Contribution agreement required for working group participation
    - Participation agreement required for community group participation
- All policies available at openid.net/policies

## 2. Agenda Adoption


## Events Update 

* IGF (Internet Governance Forum): Happening today with Gail presenting on a panel
* OpenID Foundation Japan AIdentity Meetup (last Friday). 
* * Great attendance and participation . Focus on MCP and Related Technologies.
* JF 25: July 1-3 in Geneva
* IETF: Coming up in 4 weeks in Madrid
* October 20: OIDF events including workshop prior to IIW
* November 1-7: IETF 124 in Montreal

## OIDF calendar
* OIDF calendar on website is current: https://openid.net/calendar/
* Members can contact mike.leszcz@oidf.org with any events. 


## Liaison/Ext Org
 
### FAPI 2 KSA Profile 
* Certification team working on profile
* Working with SAMA team. Securing directed funding from SAMA team for development efforts

### CMF Chile 
* Recent call confirmed adoption of grant management and RAR
* Thanks to Dima for his efforts
* Comprehensive overview of conformance testing and certification provided
* CMF may adopt FAPI certification when going live in 2026

### Canada Open Banking
* Cleared quiet period post-election
* Keen to reconnect and update on efforts, especially regarding CFPB developments in US
* Call scheduled for week after next for whiteboarding session

### Member Polls
* Two current specification polls open for OIDF members:
* Vote to Approve Proposed OpenID for Verifiable Presentations Final Specification
* Vote to Approve Proposed Implementer's Draft of OpenID Connect Relying Party Metadata Choices

## FAPI 2.0 Test review 
* Pretty close to launching certification tests for FAPI 2 final
* 1-2 pull requests still need to be merged and retested
* Proposal to launch tests for both FAPI 2 Security Profile Final and FAPI 2 Message Signing Final simultaneously
* FAPI 2 Message Signing Final
* * Spec doesn't exist in final form yet, but high confidence it will exist as currently structured
* * Risk assessment deemed acceptable


## Pull Requests / Issues Discussion
 

`PR #540 <https://bitbucket.org/openid/fapi/pull-requests/540>`_
* Has ongoing discussions
* Members asked to review and continue discussions for next week


`PR #541 <https://bitbucket.org/openid/fapi/pull-requests/541>`_
* There's a pending comment regarding URL-safe values for state parameters
* Needs concrete proposal or text changes before accepting

`PR #542 <https://bitbucket.org/openid/fapi/pull-requests/542/diff>`_
* Related to FAPI 2 implementation guidance on x-<headers>
* Nat asked members to review it during the week
* https://bitbucket.org/openid/fapi/issues/290/x-fapi-interaction-id-across-client-to-as 

 
 
New Issue: 
----------------

* Issuer Identifier with MTLS#. [ Follow up from last call ]
* * Mark raised a new concern regarding issuer identifiers when using MTLS
* * Many Australian banks host their discovery document on one domain (e.g., cdr.bank.com.au) but have MTLS endpoints on a different domain (e.g., secure.cdr.bank.com.au)
* * Issue with what the correct issuer should be in this scenario
* * Dima offered to follow up with Mark offline
* * Mark will create a ticket to track this issue

`Issue #742 <https://bitbucket.org/openid/fapi/issues/742/523-public-client-interpretation>`_: FAPI 1 Baseline 5.2.3 Public Client Interpretation

* Nat filed this issue just before the call after receiving a question earlier in the day. The issue concerns section 5.2.3 (Public Client) of FAPI 1 Baseline, specifically the interpretation of:
* * "If 'openid' is not in the scope value, then public client: 9. shall include the state parameter defined in Section 4.1.1 of [RFC6749]; 10. shall verify the scope received in the token response is either an exact match, or contains a subset of the scope sent in the request; 11. shall verify state received in the authorization response is identical to the state provided by the client in the authorization request."
* * The question is whether points 10 and 11 apply only if 'openid' is not in the scope (as the current text suggests), or if they should apply regardless. Peter Stanley noted that based on the structure, the natural reading would be that all three points (9, 10, 11) are conditional on 'openid' not being in the scope.

Action Items
============

 

Next Call
==============================
Next call will be an Atlantic Call.
Misc Items
==================
* Mike shared current public review periods for (on Atlantic call):
* * Proposed Final EAP ACR Values Specification
* * Proposed OpenID Attachments 1.0 Final Specification
* * Proposed OpenID for Verifiable Presentations Final Specification
* * Proposed Implementer's Draft of OpenID Connect Relying Party Metadata Choices


Pull Requests / Issues Discussion
====================================


`PR #540 <https://bitbucket.org/openid/fapi/pull-requests/540>`_
* Has ongoing discussions
* Members asked to review and continue discussions for next week


`PR #541 <https://bitbucket.org/openid/fapi/pull-requests/541>`_
* There's a pending comment regarding URL-safe values for state parameters
* Needs concrete proposal or text changes before accepting

`PR #542 <https://bitbucket.org/openid/fapi/pull-requests/542/diff>`_
* Related to FAPI 2 implementation guidance on x-<headers>
* Nat asked members to review it during the week
* https://bitbucket.org/openid/fapi/issues/290/x-fapi-interaction-id-across-client-to-as 

 
 
New Issue: 
----------------

* Issuer Identifier with MTLS#. [ Follow up from last call ]
* * Mark raised a new concern regarding issuer identifiers when using MTLS
* * Many Australian banks host their discovery document on one domain (e.g., cdr.bank.com.au) but have MTLS endpoints on a different domain (e.g., secure.cdr.bank.com.au)
* * Issue with what the correct issuer should be in this scenario
* * Dima offered to follow up with Mark offline
* * Mark will create a ticket to track this issue

`Issue #742 <https://bitbucket.org/openid/fapi/issues/742/523-public-client-interpretation>`_: FAPI 1 Baseline 5.2.3 Public Client Interpretation

* Nat filed this issue just before the call after receiving a question earlier in the day. The issue concerns section 5.2.3 (Public Client) of FAPI 1 Baseline, specifically the interpretation of:
* * "If 'openid' is not in the scope value, then public client: 9. shall include the state parameter defined in Section 4.1.1 of [RFC6749]; 10. shall verify the scope received in the token response is either an exact match, or contains a subset of the scope sent in the request; 11. shall verify state received in the authorization response is identical to the state provided by the client in the authorization request."
* * The question is whether points 10 and 11 apply only if 'openid' is not in the scope (as the current text suggests), or if they should apply regardless. Peter Stanley noted that based on the structure, the natural reading would be that all three points (9, 10, 11) are conditional on 'openid' not being in the scope.

Action Items
============

 

Next Call
==============================
Next call will be an Atlantic Call.