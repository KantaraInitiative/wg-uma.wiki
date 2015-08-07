> I've written up some materials in prep for the call.  Not sure where best to iterate and so I'm posting below, in this Wiki page:  

# Select Relevant Background Materials

## Key Legally Relevant UMA Provisions

> COMMENT: Section 8.4 and 9 describe direct legal benchmarks.  Sections 3.2 and 10.x relate to key transactions and log data forming evidence relevant to expected legal conduct and results. Logging is a key way to create and preserve relevant evidence and a good example in rules that apply to parties using OpenID Connect can be found here: https://github.com/mitreid-connect/trust-framework/blob/master/TrustFramework.md#36-event-logging   A great example is with Consent Receipt work.  This is fundamentally about evidence in the context of this topic: https://github.com/xmlgrrl/UMA-Specifications/wiki/UMA-Legal#legal-evidence-1

8.4. Profiles, Binding Obligations, and Trust Establishment

Parties operating and using UMA software entities have opportunities to establish agreements about mutual rights, responsibilities, and common interpretations of UMA constructs for consistent and expected software behavior. These agreements can be used to improve the parties' respective security postures, and written profiles are a key mechanism for conveying and enforcing these agreements. Section 6 discusses profiling. Section 5 discusses profiling for extensibility. [UMA-obligations] discusses the development of binding obligations.

9. Privacy Considerations

The authorization server comes to be in possession of resource set information that may reveal information about the resource owner, which the authorization server's trust relationship with the resource server is assumed to accommodate. However, the client is a less-trusted party -- in fact, entirely untrustworthy until authorization data is associated with its RPT. The more information about a resource set that is registered, the more risk of privacy compromise there is through a less-trusted authorization server.

The primary privacy duty of UMA's design is to the resource owner. However, privacy considerations affect the requesting party as well. This can be seen in the issuance of an AAT, which represents the approval of a requesting party for a client to engage with an authorization server to perform tasks needed for obtaining authorization, possibly including pushing claim tokens.

Parties operating and using UMA software entities have opportunities to establish agreements about mutual rights, responsibilities, and common interpretations of UMA constructs for consistent and expected software behavior. These agreements can be used to improve the parties' respective privacy postures. For information about the additional technical, operational, and legal elements of trust establishment, see [UMA-obligations]. Additional considerations related to Privacy by Design concepts are discussed in [UMA-PbD].


3.2. Resource Server Registers Requested Permission With Authorization Server

The resource server uses the protection API's permission registration endpoint to register a requested permission with the authorization server that would suffice for the client's access attempt. The authorization server returns a permission ticket for the resource server to give to the client in its response. The PAT provided in the API request implicitly identifies the resource owner ("subject") to which the permission applies...

10.1. JSON Web Token Claims Registration

This specification registers the claim defined in Section 3.3.2.

10.1.1. Registry Contents

Claim name: permissions
Claim description: Array of objects, each describing a set of scoped, time-limitable entitlements to a resource set
Change controller: Kantara Initiative User-Managed Access Work Group - wg-uma@kantarainitiative.org
Specification document: Section 3.3.2 in this document

10.2. Well-Known URI Registration

This specification registers the well-known URI defined in Section 1.4.

10.2.1. Registry Contents

URI suffix: uma-configuration
Change controller: Kantara Initiative User-Managed Access Work Group - wg-uma@kantarainitiative.org
Specification document: Section 1.4 in this document

## Key UMA Meeting Minutes

Here is a selection from the minutes of the July 16 meeting:
 
The license model we discussed last time could be extended with the machine-readable license language.  Tim brought up if we bake the language into the scope (or even resource set?) descriptions; this is an idea Dazza had a long time ago. 

Eve calls this a "notice model" because the act of using the scopes (exercising the license?) binds the RqP. Jon would say, rather that the RO is the licensor and has issued the license; it's the opposite of a notice model. You can have choice exercised through the issuance of multiple different licenses.

Eve's attempt at a dialogue that achieves Bob's consent need not be mapped to contract; licensure could work as a model too, says Jon.

The time seems to be right to start having legal subgroup meetings to come to recommendations about 
RO-RqP, 
RS-AS, and 
any other transactional relationships in the UMA environment. 

Adrian suggests inviting Jim Hazard as well. The goals might be:

·         Jurisdictional friendliness internationally
·         Applicability to many different vertical and horizontal use cases, including health
·         Support of higher-level access federation trust frameworks and similar efforts

[Comments: A firmer grounding in contract enforceability and other sources of legally binding rules would be helpful.  The scope authorization information seen by a user when they grant consent to access a protected resource is important.  The notes above suggest this information has been discussed as an opportunity to provide notice or grant a license.  These are both valuable and accurate views.  It is also true that the moment a user sees terms of authorization and has the choice whether to grant consent is an opportunity to create and preserve evidence of a binding agreement between the parties (current and future) to transactions conducted based on the consent then given.  It is recommended that the terms of authorization be construed as material parts of the agreement between parties to the transactions involving the authorizations provided by the user.]

## Email Summary of Eve’s Intended Direction

1. Paraphrasing, you seek to proactively map UMA’s flows to recommendations that contract lawyers would be comfortable with. The goal of this mapping and other subgroup work is to remove inhibitors to UMA’s adoption in a variety of contractual and legal ecosystems. 

There are many ways to promote lawyers' familiarity and general comfort with adoption and use of new technologies and the corresponding contracts and other legal instruments. I agree this is a great method of removing or reducing the power of inhibitors to adoption...

2. The mission is: "Develop recommendations about resource owner-and-requesting party [Alice-and-Bob], resource server-and-authorization server [service-and-hub], and any other transactional relationships in the UMA environment, keeping in mind international jurisdictional friendliness; applicability to many different vertical and horizontal use cases, including health; and support of higher-level access federation trust frameworks and similar efforts."  

This is not really coherent to me. But that's ok. See item #4. 

3. “Transaction", “consent", “licensure",  “contract" , "data protection” and “privacy” are key words. This is really helpful to see spelled out and I agree that each word and concept is important. 

4. I suggest the best initial task of the group would be to collectively (online especially) home a mission and scope statement starting from what you wrote (see item #2) in a way that tracks to whatever the people involved agree would be likely to achieve your goals (see item #1) and can more or less realistically agree to work on together until it's completed. Tweaking the mission to achieve the goals could - in a pinch - also serve as the output of this group in the form of a recommendation to the full UMA committee of what needs to be done on the legal front. Or if it is more productive the legal group may also be able to turn out some good artifacts along the lines of whatever it says needs to be created (model contracts?  Contract and Scope approaches? Legal Education webinars? Draft Statutes? Etc)

Thanks,
 - Dazza

## Recent UMA Email Regarding Consent Management:

Allan Foster Proposes: “In the discussion there was talk of the new flow,  and how we get Bob's consent.  It came to me that we are only talking about using the token endpoint, at the moment.  In order to collect claims about Bob, wouldn't we need to use the User Endpoint?  If so,  this should happen early in the flow,  and is where the actual consent can be captured”

Eve Replies: “Oh right, we were talking as if “Bob” would go to the token endpoint, and he never would. He would have to be sent to the OAuth authorization endpoint to authorize the issuance of the token. Is it accurate to say that he would also be authorizing the general interaction between the AS and client (that participating in an UMA-flavored grant flow and thus planning to do extra stuff like perhaps exchange claims)?”



# Legal Context and Opportunity Canvas

## The Grant of Authorization for Future Automated Transactions

When the user sees the individual authorizations connected to a scope and chooses to grant consent we have a major legal nexus point.  This is the time, place and manner when parties agree to the same thing.  This is the moment of value and of opportunity to structure the deals, relationships, transactions and other expectations of the parties to that agreement.  

The grant of a license is a very narrow example of the broader legal opportunity canvas I just described.  The agreement to terms certainly may in some cases be specifically to license use of intellectual property belonging to the resource owner - can cover many common OAuth 2 use cases that do not involve the license of any property right of the resource owner but do involve the contractual mutual commitment of parties to provide or receive a wide variety of services, to conduct a range of transactions or to take many other types of actions.  From a legal perspective, the agreement to terms also provides evidence of notice provided to a user.  But when you walk into a store to buy mobile phone service does the provider simply show you the contract so you have been put on notice of it, or do they ask you to sign it and give you a copy for your records?  The act of creating and preserving evidence of user assent to terms provides a clear record to all parties concerned upon which future actions can prudently be based.  This act is commonly known as an “electronic signature” and it assumes the parties (the user and the other parties) are agreeing to binding obligations.  The context and circumstances surrounding this use case should demonstrate that an ordinary reasonable person would have understood what was happening.  Some services use the flashing of OAuth 2 permissions as though it is nothing more than putting the user on notice and could plausibly be accomplished as a tiny link on the bottom of a screen of text (as happens with terms and conditions, privacy policies and other user agreements today).  By contrast, however, the cornerstone of OAuth 2 is an explicit user action that clearly indicates a human has assented to a specific set of authorizations.  All of the authorizations are visible to them on the same screen assent is provided.  This could not be a more obvious legal interaction pattern.  It is called “contractual assent”.  Assent is the basic mechanism used for UMA types of grants, which depending on the context could also be known as “consent” or “approval” or “authorization” and most notably the execution an “electronic signature”.  

## Key Legal Terms and Constructs:

UMA Legal Consent to Future Automated Transactions Through Electronic Agents 

UETA: “A contract may be formed by the interaction of electronic agents of the parties, even if no individual was aware of or reviewed the electronic agents’ actions or the resulting terms and agreements.”

“A contract may be formed by the interaction of an electronic agent and an individual, acting on the individual’s own behalf or for another person, including by an interaction in which the individual performs actions that the individual is free to refuse to perform and which the individual knows or has reason to know will cause the electronic agent to complete the transaction or performance.”

“Automated transaction” means a transaction conducted or performed, in whole or in part, by electronic means or electronic records, in which the acts or records of one or both parties are not reviewed by an individual in the ordinary course in forming a contract, performing under an existing contract, or fulfilling an obligation required by the transaction.

“Electronic agent” means a computer program or an electronic or other automated means used independently to initiate an action or respond to electronic records or performances in whole or in part, without review or action by an individual.

“Electronic signature” means an electronic sound, symbol, or process attached to or logically associated with a record and executed or adopted by a person with the intent to sign the record.

## Applying Terms and Constructs to UMA

Deploy UMA systems such that an electronic signature clearly authorizes an electronic agent to conduct pre-defined future electronic transactions on behalf of and binding upon that user.

Breaking that down, at deployment time, one would look toward the following sorts of things:

* The electronic signature is now commonly accomplished by OAuth 2 via manual user action of clicking a “yes” option (the proverbial big green button).  For UMA purposes, it would be wise to clearly signal a legal signature experience at the moment when a consent is given authorizing future UMA type electronic transactions.  

The electronic signature can in theory be effectuated by the current practice of simply manually clicking a green button. However, this practice can be shown not to constitute a valid legal signature because most people do not believe they are performing an action “with the intent to sign” a contract or other agreement when they click those buttons.  As the process of clicking to the next screen gets more and more routine it less and less resembles the important social, business and legal decision to sign on the dotted line.  Therefore, some additional gating ceremony is needed at the juncture of providing consent in order to establish a clear record of a deliberate affirmative action by the user warranting the legal conclusion that the user intended to provide their signature authorizing later automated transactions on their behalf and to which they presently agree to be legally bound in the future. 

The authorization is exists and can be captured at three levels: human readable, machine readable and lawyer readable dimensions of what the user authorizes.  Evidence demonstrating the authorizations granted by a user should be created and preserved for each consent provided and that evidence should be equally accessible to all parties to the transactions authorized by the consent. The human and technical authorizations can exist as a small JSON object (existing practices suffice) and should include a link or links to the relevant contracts or other instruments intended to legally define the transaction. 

The human readable authorization is what the user sees when they click the green button and it is what should be primarily responsible for defining the expected business and legal outcomes resulting from that user action.  The machine readable authorization is technically defined primarily by the respective scopes correlating to the permissions displayed to the user defining what they are consenting to approve.  The lawyer readable authorization is defined by the contracts, licenses, statutes, regulations, judicial holdings and other legal rules applicable to the relevant transactions and the parties.  an electronic agent (user agents and other services via OAuth 2 enabled system).

## Legal Evidence

At the end of the day, for legal purposes, a transactional log file would suffice.  The log should contain entries for each consent.  A copy of the relevant info of each entry should be readily accessible to or sent as acknowledgement or receipt to each party to whom it is relevant.  The fully entry for a consent should indicate the relevant parties, the authorization granted by the consent, links to relevant legal rules and minimum system metadata (date-time stamp, app IDs, device ID’s, etc).  Objective test: From the log file, a neutral third party should be able to identify the relevant parties, the authorizations to which consent was granted and establish basic environmental transactional metadata (ie: how/when/where the actions took place).  Periodically posting the digest of a hash or encrypted hash of consent transaction logs to the legal notices section of a newspaper of wide circulation and/or to a generally accepted blockchain of wide distribution would be a good practice.

# Potential Recommendations

The subgroup should recommend to the full UMA group that a companion implementers legal guide be created describing opportunities and options for deployment and use of UMA.  The guide should provide sample generic agreements for parties to UMA transactions to establish mutual rights, responsibilities, and common interpretations of UMA constructs.  The guide should provide specific examples of how such rights, responsibilities and common interpretations can be communicated, agreed, logged, used and retained.  The examples should be premised on updated use cases and scenarios developed after the GitHub issues are mostly wrangled and should be iteratively developed as part of drafting the legal guide.


# Select Relevant Background Materials

## Key Legally Relevant UMA Provisions

> COMMENT: Section 8.4 and 9 describe direct legal benchmarks.  Sections 3.2 and 10.x relate to key transactions and log data forming evidence relevant to expected legal conduct and results.

8.4. Profiles, Binding Obligations, and Trust Establishment

Parties operating and using UMA software entities have opportunities to establish agreements about mutual rights, responsibilities, and common interpretations of UMA constructs for consistent and expected software behavior. These agreements can be used to improve the parties' respective security postures, and written profiles are a key mechanism for conveying and enforcing these agreements. Section 6 discusses profiling. Section 5 discusses profiling for extensibility. [UMA-obligations] discusses the development of binding obligations.

9. Privacy Considerations

The authorization server comes to be in possession of resource set information that may reveal information about the resource owner, which the authorization server's trust relationship with the resource server is assumed to accommodate. However, the client is a less-trusted party -- in fact, entirely untrustworthy until authorization data is associated with its RPT. The more information about a resource set that is registered, the more risk of privacy compromise there is through a less-trusted authorization server.

The primary privacy duty of UMA's design is to the resource owner. However, privacy considerations affect the requesting party as well. This can be seen in the issuance of an AAT, which represents the approval of a requesting party for a client to engage with an authorization server to perform tasks needed for obtaining authorization, possibly including pushing claim tokens.

Parties operating and using UMA software entities have opportunities to establish agreements about mutual rights, responsibilities, and common interpretations of UMA constructs for consistent and expected software behavior. These agreements can be used to improve the parties' respective privacy postures. For information about the additional technical, operational, and legal elements of trust establishment, see [UMA-obligations]. Additional considerations related to Privacy by Design concepts are discussed in [UMA-PbD].


3.2. Resource Server Registers Requested Permission With Authorization Server

The resource server uses the protection API's permission registration endpoint to register a requested permission with the authorization server that would suffice for the client's access attempt. The authorization server returns a permission ticket for the resource server to give to the client in its response. The PAT provided in the API request implicitly identifies the resource owner ("subject") to which the permission applies...

10.1. JSON Web Token Claims Registration

This specification registers the claim defined in Section 3.3.2.

10.1.1. Registry Contents

Claim name: permissions
Claim description: Array of objects, each describing a set of scoped, time-limitable entitlements to a resource set
Change controller: Kantara Initiative User-Managed Access Work Group - wg-uma@kantarainitiative.org
Specification document: Section 3.3.2 in this document

10.2. Well-Known URI Registration

This specification registers the well-known URI defined in Section 1.4.

10.2.1. Registry Contents

URI suffix: uma-configuration
Change controller: Kantara Initiative User-Managed Access Work Group - wg-uma@kantarainitiative.org
Specification document: Section 1.4 in this document

## Key UMA Meeting Minutes

Here is a selection from the minutes of the July 16 meeting:
 
The license model we discussed last time could be extended with the machine-readable license language.  Tim brought up if we bake the language into the scope (or even resource set?) descriptions; this is an idea Dazza had a long time ago. 

Eve calls this a "notice model" because the act of using the scopes (exercising the license?) binds the RqP. Jon would say, rather that the RO is the licensor and has issued the license; it's the opposite of a notice model. You can have choice exercised through the issuance of multiple different licenses.

Eve's attempt at a dialogue that achieves Bob's consent need not be mapped to contract; licensure could work as a model too, says Jon.

The time seems to be right to start having legal subgroup meetings to come to recommendations about 
RO-RqP, 
RS-AS, and 
any other transactional relationships in the UMA environment. 

Adrian suggests inviting Jim Hazard as well. The goals might be:

·         Jurisdictional friendliness internationally
·         Applicability to many different vertical and horizontal use cases, including health
·         Support of higher-level access federation trust frameworks and similar efforts

[Comments: A firmer grounding in contract enforceability and other sources of legally binding rules would be helpful.  The scope authorization information seen by a user when they grant consent to access a protected resource is important.  The notes above suggest this information has been discussed as an opportunity to provide notice or grant a license.  These are both valuable and accurate views.  It is also true that the moment a user sees terms of authorization and has the choice whether to grant consent is an opportunity to create and preserve evidence of a binding agreement between the parties (current and future) to transactions conducted based on the consent then given.  It is recommended that the terms of authorization be construed as material parts of the agreement between parties to the transactions involving the authorizations provided by the user.]

## Email Summary of Eve’s Intended Direction

1. Paraphrasing, you seek to proactively map UMA’s flows to recommendations that contract lawyers would be comfortable with. The goal of this mapping and other subgroup work is to remove inhibitors to UMA’s adoption in a variety of contractual and legal ecosystems. 

There are many ways to promote lawyers' familiarity and general comfort with adoption and use of new technologies and the corresponding contracts and other legal instruments. I agree this is a great method of removing or reducing the power of inhibitors to adoption...

2. The mission is: "Develop recommendations about resource owner-and-requesting party [Alice-and-Bob], resource server-and-authorization server [service-and-hub], and any other transactional relationships in the UMA environment, keeping in mind international jurisdictional friendliness; applicability to many different vertical and horizontal use cases, including health; and support of higher-level access federation trust frameworks and similar efforts."  

This is not really coherent to me. But that's ok. See item #4. 

3. “Transaction", “consent", “licensure",  “contract" , "data protection” and “privacy” are key words. This is really helpful to see spelled out and I agree that each word and concept is important. 

4. I suggest the best initial task of the group would be to collectively (online especially) home a mission and scope statement starting from what you wrote (see item #2) in a way that tracks to whatever the people involved agree would be likely to achieve your goals (see item #1) and can more or less realistically agree to work on together until it's completed. Tweaking the mission to achieve the goals could - in a pinch - also serve as the output of this group in the form of a recommendation to the full UMA committee of what needs to be done on the legal front. Or if it is more productive the legal group may also be able to turn out some good artifacts along the lines of whatever it says needs to be created (model contracts?  Contract and Scope approaches? Legal Education webinars? Draft Statutes? Etc)

Thanks,
 - Dazza

## Recent UMA Email Regarding Consent Management:

Allan Foster Proposes: “In the discussion there was talk of the new flow,  and how we get Bob's consent.  It came to me that we are only talking about using the token endpoint, at the moment.  In order to collect claims about Bob, wouldn't we need to use the User Endpoint?  If so,  this should happen early in the flow,  and is where the actual consent can be captured”

Eve Replies: “Oh right, we were talking as if “Bob” would go to the token endpoint, and he never would. He would have to be sent to the OAuth authorization endpoint to authorize the issuance of the token. Is it accurate to say that he would also be authorizing the general interaction between the AS and client (that participating in an UMA-flavored grant flow and thus planning to do extra stuff like perhaps exchange claims)?”



# Legal Context and Opportunity Canvas

## The Grant of Authorization for Future Automated Transactions

When the user sees the individual authorizations connected to a scope and chooses to grant consent we have a major legal nexus point.  This is the time, place and manner when parties agree to the same thing.  This is the moment of value and of opportunity to structure the deals, relationships, transactions and other expectations of the parties to that agreement.  

The grant of a license is a very narrow example of the broader legal opportunity canvas I just described.  The agreement to terms certainly may in some cases be specifically to license use of intellectual property belonging to the resource owner - can cover many common OAuth 2 use cases that do not involve the license of any property right of the resource owner but do involve the contractual mutual commitment of parties to provide or receive a wide variety of services, to conduct a range of transactions or to take many other types of actions.  From a legal perspective, the agreement to terms also provides evidence of notice provided to a user.  But when you walk into a store to buy mobile phone service does the provider simply show you the contract so you have been put on notice of it, or do they ask you to sign it and give you a copy for your records?  The act of creating and preserving evidence of user assent to terms provides a clear record to all parties concerned upon which future actions can prudently be based.  This act is commonly known as an “electronic signature” and it assumes the parties (the user and the other parties) are agreeing to binding obligations.  The context and circumstances surrounding this use case should demonstrate that an ordinary reasonable person would have understood what was happening.  Some services use the flashing of OAuth 2 permissions as though it is nothing more than putting the user on notice and could plausibly be accomplished as a tiny link on the bottom of a screen of text (as happens with terms and conditions, privacy policies and other user agreements today).  By contrast, however, the cornerstone of OAuth 2 is an explicit user action that clearly indicates a human has assented to a specific set of authorizations.  All of the authorizations are visible to them on the same screen assent is provided.  This could not be a more obvious legal interaction pattern.  It is called “contractual assent”.  Assent is the basic mechanism used for UMA types of grants, which depending on the context could also be known as “consent” or “approval” or “authorization” and most notably the execution an “electronic signature”.  

## Key Legal Terms and Constructs:

UMA Legal Consent to Future Automated Transactions Through Electronic Agents 

UETA: “A contract may be formed by the interaction of electronic agents of the parties, even if no individual was aware of or reviewed the electronic agents’ actions or the resulting terms and agreements.”

“A contract may be formed by the interaction of an electronic agent and an individual, acting on the individual’s own behalf or for another person, including by an interaction in which the individual performs actions that the individual is free to refuse to perform and which the individual knows or has reason to know will cause the electronic agent to complete the transaction or performance.”

“Automated transaction” means a transaction conducted or performed, in whole or in part, by electronic means or electronic records, in which the acts or records of one or both parties are not reviewed by an individual in the ordinary course in forming a contract, performing under an existing contract, or fulfilling an obligation required by the transaction.

“Electronic agent” means a computer program or an electronic or other automated means used independently to initiate an action or respond to electronic records or performances in whole or in part, without review or action by an individual.

“Electronic signature” means an electronic sound, symbol, or process attached to or logically associated with a record and executed or adopted by a person with the intent to sign the record.

## Applying Terms and Constructs to UMA

Deploy UMA systems such that an electronic signature clearly authorizes an electronic agent to conduct pre-defined future electronic transactions on behalf of and binding upon that user.

Breaking that down, at deployment time, one would look toward the following sorts of things:

* The electronic signature is now commonly accomplished by OAuth 2 via manual user action of clicking a “yes” option (the proverbial big green button).  For UMA purposes, it would be wise to clearly signal a legal signature experience at the moment when a consent is given authorizing future UMA type electronic transactions.  

The electronic signature can in theory be effectuated by the current practice of simply manually clicking a green button. However, this practice can be shown not to constitute a valid legal signature because most people do not believe they are performing an action “with the intent to sign” a contract or other agreement when they click those buttons.  As the process of clicking to the next screen gets more and more routine it less and less resembles the important social, business and legal decision to sign on the dotted line.  Therefore, some additional gating ceremony is needed at the juncture of providing consent in order to establish a clear record of a deliberate affirmative action by the user warranting the legal conclusion that the user intended to provide their signature authorizing later automated transactions on their behalf and to which they presently agree to be legally bound in the future. 

The authorization is exists and can be captured at three levels: human readable, machine readable and lawyer readable dimensions of what the user authorizes.  Evidence demonstrating the authorizations granted by a user should be created and preserved for each consent provided and that evidence should be equally accessible to all parties to the transactions authorized by the consent. The human and technical authorizations can exist as a small JSON object (existing practices suffice) and should include a link or links to the relevant contracts or other instruments intended to legally define the transaction. 

The human readable authorization is what the user sees when they click the green button and it is what should be primarily responsible for defining the expected business and legal outcomes resulting from that user action.  The machine readable authorization is technically defined primarily by the respective scopes correlating to the permissions displayed to the user defining what they are consenting to approve.  The lawyer readable authorization is defined by the contracts, licenses, statutes, regulations, judicial holdings and other legal rules applicable to the relevant transactions and the parties.  an electronic agent (user agents and other services via OAuth 2 enabled system).

## Legal Evidence

At the end of the day, for legal purposes, a transactional log file would suffice.  The log should contain entries for each consent.  A copy of the relevant info of each entry should be readily accessible to or sent as acknowledgement or receipt to each party to whom it is relevant.  The fully entry for a consent should indicate the relevant parties, the authorization granted by the consent, links to relevant legal rules and minimum system metadata (date-time stamp, app IDs, device ID’s, etc).  Objective test: From the log file, a neutral third party should be able to identify the relevant parties, the authorizations to which consent was granted and establish basic environmental transactional metadata (ie: how/when/where the actions took place).  Periodically posting the digest of a hash or encrypted hash of consent transaction logs to the legal notices section of a newspaper of wide circulation and/or to a generally accepted blockchain of wide distribution would be a good practice.

# Potential Recommendations

The subgroup should recommend to the full UMA group that a companion implementers legal guide be created describing opportunities and options for deployment and use of UMA.  The guide should provide sample generic agreements for parties to UMA transactions to establish mutual rights, responsibilities, and common interpretations of UMA constructs.  The guide should provide specific examples of how such rights, responsibilities and common interpretations can be communicated, agreed, logged, used and retained.  The examples should be premised on updated use cases and scenarios developed after the GitHub issues are mostly wrangled and should be iteratively developed as part of drafting the legal guide.