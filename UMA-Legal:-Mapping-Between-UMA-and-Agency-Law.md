Because Agency law is well understood and relatively consistent in various jurisdictions around the world, and because it is more fundamental than contract law, it is valuable to map UMA parties and flows to interpretations of Principal, Agent, and Third Party roles. This is a first step towards structuring an UMA-related transaction.

It was suggested that we use [Restatement (Third) of the Law - Agency](https://users.wfu.edu/palmitar/ICBCorporations-Companion/Conexus/UniformActs/Restatement(third)Agency.pdf) to inform our analysis.

Generally, the party we are most concerned with is "Alice", our personification of an individual serving as an UMA resource owner. Thus, she is typically the Principal. See the [Terminology](https://github.com/KantaraInitiative/wg-uma/wiki/UMA-Legal:-Terminology) page in order to understand terms used on this page.

## Mapping OAuth to Agency Law

UMA is built on OAuth technology, so OAuth is fundamental to UMA.

A layman's description of OAuth entities can be found in the HEART use cases; for example, [Elderly Mom with Family Caregiver](https://docs.google.com/document/d/1V3e_fDH63fNDsV-WOGKcyg0ebuW165DOpjY_RcuMk4U/edit#heading=h.h6oukcn7dpmy). Though the use case is health-related, the OAuth description is not.

### Basic OAuth Flow

Here is a very brief list of typical OAuth technical interactions that helped us analyze the Agency proposition (leaving out many complex security-related details that are unrelated to our purposes here). Note that in OAuth, it can be assumed that the AS and RS software are co-located and are run by the same party. Hence, we say "AS/RS".

1. AS gives client credentials to C
1. (in any order with the above) AS/RS gives user credentials to RO
1. RO logs in to C
1. RO chooses AS/RS from C
1. C redirects RO to AS
1. RO logs in and consents to access token issuance
1. AS issues access token for C to use
1. AS redirects RO back to C
1. C eventually gets RO back and also gets access token
1. (ongoing) C uses access token at RS on behalf of RO, possibly operated live by RO or possibly with RO offline
1. (later) AS might expire the access token, requiring C to use a refresh token (uninteresting for our purposes here) or requiring the RO to engage in access token issuance consent again
1. (later) RO might revoke the access token

### Proposal for Mapping OAuth to Agency Law

We choose to make the (human) Authorizing Party the Principal. The AS/RS Operator is therefore the Third Party, and the Client Operator is the Agent. This is true even when the triangle among them hasn’t been fully formed yet.

Questions:

* Is it possible to see the AS/RS Operator as the Authorizing Party's Agent and the Client Operator as the Third Party instead, depending on the kind of application functionality and which side (service or app) the individual feels more aligned with? If so, what difference does the switch make?

* How do we deal with parties that act as Agents for multiple other parties, a la “brokers”?

* AS and RS are almost certainly run by the same operator; trust between is established in some unknown fashion
Thus, two legs of the triangle are formed. Later,the third leg of the triangle will be formed, enabling a full application of the roles we have chosen. Do we care about the “private” agreements that might have been formed for each of these two legs?

## Mapping UMA to Agency Law

By contrast with OAuth, UMA enables an individual resource owner to have more control over 

A layman's description of UMA entities can be found in the HEART use cases; for example, [Elderly Mom with Family Caregiver](https://docs.google.com/document/d/1V3e_fDH63fNDsV-WOGKcyg0ebuW165DOpjY_RcuMk4U/edit#heading=h.ky8slquqkq9w). Though the use case is health-related, the UMA description is not.

### Proposal for Mapping UMA to Agency Law

Adrian, with Eve's input, developed the following analysis of UMA in light of Agency law, with embedded interpretation and questions. *This needs careful review and is not normative output of the subgroup.*

1. The unique and essential value of UMA is the ability for a Principal to specify a standards-based Agent to a Third Party.
  1. The UMA resource owner (RO) is the Principal, the UMA authorization server (AS) is the Agent, and the UMA resource server (RS) is the Third Party.
1. The Third Party derives value from a “safe harbor” protection when sharing data that is under its control.
  1. The UMA RS derives value from the relationship established with the AS when the RS is releasing the data under the RS’s control.
1. The Principal derives value from the ability to delegate control to the same accountable proxy across a wide range of third parties.
  1. The UMA RO gets benefit from leveraging a single UMA AS over a wide range of (or at least multiple) RS’s. The UMA AS may also get a benefit if this is its business model (authorization-as-a-service).
1. The Principal has a direct relationship with the Third Party and can use that to introduce the Agent as well as to notify the Third Party of changes to the Agent relationship.
  1. The UMA RO has a direct relationship with the UMA RS already, independent of the AS, and the RO can introduce the RS to the RO’s AS.
1. The Principal grants Actual Authority (3.01) to the Agent to express assent for the Agent to act on the Principal’s behalf.
  1. The UMA RO, by virtue of authorizing the issuance of the UMA protection API token (PAT), signals its approval for the Third Party to use the Agent for resource protection (spec). The UMA RS retains the ability to protect any subset of the RO’s resources that it likes using different means or different Agents (spec).
1. The contract between the Principal and the Third Party that introduces the Agent is the "ROI Form" (*needs to be defined and taken out of a healthcare context*) and establishes Apparent Authority (2.03) and (3.03). The ROI Form includes provision for Notification (5.01) to and by the Agent.
  1. This contract presumes a “new ROI form” that is digital. Could it encompass the PAT issuance process, for one? The PAT process could display terms and conditions on top of just the token issuance.
1. Apparent Authority ends when the Third Party that an Agent deals with is reasonably notified. (3.11)
  1. The process in #6 should cover this.
1. The Agent may be anyone or anything, including open source software built by the Principal. (3.05)
  1. How much real choice does the RO get over their choice of AS? Is it possible for a Third Party to refuse to work with a Principal’s Agent? If so, on what grounds?
1. The UMA Requesting Party can be a coprincipal (3.16) in the Agent but this would require an Actual Authority relationship between with the Agent which might compromise the Requesting Party’s privacy.
  1. The UMA requesting party (RqP) develops a similar/reciprocal, though somewhat weaker relationship with the UMA AS than does the UMA RO. E.g., the UMA RqP, by virtue of authorizing the issuance of the UMA authorization API token (AAT), signals its approval for the [UMA client -- what is it legally?] to use the Agent for seeking and gaining authorization to the RO’s recources.
1. ??? What are the UMA Client and the Requesting Party under Agency Law?
  1. Dunno.
1. The Third Party (UMA-RS) that registers an Agent (UMA-AS) deserves a Payment (8.14) to offset their cost in offering the API and their opportunity cost of foregoing the branding and advertising benefits of a manual Web portal that would otherwise tax the Principal's attention.
1. The Third Party is encouraged to provide a choice of Agents for Principals that don't already have one. The Agent can be changed by the Principal at any later time. This is not required by Agency Law but it would provide a large incentive for RSs to adopt UMA before someone else does.
1. ??? Can an identity provider or credential broker be a subagent (3.15) of the Agent as a means to protect the Requesting Party’s privacy?
  1. Dunno.
1. Based on agency law and the analysis above, here is a list of the “minimum viable product” requirements for a technical protocol involving a Principal, an Agent, and a Third Party. The endpoints or parameters would be:
  1. a human-readable (PDF/HTML) version of the applicable contract (ROI Form?),
  1. agent URI or human-readable means to introduce the agent,
  1. agent choices offered by third-party for principals that don’t have one,
  1. protected resource URI and human-readable name for display by the Agent,
  1. endpoints for notification of contract changes or cancellation (in both directions), including public keys to enable secure and accountable communications,
  1. endpoint to notify agent of contract activity including a description, link, or reference to the client and requesting party involved,
  1. generic contract terms including expiration date of contract, option for unilateral cancellation, read, write, or read/write transactions on the resource,
  1. an account where the RS can receive payment and a means to link payment to an authorized transaction,
  1. names and signatures of both the resource owner and the third-party.