============================================
FAPI WG Agenda & Meeting Notes (2024-01-24) 
============================================
* Date & Time: 2024-01-24 14:00 UTC
* Location: https://zoom.us/j/97456084642?pwd=bTRFVzk4ZmlRK1M3bEprRlN5c3JFZz09 


.. sectnum:: 
   :suffix: .

.. contents:: Agenda

The meeting was called to order at 14:04 UTC. 

Roll Call (Nat)
=====================
* Attendees: Daniel Ffett, Nat Sakimura, Peter Stanley, Robert Gallagher, Joseph Heenan, Peter Wallach, Kosuke Koiwai, George Fletcher, Mark Andrus, Dave Tonge, Filip Skokan, Bjorn Hjelm
* Regrets: 

Adoption of agenda (Nat)
========================
* Adopted as is. 

Events (Mike L.)
======================
OpenID Summit Tokyo 2024 (Nat)
----------------------------------
https://www.openid.or.jp/summit/2024/en/

Friday, January 19, 2024, 10:00 - 18:00

Over 300 people attended with standing room only. 
Generally speaking, it was well received. 
For FAPI related topics, there was a speech by Nubank representative. 

OAuth Security Workshop 2024 (Daniel)
---------------------------------------
Submissions are open. 

Deadline: 11th February for early submissions. 

https://oauth.secworkshop.events/osw2024

Next deadline is March 10 for submissions


EIC (Joseph)
---------------
The call for presentation closes on Jan 31. 


External Orgs & Liaisons (Joseph)
======================================
Brazil (Joseph)
------------------
Certification rolling in. 

Canada (Joseph)
---------------------
An inquiry came in. 

FAPI 2.0 PRs &Issues (Dave)
================================

PR 455 Renumber attackers, fix editorial stuff
----------------------------------------------------------------
* PR #455
* Added the mapping table of attacker numbers in security analysis to new attacker numbers
* Merged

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

PR 458 attempt to clarify and improve mtls-everywhere interoperability
-----------------------------------------------------------------------
* PR #458
* Filip expects more feedback from ecosystems as this is a significant change. 
* Language similar to current version but Conformance suite does not have tests yet so uncertainty remains on how new language will affect ecosystems
* Avoids problem by having clients sidestep the problem
* Filip created an issue for the Conformance suite
* Not aware of any ecosystems relying on current behavior
* Doesn’t affect UK, Need to check with Brazil (Ralph) and AU (Dima)


PR 459 Fixes `#633 <https://github.com/openid/fapi/issues/633>`__ - Author name of Normative reference ISODIR2 is wrong
-----------------------------------------------------------------------------
* PR #459
* Accepted

PR 460 Fixes `#631 <https://github.com/openid/fapi/issues/631>`__ - Subclause 5.3 has a hanging paragraph
------------------------------------------------------------------------
* PR #460
* Some subclauses with be renumbered
* ISO does not allow hanging paragraphs
* Accepted

PR 461 Fixes `#636 <https://github.com/openid/fapi/issues/636>`__ - The first paragraph of the Normative reference shall be as provided in ISODIR2
-------------------------------------------------------------------------------------------------------
* PR #461
* Replaced with standard ISO text
* Accepted

PR 462 Fixes `#637 <https://github.com/openid/fapi/issues/637>`__ - ISO29100 and ISO29134 is not in the reference
---------------------------------------------------------------------
* PR #462
* Accepted

PR 463 Fixes `#641 <https://github.com/openid/fapi/issues/641>`__ - Update abbreviated terms
-------------------------------------------------
* PR #463
* Some of the abbreviations like "AS" has been removed from the main text so it should also be removed from the abbreviations. 
* Similarly, we should avoid "OP", “RS”.
* New issue will be created for removing those abbreviations


PR 464 Issue 661 add GM ref
--------------------------------------
* PR #464
* Accepted

PR 465 Addresses `#635 <https://github.com/openid/fapi/issues/635>`__ - Following documents are not normatively required
----------------------------------------------------------------------------
* PR #465
* Accepted
* Need merge with other Daniel’s PR changing RAR to RFC

PR 466 Addresses `#660 <https://github.com/openid/fapi/issues/660>`__ - inconsistent capitalization
--------------------------------------------------------
* PR #466
* We need to check "client" is always used in the sense of OAuth client and if that is the case, add it to the terms and definition. 
* ISO only allows capitalization at the start of sentences and proper names.
* Capitalization of keywords does not translate well to languages without capitalization (e.g. Japanese)

PR 467 fixes `#624 <https://github.com/openid/fapi/issues/624>`__ - remove unnecessary normative references
---------------------------------------------------------------
* PR #467
* Accepted


Other Issues & PRs (Dave/Nat)
==============================
Issue 673 - Additional author(s) for FAPI2
------------
* `#661 <https://github.com/openid/fapi/issues/661>`__
* Callers agreed to add Joseph to the list of authors in FAPI2. 



AOB (Nat)
=============================
n/a

The meeting adjourned at 14:59.