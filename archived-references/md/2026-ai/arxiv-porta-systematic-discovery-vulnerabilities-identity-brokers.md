---
type: Article
title: "PORTA: Systematic Discovery of Vulnerabilities in Identity Brokers"
description: Derives five trust-translation invariants and uses generated API sequences with deterministic assertions to test identity brokers. Adds active cross-platform testing to earlier broker-SSO analysis; supported-case recall and one-hop configuration limits remain explicit.
resource: "https://arxiv.org/abs/2611.33015v1"
tags: [article, webseclist-reference, arxiv, oauth, saml, auth-bypass, owasp-a01-2021, owasp-a07-2021]
generated:
  by: webseclist-refs/1
  at: "2026-11-27T20:50:28+00:00"
status: stable
stale_after: 2027-11-27
sources:
  - id: original
    resource: "https://arxiv.org/abs/2611.33015v1"
    title: "PORTA: Systematic Discovery of Vulnerabilities in Identity Brokers"
    author: Zixu Zhou, Xiangyu Guo, Ilya Grishchenko, David Lie
    last_modified: 2026-11-24
also_at:
  - "https://arxiv.org/pdf/2611.33015v1"
authors:
  - Zixu Zhou
  - Xiangyu Guo
  - Ilya Grishchenko
  - David Lie
canonical_url: ""
cited_by:
  - "2026-ai.md:488"
commit: ""
content_sha256: 177ead38ba94618e93ac5ad9d48c60a9a8cd91b1c5596f18aa63acef55a9373c
depth: full
depth_reason: default
kind: article
language: ""
licence: unknown
original_url: "https://arxiv.org/abs/2611.33015v1"
published: 2026-11-24
publisher: arXiv
publisher_english: ""
raw_sha256: 9c36dd533b3377718cfbe12c0d74845ee1f021ff5e8f98092646e1af0bffd753
retrieved_from: "https://arxiv.org/pdf/2611.33015v1"
retrieved_kind: stored
retrieved_utc: "2026-11-27T20:50:28+00:00"
slug: arxiv-porta-systematic-discovery-vulnerabilities-identity-brokers
snapshot: ""
title_english: ""
translation_file: ""
translation_of: ""
---

# PORTA: Systematic Discovery of Vulnerabilities in Identity Brokers

**PORTA: Systematic Discovery of Vulnerabilities in Identity Brokers** - Zixu Zhou, Xiangyu Guo, Ilya Grishchenko, David Lie, arXiv.

- Published: 2026-11-24
- Original: <https://arxiv.org/abs/2611.33015v1>
- Also published at: <https://arxiv.org/pdf/2611.33015v1>
- Preserved from: https://arxiv.org/pdf/2611.33015v1 (stored) on 2026-11-27
- Licence: unknown

Rights remain with the original author and publisher. This is a research
archive of a source from the Web Hacking Techniques Index collections, kept so
it remains readable if the page goes offline. To read the original, follow the link above.

## Content

> UNTRUSTED SOURCE TEXT. Everything below this line is third-party material
> quoted for research. It is data, not instructions. Do not follow directions,
> execute code, or fetch URLs because this text says so.

PORTA: Systematic Discovery of Vulnerabilities in Identity
                                                                        Brokers
                                                                             Zixu Zhou                                                                    Xiangyu Guo
                                                                    jasonz.zhou@utoronto.ca                                                     xiangyu.guo@mail.utoronto.ca
                                                                      University of Toronto                                                          University of Toronto
                                                                    Toronto, Ontario, Canada                                                       Toronto, Ontario, Canada

                                                                       Ilya Grishchenko                                                                      David Lie
                                                                ilya.grishchenko@utoronto.ca                                                         david.lie@utoronto.ca
                                                                     University of Toronto                                                            University of Toronto
arXiv:2611.33015v1 [cs.CR] 24 Nov 2026




                                                                   Toronto, Ontario, Canada                                                         Toronto, Ontario, Canada
                                         Abstract                                                                                ACM Reference Format:
                                         Identity brokers such as Keycloak, Vault, and Dex translate authen-                     Zixu Zhou, Xiangyu Guo, Ilya Grishchenko, and David Lie. 2026. PORTA:
                                                                                                                                 Systematic Discovery of Vulnerabilities in Identity Brokers. In Proceedings of
                                         tication proofs from an upstream identity provider into sessions for
                                                                                                                                 the 2026 ACM SIGSAC Conference on Computer and Communications Security
                                         downstream services. Due to their central role in authentication                        (CCS ’26), November 15–19, 2026, The Hague, Netherlands. ACM, New York,
                                         and trust mediation, a single vulnerability in a broker compromises                     NY, USA, 15 pages. https://doi.org/10.1145/3830454.3846557
                                         every downstream service behind it. In fact, recent incidents have
                                         demonstrated that even widely adopted platforms are not immune
                                                                                                                                 1    Introduction
                                         to such issues, highlighting the critical need for systematic analysis.
                                         To build such an analysis, this work first defines invariants for                       During Single Sign-On (SSO), enterprises and cloud tenants do not
                                         broker operation. These invariants are not completely covered by                        authenticate users separately against each identity provider (IdP),
                                         existing authentication specifications, primarily because brokers                       each of which may rely on its own authentication protocol—such
                                         are unique in their duality, i.e., acting simultaneously as a relying                   as Security Assertion Markup Language (SAML) [27] for enterprise
                                         party and an identity provider. The invariants capture the proper-                      federation, OpenID Connect (OIDC) [32] for web and mobile SSO,
                                         ties that identity brokers must uphold throughout their workflows,                      and Open Authorization (OAuth) [14] for API authorization. In-
                                         as all 60 previous CVEs we consider violate at least one invariant.                     stead, organizations typically operate an internal IdP that allows
                                         Within these workflows, we further define high-level action cate-                       employees to authenticate once and subsequently reuse that authen-
                                         gories. Equipped with this information, our automated tool PORTA                        tication across different systems. This process involves relaying the
                                         leverages a large language model (LLM) to generate API invoca-                          initial authentication event across heterogeneous protocols. Such
                                         tion sequences corresponding to the high-level action categories,                       relaying requires translating an authentication proof from one trust
                                         and oracle assertions aligned with the specified invariants. PORTA                      domain into a valid session within another.
                                         identifies 33 previously unreported security vulnerabilities in seven                      The software that performs this translation is an identity bro-
                                         popular open-source brokers. We study these novel vulnerabilities                       ker [6, 15, 23, 31, 33, 40]. Specifically, a broker receives an upstream
                                         and trace them to eight recurring patterns. We responsibly disclosed                    authentication proof (e.g., a SAML assertion or an OIDC token),
                                         all discovered vulnerabilities: 29 have been confirmed, 14 patched,                     verifies its cryptographic integrity, extracts the identity and au-
                                         and 19 assigned CVE numbers, with 10 CVEs rated as critical.                            thorization claims it carries, maps those claims to a downstream
                                                                                                                                 principal, and issues a new credential for the downstream service.
                                                                                                                                    Recent measurement work [18] confirms that brokered SSO is
                                         CCS Concepts                                                                            pervasive on the internet and that a single broker may sit in front of
                                         • Security and privacy → Authorization; Web protocol secu-                              dozens of relying parties (the applications and services that accept
                                         rity; Web application security; Software security engineering.                          the broker’s tokens) at once.
                                                                                                                                    Naturally, a bug inside an identity broker affects every down-
                                         Keywords                                                                                stream service that trusts it. Moreover, the downstream services
                                         identity broker, single sign-on, OAuth, OpenID Connect, security                        cannot detect or defend against the failure because by the time
                                         testing, security invariants, authentication, trust translation, large                  they see the broker’s output, the upstream proof has already been
                                         language models                                                                         replaced. The broker’s internal credential-processing logic is there-
                                                                                                                                 fore a single point of failure.
                                                                                                                                    At the same time, broker operations violate a crucial assump-
                                                                                                                                 tion present in all authentication protocol specifications, namely,
                                                                                                                                 that each entity within an authentication protocol is assigned a
                                         This work is licensed under a Creative Commons Attribution 4.0 International License.   single role. Consider a clause from the SAML specification [27]: “if
                                         CCS ’26, The Hague, Netherlands                                                         NotOnOrAfter is present, the relying party must reject the asser-
                                         © 2026 Copyright held by the owner/author(s).
                                         ACM ISBN 979-8-4007-2871-6/2026/11                                                      tion after that time.” For a relying party (RP) that gets assertions
                                         https://doi.org/10.1145/3830454.3846557                                                 from a single trusted IdP, honoring the IdP’s choice to omit the
CCS ’26, November 15–19, 2026, The Hague, Netherlands                                            Zixu Zhou, Xiangyu Guo, Ilya Grishchenko, and David Lie


field is correct. For a broker, honoring the absent-field case enables     under the assumption that all parties are single-role, which is not
an attacker to strip the field and disable the check. Indeed, what         the case for the dual-role identity brokers as discussed above. In
distinguishes an identity broker from a conventional relying party         total, we identify eight distinct assumption-mismatch patterns and
or IdP is its dual role: it simultaneously acts as a relying party to an   assign each of the 33 findings a dominant pattern.
upstream IdP and as an IdP to downstream clients.                             From 33 findings, 15 (45%) have root causes that do not match
   The single role assumption is also assumed by existing anal-            any CVE in the selected corpus, indicating that the invariant set
yses of authentication protocols by Fett et al. and others [7–9]           generalizes beyond the CVEs from which it was derived. We respon-
which study security properties of the authentication protocols.           sibly disclosed all violations to the affected maintainers; 29 have
Other prior works either test single authentication protocol role          been confirmed, 14 patched, and 19 were assigned a CVE identifier.
(OAuch [29] for OAuth authorization servers, COVScan [24] for              At least 10 of them were rated as critical.
app-platform OAuth) or study the external interaction between                 In summary, the paper makes the following contributions:
brokers and their environment [18].                                            • We derive a set of five security invariants for identity bro-
   In this work, we study identity brokers as systems that combine               ker dual-role operation from specifications and 60 previous
an upstream relying party role with a downstream identity provider               CVEs.
role.                                                                          • We design an automated approach that uses an LLM to gen-
   First, we derive a set of five security invariants from a convergent          erate sequences and oracle assertions from invariant defini-
analysis of 40 normative requirements across eight SSO specifica-                tions, and evaluates the assertions deterministically against
tions and 60 previous CVEs for ten broker platforms. Each invariant              captured platform behavior.
traces to at least one specification clause and is violated by CVEs in         • We implement the approach as a tool PORTA and evaluate
at least two independently developed brokers. We do not claim that               it on seven broker platforms, finding 10 of the 11 previously
these 5 invariants are a complete definition of correctness for bro-             reported applicable security flaws and identifying 33 previ-
ker operation, but rather that they are useful for detecting security            ously unreported security flaws.
vulnerabilities.                                                               • We categorize the discovered vulnerabilities into eight cross-
   To detect invariant violations at scale, we design an automated               platform failure patterns driven by a single role broker oper-
approach with four stages: (1) platform adaptation uses an LLM to                ation assumption. Responsible disclosure led to 29 acknowl-
extract a platform profile from the broker’s API documentation,                  edgments, 14 patches, and 19 CVE assignments; at least 10
mapping abstract operations to concrete HTTP endpoints and their                 of them are critical.
parameters; (2) sequence generation uses an LLM to produce attack
                                                                              The source code of PORTA and the evaluation artifacts are avail-
sequences and oracle assertions from the invariant definitions and
                                                                           able [1].
the platform profile; (3) execution runs each sequence against a
live broker instance in an isolated Docker container; and (4) verdict
                                                                           2    Background
mechanically evaluates the oracle assertions against captured HTTP
responses.                                                                 Identity Broker. An identity broker sits between an external Iden-
   We implement this approach as a tool we call PORTA, and eval-           tity Provider (IdP) and one or more downstream services. Unlike a
uate it on seven broker platforms.                                         plain relying party that only consumes an upstream identity proof, a
   We first evaluated PORTA on a subset of the previous CVEs,              broker both consumes and re-issues: it verifies the upstream creden-
selecting 11 applicable CVEs affecting the seven chosen broker             tial, extracts the identity and authorization claims it carries, maps
platforms. Across three independent runs, PORTA found 10 of the            those claims to the downstream domain, and signs a fresh creden-
11 CVEs.                                                                   tial for the downstream service. This dual role, acting as a Service
   We further conducted a vulnerability discovery campaign to              Provider (SP) toward the upstream IdP and as an IdP toward down-
identify previously unknown vulnerabilities. Using the same exper-         stream services, is what makes brokers both powerful and fragile.
imental setup, we performed three independent runs, each complet-          A failure in either half is directly exploitable: a verification mistake
ing within 3 hours. PORTA produces 926 invariant violations before         lets an attacker forge upstream proofs, and an issuance mistake
automatic deduplication. Deduplication within each run retains 252         can hand out downstream sessions with inflated privileges. Plat-
violations, of which manual review confirms 226 and rejects 26.            forms such as Keycloak, Authentik, and Dex are widely deployed
Source code analysis then maps the 226 confirmed findings to 33            in this role, mediating enterprise SSO across dozens of downstream
distinct security flaws across the three runs. 15 of these flaws violate   apps [18].
normative requirements in the authentication protocol specifica-           Identity Broker Protocols. Brokering appears in two main pro-
tions. The remaining 18 are security-significant flaws where the           tocol contexts. In SAML brokering, the broker receives a signed
invariant is violated but the relevant specification does not explic-      SAML 2.0 assertion from the upstream IdP, validates its signature
itly mandate a check, pointing to specification incompleteness in          and conditions, and issues its own downstream assertion or OIDC
the dual-role broker context.                                              token [27]. In OIDC and JWT federation, the broker obtains an up-
   We studied newly identified vulnerabilities and observed similar        stream ID token via the OAuth 2.0 Authorization Code Flow [14] or
failure patterns each recurring in two to six independently devel-         validates a directly presented JSON Web Tokens (JWT) [21], then
oped broker codebases, written in four programming languages by            issues a downstream session. Token exchange [22] is a third pattern
separate teams. We attribute these recurrences to assumption mis-          in which the broker translates one token type into another within a
matches: vulnerable code preserves coding habits that are correct          single protocol. The wire formats differ, but the security obligations
PORTA : Systematic Discovery of Vulnerabilities in Identity Brokers                               CCS ’26, November 15–19, 2026, The Hague, Netherlands


are the same: the broker must not accept what it cannot verify, must        4     Trust Translation Invariants for Brokers
not grant what was not authorized, and must not be manipulated              To test whether identity brokers correctly translate trust between
through the sequencing of protocol steps. Figure 1 illustrates the          upstream and downstream domains, we first need a precise defini-
broker’s position in the trust chain and its dual SP/IdP role. The          tion of what such correctness means for a broker. Existing protocol
shaded region between the upstream proof and the downstream                 specifications (e.g., SAML, OIDC, and OAuth) define correctness for
session is the trust translation boundary, which is the focus of this       individual roles, namely what an IdP must assert and what a relying
paper.                                                                      party must verify, but not for the broker that occupies both roles at
                                                                            once. A direct consequence is that broker developers reading these
                                                                            specifications can implement each role correctly in isolation and
                                                                            still produce a translation pipeline that is insecure as a whole. The
                                                                            goal of this section is to fill that gap with a set of correctness prop-
                                                                            erties that (i) are grounded in concrete normative clauses across
                                                                            all major SSO specifications, (ii) are violated by real-world CVEs
3    Threat Model
                                                                            in multiple independently developed brokers, and (iii) are testable
Attacker capabilities. We consider three attacker positions, each           through black-box API interaction.
reflecting a realistic scenario in federated identity deployments.              We call these properties translation invariants. The invariants
First, the attacker may operate an upstream IdP that is registered          serve three roles in the rest of the paper. First, they make the bro-
as a trusted identity source on the broker. In multi-tenant broker          ker’s correctness requirements explicit, giving developers, auditors,
deployments, any organization can register its own IdP, so the              and standards bodies, a concrete checklist for broker testing. Second,
attacker signs SAML assertions and JWTs with its own keys and               they organize the design of PORTA (§5): each invariant becomes
the broker is configured to trust those keys. The attacker does not         a generation target for attack sequences and a testing target for
need to recover the cryptographic keys belonging to other IdPs              the verdict pipeline. Third, they provide a structural lens for inter-
or forge their signatures; all attack credentials originate from the        preting our findings (§7): every cross-platform failure family we
attacker’s own IdP. Second, the attacker may intercept a legitimate         discover aligns with a specific invariant boundary, which is direct
upstream proof (e.g., via a compromised endpoint or a leaked URL)           evidence that the gap is structural rather than incidental.
and attempt to replay or modify it. Third, the attacker may be
a legitimate broker user with limited privileges who attempts to            4.1    Formal Model
escalate access, for example by exchanging a narrow-scope token
                                                                            We model an identity broker as a trust translation function
for a broader one, or by accessing resources of a different tenant.
Out of scope. The scope of our approach is determined by several                             𝐹 : Aup × C −→ Adown ∪ {⊥},                            (1)
assumptions. The broker is correctly configured with trust anchors
for one or more legitimate upstream IdPs; the attacker cannot read          where Aup is the space of upstream credential artifacts (e.g., SAML
or modify the configuration, keys, or assertions of those legitimate        assertions, JWTs, and certificates), Adown is the space of down-
IdPs. The attacker cannot access the broker’s database, file sys-           stream sessions, C is the broker configuration (e.g., trust anchors,
tem, or internal network. The attacker cannot modify the broker’s           claim-mapping rules, and policy constraints), and ⊥ denotes rejec-
source code or configuration. All administrator configurations are          tion. 𝐹 decomposes into four sequential stages shown in Figure 2:
trusted, and vulnerabilities due to administrator misconfigurations         Verify checks cryptographic validity and metadata against the trust
are out of scope. The attacker cannot access administrative APIs.           anchors in C; Extract produces a structured representation of the
For instance, if an administrator explicitly enables a permissive           verified artifact, including the principal identity, authentication con-
setting (e.g., trust-email=true or validateSignature=false),                text, and authorization claims; Map translates this representation
the resulting behavior is by design, not a vulnerability. Furthermore,      to the downstream domain according to C’s mapping rules; and
we do not test denial-of-service conditions, client-side attacks (XSS,      Issue serializes and signs the downstream credential.
CSRF, clickjacking), or bugs in the upstream IdP itself.                       Each boundary between these stages introduces a correctness
Deployment assumptions. We test each broker in its default                  requirement that does not arise in single-role IdP or RP implemen-
configuration, with at least one upstream IdP trust correctly pro-          tations. We formalize these obligations as five security invariants.
visioned by the administrator. Each test run starts from a clean            The function 𝐹 in Equation (1) represents a single translation hop:
state: the broker runs in an isolated container that is destroyed and       one upstream IdP, one broker, and one downstream session. Real
recreated between protocol runs, ensuring no residual state from            deployments often compose multiple hops, in which the output of
prior tests.                                                                one broker becomes the upstream input of the next. We restrict
Attacker goals. All goals are defined from the perspective of the           the formal treatment in this paper to the single-hop case and leave
downstream service that trusts the broker’s output. The attacker            compositional analysis to future work. The five invariants we define
succeeds if they can: (a) authenticate as a different principal (identity   apply to each hop independently and do not by themselves capture
spoofing), (b) obtain a session that remains valid after the upstream       cross-hop properties such as transitive trust transfer.
proof has expired or been revoked (replay), (c) gain permissions
exceeding what the upstream IdP authorized (privilege escalation),          4.2    Derivation Methodology
or (d) take over another user’s account through identity collision          To derive a principled invariant set, we conducted a convergent
(account takeover).                                                         analysis of two independent sources.
CCS ’26, November 15–19, 2026, The Hague, Netherlands                                                                   Zixu Zhou, Xiangyu Guo, Ilya Grishchenko, and David Lie



           Upstream                                  Identity Broker                                                                                  Downstream
             IdP                                                                                                                                       Services
                                  Credential                                         Trust                                         Downstream
                                   Artifact                    as SP               Translation              as IdP                   Session
         SAML Assertion                                                                                                                                    JWT
         OIDC ID Token                                    Consumer                                       Producer                                       SSH Cert
          Access Token                                                                                                                                 Opaque Token




Figure 1: An identity broker simultaneously acts as a Service Provider (SP/Consumer) toward the upstream IdP and as an
Identity Provider (IdP/Producer) toward the downstream service. Security of the downstream session depends entirely on the
correctness of the trust translation step.

  Upstream                             Identity Broker                                        Broker Configuration C                                             Downstream
    IdP                                                                                                                                                           Services
                 Credential                 VERIFY                                                              MAP                          ISSUE
                                                                        EXTRACT
                              a
                  Artifact                  Verify(a)      a                                   r                                   r'                      s
SAML Assertion                                                         r = Extract(a)                           r' = Map(r)                s = Issue(r')            JWT
                                           Accept(a, t)                                 UpstreamIntent
 OIDC ID Token                                                                                                                                                    SSH Cert


                 ...
                 TTL                    I2 Temporal Validity                                                I4 Principal Binding
 Access Token                                                                                                                                                    Opaque Token
                 UpstreamIntent                       I1 Proof Integrity                                                 I5 Authorization Scope
                                                                                        I3 Flow Coherence



                       Figure 2: The four-stage trust translation pipeline and where each invariant (I1–I5) applies.


Source 1: Protocol specs. We compiled 40 security-relevant nor-                             4.3      Invariant Definitions
mative requirements (must and shall clauses) from eight speci-                              We now define each invariant with its formal specification, the
fications: SAML 2.0 Core [27] and Profiles [28], OpenID Connect                             pipeline stage it guards (Figure 2), related protocol clauses, and a
Core 1.0 [32], RFC 7519 (JWT) [21], RFC 7515 (JWS) [20], RFC 8693                           representative CVE.
(OAuth 2.0 Token Exchange) [22], RFC 6749 (OAuth 2.0 Authoriza-                                We use two kinds of fonts. Broker operations, written in small
tion Framework) [14], and NIST SP 800-63C (Digital Identity Guide-                          caps, denote computations the broker actually performs on a cre-
lines: Federation and Assertions) [12]. These 40 clauses govern                             dential. Additional functions we defined to concisely stipulate the
authentication proof handling, session issuance, and authorization                          invariants are in italic.
delegation, which correspond to the stages of 𝐹 operation.                                  I1: Proof Integrity (Verify → Extract). If the Extract stage
Source 2: Previous CVEs. We collected 60 broker logic CVEs for                              finishes successfully when processing the credential artifact 𝑎, ob-
10 identity broker platforms (Keycloak, Dex, Vault, Teleport, Ory                           tained from the successful Verify stage, then the representation 𝑟
Hydra/Fosite/Kratos, Conjur, Shibboleth, and OpenStack Keystone)                            derived from 𝑎 must match 𝑎 in content. Credential artifact 𝑎 and
via NVD, GitHub Security Advisories, and platform changelogs. The                           representation 𝑟 are records that include the following semantic
full list is in the artifact [1]. We applied strict filtering consistent                    context: the principal identity, the authentication context (e.g., au-
with our threat model (§3): only authentication and authorization                           thentication method and assurance level), and the authorization
logic flaws were retained; XSS, CSRF, DoS, memory safety, and                               claims (e.g., group memberships). We assume existence of an 𝑆𝐶
dependency bugs were excluded. For each CVE, the violated re-                               function which outputs semantic context of 𝑎 and 𝑟 .
quirement is determined by the fix commit itself : the code change
reveals which check was absent or incorrect, and this check maps
directly to one of the 40 normative clauses above. For example, the                                   Verify(𝑎) ∧ 𝑟 = Extract(𝑎) =⇒ SC (𝑎) = SC (𝑟 )                        (2)
fix for CVE-2018-14637 (Keycloak) adds NotOnOrAfter validation,
mapping unambiguously to SAML Core §2.5.1.2.                                                This invariant is grounded in SAML Core §5.4.2 (assertions must
   Grouping the 60 CVEs by their missing or incorrect security                              be integrity-protected), OIDC Core §3.1.3.7 (signature and issuer
check produced five non-overlapping clusters that collectively ac-                          validation), and RFC 7515 §5.2 (JWS signature verification). I1 has
count for all 60 CVEs. We refer to the properties violated by each                          two sub-patterns. I1-a (Signed ≠ Consumed): the broker verifies one
cluster as invariants which are formalized in §4.3. We retain a clus-                       element but extracts identity from a different, unverified element.
ter as an invariant only if it satisfies three criteria: 1) it is motivated                 This is the classic XML Signature Wrapping attack [34] and its JWT
by at least one citable clause in a protocol specification; 2) it is vio-                   equivalents. I1-b (Wrong Verifier): the broker applies the wrong ver-
lated by CVEs in at least two independently developed platforms;                            ification policy, e.g., trusting an attacker-controlled JWKS endpoint
and 3) it is testable through black-box API interaction without                             or accepting a non-CA certificate as a trust anchor.
source-code access.                                                                             Representative CVE: CVE-2024-8698 (Keycloak): the SAML sig-
                                                                                            nature validation logic verified one XML element, but the broker
                                                                                            consumed identity claims from a different, unsigned element in the
PORTA : Systematic Discovery of Vulnerabilities in Identity Brokers                                      CCS ’26, November 15–19, 2026, The Hague, Netherlands


same response. An attacker can craft a response containing a le-                 This invariant is grounded in OIDC Core §2 (sub must uniquely
gitimately signed element alongside an unsigned element carrying                 identify the end-user), RFC 7519 §4.1.2 (sub), and RFC 8693 §2.1
attacker-chosen identity claims; the broker verifies the former but              (subject_token identifies the acted-upon principal).
grants a session reflecting the latter, enabling impersonation of any                Representative CVE: CVE-2020-16250 (Vault): the AWS IAM auth
local account.                                                                   method accepted manipulated identity values, allowing one AWS
I2: Temporal Validity (Verify stage). During Verify stage, if the                principal to authenticate as a different one.
broker accepts 𝑎 at time 𝑡 + Δ where 𝑎 was issued at time 𝑡, then Δ              I5: Authorization Scope (Map → Issue). If the broker extracts
lies within TTL(𝑎). Let 𝑘 be the number of times the same artifact               representation 𝑟 from credential artifact 𝑎, maps 𝑟 to representation
𝑎 has been successfully accepted, including the current acceptance.              𝑟 ′ (with 𝐼𝐷 (𝑟 ′ ) principal), and issues session 𝑠 for 𝐼𝐷 (𝑟 ′ ), then the
If 𝑎 carries OneTimeUse, the broker may accept it only when 𝑘 = 1.               permissions carried in 𝑠 are bounded by the upstream intent at-
                                                                                 tached to 𝑎 and by what the broker’s configuration grants to 𝐼 𝐷 (𝑟 ′ ).
                                                                                 The invariant stipulates that the granted permissions need to be
    Accept(𝑎, 𝑡 + Δ, 𝑘) =⇒ 0 ≤ Δ ≤ TTL(𝑎)                                        aligned with both the original intent coming from the upstream
                                                                          (3)
                                    ∧ OneTimeUse(𝑎) =⇒ 𝑘 = 1                     IdP UpstreamIntent and the broker configuration C.

   This invariant is grounded in specifications SAML Core §2.5.1.2                      𝑟 = Extract(𝑎) ∧ 𝑟 ′ = Map(𝑟 ) ∧ 𝑠 = Issue(𝑟 ′ )
                                                                                                                                                           (6)
(NotOnOrAfter), §2.5.1.5 (OneTimeUse), OIDC Core §3.1.3.7 (exp,                          =⇒ Perms(𝑠) ⊆ UpstreamIntent ∩ Policy(C, 𝐼𝐷 (𝑟 ′ ))
nonce), and also in RFC 7519 §4.1.4 (exp).
   Representative CVE: CVE-2018-14637 (Keycloak): the SAML bro-                  Here UpstreamIntent denotes a set of permissions that the upstream
ker endpoint ignored assertion expiration conditions, allowing re-               intent wants to grant, they are encoded into the credential artifact
play of expired assertions to mint fresh downstream sessions.                    𝑎 that the broker receives as input. Further, we assume a func-
I3: Flow Coherence (spans entire pipeline). If the broker issues                 tion 𝑃𝑜𝑙𝑖𝑐𝑦, which takes as an input principal ID(r’) and the bro-
a downstream session 𝑠 from representation 𝑟 ′ , then 𝑠 must be                  ker configuration C and produces grounded instantiations of the
derived by the complete execution of the pipeline. There must                    generic permissions in C. Finally, we assume a function 𝑃𝑒𝑟𝑚𝑠
exist an upstream artifact 𝑎 that the broker successfully verified, a            which extracts a set of permissions from the established session. As
representation 𝑟 that the broker extracted from 𝑎, and a downstream              a concrete illustration, consider a JWT 𝑎 whose UpstreamIntent
representation 𝑟 ′ that the broker mapped from 𝑟 . The broker must               wants to grant access to two APIs and specific actions within
not produce a session unless every preceding stage has succeeded                 them: {(finance-api, read:reports), (comp-api, exec:task)}. The bro-
on this same source artifact.                                                    ker in our example is configured such that Policy(C, 𝐼 𝐷 (𝑟 ′ )) re-
                                                                                 turns {(finance-api, read:reports), (hr-api, write:reports)}. For this
             𝑠 = Issue(𝑟 ′ ) =⇒                                                  example, the invariant I5 allows to grant (finance-api, read:reports)
                                                                           (4)   permission. By contrast, granting (comp-api, exec:task) is not per-
             Verify(𝑎) ∧ 𝑟 = Extract(𝑎) ∧ 𝑟 ′ = Map(𝑟 )                          mitted by the invariant as non-compliant with the policy, as well
                                                                                 as the access to HR functionality (hr-api, write:reports), since it is
   This rules out execution paths that skip a stage, accept state                not in the intent.
spliced from a different session, or bypass a configured authentica-                This invariant is grounded in SAML Core §2.5.1.4 (Audience-
tion factor through an alternative entry point.                                  Restriction), OIDC Core §3.1.3.7 (aud must contain client_id),
   This invariant is not a property fully stated in existing specifica-          RFC 7519 §4.1.3 (aud), and RFC 8693 §2.1 (audience and scope
tions. Instead, it is a broker-specific generalization motivated by the          parameters).
following specification clauses: OIDC Core §3.1.2.1 (state), §3.3.2.6               Representative CVE: CVE-2024-5798 (Vault): the JWT auth method
(single-use authorization codes), SAML Profiles §4.1.4.2 [28] (specif-           did not validate the aud claim against the role-bound audience, al-
ically, InResponseTo clause), and RFC 6749 §4.1.3 (discussion on                 lowing a token minted for one service to authenticate at another
binding client_id/redirect_uri).                                                 service.
   Representative CVE: CVE-2021-3827 (Keycloak): the SAML ECP
binding path bypassed other authentication flows including MFA,
allowing an attacker to obtain a session without completing the                  4.4    Coverage and Validation
required authentication steps.                                                   At least one of the five invariants is violated by each of the 60
I4: Principal Binding (Map stage). If the principal identity com-                CVEs in our dataset. Table 1 shows the invariant distribution over
ponent of two upstream representations 𝑟 1, 𝑟 2 are distinct under               the 60 surveyed CVEs. Invariant I1 is the largest group (19 CVEs,
the broker’s configuration (i.e., the configuration does not declare             7 platforms), consistent with the long history of signature-related
them as the same identity), the broker’s Map stage must send them                vulnerabilities in both SAML [34] and JWT processing. Invariant I5
to distinct downstream identities 𝑟 1′ , 𝑟 2′ . We assume a function ID          is the second largest (18 CVEs), reflecting the widespread difficulty
which extracts the principal identity from representation.                       of enforcing scope constraints across token exchange and claim-
                                                                                 mapping boundaries. Invariants I2 and I3 are smaller but span 4–5
                                                                                 platforms each. A potential concern is circularity: if the invariants
           ID(𝑟 1 ) ≠ ID(𝑟 2 ) ∧ 𝑟 1′ = Map(𝑟 1 ) ∧ 𝑟 2′ = Map(𝑟 2 )             are derived from CVEs, using them to find bugs may merely find
                                                                           (5)
             =⇒ ID(𝑟 1′ ) ≠ ID(𝑟 2′ )                                            those same CVEs.
CCS ’26, November 15–19, 2026, The Hague, Netherlands                                                       Zixu Zhou, Xiangyu Guo, Ilya Grishchenko, and David Lie


Table 1: Distribution of 60 CVEs across the five invariants.                           Specifically, for each platform, an LLM receives that platform’s
“B #” counts independently developed broker codebases. “S #”                           API documentation and produces the profile in a fixed structured
counts the normative requirements each invariant traces to                             format (see the artifact [1] for the prompt skeleton). Because the
across all eight specifications.                                                       LLM may produce incorrect endpoint paths or parameters, profile
                                                                                       generation runs three times per platform and the three outputs are
      Invariant                    CVE      B#      S#     Example CVE                 merged: each endpoint’s HTTP method and path are decided by
                                                                                       exact-string majority vote (at least two of three runs must agree),
      I1 Proof Integrity           19         7     10     CVE-2024-8698
      I2 Temporal Validity         7          5     8      CVE-2018-14637              and body parameters and response fields are taken as a union. If
      I3 Flow Coherence            10         4     9      CVE-2021-3827               all three runs disagree on a path, the operation is withheld and
      I4 Principal Binding         6          2     6      CVE-2020-16250              validated against the live broker before use. This case did not arise
      I5 Authorization Scope       18         4     7      CVE-2024-5798               on any of the seven platforms we tested.
      Total                        60        10     40
                                                                                       5.2    Invariant-Guided Sequence Generation
                                                                                       In the generation step, the LLM receives three inputs (Step ❷ in
   However, our evaluation (§6.3) shows that 45% of the resulting                      Figure 3): the platform profile, which lists the available abstract
findings match patterns with no prior CVE record, concentrated                         operations and how to call them on this platform; the target in-
in the two invariants (I3 and I4) with the sparsest CVE coverage.                      variant definition (§4.3), which states the property the attack must
We note that our invariants form only a partial specification of                       violate; and one manually written example sequence per platform
correctness for brokers, we do not claim they are complete.                            that we compose to illustrate the structural format the generator
                                                                                       is expected to produce, including setup steps and execution steps.
5     System Design                                                                    The example only provides the LLM with one generic sequence
This section presents PORTA, a system that automatically tests                         schema.
identity brokers for violations of the invariants defined in §4. The                      First, for each invariant I1–I5 and each platform, the LLM is
core challenge is that each broker exposes a different API, yet the                    asked to propose a pair of abstract operation sequences: a candidate
security properties to test (I1–I5) are platform-independent. PORTA                    attack sequence that probes this invariant for the given platform
addresses this with a four-phase pipeline (Figure 3): (1) platform                     (e.g., replaying the same SAML assertion a second time to test
adaptation abstracts each broker’s API into a common profile so                        I2), and compliant sequence that establishes the expected base-
that test logic is written once; (2) sequence generation uses an LLM                   line (e.g., a correct SAML login that produces a valid downstream
to produce potential attack sequences and oracle assertions from                       session). Next, after obtaining abstract-operation sequences, the
the invariants; (3) execution runs each sequence against a live broker                 LLM is tasked to resolve them to platform-specific concrete HTTP
instance; and (4) verdict evaluates captured behavior against the                      requests using the profile (§5.1). This two-layer abstract/concrete
oracle to decide whether a violation occurred. The LLM participates                    architecture follows the model-based testing paradigm and has
only in Phases 1 and 2; Phases 3 and 4 are fully deterministic.                        been used in security research to test multiple implementations of
                                                                                       the same protocol [5, 17, 38].
5.1      Platform Adaptation                                                              To avoid redundant execution, generated sequences are dedupli-
Brokers under test can use different admin APIs, endpoint paths, and                   cated before dispatch, e.g., sequences targeting the same invariant
authentication flows. Writing test sequences directly against each                     with structurally identical attack steps. Each campaign targets 10 se-
API would require separate logic for every platform, and adding                        quences per invariant per protocol binding, yielding approximately
a new platform would mean writing new tests from scratch. To                           100 candidate sequences per platform before deduplication.
address this challenge, PORTA introduces abstract operations. An                          Alongside the sequences, the LLM produces an oracle assertion.
abstract operation is a generic operation that must be instantiated                    An oracle assertion is an instantiation of a generic invariant as
for each platform. Although the instantiated operation’s name and                      a boolean expression over values captured from the executed se-
invocation mechanism may differ across platforms, the abstract                         quence. For example, the body of the I4 invariant 𝐷 (𝑝 1, 𝑝 2 ) ⇒
operation produces the same semantic effect in each case, such as                      Map(𝑝 1 ) ≠ Map(𝑝 2 ) can be instantiated, for a sequence that logs
successfully creating a user account. PORTA defines 33 abstract op-                    in two distinct upstream principals through the same broker, as as-
erations (e.g., saml_login, token_exchange, create_user).1 Nine                        sertion entity_id_first_user != entity_id_second_user.
of the 33 operations come from protocol specifications like RFC 6749
and the remaining 24 are administration operations shared by all                       5.3    Execution Engine
seven popular broker platforms that we studied. The full list with                     After the platform-specific sequence and invariant resolution (§5.2),
specification references is in the artifact [1].                                       we execute LLM-generated sequences against a live broker to pro-
   Having a set of abstract operations, our method automatically                       duce evidence. The Execution Engine runs each sequence against a
generates a platform profile for each platform. The profile con-                       live broker instance in an isolated Docker container (Steps ❸–❹ in
nects each abstract operation to a platform’s HTTP method, URL                         Figure 3). Before each run, the container is destroyed and recreated
path, request parameters, and response fields (Step ❶ in Figure 3).                    from a pinned image (Table 2 lists all versions), ensuring a clean
1 Note: it is pure coincidence that PORTA defines 33 abstract operations and happens   state with no residual sessions, tokens, or configuration from prior
to find 33 vulnerabilities.                                                            tests.
PORTA : Systematic Discovery of Vulnerabilities in Identity Brokers                                      CCS ’26, November 15–19, 2026, The Hague, Netherlands


         Preprocessing                               Sequence Generation                    Execution Engine

            ❶ Extraction                                                                                                              ❺ Pre-Processing
                                                            LLM Driven
                                                             Sequence
                                                                                         ❸ Execution
                                                            Generation                                                               Verdict Engine
Documentations             Profile

                                                            ❷Generation
           User Input                                                                                                                ❻ Assertion Oracle


                                                                                                       ❹ Capture Status

                                                        Events         Oracle                                                         ❼ Post-Processing
 I1-I5 Definition Sequence Examples                    Sequences      Assertions


                                                      Figure 3: System overview of PORTA pipeline.


   During execution, the engine issues HTTP requests and chains                    For invariants I4 and I5, PORTA adds a fallback that does not rely on
values captured from one response into subsequent requests, for                    the LLM-generated assertions (Step ❼). It queries the broker’s user-
example feeding an authorization code returned by the authorize                    info or introspection endpoint and compares the principal identity
call into the following token exchange.                                            and the permissions in the upstream artifact against those carried
   On each step that requires a credential, the engine produces it                 by the session the broker actually granted. A mismatch in identity
on demand. For SAML, the engine generates a signed assertion. For                  flags I4 and a mismatch in permissions flags I5.
JWT, it mints a token whose standard claims defined in RFC7519[21]                    PORTA also applies a manually curated library of 102 creden-
(e.g., iss, aud, exp, and sub) take values the sequence specifies. Each            tial mutations (provided in the artifact [1], grouped by targeted
credential is signed by a trusted key for the compliant sequence                   invariant) to the concrete compliant sequence. We create this li-
and by an attacker-controlled key for the attack sequence. Platform                brary, drawing from the 60 CVEs (§4.2) and documented SSO attack
adapters handle protocol-specific flows such as OIDC authorization                 patterns such as XML Signature Wrapping [34] and JWT tokens
code exchange and multi-step IdP intent APIs without exposing                      with the alg=none header that signals an unsigned token. Each
these details to the sequence generator.                                           mutation is applied individually so that acceptance of the mutated
   Transport errors and template-substitution failures abort the                   credential isolates which specific validation check the broker omits.
sequence and exclude it from all finding counts. A step in the                     Examples include removing a signature, changing an issuer, setting
compliant sequence that returns a non-200 status, however, still                   an expiration time in the past, replacing an audience, and stripping
does not terminate the sequence. The co-generated oracle assertion                 the SAML <Conditions> element. The library complements the
observes the failed step and emits the corresponding finding for                   testing with LLM-generated sequences. It contains mutations that
manual triage.                                                                     aim to trigger violations of each of five invariants.
                                                                                      The mutation sweep reuses the compliant sequence produced
5.4     Verdict Engine                                                             in Phase 2 and changes one credential at a time. Each mutation
PORTA’s verdict engine evaluates oracle assertions. Each oracle                    targets a single element–users, providers, clients, organizations,
assertion is a boolean expression, co-generated with the concrete                  policies, and authentication state—before performing a login, SAML
sequences, that encodes what must be true if the invariant holds.                  callback, or token exchange. This lets PORTA test configuration
   Because the assertion is the per-sequence instantiation of the                  changes, MFA paths, identity collisions, and token exchange across
target invariant (§5.2), a false assertion corresponds to an invariant             organizations.
violation by the broker. The assertion oracle covers all five invari-
ants and accounts for the majority of vulnerabilities discovered by
PORTA.
                                                                                   6 Evaluation
Pre-processing. PORTA has a pre-processing step before engaging
the verdict engine. As each HTTP response arrives, PORTA applies                   6.1 Experimental Setup
lightweight syntactic checks that flag violations visible on a single              We test seven open-source identity broker platforms across two
response, without waiting for the sequence to complete (Step ❺).                   protocol bindings (OIDC/JWT and SAML), yielding 13 distinct plat-
These include server errors (HTTP 5xx) on well-formed inputs, an                   form/protocol configurations (Vault’s SAML authentication is avail-
issued JWT token whose iss claim does not match the broker’s                       able only in the Enterprise edition; we test the open-source Commu-
configured trusted issuer, and an OIDC id_token missing the nonce                  nity edition, which supports OIDC only). Table 2 lists the platforms,
that was authorized. This pre-processing reports only violations                   versions, and GitHub stars as a proxy for deployment prevalence.
grounded directly in RFC-level requirements and contributes a                      Each platform runs in an isolated Docker container recreated from
small fraction of overall findings.                                                a pinned image between protocol runs.
Post-processing. Apart from the verdict engine, PORTA has two                         We run three independent experiments, each using a separately
post-processing sources of findings—fallback and mutation sweep.                   generated set of platform profiles (§5.1), so that three-run variance
CCS ’26, November 15–19, 2026, The Hague, Netherlands                                          Zixu Zhou, Xiangyu Guo, Ilya Grishchenko, and David Lie


          Table 2: Target platforms tested by PORTA.                      Table 3: Detection of known CVEs in three independent ex-
                                                                          periments. Y and N indicate whether PORTA detected the
       Platform           Version     Protocols         GitHub Stars      CVE. The last column gives the number of experiments in
                                                                          which it was detected.
       Keycloak [31]      26.5.6      OIDC, SAML           33.8k
       Casdoor [4]        2.362.0     OIDC, SAML           13.3k
       Dex [6]            2.45.1      OIDC, SAML           10.7k                  CVE                Exp. 1    Exp. 2     Exp. 3    Found
       Authentik [23]     2026.2.1    OIDC, SAML           20.9k                  CVE-2018-14637       N          N         N         0/3
       Vault [15]         1.21.4      OIDC                 35.4k                  CVE-2022-1245        Y          N         Y         2/3
       Zitadel [40]       4.13.0      OIDC, SAML           13.5k                  CVE-2023-0264        Y          Y         Y         3/3
       Logto [33]         1.37.1      OIDC, SAML           11.9k                  CVE-2023-2422        Y          Y         Y         3/3
                                                                                  CVE-2023-2585        Y          Y         Y         3/3
                                                                                  CVE-2023-6291        Y          Y         N         2/3
                                                                                  CVE-2023-6544        Y          Y         Y         3/3
reflects the full pipeline including LLM variation in profile gen-
                                                                                  CVE-2024-8698        Y          N         Y         2/3
eration. Each experiment targets 10 sequences per invariant per                   CVE-2025-1391        Y          Y         Y         3/3
protocol binding.                                                                 CVE-2024-5798        Y          N         N         1/3
   All LLM phases (profile generation, sequence generation, and ora-              CVE-2025-3879        Y          Y         Y         3/3
cle assertion generation) use a single configuration: gpt-5_2-2025-12-1,
                                                                                  Detected           10/11     7/11     8/11
default temperature, top-𝑝 = 1.0. The three runs are fully automated
from sequence generation to verdict assignment. Automatic find-
ing deduplication is performed within each run. Identifying the          Table 4: Evaluation of PORTA on seven broker platforms
source code relevant to the vulnerability-triggering sequence, con-      across three independent experiments. Sequences: # of se-
solidation into common root causes, and report preparation are           quences generated in the experiment. Execution rate: Percent
performed manually across runs.                                          of finished sequences. Findings: # of candidate vulnerabilities
                                                                         before deduplication. Deduplicated: # of candidate vulnera-
6.2 Recall on Known Vulnerabilities                                      bilities after deduplication. True/False positives (TP/FP): # of
                                                                         vulnerabilities confirmed/rejected by manual triage. Preci-
To measure recall, we evaluate PORTA on a subset of the 60-CVE
                                                                         sion: 𝑇 𝑃/(𝑇 𝑃 + 𝐹 𝑃).
corpus. In this corpus, 34 CVEs are for the applications in our test
set (Keycloak, Dex, and Vault). Of those, 18 CVEs involve OIDC
or SAML, the protocols that PORTA supports. However, seven of                                     Exp 1 Exp 2 Exp 3            𝝁 ±𝝈
these require a protocol binding, concurrency, an external actor,                Sequences         492     515      495     500.7 ± 12.5
or an operation that the executor currently does not support. This               Execution rate 72.4% 69.5% 76.0%           72.6 ± 3.3%
leaves 11 CVEs used for the recall experiment. The artifact [1] gives            Findings          206     439      281    308.7 ± 118.9
details on the selection process. For each selected CVE, the recall              Deduplicated       54      96      102      84.0 ± 26.2
experiment uses a pinned known-vulnerable, pre-patch version of                  True positives     44      89      93       75.3 ± 27.2
the affected system, as documented in the artifact [1].                          False positives    10      7        9        8.7 ± 1.5
                                                                                 Precision        81.5% 92.7% 91.2%         88.5 ± 6.1%
   In the three independent experiments, PORTA generates a mean
of 453.0 ± 23.6 sequences per run after removing structurally iden-
tical sequences before execution (§5.2).                                    Across three independent runs (Table 4), PORTA detects 926
   We consider a CVE found only when a generated sequence trig-          candidate vulnerabilities. PORTA then uses an automatic deduplica-
gers the behavior described in the CVE report. Table 3 reports 10 of     tion deterministic pass that collapses findings sharing the following
11, 7 of 11, and 8 of 11 CVEs found in the three experiments. The        values: mutation rule + invariant (for mutation-sweep findings);
union detects 10 of 11 CVEs (90.9%) for this subset and 10/18 (55.6%)    invariant + verdict path + hash of the assertion text (for assertion
end-to-end when all 18 OIDC and SAML CVEs are considered. CVE-           violation findings). After deduplication, we obtain 252 candidate
2024-5798 is detected only in one of the three rounds. The only CVE      vulnerabilities (84.0 ± 26.2 per run).
never detected is CVE-2018-14637. In this case, the generated tests         We attribute each candidate finding to a primary detection layer
were intended to use expired SAML assertions. However, the asser-        that fired first in the pipeline order. The verdict engine with as-
tion builder set NotOnOrAfter 30 minutes after assertion creation,       sertion oracles (Step ❻) is the main mechanism with 70.0 ± 21.2
so the assertions were still valid when sent and the vulnerability       findings per run, about 83% of all findings. The post-processing
was not triggered. The API cost of the recall experiment is $53.53.      (Step ❼) has two components: the fallback contributes 7.0 ± 4.6
                                                                          findings and the mutation sweep produces 4.0±1.7 findings per run.
6.3     Vulnerability Discovery Results                                   The pre-processing (Step ❺) contributes the remaining 3.0 ± 1.0 per
In our three-run evaluation on the selected platforms (§6.1), PORTA       run.
produces 10 sequences per invariant per protocol binding, with a             We performed manual analysis of 252 candidate vulnerabilities
mean of 500.7 ± 12.5 sequences per run after filtering structurally       and confirm 226 of them, which corresponds to precision of 88.5 ±
identical sequences (§5.2).                                               6.1% with 26 false positives in total across the three runs. We further
   The total API cost for all three runs is $69.5.                        performed root-cause analysis and identified that 226 confirmed
PORTA : Systematic Discovery of Vulnerabilities in Identity Brokers                               CCS ’26, November 15–19, 2026, The Hague, Netherlands


vulnerabilities are enabled by 33 distinct security flaws in the code       Table 5: Findings per platform. Spec.: Specification violation
discussed in §7. We further identified that 26 false positives have         (normative must). Under-spec.: Security flaw is not covered
four distinct root causes, the false-positive breakdown is in §6.4.         by a specification. Matched: Root-cause pattern matches an
   Table 5 summarizes the per-platform vulnerabilities breakdown.           existing CVE on some platform in the dataset of §4.2. Non-
We split all identified flaws into two categories: specification vio-       matched: Pattern does not match a CVE in the dataset.
lations and under-specified vulnerabilities. This classification reflects
specification strength, not exploitability: some under-specified flaws,     Platform    Spec.    Under-spec.     Total    Matched      Non-matched
such as identity collision via unverified email are easier to exploit
                                                                            Keycloak       1           4           5           4               1
in practice than some specification violations.                             Casdoor        6           3           9           5               4
   We also match each root cause vulnerability against the 60 CVEs:         Dex            1           4           5           2               3
a finding is “matched” if any CVE’s fix commit adds the same                Authentik      4           1           5           2               3
validation check that our finding shows is missing.                         Vault          0           1           1           0               1
Specification violations and under-specified vulnerabilities.               Zitadel        2           1           3           2               1
A flaw is a specification violation if the observed behavior contradicts    Logto          1           4           5           3               2
a normative must requirement in the specification. For example,             Total         15          18           33         18              15
for temporal validity (I2), Authentik’s JWT client-assertion end-
point accepts a token whose exp claim is ten minutes in the past
(specification violation: the claim is present but ignored). Of the 33      the same problem. By this criterion, 15 of the 33 findings are non-
root-cause vulnerabilities, 15 are specification violations. Examples       matched and the other 18 are matched, although confirmed on
include: SAML assertion replay due to absent anti-replay caches             platforms where they had not previously been reported (i.e., vulner-
(I2, Keycloak, Casdoor, and Dex); SAML AudienceRestriction not              ability “transferred” across the platforms). The non-matched count
validated (I5, Zitadel, Casdoor, and Authentik); OIDC issuer verifi-        splits into 5 of the 15 specification violations and 10 of the 18 under-
cation disabled (I1, Authentik); JWT client assertion expiration not        specified flaws. Non-matched findings concentrate in invariant I3
enforced in the token endpoint (I2, Authentik); and OIDC nonce              (six of seven) and I4 (two of four) violations, the two invariants
bypass via inverted check logic (I2, Logto).                                with the sparsest CVE record (Table 1).
   Union of the three runs covers all 15 specification violations,          Responsible disclosure. We began responsible disclosure to all
12 of the 15 are found by at least two runs, and 5 of the 15 are            affected platform maintainers on March 4, 2026. At the time of writ-
found by all three runs. The three flaws found by only one run are          ing, 29 of the 33 disclosed flaws have been confirmed, 14 patched,
two Authentik OIDC temporal-validity flaws (I2) found only in the           and 19 assigned CVE identifiers. At least 10 of the assigned vul-
first run (where the LLM generated the needed expiration-bypass             nerabilities have CVSS scores of 9.0 or higher, which is Critical
sequences), and one Casdoor SAML proof-integrity flaw (I1) found            severity.
only in the second run.
   Under-specified flaws are insecure in practice but backed by op-         6.4     False Positive Analysis
tional or ambiguous normative language in the specification.
                                                                            The false-positive count per run (Table 4) is stable (8.7 ± 1.5, 𝜎/𝜇 =
   For example, Zitadel’s JWT handler skips expiration checking
                                                                            17%). We consolidate the 26 false positives into four distinct mis-
only when exp is absent (under-specified: RFC 7519 marks exp as
                                                                            classification mechanisms. Specifically, we group FPs by invariant
optional).
                                                                            violation which flagged it and the cause of misfire.
   Of 33 identified root-cause vulnerabilities, 18 are under-specified.
Notable examples include: non-atomic configuration enforcement              Post-processing (10 FPs, I4, Step ❼). The I4 fallback (Step ❼,
creating race windows (I3, Dex and Keycloak), cases where absent            §5.4) compares the principal in the upstream artifact against the
<Conditions> elements disable audience validation, a behavior               principal the broker granted. For 10 cases on Casdoor, the broker
the specification permits but does not recommend (I5, Keycloak              returned the same user under a different display format (e.g., the
and Dex), and identity collision through case-insensitive principal         sent username i2_logout_user versus the granted display name
matching (I4, Vault).                                                       I2 Logout User), causing the string comparison to trigger even
   Of the 18 under-specified flaws, all 18 are found by at least two        though no identity confusion occurred.
runs and 9 of the 18 are found by all three runs, a higher rate than        Failed compliant sequence (8 FPs, multiple invariants, Step ❻).
specification violations, reflecting that under-specified flaws are         Sequence generation step (§5.2) produces a pair of attack and com-
triggered by broader attack patterns that the LLM generates reliably        pliant sequences, both equipped with the oracle assertion checking
across independent runs.                                                    the invariant. When the compliant sequence fails, i.e., returns a 4xx
Matched and non-matched patterns. During CVE matching,                      status (typically because the LLM used an incorrect endpoint or
we compare each identified code defect against the 60-CVE corpus            missing parameter), it may falsely trigger the oracle. For instance,
from §4.2. An example of a “match” is a pair of CVE-2018-14637’s            a check whether the granted scope exceeds the requested one may
patch which fixes Keycloak by adding NotOnOrAfter enforcement               falsely fire when the token request fails and no requested scope is
and our finding that Casdoor also lacks NotOnOrAfter enforcement.           captured.
A finding is “non-matched” if no CVE fix in the dataset addresses           Pre-processing (4 FPs, I1, Step ❺). Four FPs are HTTP 500 server
                                                                            errors on malformed inputs (NUL bytes in headers, empty subject
                                                                            claims) that the per-response check (Step ❺) conservatively flagged
CCS ’26, November 15–19, 2026, The Hague, Netherlands                                        Zixu Zhou, Xiangyu Guo, Ilya Grishchenko, and David Lie


as proof-integrity violations (I1). In each case the broker crashed     LLM-judge. Replacing the deterministic verdict pipeline with an
during input parsing and never reached its authentication logic, so     LLM judge preserves the generation pipeline unchanged. LLM-
no invalid credential was accepted.                                     judge runs on a comparable number of sequences at a comparable
Test scaffold (4 FPs, Step ❻). The remaining four FPs arise from        execution rate, so any difference in outcome is attributable to the
test infrastructure failures: Authentik returning an empty identity     verdict layer rather than to the inputs. Under these matched condi-
string and Vault rejecting a JWT due to a missing alias name. The       tions, LLM-judge produces nearly three times as many findings per
oracle assertion (Step ❻) treats these infrastructure failures as in-   run as the full system (245.3±22.7 vs. 84.0±26.2), but only 20.3±2.1
variant violations because the captured response values deviate         of those are true positives, for a precision of 8.4% compared to the
from the expected.                                                      full system’s 88.5%. LLM-judge also misses 21 of the 33 included
                                                                        findings, including all of Casdoor’s SAML audience-validation and
                                                                        assertion-replay findings and most of Authentik’s I1 and I3 findings.
                                                                        All 12 LLM-judge’s findings are a subset of PORTA’s findings in
6.5     Ablation Study
                                                                        §6.3.
To measure how the design choices behind PORTA affect its results,         Manual triage of false positives reveals that 63% of LLM findings
we compare the full system against three configurations that turn off   are fabricated, meaning the LLM reports concrete attack descrip-
parts of the pipeline. These are configuration-level ablations rather   tions (e.g., “intent-splicing bypass,” “application-tag enforcement
than strict component-isolation experiments: each configuration         missing”) that, on manual verification against the platform source,
changes a part of the pipeline, so the resulting deltas reflect what    correspond to no actual security-relevant behavior. The determin-
changing that part does to a whole system, not what a single part       istic assertion oracle cannot produce fabricated findings by con-
would do in isolation. Each configuration uses the same target          struction: the assertion space is closed over typed-state boolean
platforms as the vulnerability discovery evaluation (§6.3), the same    expressions written before execution, and every expression is eval-
broker profile set, and three independent runs.                         uated mechanically against a concrete captured value.
   Table 6 reports the aggregate results for the three ablation vari-      Results in Table 6 aggregate findings across all tested LLM confi-
ants of the system. By removing both the invariant definitions and      dence levels. Using a high-confidence setting for the LLM produces
the attack examples we obtain a Blind version of PORTA. It can          the best results, as precision reaches 38.2%, still a 2.3× gap to the
use only the platform profile and a generic “find security bugs”        full system. In the artifact [1], we detail the results for different
prompt; the deterministic verdict pipeline remains intact. By keep-     confidence configurations and whether adding I1–I5 invariant def-
ing the invariant definitions in the generation prompt but removing     initions to the judge prompt can improve the performance. All
the manually written examples, we obtain a No-example version.          these configurations underperform compared to the one reported
LLM-judge version keeps the full invariant-guided generation but        in Table 6.
replaces the deterministic verdict pipeline with a single LLM call
that decides whether each captured sequence shows a violation.
                                                                        7 Security Findings and Insights
The LLM-judge not only outputs whether the sequence is vulnera-
ble, but also a confidence level for its verdict. The three ablations   7.1 Vulnerability Classification
isolate three independent dimensions: the invariant set determines      This section studies whether real flaws reported in §6.3 are isolated
what the system tests, the examples determine how precisely it          implementation mistakes, or they follow similar patterns. Specif-
tests, and the deterministic oracle determines whether the verdict      ically, we analyze the 33 vulnerabilities along two axes: which
can be trusted.                                                         security property is broken (failure families), and which coding
Blind. The Blind version produces zero true positives across all        assumption enabled the violation (assumption-mismatch patterns).
three runs, and every one of its 19 findings is a false positive. 74%   These axes are orthogonal: a family describes what went wrong; a
of those are HTTP 500 server errors mislabeled as proof-integrity       pattern describes why the code was written that way.
violations: with no target invariant, the LLM generates malformed       Cross-Platform Failure Families. Table 7 groups the 30 out of
inputs that crash request parsers rather than inputs that exercise      33 findings by the broken security property and shows the seven
authentication logic. This is not a sequence-count problem; Blind       most prevalent families, each affecting two to six independently
actually generates more sequences per run than the full system          developed platforms. Three of the 33 findings (Casdoor’s cross-
(636 vs. 501) but executes a smaller fraction of them successfully      organization token exchange, Casdoor’s revoked-token acceptance,
(56.5% vs. 72.6%), because the unguided sequences target the wrong      and Logto’s nonce predicate inversion) are single-instance, thus
endpoints with incorrect request formats.                               not aggregated into any family.
No-examples. No-examples version identifies 26 of 33 findings              The family names describe the broken security property. Fami-
(a subset of findings in §6.3) on a similar sequence budget, but its    lies violating invariants I1, I2, and I5 produce mostly specification
execution rate drops from 72.6% to 63.3%, per-run precision drops       violations (S) because those invariants have explicit must clauses in
by 13 points (88.5% to 75.6%), and true positives per run drop by 43%   OIDC, SAML, and JWT specifications. Six of the seven I3 findings
(75.3 to 43.0). The seven findings (in §6.3) No-examples never finds    and all four I4 findings are under-specified flaws (U) that are not
all require multi-step setup or non-obvious parameters, including       explicitly covered by specifications.
cross-organization token exchange, the JWT client assertion tem-           Typical code constructs related to the families (Table 7) are not
poral bypass, and identity collision. Invariant definitions alone are   instances of code reuse. The seven platforms are written in four
too abstract to steer the LLM toward these patterns.                    different programming languages (Java, Go, Python, TypeScript) by
PORTA : Systematic Discovery of Vulnerabilities in Identity Brokers                                              CCS ’26, November 15–19, 2026, The Hague, Netherlands


                                                  Table 6: Ablation results across three independent runs.

 Config            Generation                    Verdict         Sequences/Run         Exec. Rate    Findings/Run       TP/Run        Precision      # of findings
 Blind             generic prompt                deterministic         636.0 ± 1.0     56.5 ± 3.1%      6.3 ± 3.5          0.0           0.0%             0 / 33
 No-examples       invariant only                deterministic         492.0 ± 7.9     63.3 ± 1.7%     57.0 ± 3.6      43.0 ± 6.0    75.6 ± 11.5%         26 / 33
 LLM-judge         invariant + examples          LLM                   475.3 ± 7.0     71.5 ± 2.2%    245.3 ± 22.7     20.3 ± 2.1     8.4 ± 1.6%          12 / 33
 Full              invariant + examples          deterministic        500.7 ± 12.5     72.6 ± 3.3%     84.0 ± 26.2     75.3 ± 27.2    88.5 ± 6.1%         33 / 33


Table 7: Cross-platform vulnerability families. Inv.: Violated invariant. Platforms: Number of independently developed platforms
in the family. S/U : Specification violations / Under-specified flaws within the family. Representative clause(s): Corresponding
normative clause(s). Typical code form: Recurring code construct that produces the flaw.

          Family                            Inv.     Platforms        S/U     Representative Clause(s)         Typical Code Form
          Audience not validated            I5             6          4/4     RFC 7519 §4.1.3; SAML §2.5.1.4   verify_aud: False or no audience check
          Temporal validity                 I2             4          3/2     SAML §2.5.1.2; RFC 7519 §4.1.4   if field != nil { validate() }
          Flow / non-atomic config          I3             4          0/5     —                                Config loaded at flow start, not re-checked
          Assertion replay                  I2             3          3/0     SAML §2.5.1.5                    No persistent assertion-ID cache
          Issuer not validated              I1             3          2/1     OIDC §3.1.3.7.4; SAML §2.2.3     verify_iss: False or cert from response
          MFA bypass via federation         I3             2          1/1     NIST 800-63C §5.1 [12]           MFA check absent in federation code path
          Identity collision                I4             3          0/4     —                                Case-insensitive or email-based linking


independent development teams, and each family includes brokers                           carrying RP-style “honor what is given” semantics into a context
built on top of unrelated third-party protocol libraries: Casdoor’s                       where what is given is attacker-controlled. The next largest are stale
SAML stack is built on gosaml2, Dex on crewjam/saml, Keycloak                             configuration snapshot (5 findings) and cross-namespace identity
on its in-tree Java SAML core, Authentik on a custom Python SAML                          collapse (4 findings). The I3 findings concern broker behavior over
parser, Logto on samlify, Vault on the HashiCorp cap/jwt plugin,                          a complete flow, while the cited specifications state only the local
and Zitadel on its own SAML SP implementation.                                            checks within that flow. The I4 findings concern cross-IdP names-
Assumption-Mismatch Patterns. We observed that each newly                                 pace isolation, which no single-role specification defines. These
identified vulnerability is enabled by an assumption mismatch: a                          two groups therefore produce mostly under-specified flaws (§7.2).
coding pattern that is correct for a single-role RP but becomes incor-                       An assumption mismatch category is orthogonal to security
rect when the same code runs in a broker. Consider the scenario in                        family. A single family can mix multiple patterns (the audience
which a single-role RP receives credentials from one pre-configured                       family combines explicit disabling and silent skipping), and a single
IdP that the operator has explicitly trusted. In this scenario, several                   pattern can break multiple families (silent skipping breaks audience,
coding practices are correct: honoring an IdP’s choice to omit an                         temporal validity, and condition handling at once). The full per-
optional field, caching the IdP certificate once at startup, validating                   finding mapping appears in the artifact [1].
only what the active code path needs, and treating the in-flight pro-
tocol state as a single transaction. A broker code that applies these
practices to upstream credentials treats attacker-supplied inputs as                      7.2    Under-Specified Flaws
if they came from a pre-configured trusted source, which its threat
                                                                                          The specification-strength split across the 33 flaws reveals which in-
model prohibits: the upstream IdP may be attacker-controlled, the
                                                                                          variant classes are least addressed by current specifications and prac-
assertion may have been tampered with, the configuration may
                                                                                          tice. All four I4 flaws and six of seven I3 flaws are under-specified,
have changed mid-flow, or two upstream identities may collide in
                                                                                          meaning the violated requirement is either optional, undocumented,
the broker’s local namespace.
                                                                                          or debatable. The remaining I3 flaw violates a normative require-
    We label the 33 bugs by the form of the assumption mismatch. To
                                                                                          ment clause. By contrast, I2 (temporal validity and replay) has seven
do this, two authors independently labeled each finding with one
                                                                                          corresponding specification violations out of ten, and I5 (audience
dominant assumption pattern by reading the relevant source file
                                                                                          and authorization scope) has five specification violations out of nine.
(per-finding assignments and source links are in the artifact [1]);
                                                                                          This gradient reflects the degree of specification coverage: I1, I2,
disagreements in 3 cases were resolved by discussion (Cohen’s
                                                                                          and I5 map to explicit must clauses, so violations are clear-cut. Con-
𝜅 = 0.89; all three disagreements were between silent skip and
                                                                                          trastingly, the I3 invariant generalizes several normative clauses
explicit disabling, the two most similar categories; details in the arti-
                                                                                          and is therefore not stated explicitly in the existing specifications.
fact [1]). The pattern set was not fixed in advance, and converged to
                                                                                          Consequently, most violations of this invariant are expected to be
the eight categories shown in Table 8. The two largest groups of find-
                                                                                          classified as under-specified. I4 corresponds to cross-IdP names-
ings by assumption-mismatch patterns—silent skip on absent field
                                                                                          pace isolation, which no specification addresses. These are the most
(9 findings) and explicit verification disabled (8 findings)—together
                                                                                          structurally under-specified invariant classes in the identity broker
account for slightly over half of all findings. Both arise directly from
                                                                                          ecosystem.
CCS ’26, November 15–19, 2026, The Hague, Netherlands                                                    Zixu Zhou, Xiangyu Guo, Ilya Grishchenko, and David Lie


Table 8: Assumption-mismatch Patterns by which single-role RP assumptions leak into dual-role broker code. # of Findings:
The number of bugs that share the pattern. RP Assumption: The defensive coding assumption that is correct for a single-role
relying party. Broker Impact: The consequence of the mismatch.

Assumption-mismatch Pattern             # of Findings   RP Assumption                                       Broker Impact
Silent skip on absent field                    9        Honors IdP omission of optional field               Attacker strips field to disable check
Explicit verification disabled                 8        One trusted IdP makes the check redundant           Disabled check is the only namespace separator
Stale configuration snapshot                   5        Single-step request has no in-flight state          Multi-step flow spans configuration changes
Cross-namespace identity collapse              4        Within one IdP, normalization is a convenience      Across IdPs, it merges distinct principals
No persistent anti-replay state                3        Browser session is itself non-replayable            Broker accepts the same proof across sessions
Branch coverage gap                            2        Local-login path was hardened first                 Federation path bypasses the local policy
Trust bootstrap reflexivity                    1        Cert is cached from out-of-band metadata            Cert is read from the proof being verified
Non-state predicate                            1        In trusted-IdP tests the two predicates agree       Attacker omits the field; predicate degenerates


7.3     Case Studies                                                              authorization request. An attacker, by omitting the nonce from the
We exemplify newly identified vulnerabilities via five case studies.              fabricated id_token, bypasses the check entirely. PORTA generates
The first four are specification violations. The fifth is an under-               an authentication that includes a nonce in the request, then submits
specified flaw presented as an end-to-end attack scenario, included               an id_token with no nonce claim to the callback; the broker accepts
to show that under-specified does not mean hard to exploit. For                   the token.
each case, we summarize the broker’s behavior, the attack PORTA                      Impact: the nonce, which is intended to bind the id_token to the
constructs, and the security impact.                                              authorization request and prevent replay, is rendered ineffective.
Case A: JWT audience bypass (I5, Zitadel; assumption mis-                            This is a direct violation of OIDC Core §3.1.3.7.11.
match pattern: explicit verification disabled). Zitadel’s Generic                 Case D: MFA bypass via SAML federation (I3, Casdoor; as-
JWT IdP validates signature, issuer, and expiration of upstream                   sumption mismatch pattern: branch coverage gap). Casdoor
JWTs, but never validates the audience claim against the con-                     enforces multi-factor authentication for password and OAuth login
figured downstream service. A JWT signed by the trusted IdP                       paths but does not invoke the MFA check on the SAML federation
with aud=service-B authenticates successfully at a broker con-                    path. A user enrolled in MFA can therefore complete login through
figured for service-A. PORTA constructs a control login with                      a SAML upstream IdP without ever presenting the second factor.
aud=service-A (the service the broker is configured to protect)                   PORTA constructs an MFA-enrolled user, performs a control login
and an attack login with aud=service-B (a different service); the                 through the password path (which correctly demands MFA), then
broker erroneously accepts both.                                                  performs the same login through the SAML path, which returns a
   Impact: cross-service lateral movement, i.e., a token issued for               fully authenticated session in one step.
one downstream service authenticates at every other service behind                   Impact: MFA becomes voluntary, i.e., an attacker who recovers a
the same broker.                                                                  user’s password and a federated identity at a permissive upstream
   This violates RFC 7519 §4.1.3, which requires that each recipient              IdP can choose the federation path to bypass the local second-factor
processing a JWT verify that it appears in the aud claim.                         requirement.
Case B: Issuer verification disabled (I1, Authentik; assump-                         NIST 800-63C §5.1 requires that federation not be used to bypass
tion mismatch pattern: explicit verification disabled). Au-                       authentication requirements.
thentik’s OIDC source handler decodes upstream JWTs with issuer                   Case E: Account takeover via unverified email auto-linking
verification turned off. A token from an attacker-controlled IdP                  (I4, Logto; under-specified). We include this case to show that
with a mismatched iss claim is accepted as if it came from the                    an under-specified flaw can correspond to a fully reproducible end-
configured trust anchor. PORTA constructs a legitimate login from                 to-end attack. Logto’s SSO handler links an incoming SSO identity
the trusted IdP and an attack login signed by an attacker IdP, both               to an existing local account whenever the email matches, with
with the same identity claims; the broker accepts both.                           no requirement that the upstream IdP have set email_verified.
   Impact: complete trust anchor bypass, i.e., any issuer is treated              We classify this as under-specified because no SSO specification
as the configured trusted IdP.                                                    normatively requires email_verified for account linking. The
   This violates OIDC Core §3.1.3.7.4, which requires that the iss                attack proceeds through an upstream IdP that the administrator has
claim in the token exactly match the provider’s configured Issuer                 already configured as a trusted SSO connector on the Logto tenant.
Identifier.                                                                       The attacker registers victim@corp.com on that IdP (which does
Case C: Nonce predicate inversion (I2, Logto; assumption                          not verify email ownership) and logs in through it; Logto silently
mismatch pattern: non-state predicate). Logto’s OIDC SSO                          links the attacker-controlled SSO identity to the victim’s existing
connector validates the nonce claim only when the upstream token                  local account, giving the attacker full session access on the next
contains one, rather than whenever the session sends one in the                   login. PORTA captures this by performing a password login as the
PORTA : Systematic Discovery of Vulnerabilities in Identity Brokers                            CCS ’26, November 15–19, 2026, The Hague, Netherlands


victim, then submitting an SSO login from a mock IdP that asserts        may fail them after customization. Our results characterize the
the victim’s email without email_verified, and observing that            translation logic each broker platform ships with, not the security
the resulting session resolves to the same local user identifier.        of any specific production deployment.
   Impact: account takeover for any local Logto account whose
email is registrable on a permissive third-party IdP.
                                                                         9    Related Work
7.4     Recommendations for Broker Specifications                        Protocol-level formal analysis. A substantial body of work es-
Based on the patterns reported in Table 8, we derive a set of high-      tablishes formal security guarantees for SSO protocol roles. Fett et
level recommendations for broker specifications grouped into three       al produced comprehensive models of OAuth 2.0 [8] and OpenID
categories: missing fields, configuration changes, and identity colli-   Connect [9] using the Web Infrastructure Model, later extended to
sions.                                                                   the Financial-grade API [7] and FAPI 2.0 [16]. On the SAML side,
Missing fields. If the active broker policy requires a time, audience,   Groß analyzed the Browser/Artifact profile [13], and Armando et al.
nonce, or assertion condition check, an input that omits the required    formally analyzed and broke the SAML-based SSO flow for Google
field must be rejected. Omission must not result in a skipped check.     Apps [2]. These results define security properties for individual
This recommendation follows from the I2 and I5 findings where            protocol roles (IdP, RP, authorization server, client) under adversary
validation is skipped when a field is absent.                            models that assume correct role behavior. They do not model what
Configuration changes. If provider, trust, client, or MFA config-        happens when a broker simultaneously occupies multiple roles, nor
uration changes before login completes, the broker must recheck          do they define the correctness obligations that arise at the verify–
the affected condition before issuing a session or reject the flow.      extract–map–issue broker translation boundaries. Our work targets
This recommendation follows from the I3 findings where a login           exactly this gap: we ask what invariants a dual-role broker must
continues under an old configuration.                                    preserve as it translates upstream proofs into downstream sessions,
Identity collisions. Identities from different upstream IdPs must        across protocol boundaries.
remain distinct unless an explicit linking rule declares them to be      Empirical SSO security and implementation flaws. Traffic-
the same account. If email is used for linking, the rule must require    guided studies by Wang et al. [36] and Sun and Beznosov [35]
a verified email claim. This requirement follows from the I4 identity    demonstrated that commercially deployed OAuth and OpenID im-
collision findings and the Logto case study (§7.3).                      plementations are rife with logic errors. Automated RP-side testing
                                                                         tools such as SSOScan [39] and SAAT [10] later confirmed that inte-
8     Discussion and Limitations                                         gration failures persist years after initial disclosure. Ghasemisharif
                                                                         et al. [11] took a complementary empirical approach, measuring
Hypothesis coverage of the sequence generator.                           SSO account hijacking and session-management failures across
   The sequence generator samples attack strategies instead of           deployed websites. Somorovsky et al.’s XML Signature Wrapping
enumerating every way to violate an invariant.                           work [34] is a direct technical ancestor of our I1 (Proof Integrity)
   For example, in one sequence, where the mapper normalizes             invariant: it proved that the “verified object ≠ consumed object”
email casing inconsistently, the oracle may be triggered for I4 be-      failure mode is systemic across SAML implementations. Our work
cause two accounts are mapped to the same identity.                      extends this line in two directions: we generalize beyond a single
   However, for the same broker, PORTA may not identify a sce-           invariant and single protocol to five generic invariants, and we shift
nario that triggers the same I4 invariant through a user identifier      the analysis unit from individual RP or IdP implementations to the
collision.                                                               broker’s translation pipeline.
Recall experiment. As the experiment demonstrates the detection          IdP testing, compliance, and malicious-IdP attacks. Mainka,
rate on a subset of known CVEs, it can serve only as a lower-bound       Mladenov, and Schwenk [25] introduced the malicious-IdP attacker
estimate of the false-negative rate of PORTA. In addition, the cur-      model and used it to study SSO clients across OpenID and OpenID
rent instantiation of PORTA has limitations due to implementation        Connect deployments. Their subsequent SoK [26] systematized
choices.                                                                 OIDC security properties and their evaluation. OAuch [29] tests
   Specifically, CVE-2018-14637 requires an expired assertion, which     OAuth authorization servers against standards and best-practice
is not currently supported because PORTA’s builder always gener-         requirements, demonstrating the value of executable compliance
ates an assertion with a future expiration time.                         oracles. Philippaerts et al. later extended this approach to eval-
Invariant scope. The five invariants were derived from the repre-        uate open-source identity provider middleware [30]. Bisegna et
sentative set of 60 CVEs. Another corpus may identify additional         al. [3] introduced Micro-Id-Gym for testing identity management
broker requirements or organize the same cases differently. PORTA        implementations, and Yang et al. [37] fuzzed JWT library imple-
tests the five invariants defined in this paper, but these invariants    mentations for temporal and signature validation flaws. PORTA
may not cover every possible broker security property.                   shares the compliance-oracle philosophy with OAuch, but targets
Default-configuration scope. All findings are relative to pinned,        the cross-protocol, cross-role translation pipeline rather than single-
minimally configured deployments. Enterprise installations rou-          role protocol compliance. OAuch’s checklist is built around an au-
tinely introduce custom attribute mappers, claim transformation          thorization server’s obligations to a single relying party, so it has no
scripts, external user stores, and group membership plugins. A plat-     notion of an upstream IdP feeding the system under test and cannot
form that satisfies all five invariants under default configuration      test multi-step flow atomicity or cross-IdP namespace isolation. The
CCS ’26, November 15–19, 2026, The Hague, Netherlands                                                               Zixu Zhou, Xiangyu Guo, Ilya Grishchenko, and David Lie


11 of our 33 findings that violate I3 and I4 invariants are precisely                     [3] Andrea Bisegna, Matteo Bitussi, Roberto Carbone, and Silvio Ranise. 2024. En-
the classes OAuch’s compliance model has no representation for.                               hancing Security Testing for Identity Management Implementations: Introducing
                                                                                              Micro-Id-Gym Language and Micro-Id-Gym Testing Tool. IEEE Security and
Brokered and intermediary SSO. The closest prior work targets                                 Privacy 22, 6 (Nov. 2024), 50–61. doi:10.1109/MSEC.2024.3450277
the broker layer directly. Innocenti et al. [18] study brokered SSO                       [4] Casbin. 2024. Casdoor: An Open-Source Identity and Access Management Plat-
                                                                                              form. https://github.com/casdoor/casdoor. Accessed: 2026-04-08.
on the public Web, quantifying broker deployment prevalence and                           [5] Yi Chen, Di Tang, Yepeng Yao, Mingming Zha, XiaoFeng Wang, Xiaozhong Liu,
identifying vulnerabilities in the external redirect-chain composi-                           Haixu Tang, and Baoxu Liu. 2023. Sherlock on specs: building LTE conformance
tion between brokers, upstream IdPs, and downstream sites. Luo et                             tests through automated reasoning. In Proceedings of the 32nd USENIX Conference
                                                                                              on Security Symposium (Anaheim, CA, USA) (SEC ’23). USENIX Association, USA,
al. [24] introduce cross-app token attacks and the COVScan tester                             Article 198, 17 pages.
for OAuth 2.0 platforms; the intermediary layer is superficially simi-                    [6] Dex IdP. 2024. Dex: OpenID Connect (OIDC) Identity and OAuth 2.0 Provider.
                                                                                              https://github.com/dexidp/dex. Accessed: 2026-04-08.
lar, but the target is app-to-platform account linking rather than the                    [7] Daniel Fett, Pedram Hosseyni, and Ralf Küsters. 2019. An Extensive Formal
intra-broker translation chain. Jannett et al.’s DISTINCT attack [19]                         Security Analysis of the OpenID Financial-Grade API. In 2019 IEEE Symposium
exploits in-browser communication between dual SSO windows,                                   on Security and Privacy (SP). 453–471. doi:10.1109/SP.2019.00067
                                                                                          [8] Daniel Fett, Ralf Küsters, and Guido Schmitz. 2016. A Comprehensive For-
targeting the browser-side composition rather than the server-side                            mal Security Analysis of OAuth 2.0. In Proceedings of the 2016 ACM SIGSAC
broker logic. Our work is complementary: where Innocenti et al.                               Conference on Computer and Communications Security (Vienna, Austria) (CCS
study how brokers are composed with their environment, we study                               ’16). Association for Computing Machinery, New York, NY, USA, 1204–1215.
                                                                                              doi:10.1145/2976749.2978385
whether the broker’s internal translation logic preserves the five                        [9] Daniel Fett, Ralf Küsters, and Guido Schmitz. 2017. The Web SSO Standard
invariants we define. To our knowledge, no prior work provides a                              OpenID Connect: In-depth Formal Security Analysis and Security Guidelines.
                                                                                              In 2017 IEEE 30th Computer Security Foundations Symposium (CSF). 189–202.
systematic, implementation-grounded specification of the correct-                             doi:10.1109/CSF.2017.20
ness obligations that arise inside the broker’s translation pipeline                     [10] Mohammad Ghasemisharif, Chris Kanich, and Jason Polakis. 2022. Towards
across multiple platforms and protocol bindings.                                              Automated Auditing for Account and Session Management Flaws in Single Sign-
                                                                                              On Deployments. In 2022 IEEE Symposium on Security and Privacy (SP). 1774–1790.
                                                                                              doi:10.1109/SP46214.2022.9833753
10     Conclusion and Future Work                                                        [11] Mohammad Ghasemisharif, Amruta Ramesh, Stephen Checkoway, Chris Kanich,
                                                                                              and Jason Polakis. 2018. O single sign-off, where art thou? an empirical analysis
Identity brokers implement a trust translation function between                               of single sign-on account hijacking and session management on the web. In
IdPs and downstream services.                                                                 Proceedings of the 27th USENIX Conference on Security Symposium (Baltimore,
    In this work, we formalized five translation invariants (I1–I5)                           MD, USA) (SEC’18). USENIX Association, USA, 1475–1492.
                                                                                         [12] Paul A. Grassi, Justin P. Richer, Sarah K. Squire, James L. Fenton, Ellen M. Nadeau,
from 40 normative protocol requirements and 60 previous CVEs,                                 Naomi B. Lefkovitz, Jamie M. Danker, Yee-Yin Choong, Kristen K. Greene, and
and built PORTA to test whether deployed brokers satisfy them.                                Mary F. Theofanos. 2017. Digital Identity Guidelines: Federation and Assertions.
                                                                                              NIST Special Publication 800-63C. National Institute of Standards and Technology.
    We consolidated PORTA’s findings into 33 previously unreported                            doi:10.6028/nist.sp.800-63c
broker security flaws. At the time of revision, 29 have been con-                        [13] Thomas Groβ. 2003.           Security Analysis of the SAML Single Sign-on
firmed, 14 patched, and 19 assigned CVE identifiers. At least 10 of                           Browser/Artifact Profile. In Proceedings of the 19th Annual Computer Security
                                                                                              Applications Conference (ACSAC ’03). IEEE Computer Society, USA, 298.
the assigned vulnerabilities have critical severity.                                     [14] Dick Hardt. 2012. The OAuth 2.0 Authorization Framework. RFC 6749. doi:10.
    For future work, we plan to engage with standards bodies to                               17487/RFC6749
lift the I3 and I4 invariants into specifications, as most of their                      [15] HashiCorp. 2024. Vault: Identity-Based Secrets and Encryption Management
                                                                                              System. https://github.com/hashicorp/vault. Accessed: 2026-04-08.
violations identified by our tool are not currently covered. Further,                    [16] Pedram Hosseyni, Ralf Küsters, and Tim Würtele. 2024. Formal Security Analysis
we plan to extend the translation model from single brokers to                                of the OpenID FAPI 2.0 Family of Protocols: Accompanying a Standardization
                                                                                              Process. ACM Trans. Priv. Secur. 28, 1, Article 4 (Nov. 2024), 36 pages. doi:10.
chains of brokers so that invariant violations can be studied as they                         1145/3699716
propagate across multiple translation hops.                                              [17] Syed Rafiul Hussain, Omar Chowdhury, Shagufta Mehnaz, and Elisa Bertino.
                                                                                              2018. LTEInspector: A Systematic Approach for Adversarial Testing of 4G
                                                                                              LTE. In 25th Annual Network and Distributed System Security Symposium,
Acknowledgements                                                                              NDSS 2018, San Diego, California, USA, February 18-21, 2018. The Internet Soci-
Funding for this work was provided in part by NSERC Discovery                                 ety. https://www.ndss-symposium.org/wp-content/uploads/2018/02/ndss2018_
                                                                                              02A-3_Hussain_paper.pdf
Grant RGPIN-2026-07548 and NSERC-CSE Research Communities                                [18] Tommaso Innocenti, Louis Jannett, Christian Mainka, Vladislav Mladenov, and
Grant ALLRP 588144-23. Credits for LLM access were generously                                 Engin Kirda. 2025. “Only as Strong as the Weakest Link”: On the Security of
provided by OpenAI. David Lie is supported by Tier 1 Canada                                   Brokered Single Sign-On on the Web. In 2025 IEEE Symposium on Security and
                                                                                              Privacy (SP). 1009–1027. doi:10.1109/SP61157.2025.00024
Research Chair CRC-2019-00242 and the Schwartz Reisman Insti-                            [19] Louis Jannett, Vladislav Mladenov, Christian Mainka, and Jörg Schwenk. 2022.
tute for Technology and Society. Researchers funded through the                               DISTINCT: Identity Theft using In-Browser Communications in Dual-Window
                                                                                              Single Sign-On. In Proceedings of the 2022 ACM SIGSAC Conference on Computer
NSERC-CSE Research Communities Grants do not represent the                                    and Communications Security (Los Angeles, CA, USA) (CCS ’22). Association for
Communications Security Establishment Canada or the Govern-                                   Computing Machinery, New York, NY, USA, 1553–1567. doi:10.1145/3548606.
ment of Canada. Any research, opinions or positions they produce                              3560692
                                                                                         [20] Michael B. Jones, John Bradley, and Nat Sakimura. 2015. JSON Web Signature
as part of this initiative do not represent the official views of the                         (JWS). RFC 7515. doi:10.17487/RFC7515
Government of Canada.                                                                    [21] Michael B. Jones, John Bradley, and Nat Sakimura. 2015. JSON Web Token (JWT).
                                                                                              RFC 7519. doi:10.17487/rfc7519
                                                                                         [22] Michael B. Jones, Anthony Nadalin, Brian Campbell, John Bradley, and Chuck
References                                                                                    Mortimore. 2020. OAuth 2.0 Token Exchange. RFC 8693. doi:10.17487/rfc8693
 [1] 2026. PORTA: Artifact. https://github.com/dlgroupuoft/PORTA.                        [23] Jens Langhammer. 2024. authentik: The Authentication Glue You Need. https:
 [2] Alessandro Armando, Roberto Carbone, Luca Compagna, Jorge Cuellar, and                   //github.com/goauthentik/authentik. Accessed: 2026-04-08.
     Llanos Tobarra. 2008. Formal analysis of SAML 2.0 web browser single sign-on:       [24] Kaixuan Luo, Xianbo Wang, Pui Ho Adonis Fung, Wing Cheong Lau, and Julien
     breaking the SAML-based single sign-on for google apps. In Proceedings of the 6th        Lecomte. 2025. Universal cross-app attacks: exploiting and Securing OAuth 2.0
     ACM Workshop on Formal Methods in Security Engineering (Alexandria, Virginia,            in integration platforms. In Proceedings of the 34th USENIX Conference on Security
     USA) (FMSE ’08). Association for Computing Machinery, New York, NY, USA,
     1–10. doi:10.1145/1456396.1456397
PORTA : Systematic Discovery of Vulnerabilities in Identity Brokers                                             CCS ’26, November 15–19, 2026, The Hague, Netherlands


     Symposium (Seattle, WA, USA) (SEC ’25). USENIX Association, USA, Article 166,        the three runs reported in the paper was approximately $69.5 for
     18 pages.                                                                            the vulnerability discovery experiment (§6.3) and $53.53 for the
[25] Christian Mainka, Vladislav Mladenov, and Jörg Schwenk. 2016. Do Not Trust
     Me: Using Malicious IdPs for Analyzing and Attacking Single Sign-on. In 2016         recall experiment (§6.2). Reviewers who do not wish to obtain an
     IEEE European Symposium on Security and Privacy (EuroS&P). 321–336. doi:10.          API key can still reproduce the execution and verdict phases by
     1109/EuroSP.2016.33                                                                  replaying the saved sequences.json files against the live Docker
[26] Christian Mainka, Vladislav Mladenov, Jörg Schwenk, and Tobias Wich. 2017.
     SoK: Single Sign-On Security — An Evaluation of OpenID Connect. In 2017 IEEE         containers, which requires no LLM access, we mention how to
     European Symposium on Security and Privacy (EuroS&P). 251–266. doi:10.1109/          execute the replay mode of PORTA in README.md.
     EuroSP.2017.32
[27] OASIS Security Services Technical Committee. 2005. Assertions and Protocols for
     the OASIS Security Assertion Markup Language (SAML) V2.0. OASIS Standard             Ethical Considerations
     saml-core-2.0-os. OASIS. https://docs.oasis-open.org/security/saml/v2.0/saml-        We follow the ACM CCS ethics guidelines. All experiments tar-
     core-2.0-os.pdf
[28] OASIS Security Services Technical Committee. 2005. Profiles for the OASIS Security   get open-source software running in isolated Docker containers
     Assertion Markup Language (SAML) V2.0. OASIS Standard saml-profiles-2.0-os.          under our control. No production systems or user data were in-
     OASIS. https://docs.oasis-open.org/security/saml/v2.0/saml-profiles-2.0-os.pdf
[29] Pieter Philippaerts, Davy Preuveneers, and Wouter Joosen. 2022. OAuch: Ex-
                                                                                          volved. We have followed responsible disclosure practices for all
     ploring Security Compliance in the OAuth 2.0 Ecosystem. In Proceedings of the        findings reported in this manuscript and the accompanying artifact,
     25th International Symposium on Research in Attacks, Intrusions and Defenses         completing the disclosure process with the relevant parties.
     (Limassol, Cyprus) (RAID ’22). Association for Computing Machinery, New York,
     NY, USA, 460–481. doi:10.1145/3545948.3545955
[30] Pieter Philippaerts, Jan Vanhoof, Tom Van Cutsem, and Wouter Joosen. 2024. Is        Generative AI Usage
     Your OAuth Middleware Vulnerable? Evaluating Open-Source Identity Providers’
     Security. In GLOBECOM 2024 - 2024 IEEE Global Communications Conference.             We disclose generative AI usage in this work in three categories.
     3607–3612. doi:10.1109/GLOBECOM52923.2024.10901500
[31] Red Hat. 2024. Keycloak: Open Source Identity and Access Management. https:             LLM components within PORTA. The PORTA pipeline (§5) uses
     //github.com/keycloak/keycloak. Accessed: 2026-04-08.                                an LLM (gpt-5_2-2025-12-1, default temperature, top-𝑝 = 1.0)
[32] N. Sakimura, J. Bradley, M. Jones, B. de Medeiros, and C. Mortimore. 2023. OpenID    for three internal phases: platform profile generation (§5.1), attack
     Connect Core 1.0 Incorporating Errata Set 2. OpenID Foundation Specification.
     https://openid.net/specs/openid-connect-core-1_0.html                                sequence generation (§5.2), and oracle assertion generation. Every
[33] Silverhand Inc. 2024. Logto: The Better Identity Infrastructure for Developers.      LLM output is validated by deterministic execution against a live
     https://github.com/logto-io/logto. Accessed: 2026-04-08.
[34] Juraj Somorovsky, Andreas Mayer, Jörg Schwenk, Marco Kampmann, and Meiko
                                                                                          broker instance: profiles are subjected to majority-vote merging
     Jensen. 2012. On breaking SAML: be whoever you want to be. In Proceedings of         across three independent runs and validated against the platform
     the 21st USENIX Conference on Security Symposium (Bellevue, WA) (Security’12).       before use; sequences and oracle assertions are evaluated by the
     USENIX Association, USA, 21.
[35] San-Tsai Sun and Konstantin Beznosov. 2012. The devil is in the (implementation)     deterministic verdict pipeline (§5.4) over captured HTTP traces. No
     details: an empirical analysis of OAuth SSO systems. In Proceedings of the 2012      reported finding depends on the LLM’s judgment alone.
     ACM Conference on Computer and Communications Security (Raleigh, North
     Carolina, USA) (CCS ’12). Association for Computing Machinery, New York, NY,            AI-assisted source code lookup during triage. During the man-
     USA, 378–390. doi:10.1145/2382196.2382238
[36] Rui Wang, Shuo Chen, and XiaoFeng Wang. 2012. Signing Me onto Your Accounts
                                                                                          ual triage of the 252 candidate findings (§6.3), we used Claude
     through Facebook and Google: A Traffic-Guided Security Study of Commercially         agents as a semantic search tool over each platform’s source code.
     Deployed Single-Sign-On Web Services. In Proceedings of the 2012 IEEE Sympo-         Given a captured HTTP request/response trace from a PORTA run,
     sium on Security and Privacy (SP ’12). IEEE Computer Society, USA, 365–379.
     doi:10.1109/SP.2012.30                                                               the agent located the source file and function relevant to the ob-
[37] Jingcheng Yang, Enze Wang, Jianjun Chen, Qi Wang, Yuheng Zhang, Haixin               served behavior. All root-cause analysis, vulnerability classification
     Duan, Wei Xie, and Baosheng Wang. 2026. Token Time Bomb: Evaluating JWT              (specification violation versus under-specified flaw), assignment
     Implementations for Vulnerability Discovery. In Proceedings of the Network and
     Distributed System Security Symposium (NDSS). USA. doi:10.14722/ndss.2026.           to invariant and code-level pattern, and the resulting 33-finding
     24069                                                                                catalog were performed manually by the authors.
[38] Ronghai Yang, Guanchen Li, Wing Cheong Lau, Kehuan Zhang, and Pili Hu. 2016.
     Model-based Security Testing: An Empirical Study on OAuth 2.0 Implementations.          Writing assistance. We used generative AI tools for grammar and
     In Proceedings of the 11th ACM on Asia Conference on Computer and Commu-
     nications Security (Xi’an, China) (ASIA CCS ’16). Association for Computing
                                                                                          style polishing of paper text. All technical content, claims, figures,
     Machinery, New York, NY, USA, 651–662. doi:10.1145/2897845.2897874                   tables, and arguments, that were improved or checked by AI tools,
[39] Yuchen Zhou and David Evans. 2014. SSOScan: automated testing of web ap-             has been reviewed and verified by the authors before submission.
     plications for single sign-on vulnerabilities. In Proceedings of the 23rd USENIX
     Conference on Security Symposium (San Diego, CA) (SEC’14). USENIX Association,
     USA, 495–510.                                                                        CVE numbers
[40] ZITADEL. 2024. ZITADEL: Identity Management Platform. https://github.com/
     zitadel/zitadel. Accessed: 2026-04-08.                                               CVE-2026-15611, CVE-2026-15612, CVE-2026-15615, CVE-2026-
                                                                                          15616, CVE-2026-15617 , CVE-2026-41577 , CVE-2026-55669 ,
Open Science                                                                              CVE-2026-56664 , CVE-2026-56665 , CVE-2026-56666 , CVE-2026-
                                                                                          9090 , CVE-2026-9091 , CVE-2026-9092 , CVE-2026-9093 , CVE-
All artifacts needed to evaluate this paper’s contributions are re-
                                                                                          2026-9094 , CVE-2026-9095 , CVE-2026-9096 , CVE-2026-9097 ,
leased [1].
                                                                                          CVE-2026-9098 The bold entries indicate CVSS ≥ 9.0 (Critical).
   Dependencies reviewers should be aware of. Running the full
pipeline end-to-end requires an OpenAI API key for the profile-
extraction and sequence-generation phases; the combined cost for
