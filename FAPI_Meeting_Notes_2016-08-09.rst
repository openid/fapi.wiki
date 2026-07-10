============================================
FAPI WG Meeting Notes (2016-08-09)
============================================
Date & Time: 2016-08-09 23:00 UTC (16:00 PDT) - 23:59 UTC

Location: GoToMeeting https://global.gotomeeting.com/join/321819862

Attendees: Nat, Anoop, (Abel Rojas as guest), Edmund, Henrik

.. sectnum::
   :suffix: .

.. contents:: Agenda

Roll Call
=============
Each attendee introduced themselves. 
Abel Rojas is from Mexico City and was observing as guest. 
Nat explained that to be a member, one has to sign the IPR Contribution Agreement. 

Adoption of the Agenda
=========================
The agenda was adopted unanimously as previously distributed. 

Document Restructuring
============================
Nat introduced the document restructuring proposal. 
Current draft jumps all around on different topics and is hard to read. 
Proposed new structure is as follows, which is available on the 
WG Wiki(https://github.com/openid/fapi/wiki/Editors-Draft-00)

Financial Services – Financial API::

    1. Scope
    2. Normative references
    3. Terms and definitions
    4. Symbols and Abbreviated terms
    5. Getting Tokens
    5.1. Introduction
    5.2. Read Only Access
    5.3. Write Access
    6. Using Tokens
    6.1 Introduction
    6.2 Read Only Access
    6.3 Write Access
    7. Resource APIs
    8. Security Considerations
    8.1 TLS Considerations
    9. Privacy Considerations
    10. Acknowledgement
    11. Bibliography
    Annex A Financial Data API Level 1 (Normative)

Note that the section structures are according to the ISO Directive Part 2. 

    ASK: Discuss whether the proposed structure is adequate, and give mandate 
    to editors to come up with a new WD. 

::

    The callers agreed to adopt the new structure and gave mandate to editors to act on it. 

External Org Relationships
=============================

UK Open Banking Development Group
------------------------------------

As the follow up to UK Open Banking Worg Group (OBWG) at ODI, Open Banking Development Group (OBDG) has been announced. 
See ODI Announcement (http://theodi.org/news/announcing-the-open-banking-development-group?platform=hootsuite). 

Membership strucutre etc. are available at (https://docs.google.com/document/d/1fUx0Hbc3k2F_NF4mXD55r2E_TKVU5KY6gDM1RJ0J1ds/edit#heading=h.g10eedc4thyf). 

Fee Structure:: 

    Corporate: GBP 5,000
    SME: GBP 720

Should we seek to be a member (under SME) or try to establish a liaison? 

    ASK: Discuss whether we should be a member or request a liaison relationship. 

Anoop shared the information from Intuit's UK team on this. 
He is concerned that we will end-up with multiple standards, where some of them are local. 
Nat pointed out that we should at least be able to come together on the security aspect and should strive 
to get the unified API. 
Callers agreed that it would be good to try to open a liaison channel. 
At the same time, each member should try to get the communication going. 

Action::

    * Nat to draft liaison request
    * Anoop to follow up with Intuit UK Team
    * Henrik to follow up with Danish Bank, who is a member of OBDG

ISO TC68
----------------

ISO TC68 will have a meeting this November. We probably should send a liaison request. 

    ASK: To Mandate Nat to develop a liaison request. 

Nat explained what is ISO TC68 and why it is valuable to submit the finished specs to ISO 
in relationship with WTO TBT treaty. While OpenID Process is WTO TBT treaty compliant and 
should count as an international standard, in many countries, they are not aware of OIDF 
standard and getting it published as ISO standard with ISO number is valuable in these 
cases. 

Action::

    Nat to draft liaison request

Nat further explained the liaison process, that it has to go through the liaison committee 
which is composed of Board EC and WG Chairs so that it can be sent as OIDF and not as a WG. 

New & Open Issues
======================
In the call, participants discussed the following issues 
listed in the [issue tracker](https://github.com/openid/fapi/issues)

Since we were short of time, we have gone through only the following issues: 

* issue `#2 <https://github.com/openid/fapi/issues/2>`__: Accounts: Total Pages and Page does not make sense

    It is not meant to be physical page but "memory page". Some companies have hundreds of accounts 
    and need "pagination". 
    Assigned to Anoop. Anoop is going to send the example so that we can make a better "description" 

* issue `#7 <https://github.com/openid/fapi/issues/7>`__: Add "Open Data" data set

    There is no such thing in DDA. We need to create our own. 
    David Tonge's group in UK is creating this. We need to get more info on it. 
    At the same time, we should gather more data on each countries so that we can come up with a sensible one. 
    Assigned to Anoop. 

* issue `#8 <https://github.com/openid/fapi/issues/8>`__: Should hard coded paths be avoided

    It is desirable not to constrain the path. DDA's path is just an example and implementations are free to 
    create their own path as long as they adhere to the functional requirements. 
    We will write in the main text that the paths in Annex A are only examples. 
    Assigned to Nat. 

Working Group members are asked to go through the rest of issues and put comments in the tracker / discuss on the email list. 

* issue `#4 <https://github.com/openid/fapi/issues/4>`__: Remove MessageFormat and references to it
* issue `#10 <https://github.com/openid/fapi/issues/10>`__: Internationalization of strings
* issue `#11 <https://github.com/openid/fapi/issues/11>`__: OAuth Profile should mandate RFC7636 (PKCE) for code flow
* issue `#12 <https://github.com/openid/fapi/issues/12>`__: OAuth Profile should mandate per AS redirect URI for Clients with session comparison
* issue `#13 <https://github.com/openid/fapi/issues/13>`__: TLS 1.0 should be banned
* issue `#14 <https://github.com/openid/fapi/issues/14>`__: Allowed Redirection Client URI is not a defined term
* issue `#15 <https://github.com/openid/fapi/issues/15>`__: Client Authentication, not Client Authorization
* issue `#16 <https://github.com/openid/fapi/issues/16>`__: Client Authentication -- Do we need TLS mutual authentication?
* issue `#17 <https://github.com/openid/fapi/issues/17>`__: Incomplete sentence "In line with FFIEC (Federal Financial Institutions Examination Council) guidance on Authentication to mitigate security risks."
* issue `#18 <https://github.com/openid/fapi/issues/18>`__: "Authorization token" is not a defined term in RFC6749
* issue `#19 <https://github.com/openid/fapi/issues/19>`__: Remove or Improve OAuth Interactions Diagram
* issue `#20 <https://github.com/openid/fapi/issues/20>`__: Meaning of the Surrogate Identifier Clause not clear
* issue `#21 <https://github.com/openid/fapi/issues/21>`__: Residual Data clause should be generalized and moved to privacy considerations
* issue `#22 <https://github.com/openid/fapi/issues/22>`__: Undefined OAuth response parameter `user_id` appears in the text
* issue `#23 <https://github.com/openid/fapi/issues/23>`__: How do I find AccountID to use in transfer?

The previous discussion results are recorded in each issue tickets. 

Some of the issue was related to the ambiguity etc. of 
the DDA spec that we are basing on. These (`#17 <https://github.com/openid/fapi/issues/17>`__, `#20 <https://github.com/openid/fapi/issues/20>`__, `#22 <https://github.com/openid/fapi/issues/22>`__) was 
assigned to Anoop, and Anoop will follow up. 

Action: 

    WG members to follow up with the issues. Anoop to send notes especially on (`#17 <https://github.com/openid/fapi/issues/17>`__, `#20 <https://github.com/openid/fapi/issues/20>`__, `#22 <https://github.com/openid/fapi/issues/22>`__). 

AOB
========

Next Call
----------
* Wed Aug 17, 2pm UTC (4pm Denmark, 7am PDT, 11pm JST)

    Anoop will not be able to join this call, but he will send notes before it so that the group can discuss it. 

Meeting was adjourned at 23:59 UTC. 
