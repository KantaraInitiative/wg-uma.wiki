Because Agency law is well understood and relatively consistent in various jurisdictions around the world, and because it is more fundamental than contract law, it is valuable to map UMA parties and flows to interpretations of Principal, Agent, and Third Party roles. This is a first step towards structuring an UMA-related transaction.

It was suggested that we use [Restatement (Third) of the Law - Agency](https://users.wfu.edu/palmitar/ICBCorporations-Companion/Conexus/UniformActs/Restatement(third)Agency.pdf) to inform our analysis.

Generally, the party we are most concerned with is "Alice", our personification of an individual serving as an UMA resource owner. Thus, she is typically the Principal. See the [legal terminology page](tbs) for important information about terminology in order to understand the analysis on this page.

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

Adrian developed the following analysis of UMA in light of Agency law.

tbs
