===========================================
FAPI WG Agenda & Meeting Notes (2025-04-03) 
===========================================
* Date & Time: 2025-04-04 01:00 UTC
* Location: https://zoom.us/j/97456084642?pwd=bTRFVzk4ZmlRK1M3bEprRlN5c3JFZz09 


.. sectnum:: 
   :suffix: .

.. contents:: Agenda

The meeting was called to order at 00:00 UTC. 

Roll Call (Anoop)
=====================
* Attendees:  Nat, Mark, Dima, Anoop 
* Regrets:    

Events Update
================= 
 
* ISO/IEC JTC 1/SC 27/WG5: March 10-15, 2025 in Fairfax
* ISO/IEC JTC 1/SC 27: March 17-18, 2025 in Fairfax
* MOSIP Connect: March 11-13 in Philippines
* IETF Bangkok: March 15-21
* OIDF Workshop prior to IIW: April 7
* DCP Working Group meeting prior to the workshop at Google
* IIW Spring 2025: April 8-10
* OpenID Federation Interop Event, April 28-30, 2025
* RSA 2025 (April 28-May 1) in San Francisco
* EIC in Berlin (May 6-9)
* Identiverse in Las Vegas (June 3-6)
* FDX Global Summit (end of April in Washington, D.C.) - Joseph and Gail will present on the benefits of the "blue" profile
* Federation Interop event in Sweden (end of April)


OIDF calendar
-----------------------------
OIDF calendar on website is current: https://openid.net/calendar/

Liaison/Ext Org
==================


Pull Requests / Issues Discussion
====================================

* Issue #273 (Security considerations for large access tokens)
* * https://bitbucket.org/openid/fapi/issues/273/security-considerations-re-large-access 
* * George proposed text for the implementation and deployment advice document:
* * 
* * "As key size grows, and more claims added to access tokens, it's possible for the HTTP authorization header containing the access token plus other headers to cumulatively be larger than the allowed buffer size for HTTP requests in many web infrastructure components. It's important to watch this closely via logging and alerting to ensure that production traffic is not adversely affected, and that adjustments to the allowed buffer size can be made in a timely manner."
* *  Consensus was to add the text to the implementation advice document
* * The default buffer size is typically around 8K, but this wasn't added to the text to avoid being too specific
- **Notes**
- No specific size limit is being proposed
- The main issue is not just browser limitations but server-side header size limits
- George Fletcher had proposed text for implementation guidance
- Adding text to the troubleshooting section of the implementer guide
- Similar issues exist for State parameter which in some implementations contains scopes that exceed URI limitations

* Issue #260 (Android app links)
* *  https://bitbucket.org/openid/fapi/issues/260/add-section-in-the-implementation-advice
* * Joseph reported that Android app links remain weaker than Universal Links:
* * *  The auto-verify feature helps, but there are still issues if the official app isn't installed
* * *  A rogue app can claim the URL using lower security mechanisms
* * * Android has not fixed the issue where only one app can claim the URL (like Universal Links)
* * * **Recommendations:**
* * * Include guidance in security considerations that Android app links are not a full protection against impersonation
* * * Mention that app links are still better than custom schemes
* * * Note other methods to protect against impersonation on Android (app attestation, device attestation)
* x-fapi Headers (Issue #282)
* * https://bitbucket.org/openid/fapi/issues/282/fapi-20-x-fapi-headers 
* * Discussion about the use of X-FAPI headers that were in FAPI 1 but removed from FAPI 2
* * Dima noted that while most headers aren't properly used, the X-FAPI-Interaction-ID is valuable for debugging and tracking.
* * Note that x- prefix convention is outdated
* Issue #290 (X-FAPI-Interaction-ID)
* * https://bitbucket.org/openid/fapi/issues/290/x-fapi-interaction-id-across-client-to-as
* * Discussion about interaction IDs for debugging and flow tracking:
* * *  The X-FAPI-Interaction-ID header is useful for troubleshooting
* * *  Question about using the same interaction ID across multiple parts of the flow
* * * Filip noted it's not possible for clients to add the interaction ID to authorization requests in redirects
* * *  The interaction ID is not trusted for security, just useful for debugging
* * *  Consensus to keep using the X- prefix despite it being technically deprecated (RFC 6648)
* * *  Dima will update the issue and suggest a PR with guidance that:
  1. Keep the existing X-FAPI-Interaction-ID usage similar to FAPI 1
  2. Acknowledge that linking to multiple requests is possible but not for redirect parts of the flow

* Issue #306: Webhook support in FAPI
* * https://bitbucket.org/openid/fapi/issues/306/webhook-support-in-fapi 
* * Each ecosystem has done their desired implementation. Dima pointed out while back in UK (link in ticket),  as well FDX has implemented Notification framework. 
* * We can decide to close this request. 


* Issue # 223 (Need of a customer unique/immutable identity as part of ID Token) 
* * https://bitbucket.org/openid/fapi/issues/223/need-of-a-customer-unique-immutable



Next Call
==============================
Next call will be an Atlantic Call.