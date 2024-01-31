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
* Related to Issue #670
* Lengthy discussion. It seems there are mTLS everywhere issue and other issues in #670. 
* Separate 

PR 468 Add Joseph to the FAPI2 SP & MS authors list
-----------------------------------------------------------------------
* Approved. To be merged. 

PR 454 add text around enforcement of one-time use of require_uri
----------------------------------------------------------------------
* PR #454
* Removed text regarding anti-virus software
* Changed enforcement of one-time use to at the point of authentication
* George approved the suggested language. 
* Joseph asked if this was enough to generate a warning in the certification. 
* No pushback. 

PR 457 Various editorial fixes
------------------------------------
* PR #457
* Accepted

PR 463 Fixes #653 - Update abbreviated terms
-------------------------------------------------
* PR #463
* Some of the abbreviations like "AS" has been removed from the main text so it should also be removed from the abbreviations. 
* Similarly, we should avoid "OP", “RS”.
* New issue will be created for removing those abbreviations

PR 466 Addresses #672 - inconsistent capitalization
--------------------------------------------------------
* PR #466
* We need to check "client" is always used in the sense of OAuth client and if that is the case, add it to the terms and definition. 
* ISO only allows capitalization at the start of sentences and proper names.
* Capitalization of keywords does not translate well to languages without capitalization (e.g. Japanese)

Issue 658
-----------------------
* Issue #658
* Filip to propose a language to account for it

Issue 666 Requiring PAR for authorization code flow
----------------------------------------------------------
* #666
* Noop

Issue 659 No normative statement on id_token encryption
------------------------------------------------------------
* #659
* Joseph will propose the change in the text in the table. 

Other Issues & PRs (Dave/Nat)
==============================
n/a



AOB (Nat)
=============================
n/a

The meeting adjourned at 14:59.