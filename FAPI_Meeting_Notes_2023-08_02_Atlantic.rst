============================================
FAPI WG Agenda & Meeting Notes (2023-08-02) 
============================================
* Date & Time: 2023-08-02 14:00 UTC
* Location: https://zoom.us/j/97456084642?pwd=bTRFVzk4ZmlRK1M3bEprRlN5c3JFZz09 


.. sectnum:: 
   :suffix: .

.. contents:: Agenda

The meeting was called to order at 14:03 UTC. 

Roll Call (Nat)
=====================
* Attendees: Nat Sakimura, Arnaud Bruyer, Mike Leszcz, Robert Gallagher, Joseph Heenan, Peter Wallach, Lukasz Jaromin, Daniel Castillo, Mark Andrus, Dave Tonge, Daniel Fett, Dima Postnikov, Takahiko Kawasaki, Chris Michael, Kosuke Koiwai, George Fletcher, Domingos Creado, Craig Borysowich
* Regrets:   

Adoption of agenda (Nat)
========================
* Adopted as is. 

Events (Mike L.)
=====================
OAuth Security Workshop
-----------------------------
* Registration is open https://onlinestore.rhul.ac.uk/product-catalogue/events-and-conferences/information-security-group/oauth-security-workshop-2023-registration/oauth-security-workshop-2023-registration
* Agenda is online
* Half of workshop will be unconference style


IIW Workshop
-----------------------------
OIDF planning workshop prior to IIW on Oct 9 at Cisco in Mountain View, California.

Details TBD




Liaison/Ext Org (Mike)
================================

Brazil
----------
FIDO conversation is still ongoing. 

Moving towards using FIDO as an fraud signal rather than an authenticator.




PRs (Dave)
=================
PR 430 - fixes #458 - FAPI1 Part1: not clear as to which auth flows are supported
------------------------------------------------------------------------------------

PR 417
-----------

PR 431
--------------



Issues (Dave)
==============================

* #618 - Certification/conformance: Strictness of checking error responses

  * Some negative test cases that test security properties
  * Some clients returned different error codes than specified
  * The certification team is asking if the error code conditions should be relaxed
  * Some conformance tests that are unrecoverable at the authorization endpoint and which result in a error displayed have been relaxed so this seems uncontroversial
  * The cases to relax these restrictions are cases where the client cannot recover from and normally do not happen in production systems
  * Allow multiple error codes will have implications for clients and libraries
  * Clients have no way to know in which cases to relax error codes
  * AS should not return different code than spec allows
  * Issue arose due to a bank trying to certify FAPI deployment but changing AS software is complicated
  * Conformance suite has a range of warning results that are not hard pass/fail
  * Could have different degrees of warnings
  * E.g. misconfigured clients which usually do not happen on production systems is not too concerned with actual error code
  * Situations where clients can recover at runtime must fail if wrong errors are returned
  * If best practice is to display an error, anything that does not display an error is a warning
  * Conformance suite has allow both options a) display error b) return error code
  * Warnings should have details of why warnings were issued
  * Trying to discern whether clients can recover from an error can be very subjective
  * E.g. MTLS client authentication either succeeds or fails and clients cannot automatically recover
  * Propose to go with the more restrictive case and decide on case by case basis


* #617 - Security issue in the JWT Response for OAuth Token Introspection specification

  * Could allow clients to introspect access tokens for other client applications
  * Privacy/security considerations of JWT response do not mention this possibility
  * JWT Response for OAuth Token Introspection is in publication queue so it cannot be changed
  * Could add security considerations to our JWT spec
  * WG can add constraints in profiles
  * AS needs to distinguish between RS and clients
  * Introspection endpoint is loose on authorization policy

    * Is caller allowed to access the endpoint
    * Is caller allowed to introspect the presented token

  * Allowing clients to introspect tokens for other clients can be managed via metadata on backend
  * Daniel will try to add security considerations

* #602 - "Client" is misleading in the context of signed introspection responses

  * Related to #617


AOB (Nat)
==============================


The meeting adjourned at 14:55.