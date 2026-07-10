============================================
FAPI WG Meeting Notes (2019-08-21) 
============================================
Date & Time: 2019-08-21 14:00 UTC

Location: GoToMeeting https://global.gotomeeting.com/join/321819862

.. sectnum:: 
   :suffix: .


.. contents:: Agenda

The meeting was called to order at 14:04 UTC. 

Roll Call
===========
Attending:
--------------------
#. Nat Sakimura
#. Dima Postnikov
#. Kosuke Koiwai 
#. Joseph Heenan
#. Dave Tonge
#. Anthony Nadalin
#. Brian Campbell
#. Torsten Lodderstedt
#. Eric Tedeschi
#. Bjorn Hjelm
#. Ralph Bragg

Regrets: 
---------------------    
#. Anoop Saxena

Adoption of the Agenda (Nat)
==================================
* Added Certification

Certification
=====================
2 Banks paid. One has not submit the result yet. 
The other has, but not yet publisheable. 
Request from Open Banking to separate FAPI Certification result. This was discussed and those on the call agreed that it would be beneficial to separate the FAPI results from the OIDC results. Jospeh to speak to the certification team about this.

External Organizations
=============================
FDX
----
* Sept. 13, 14 in Detroit. 
* Presso needed. If you have one already, please send it to Bjorn and nat. 


Pull requests 
=================
`#131 <https://github.com/openid/fapi/issues/131>`__ first proposal to integrate JARM as equal option
-----------------------------------------------------------
JOseph is doing the final review. 

`#137 <https://github.com/openid/fapi/issues/137>`__ changed the draft to use the application/x-www-form-urlencoded encoding
-------------------------------------------------------------------------------
Related to issue `#253 <https://github.com/openid/fapi/issues/253>`__. 
Changes the JSON POST to form encoding. 

Brian asked that posting raw JSON may be simpler. 

`#134 <https://github.com/openid/fapi/issues/134>`__ FAPI-R/RW: client authentication restrictions apply to all endpoints
--------------------------------------------------------------------------------
Joseph will make the change to pull request. 

`#130 <https://github.com/openid/fapi/issues/130>`__ Initial attempt at listing requirements for FAPI HTTP signing
-----------------------------------------------------------------------
Accepted as a new document. 

`#129 <https://github.com/openid/fapi/issues/129>`__ First Cut
-----------------------

`#113 <https://github.com/openid/fapi/issues/113>`__ FAPI-R: Clarify authorization code reuse requirements
---------------------------------------------------------------


`#135 <https://github.com/openid/fapi/issues/135>`__ FAPI-RW: Apply cipher restrictions to < TLS 1.3
-----------------------------------------------------------
Just qualifying TLS cipher restrictions. 

Code reuse issue
-----------------------
Merged. 

`#125 <https://github.com/openid/fapi/issues/125>`__ CIBA: let AS determine whether signed request is mandatory
------------------------------------------------------------------
Merged. 

Issues
==============
`#239 <https://github.com/openid/fapi/issues/239>`__ FAPI part 2 should mention/require discovery? (Joseph)
--------------------------------------------------------------
In Open Banking, Discovery is mandated so there is no deployment impact in that respect. 
Two good comments from Brian and Torsten. 
Joseph will create a pull request. 

`#250 <https://github.com/openid/fapi/issues/250>`__ certification clarification request: grant_types_supported in discovery (Joseph)
---------------------------------------------------------------------------------------
People in the call agreed that it should be advertised, but we did not get to 
the conclusion whether it should be "SHALL" or "SHOULD". 

Discussion is going to be continued on the ticket and we will come back to it in the next call. 


AOB
==========================

The meeting was adjourned at 15:09 UTC.