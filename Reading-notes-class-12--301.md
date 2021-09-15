Harrison Evans

9/15/21


Users new to RADIUS, EAP or AAA in general are encouraged to read the following standards:
* RFC 2865 - Remote Authentication Dial In User Service (RADIUS)
* RFC 2866 - RADIUS Accounting
**and if working with EAP:**
* RFC 3748 - Extensible Authentication Protocol (EAP)
* RFC 3579 - RADIUS (Remote Authentication Dial In User Service) Support For Extensible Authentication Protocol (EAP)

This should provide a solid foundation in RADIUS and EAP at a protocol level.

**How things work in Radius,**

“The client sends the server a RADIUS authentication request. You don't decide what's in the request, the client does. The server doesn't decide what's in the request, the client does. The client is 100% responsible for everything in the request.”
“Authentication a user - authenticate {}
At the end of authorization, the server will check if anything sets the Auth-Type.
If nothing did, it immediately rejects the request.
Let's suppose that the client sends a request with a User-Password attribute, and pap is enabled, the pap module will then have set Auth-Type = pap."
**Insufficient information:**

"But WAIT! What if the client sends a MSCHAP request? What does the radius server say then?
Well that's a fine kettle of fish! That client has really really tied my hands on this one!
In this case, the mschap module looks at the request, and finds the MS-CHAP attributes. It sets the Auth-Type to itself (mschap). A database module (such as LDAP, above) gets the "known good" password, and adds it to the request. The mschap module is then run for authentication. It looks for either a clear text password or nt-hash (why? look at the protocol table). If one of those hasn't been added by a datastore, the mschap module says:
Sorry, I can't authenticate the user, because I don't have the information I need to validate MSCHAP.
But now the server has run out of options! Its only choice was mschap because that's what the client sent in the request. The mschap module can't do anything because you didn't give it a useful "known good" password . So the server has no choice but to reject the request. The MSCHAP data might be correct, but the server has no way to know that. So it replies with a reject.”
 
 

https://docs.google.com/document/d/1oikV1RTXk6_uoZpmErTuEaH7bolFMOBe31rw7Bxxt78/edit?usp=sharing 


