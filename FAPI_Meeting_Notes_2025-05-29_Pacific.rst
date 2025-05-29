===========================================
FAPI WG Agenda & Meeting Notes (2025-05-29) 
===========================================
* Date & Time: 2025-05-30 01:00 UTC
* Location: https://zoom.us/j/97456084642?pwd=bTRFVzk4ZmlRK1M3bEprRlN5c3JFZz09 


.. sectnum:: 
   :suffix: .

.. contents:: Agenda

The meeting was called to order at 00:00 UTC. 

Roll Call (Anoop)
=====================
* Attendees:    
* Regrets:    

Events Update
================= 
 
* June 3-6 - Identiverse - Las Vegas
* June 17-18 - Identity Week Europe 2025 - Amsterdam
* July 19-25 - IETF 123 - Madrid
* October 20: OIDF events including workshop prior to IIW
* November 1-7: IETF 124 in Montreal

OIDF calendar
-----------------------------
OIDF calendar on website is current: https://openid.net/calendar/
Members can contact mike.leszcz@oidf.org with any events for the second half of 2025. 


Liaison/Ext Org
==================

* Working diligently to get FAPI 2 final tests in place
* Coordinating with Saudi Arabia (SAMA team) as they transition from FAPI 1 Advanced to FAPI 2
* * KSA FAPI profile for FAPI 2 expected in early June to align with their transition milestones
* Majority of annual FAPI recertifications in Brazil completed for both Open Finance Brazil and Open Insurance

Misc Items
==================
* Mike shared current public review periods for (on Atlantic call):
* * Proposed Final EAP ACR Values Specification
* * Proposed OpenID Attachments 1.0 Final Specification
* * Proposed OpenID for Verifiable Presentations Final Specification
* * Proposed Implementer's Draft of OpenID Connect Relying Party Metadata Choices

Pull Requests / Issues Discussion
====================================

Issue #273 (Security considerations for large access tokens) 
------------------------------------------------------------------------
* https://bitbucket.org/openid/fapi/issues/273/security-considerations-re-large-access
* PR is created https://bitbucket.org/openid/fapi/pull-requests/539 

 
Issue #290 (X-FAPI-Interaction-ID)
------------------------------------------------
- #290
- Dima added three decisions to #290
https://bitbucket.org/openid/fapi/issues/290/x-fapi-interaction-id-across-client-to-as 



Issue # 223 (Need of a customer unique/immutable identity as part of ID Token) 
------------------------------------------------------------------------------------------------
- #223
- https://bitbucket.org/openid/fapi/issues/223/need-of-a-customer-unique-immutable
- Dave will add content to deployment advice document about using PPID or similar. Review the issue 223.

New Issue: Issuer Identifier with MTLS#. [ Follow up from last call ]
------------------------------------------------
- Mark raised a new concern regarding issuer identifiers when using MTLS
- Many Australian banks host their discovery document on one domain (e.g., cdr.bank.com.au) but have MTLS endpoints on a different domain (e.g., secure.cdr.bank.com.au)
- Issue with what the correct issuer should be in this scenario
- Dima offered to follow up with Mark offline
- Mark will create a ticket to track this issue

Issue #537 - DPoP vs MTLS
------------------------------------------------

https://bitbucket.org/openid/fapi/issues/537/document-trade-offs-between-dpop-and-mtls

Dave is documenting - https://bitbucket.org/openid/fapi/pull-requests/540 

Issue #738: Create an ecosystem comparison table
------------------------------------------------

Dima started a Google doc (not yet shared with everyone)
https://bitbucket.org/openid/fapi/issues/738/create-an-ecosystem-comparison-table 
Action Items
============

 

Next Call
==============================
Next call will be an Atlantic Call.