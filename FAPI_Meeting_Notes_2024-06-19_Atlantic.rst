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




Issues (Dave)
================================

698 - Vulnerability in TLS_DHE_RSA_WITH_AES_128_GCM_SHA256
------------------------------------------------
# 698 

BCP 195 has been updated to drop usage of 2 ciphers mentioned in FAPI 1 and 2

RSA TLS keys will not work anymore because there are no approved ciphers for them

Only applies to endpoint to endpoint TLS. FAPI allows exceptions for browser communications.

Propose to reference BCP 195 for approved ciphers

Removal of FAPI1 ID2 tests will start beginning of December

Notifications have been sent in FAPI mailing list and has been made clear in the certification suite


699 - FAPI 2 vs. Security BCP Gap Analysis
------------------------------------------------
Latest BCP (-29) has some discrepancies with FAPI2

* Access token privilege restriction

  * should be restricted to minimum required

* Client ID

  * Under certain conditions, RS can mistake an access token for client in a client credentials grant for one issued to an end user
  * Ecosystems may not encounter such conditions

* TLS requirements

  * Recommended to use end-to-end TLS
  * Authorization responses MUST NOT be transmitted over unencrypted network connections.
  * Authorization servers MUST NOT allow redirect URIs that use the http scheme except for native clients that use Loopback Interface Redirection. (NOT explicitly mentioned in FAPI2)

* In-Browser communication

  * If the authorization response is sent with in-browser communication techniques like postMessage WHATWG.postmessage_api instead of HTTP redirects, both the initiator and receiver of the in-browser message MUST be strictly verified as described in Section 4.17.
  * Post message not used with FAPI 2
  * Adding this to FAPI2 will need extra text for context due to uncommon use case

* Cross-Origin Resource Sharing

  * List requirements for browser based clients which are out of scope for FAPI2

Add text in FAPI2 for easy ones and reference BCP for others

* Client ID

  * Client credential grant not used by FAPI2

* Browser communications

  * Explicitly mention in browser communication is not used by FAPI2

Clarify assumptions  for FAPI2

Dave will make separate PR for each issue mentioned.

BCP is living document and the intent is to keep up with the BCP where possible.

Make it clear implementers should keep up with it



AOB
===========
- No other business raised

The meeting adjourned at 15:02.