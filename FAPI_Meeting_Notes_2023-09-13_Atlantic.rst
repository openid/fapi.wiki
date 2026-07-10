============================================
FAPI WG Agenda & Meeting Notes (2023-09-13) 
============================================
* Date & Time: 2023-09-13 14:00 UTC
* Location: https://zoom.us/j/97456084642?pwd=bTRFVzk4ZmlRK1M3bEprRlN5c3JFZz09 


.. sectnum:: 
   :suffix: .

.. contents:: Agenda

The meeting was called to order at 14:03 UTC. 

Roll Call (Nat)
=====================
* Attendees:  Nat, Joseph, Mike, Craig, Kyle, Lukasz, Robert, Peter Stanley, Peter Wallach, Kosuke, Mark Andrus, Bjorn, George, Venkatasubramanian
* Regrets:

Adoption of agenda (Nat)
========================
* Adopted as is. 

Events (Mike L.)
=====================
IIW Workshop
-----------------------------
OIDF planning workshop prior to IIW on Oct 9 at Cisco in Mountain View, California. 
Need to register 1 week before the workshop. 

Link: https://openid.net/registration-workshop-october-9-2023/


Liaison/Ext Org (Mike/Chris)
================================
Brazil
----------
* Open Finance and Insurance -- Milestones coming week. Both OPs and RPs certifications starting in Feb-April 2024


Australia
-----------
* Minor changes to conformance suite



PRs (Dave)
=================

* `#431 <https://github.com/openid/fapi/issues/431>`__ - Proposal to fix Issue `#605 <https://github.com/openid/fapi/issues/605>`__ - Security issue in the JWT Response for OAuth Token Introspection specification

  * Ensures that regular clients are not confused with RS acting as a client when calling the introspection endpoint to prevent information leakage related to the access token
  * Merged



Issues (Dave)
==============================
* `#591 <https://github.com/openid/fapi/issues/591>`__ - Require servers to allow for clock skew

  * Decided Shall be no less than 10 seconds and should not be more than 60 seconds.
  * Ecosystems may adjust values maximum as necessary.

* `#490 <https://github.com/openid/fapi/issues/490>`__ - Request for suggestions for tests for FAPI2-Baseline RP/client testing

  * assigned to Joseph

* `#590 <https://github.com/openid/fapi/issues/590>`__ - "Client" is misleading in the context of signed introspection responses

  * Solved with PR #431

* `#613 <https://github.com/openid/fapi/issues/613>`__ - Changes to introduction of http signing section

  * Assigned to Dave

* `#612 <https://github.com/openid/fapi/issues/612>`__ - " client's misconfigured token endpoint" is confusing

  * Use text suggestion from Daniel
  * Assigned to Nat

* `#611 <https://github.com/openid/fapi/issues/611>`__ - Replace reference to obsolete RFC7525 with BCP195

  * Replace obsoleted reference with BCP 195
  * Need to replace DPoP references also
  * Assigned to Daniel


* `#607 <https://github.com/openid/fapi/issues/607>`__ - Authentication property of FAPI 2.0

  * Should authentication be considered in security analysis and whether it needs to be addressed
  * Identity aspects are out of scope but it’s important to ensure proper user authentication
  * Clarify that Identity management layer is not part of FAPI2
  * Add text in intro and scope

* `#469 <https://github.com/openid/fapi/issues/469>`__ - Add protocol version and variant identifier

  * Priority lowered to minor

* `#457 <https://github.com/openid/fapi/issues/457>`__ - Create JSON Schema for Grant Management Specification

  * Priority lowered to minor


* `#549 <https://github.com/openid/fapi/issues/549>`__ - Network Layer Protections restrict use of more recent TLS 1.2 ciphers

  * Context of issue is no longer valid since updated TLS BCP does not recommend usage of some newly added ciphers
  * Mark as resolved, no action needed

* `#555 <https://github.com/openid/fapi/issues/555>`__ - Tracking: Implementers of FAPI 1.0 and FAPI 2.0

  * Add new implementations to the issue

* `#614 <https://github.com/openid/fapi/issues/614>`__ - DPoP reference needs to be updated to the RFC

  * assigned to Daniel


AOB (Nat)
==============================
* n/a 

The meeting adjourned at 15:00.