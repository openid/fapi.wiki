============================================
FAPI WG Agenda & Meeting Notes (2024-01-17) 
============================================
* Date & Time: 2024-01-17 14:00 UTC
* Location: https://zoom.us/j/97456084642?pwd=bTRFVzk4ZmlRK1M3bEprRlN5c3JFZz09 


.. sectnum:: 
   :suffix: .

.. contents:: Agenda

The meeting was called to order at 14:04 UTC. 

Roll Call (Nat)
=====================
* Attendees: Nat Sakimura, Joseph Heenan, Brian Campbell, Daniel Fett, Filip Skokan, George Fletcher, Kosuke Koiwai, Mark Andrus, Matt Belanger, Peter Stanley, Peter Wallach, Robert Gallager, Victor Lu, Kelley Burgin, Bjorn Hjelm, Dave Tonge, Dima Posnikov, Matt Belanger, Rifaat Shekh-Yusef
* Regrets: 

Adoption of agenda (Nat)
========================
* 

Events (Mike L.)
======================
OIDF Hybrid Workshop in Tokyo
-------------------------------
Tokyo, Japan on Thursday, January 18, 2024

https://openid.net/registration-oidf-workshop-tokyo-2024/

In-person registration is full, virtual attendance is still available.


OpenID Summit Tokyo 2024
----------------------------------
https://www.openid.or.jp/summit/2024/en/

Friday, January 19, 2024, 10:00 - 18:00

OAuth Security Workshop 2024
---------------------------------------
Submissions are open. 
Deadline: Early February


External Orgs & Liaisons (Joseph)
======================================
OBIE
------------
Ceasing FAPI 1.0 RW ID-2 Certification at the end of the next year. 
We probably can close https://bitbucket.org/openid/fapi/issues/570/deprecation-removal-of-fapi-1-implementers

Columbia
------------
Mandating FAPI 2 Security Profile. It came out last year. 

FAPI 2.0 Issues (Dave/Nat)
================================
PR 456
-----------
* https://bitbucket.org/openid/fapi/pull-requests/456
* Merged

PR 455
----------
* https://bitbucket.org/openid/fapi/pull-requests/455
* Text starting on line 335 does not seem to be explicit enough. 
* Joseph is going to add comments

PR 457
----------
* https://bitbucket.org/openid/fapi/pull-requests/457

Issue 670 Use of FAPI with mandatory MTLS
--------------------------------------------
* https://bitbucket.org/openid/fapi/issues/670/use-of-fapi-with-mandatory-mtls

Issue 659 No normative statement on id_token encryption
----------------------------------------------------------
* https://bitbucket.org/openid/fapi/issues/659/no-normative-statement-on-id_token
* Discussed if ID Token encryption should just cause a warning. 
* Filip and Brian argued that the line should be removed. 


Other Issues & PRs (Dave/Nat)
==============================

PRs
-----------------------------

* #454 - add text around enforcement of one-time use of require_uri

  * #635 - one-time use of request_uri causing error
  * https://bitbucket.org/openid/fapi/pull-requests/454
  * Request objects and JAR has been in use for years, why did this problem surface now?
  * But one time use of JAR was not a requirement and was not tested.
  * PAR requirement is more stringent than JAR
  * Problem may arise due to the link with the request_uri is being rendered somewhere
  * Could also be some proxy that is preloading links
  * The problem may be implementation specific that occurs on the client side which invalidates the request_uri
  * Add note 
  * Dave will update



Issues: 
--------

* #657 - Fix sentence fragments

  * Attacker description contains sentence fragments



AOB (Nat)
=============================

* Elections for 2024 Community Representative

  * All members in good standing may vote

* 2 corporate representative seats are available

  * Candidate statements and election details have been sent to corporate members



The meeting adjourned at 14:__.