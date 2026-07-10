============================================
FAPI WG Agenda & Meeting Notes (2024-06-19) 
============================================
* Date & Time: 2024-06-19 14:00 UTC
* Location: https://zoom.us/j/97456084642?pwd=bTRFVzk4ZmlRK1M3bEprRlN5c3JFZz09 


.. sectnum:: 
   :suffix: .

.. contents:: Agenda

The meeting was called to order at 14:05 UTC. 

Roll Call (Nat)
=====================
* Attendees: 
* Regrets:

Adoption of agenda (Nat)
=========================
* 


Events (Mike L.)
======================
* None

External Orgs & Liaisons (Mike L.)
======================================
* None

PRs (Dave)
=========================
500 - Remove explicit reference to ciphers
------------------------------------------------
* https://bitbucket.org/openid/fapi/pull-requests/500/diff
* Now with separate issue to track with so this PR can be merged. 

497 - editorial: attempt to improve readability for clock skew clause
-----------------------------------------------------------------------
* https://bitbucket.org/openid/fapi/pull-requests/497
* To be merged. 

496 - issue-694 readability of refresh token rotation clause
------------------------------------------------------------------
* https://bitbucket.org/openid/fapi/pull-requests/494
* Lukasz is going to look at the diff. 
* Dave will reach out to Ralph and Lukasz offline to try to come to an acceptable language. 

502 - access token privilege restriction
----------------------------------------------
* https://bitbucket.org/openid/fapi/pull-requests/502
* This one tries to fix one of the diffs between FAPI2 and OAuth Security Best Practices. 

503 - client impersonation
------------------------------
* https://bitbucket.org/openid/fapi/pull-requests/503/diff
* Just stating "influencing" is problematic from the PoV of the Federation spec. 
* We need to add some qualifiers regarding the mix-up with the end-user subject identifier. 

504 - initial attempt at CORS wording
----------------------------------------
* https://bitbucket.org/openid/fapi/pull-requests/504/diff
* Security BCP is only talking about the authorisation endpoint so the PR should not over-reach to other endpoints. 

Issues (Dave)
================================
699 - FAPI 2 vs. Security BCP Gap Analysis
-----------------------------------------------
* `#687 <https://github.com/openid/fapi/issues/687>`__

End-to-end TLS recommendation
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
* It was pointed out that it is not realistic to demand it in the current environment. 
* It is not testable, either. 

In-Browser communication
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
* Different views expressed whether to restrict or not. 
* Perhaps a security consideration that defers to the Security BCP? 

AOB
===========
- No other business raised

The meeting adjourned at 15:01.