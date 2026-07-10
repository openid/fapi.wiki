============================================
FAPI WG Agenda & Meeting Notes (2024-01-31) 
============================================
* Date & Time: 2024-01-24 14:00 UTC
* Location: https://zoom.us/j/97456084642?pwd=bTRFVzk4ZmlRK1M3bEprRlN5c3JFZz09 


.. sectnum:: 
   :suffix: .

.. contents:: Agenda

The meeting was called to order at 14:05 UTC. 

Roll Call (Nat)
=====================
* Attendees: Mike Leszcz, Nat Sakimura, Filip Skokan, Joseph Heenan, Peter Wallach, Brian Campbell, Dima Postnikov, Victor Lu, Kosuke Koiwai, Daniel Fett, Bjorn Hjelm, Dave Tonge, Michael Palage, Takahiko Kawasaki
* Regrets: 

Adoption of agenda (Nat)
========================
* Adopted as is. 

Meeting Minutes Using Zoom Start Summary
================================================
Mike discussed using Zoom’s Start Summary for WG meeting notes

Will create new roles so recordings and meetings can be accessed by co-hosts

Tends to record incorrect information and misses important information like PR/issue numbers being discussed

Still needs manual review and corrections. 

Summaries are not suitable for meeting minutes as is.


Events (Mike L.)
======================
OAuth Security Workshop 2024 (Daniel)
---------------------------------------
Submissions are open. 

Deadline: 11th February for early submissions. 

https://oauth.secworkshop.events/osw2024

The next deadline is March 10 for submissions.


EIC (Joseph)
---------------
The call for presentation closes on Jan 31. 

Joseph and Daniel have made submissions for FAPI2. 

OpenID Foundation Workshop (Mike)
-------------------------------------
April 15 @ Google. 
Details to be published next week. 


External Orgs & Liaisons (Mike L.)
======================================
Brazil (Mike)
----------------
The Certs team is deeply involved in the next round of certification. 


FAPI 2.0 PRs &Issues (Dave)
================================
PR 458 attempt to clarify and improve mtls-everywhere interoperability
-----------------------------------------------------------------------
* PR 458 https://bitbucket.org/openid/fapi/pull-requests/458
* Related to Issue `#658 <https://github.com/openid/fapi/issues/658>`__
* Lengthy discussion. It seems there are mTLS everywhere issue and other issues in `#658 <https://github.com/openid/fapi/issues/658>`__. 
* MTLS used everywhere and for different reasons : client authentication, token binding, system transport level security.
* MTLS sometimes used in conjunction with private key JWTs
* Will be helpful to have some guidance backed by security research as reference for ecosystems
* Clients are sometimes unaware that MTLS is required at PAR endpoint when using private key JWT, so they do not look for MTLS alias endpoints
* PR adjusts text so that servers must not use MTLS aliases for endpoints that wouldn’t need them, e.g. endpoints that only require client authentication but not token binding
* If an endpoints requires MTLS, it should not use MTLS alias
* Need to check with Ralph regarding whether this will break Brazil ecosystem
* Filip suggest data mining certifications to check if any certifications have this problem
* Joseph will add warnings to certification suite if MTLS aliases are being used inappropriately
* May need more guidance for certification profiles
* “MTLS everywhere” may have different meanings in different ecosystems
* Create a separate issue around use of MTLS everywhere


PR 468 Add Joseph to the FAPI2 SP & MS authors list
-----------------------------------------------------------------------
* Approved. To be merged. 


PR 463 Fixes `#641 <https://github.com/openid/fapi/issues/641>`__ - Update abbreviated terms
-------------------------------------------------
* PR #463
* Some of the abbreviations like "AS" has been removed from the main text so it should also be removed from the abbreviations. 
* FAPI1 still contains AS, RS
* Message signing needs some updates
* Use consistent hyphens


PR 466 Addresses `#660 <https://github.com/openid/fapi/issues/660>`__ - inconsistent capitalization
--------------------------------------------------------
* PR #466
* We need to check "client" is always used in the sense of OAuth client and if that is the case, add it to the terms and definition. 
* ISO only allows capitalization at the start of sentences and proper names.
* Capitalization of keywords does not translate well to languages without capitalization (e.g. Japanese)
* Add client to definition 


Issue 658
-----------------------
* Issue `#646 <https://github.com/openid/fapi/issues/646>`__
* Algorithm name draft not finalized 
* Brian suggest using general algorith name instead of specific identifiers
* Filip to propose a language to account for it

Issue 666 Requiring PAR for authorization code flow
----------------------------------------------------------
* `#654 <https://github.com/openid/fapi/issues/654>`__
* Spec allows AS for use for other purposes so should not be set to true
* Noop

Issue 659 No normative statement on id_token encryption
------------------------------------------------------------
* `#647 <https://github.com/openid/fapi/issues/647>`__
* Clarify that ID token encryption is not required in FAPI2
* Joseph will propose the change in the text in the table. 

Other Issues & PRs (Dave/Nat)
==============================
n/a



AOB (Nat)
=============================
n/a

The meeting adjourned at 14:59.