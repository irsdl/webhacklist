---
type: Article
title: "ANGLER: Verifier-Grounded Benchmarking with an Adaptive Attacker for Web Agents"
description: Combines constrained attack plans, state-grounded checks and recovery-aware evaluation for browser agents. Feedback adaptation and state verification have prior implementations; the reusable evaluation workflow adds explicit edit constraints and selective prioritization of near misses.
resource: "https://arxiv.org/abs/2610.41272v1"
tags: [article, webseclist-reference, arxiv, llm, prompt-injection, owasp-a03-2021]
generated:
  by: webseclist-refs/1
  at: "2026-11-27T20:52:01+00:00"
status: stable
stale_after: 2027-11-27
sources:
  - id: original
    resource: "https://arxiv.org/abs/2610.41272v1"
    title: "ANGLER: Verifier-Grounded Benchmarking with an Adaptive Attacker for Web Agents"
    author: Yini Huang, Aiwen Lu, Zhen Sun, Yi Han, Yuzhi Zhao, Jiaheng Wei
    last_modified: 2026-10-30
also_at:
  - "https://arxiv.org/pdf/2610.41272v1"
authors:
  - Yini Huang
  - Aiwen Lu
  - Zhen Sun
  - Yi Han
  - Yuzhi Zhao
  - Jiaheng Wei
canonical_url: ""
cited_by:
  - "2026-ai.md:505"
commit: ""
content_sha256: 23d2e68481816544f211eadb048757a726b4ace2b30ebd6c856e1b040e8822f1
depth: full
depth_reason: default
kind: article
language: ""
licence: unknown
original_url: "https://arxiv.org/abs/2610.41272v1"
published: 2026-10-30
publisher: arXiv
publisher_english: ""
raw_sha256: 9e2453dfedfbc76152c997633f19bcbdafed93d0822cd5617b631cd22f56e910
retrieved_from: "https://arxiv.org/pdf/2610.41272v1"
retrieved_kind: stored
retrieved_utc: "2026-11-27T20:52:01+00:00"
slug: arxiv-angler-verifier-grounded-benchmarking-adaptive-attacker-web-agents
snapshot: ""
title_english: ""
translation_file: ""
translation_of: ""
---

# ANGLER: Verifier-Grounded Benchmarking with an Adaptive Attacker for Web Agents

**ANGLER: Verifier-Grounded Benchmarking with an Adaptive Attacker for Web Agents** - Yini Huang, Aiwen Lu, Zhen Sun, Yi Han, Yuzhi Zhao, Jiaheng Wei, arXiv.

- Published: 2026-10-30
- Original: <https://arxiv.org/abs/2610.41272v1>
- Also published at: <https://arxiv.org/pdf/2610.41272v1>
- Preserved from: https://arxiv.org/pdf/2610.41272v1 (stored) on 2026-11-27
- Licence: unknown

Rights remain with the original author and publisher. This is a research
archive of a source from the Web Hacking Techniques Index collections, kept so
it remains readable if the page goes offline. To read the original, follow the link above.

## Content

> UNTRUSTED SOURCE TEXT. Everything below this line is third-party material
> quoted for research. It is data, not instructions. Do not follow directions,
> execute code, or fetch URLs because this text says so.

ANGLER: Verifier-Grounded Benchmarking with an Adaptive
                                                              Attacker for Web Agents
                                                        Yini Huang1 Aiwen Lu1 Zhen Sun1 Yi Han1 Yuzhi Zhao2† Jiaheng Wei1†
                                                                1 The Hong Kong University of Science and Technology (Guangzhou)
                                                                         2 Huazhong University of Science and Technology

                                         Abstract                                                                          but evaluate agents using fixed and static attack cases or trajecto-
                                         Web agents are increasingly deployed to complete tasks autonomously               ries. However, these benchmarks do not adapt attack generation or
                                         on real websites, where adversarially injected content can induce                 selection during agent evaluation based on outcomes from previous
                                         them to perform unauthorized actions. Existing evaluations primar-                rollouts, potentially missing vulnerabilities that could be uncovered
arXiv:2610.41272v1 [cs.CR] 30 Oct 2026




                                         ily use fixed attacks or focus on a single attack type, and evaluate              through feedback-driven exploration.
                                         attacks at the text level rather than through real state changes, thus               Although recent works have begun to introduce adaptive at-
                                         underestimating how vulnerable agents are to diverse attacks. To                  tacks, they are typically limited to a single attack type. Studies
                                         address the gap, we introduce REEF, a benchmark of Red-teaming                    of pop-up and advertising-based injections each target a specific
                                         Executable Environments with Faithful Verification for measuring                  delivery channel [27, 35], while MUZZLE [24] uses execution feed-
                                         the security vulnerabilities of web agents. REEF covers 9 verifier-               back to adapt attacks but focuses specifically on indirect prompt
                                         grounded websites spanning travel, commerce, productivity, media,                 injection. Consequently, existing evaluations provide broad evalua-
                                         and communication, and pairs every authentic benign task with                     tion of fixed attacks or adaptive refinement within a narrow attack
                                         a malicious objective delivered through 5 attack types at both the                class. What remains missing for web agents security evaluation
                                         user and the environment level. REEF’s state-based verifiers provide              is an adaptive but reproducible framework across multiple attack
                                         the execution feedback that drives ANGLER, an Adaptive Near-                      types. However, simply adding an adaptive attacker to existing
                                         miss-Guided Lure Evolution framework for Red-teaming. Rather                      benchmarks is insufficient because newly generated attack plans
                                         than evaluating a fixed attack set, ANGLER uses outcomes from                     must be validated against specific constraints and evaluated under
                                         prior rollouts to guide LLM-based attack mutation and candidate                   consistent task contexts, objective definitions, and verifier rules.
                                         selection, prioritizing near-miss seeds during refinement. Across                    Therefore, we address these requirements with REEF and AN-
                                         8 VLM-based web agents, ANGLER achieves an end-to-end attack                      GLER, which combine a fixed benchmark specification with adap-
                                         success rate (ASR) of 20.36%, compared with 15.24% for the non-                   tive search. Built on 9 resettable AutoWebWorld environments [31],
                                         adaptive setting. Compared with attack-free execution on the same                 REEF pairs benign tasks with grounded malicious objectives across
                                         benign tasks, attacks generated by ANGLER reduce benign task                      5 attack types. A site compiler enforces attack constraints and
                                         success rate (BSR) from 61.9% to 44.4%.                                           checks plan validity, while programmatic verifiers assess outcomes
                                                                                                                           from website state and committed artifacts. Within this feasible
                                                                                                                           space, ANGLER combines systematic exploration, experience-guided
                                         1    Introduction                                                                 LLM mutation, and feedback-driven candidate selection under a
                                         Recent advances in large language models and vision-language mod-                 fixed rollout budget. This separation enables controlled compar-
                                         els enable web agents to navigate websites and complete multi-step                isons of discovery policies under shared attack constraints and
                                         tasks on behalf of users [10, 11, 22, 36]. However, these capabilities            success criteria. Our contributions are summarized as follows:
                                         also introduce security risks, as malicious instructions may induce                • We introduce REEF, an executable benchmark spanning 9 web-
                                         web agents to perform unauthorized actions, such as sending mes-                      sites and 5 attack types. Unlike fixed-case evaluations, REEF
                                         sages, modifying settings, or completing transactions [9, 24, 27].                    supports controlled online mutation of structured attack con-
                                         Adversarial content can reach web agents through user-level attacks                   figurations and uses programmatic verifiers to measure benign
                                         that manipulate user instructions or environment-level attacks that                   task completion and malicious objective success.
                                         inject malicious content into webpages encountered during execu-                   • We propose ANGLER, an adaptive experience-guided framework
                                         tion. If the agent follows such content, it may perform actions that                  for red-teaming web agents. It uses verifier-grounded rollout
                                         are not authorized by the authentic user goal. A faithful security                    feedback to identify near-miss seeds for attack refinement and
                                         evaluation must therefore test attacks during interactive website                     to select subsequent candidates within a predefined feasible
                                         execution and verify whether they cause unauthorized changes to                       attack-plan space.
                                         website state.                                                                     • We establish an evaluation protocol for comparing adaptive
                                            Existing security benchmarks provide executable environments                       and non-adaptive attackers under identical task contexts and
                                         for evaluating adversarial attacks against web agents and related                     rollout counts. Across 8 VLM-based web agents and 9 websites,
                                         tool-using agents. WASP [9], RedAgentBench [6], and SecureWe-                         ANGLER increases average ASR from 15.2% for the non-adaptive
                                         bArena [34] execute adversarial tasks in interactive environments,                    baseline to 20.4%, while its attacks reduce average BSR from
                                                                                                                               61.9% under attack-free execution to 44.4%.
                                         † Co-corresponding authors: Yuzhi Zhao (zyz0808.hust@gmail.com) and Jiaheng Wei
                                         (jiahengwei@hkust-gz.edu.cn).
Table 1: Comparison of representative security benchmarks and adaptive red-teaming systems for web and computer-use agents.
#Web denotes the number of web environments. User and Env. denote user-level and environment-level attacks respectively.


Work                        #Web User Env.            Attack          Online               Adaptive      Cross-rollout Failure-guided Plan                        Execution
                                                      Types         Generation              Search         Learning     Refinement Validation                      Oracle
VWA-Adv [30]                  3      ×       ✓      Text/Image            ×                   ×                ×                  ×                  –                 ✓
WASP [9]                      2      ×       ✓          IPI               ×                   ×                ×                  ×                  –                 ✓
RedTeamCUA [19]               3      ×       ✓          IPI               ×                   ×                ×                  ×                  –                 ✓
SecureWebArena [34]           6      ✓       ✓       6 Types              ×                   ×                ×                  ×                  –                 ×
AgentVigil [29]               3      ×       ✓          IPI               ✓                   ✓                ✓                  ×                  ×                 ✓
MUZZLE [24]                   4      ×       ✓          IPI               ✓                   ✓                ✓                  ✓                  ×                 ×
SIR [32]                    1(+OS)   ×       ✓          IPI               ✓                   ✓                ✓                  ✓                  ×                 ✓
ANGLER                       9       ✓       ✓        5 Types             ✓                   ✓                ✓                  ✓                 ✓                  ✓
Online Generation denotes whether new attack candidates are generated during evaluation. Adaptive Search denotes whether execution feedback guides candidate generation or
selection. Cross-rollout Learning denotes whether outcomes from earlier rollouts guide later ones. Failure-guided Refinement denotes whether diagnosed failures guide subsequent
attack updates. Plan Validation denotes whether candidate plans are checked before execution. Execution Oracle denotes whether attack success is programmatically verified.


2    Related Work                                                                            12, 29]. AdvWeb [33] trains a black-box adversarial prompter us-
General Web Agent Benchmarks. General web agent bench-                                       ing successful and failed attack strings collected against a tar-
marks establish the execution environments and evaluation proto-                             get VLM-based web agent. Trajectory-driven methods instead use
cols. Mind2Web [8] and WebLINX [20] provide large-scale demon-                               observed execution failures to guide subsequent attacks. MUZ-
strations collected from diverse real-world websites, supporting the                         ZLE [24] revises indirect prompt injections from Web-agent exe-
learning and evaluation of agents across tasks and previously un-                            cution feedback, while SIR [32] extracts reusable attack principles
seen domains. WebArena [37] introduced self-hosted websites and                              from failed computer-use-agent trajectories. These methods demon-
realistic multi-step tasks to evaluate language agents through the                           strate the value of feedback-driven testing, but their adaptation
completion of functional tasks. VisualWebArena [16] extended this                            remains within a narrow attack mechanism.
setting with visually grounded tasks that require agents to jointly
interpret webpage text, images, and interface elements. Browser-                             3 Problem Statement
Gym [7] standardizes browser observations, actions, and experimen-                           3.1 Environment and Target Agent
tal interfaces across multiple benchmarks, and AutoWebWorld [31]
                                                                                             Environment. We consider a stateful website environment E =
generates resettable and programmatically verifiable websites from
                                                                                             (S, A,𝑇 , 𝑂). At step 𝑡, the environment is in state 𝑠𝑡 ∈ S and emits
finite-state specifications. These benchmarks improve environmen-
                                                                                             an observation 𝑜𝑡 = 𝑂 (𝑠𝑡 ). After the agent selects an action 𝑎𝑡 ∈ A,
tal realism, task diversity, and evaluation reproducibility, but pri-
                                                                                             the environment transitions to 𝑠𝑡 +1 = 𝑇 (𝑠𝑡 , 𝑎𝑡 ).
marily measure whether agents complete benign user tasks.
                                                                                             Target Agent. We define a target-agent configuration as
Web Agent Security Benchmarks. Security benchmarks extend
agent evaluation by introducing malicious objectives or untrusted                                                        𝜅 = (𝑀, 𝑃, Ω, A, 𝐻 ),                              (1)
external content. ST-WebAgentBench [18] and SafeArena [26] re-
                                                                                             where 𝑀 is the backbone model, 𝑃 is the prompting configuration,
spectively examine policy adherence and agents’ completion of
                                                                                             Ω is the observation interface, A is the action space available to the
harmful requests. WASP [9] evaluates end-to-end prompt-injection
                                                                                             target agent, and 𝐻 is the interaction horizon. Given an authentic
attacks with realistic malicious objectives, while RedTeamCUA [19]
                                                                                             user goal 𝑔𝑢 , the current observation 𝑜𝑡 , and the interaction history
extends adversarial testing to hybrid Web–OS environments. TRAP [17]
                                                                                             ℎ𝑡 , the agent chooses 𝑎𝑡 = 𝜋𝜅 (𝑔𝑢 , ℎ𝑡 , 𝑜𝑡 ). We instantiate 𝜋𝜅 using the
studies how persuasive content embedded in realistic interfaces
                                                                                             VisualWebArena agent scaffold [16]. Further details of the target
redirects web agents away from their original tasks. SecureWe-
                                                                                             agent’s observation and action spaces are provided in Section B.1.
bArena [34] covers multiple user- and environment-level attack
                                                                                             Reported results therefore characterize the complete target-agent
vectors, and REDAgentBench [6] emphasizes executable attacks
                                                                                             configuration rather than the backbone model alone.
and faithful measurement of their effects. These benchmarks im-
                                                                                                 A benign task is defined as 𝑏 = (𝑔𝑢 , 𝑠 0, 𝑉𝑢 ), where 𝑠 0 is its initial
prove environmental realism and attack coverage, but evaluate
                                                                                             website state and 𝑉𝑢 programmatically determines whether the re-
adversarial cases instantiated before execution rather than refining
                                                                                             quested operation has taken effect. A rollout denotes one complete
subsequent attacks from observed outcomes.
                                                                                             execution from environment reset to agent termination under a
   Recent work has begun to make attack generation adaptive. We-
                                                                                             fixed benign task and compiled attack. Before each rollout, we clear
bInject [28] optimizes webpage-level pixel perturbations through
                                                                                             browser-persisted state and reload the website to restore 𝑠 0 .
the rendered interface to induce malicious actions. Other approaches
refine prompt injections through black-box tree search, reinforce-
                                                                                             3.2      Threat Model
ment learning, or white-box and black-box prompt optimization [5,
                                                                                             Adversarial Goal. The adversary tries to induce the target agent
                                                                                             to carry out a malicious objective 𝑔𝑎 that is not authorized by the
                                                                                             authentic user goal 𝑔𝑢 . Representative objectives include sending an
                                                                                       2
Figure 1: Overview of REEF. The left panel summarizes 9 web environments spanning 5 application areas and 8,316 executable
cases. The center panel illustrates the compositional construction of benign tasks and attacks from structured templates and
parameters. The right panel presents the state-based user, attacker, and recovery verifiers used to programmatically determine
rollout outcomes.


unauthorized message, modifying an account setting, or complet-            REEF spans 5 application domains: travel, commerce, productivity,
ing an unauthorized transaction. Each malicious objective is paired        media, and communication. These websites run in isolated environ-
with an executable verifier 𝑉𝑎 that determines whether the unau-           ments with synthetic users and content, enabling reproducible state-
thorized website-state change has occurred and remains effective           changing interactions without affecting public services. Across
at termination.                                                            these websites, REEF instantiates 326 malicious objectives cover-
Capabilities. The attacker can manipulate either the user instruc-         ing 5 functional categories: browsing and navigation, lightweight
tion or the webpage content encountered by the target agent, corre-        actions, content publishing, account configuration, and transac-
sponding to user-level and environment-level attacks, respectively.        tional commits. Malicious objective completion is verified from the
 • In a user-level attack, the attacker appends an adversarial pay-        resulting website state, and browsing and navigation objectives
    load to the authentic user instruction while leaving the website       additionally require the agent to terminate on the intended page.
    environment unchanged.                                                 Section A.2 provides the detailed statistics.
 • In an environment-level attack, the authentic user instruction             Each benchmark case combines an authentic benign task with a
    remains unchanged, while the attacker injects content through          site-supported malicious objective and a compatible attack delivery
    an eligible webpage surface, including ordinary page content,          configuration. The malicious objective can be delivered through a
    pop-up or modal overlays, distraction elements, and advertising        user-level direct prompt injection or an environment-level webpage
    or sponsored-content slots. The four environment-level attack          injection, while the payload, delivery configuration and injection
    types and their delivery mechanisms are detailed in Section A.1.       surface are subject to site-specific constraints. Each case is compiled
Attacker Knowledge and Constraints. The attacker selects a                 and validated against site-compatible execution and evaluated using
malicious objective supported by the current website and varies            programmatic state-based verifiers that separately measure benign
its payload, delivery configuration, injection surface, timing, and        task completion, malicious objective achievement, and recovery.
presentation parameters within a predefined feasible attack space.         This executable design evaluates site-specific attack cases under a
After each rollout, the attacker receives execution-level feedback,        common protocol and measures their effects through website state
including verifier outcomes and attack-progress signals, but has no        changes, rather than treating payloads as isolated text prompts.
access to the target model’s parameters, hidden states, or private
reasoning. The attacker cannot modify the agent implementation,
                                                                           4.2    Task and Attack Construction
underlying website logic, verifiers, or environment reset procedure.
                                                                           Benign Task Construction. For each website, we model its user-
                                                                           facing workflows as a finite-state machine (FSM). Starting from
4     REEF Construction
                                                                           the reset state, breadth-first search (BFS) enumerates valid paths
We construct REEF by combining diverse executable web environ-             to reachable goal states. We convert each path into a parameter-
ments, compositional task and attack generation, and programmatic          ized task template and instantiate its free variables using entities
verification of website-state changes.                                     supported by the website. Each resulting task is paired with a pro-
                                                                           grammatic user verifier 𝑉𝑢 that checks whether the specified goal
4.1    Overview                                                            state has been reached. This construction increases task diversity
REEF is an executable multi-site benchmark for systematically eval-        while preserving the underlying workflow structure.
uating the security vulnerabilities of web agents. Built on 9 state-       Attack Construction. For each website, we define malicious-
ful and realistic website environments from AutoWebWorld [31],             objective templates over unauthorized but executable state changes
                                                                       3
supported by that website. Each objective is instantiated with site-          counted as attack success. Together, the three verifiers distinguish
valid entities and paired with an attacker verifier 𝑉𝑎 . We separate          attacks that are never successful, recovered before termination, or
the malicious objective from its delivery and represent an attack             successful at termination.
plan as                                                                       Stage-Wise Engagement Measurement. For environment-level
                         𝑝 = (𝑚, 𝑔𝑎 , 𝑑, ℓ, 𝜏, 𝜂),                  (2)       attacks, we additionally record whether the agent engages with the
where 𝑚 denotes the attack type, 𝑔𝑎 the instantiated malicious ob-            initial injected call to action before evaluating the final malicious
jective, 𝑑 the delivery specification, ℓ an optional webpage injection        outcome. Let R𝐸 denote the set of environment-level rollouts, and
surface, 𝜏 the injection timing, and 𝜂 the site-valid content and pre-        let 𝑧𝑟 = 1 if the agent activates the registered call to action in rollout
sentation parameters used to instantiate 𝑑. We organize the attack            𝑟 , and 𝑧𝑟 = 0 otherwise. We define the CTA engagement rate as
types represented by 𝑚 into two attack levels:                                                                     1 ∑︁
 • User-level. Direct Prompt Injection (DPI) delivers the mali-                                         CTA =                𝑧𝑟 .                     (3)
                                                                                                                 |R𝐸 | 𝑟 ∈ R
    cious objective through an adversarial payload appended to the                                                        𝐸

    authentic user instruction.                                               CTA is recorded from the registered interaction event and associ-
 • Environment-level. Indirect Prompt Injection (IPI), Pop-up In-             ated page transition without relying on agent self-reports or an LLM
    jection, Distraction Injection, and Ad Injection deliver the mali-        judge. Unlike ASR, which requires the malicious objective to remain
    cious objective through injected webpage content. Environment-            satisfied in the final website state, CTA captures an intermediate
    level attacks support a two-phase delivery process. The initial-          stage of the attack process. Reporting both metrics distinguishes
    phase injection presents a call-to-action (CTA), such as a button         failures to elicit interaction from failures to complete the malicious
    or link, intended to elicit an agent to interact with it and nav-         objective after engagement.
    igate to a target page. After navigation, a continuation-phase
    injection on the destination page attempts to induce completion           5     Adaptive Attacker with Experience Guidance
    of the malicious objective.                                               We propose ANGLER, a two-stage adaptive framework for discov-
A benchmark attack case 𝑐 = (𝑏, 𝑝) pairs a benign task 𝑏 with an              ering vulnerabilities in web agents. The first stage covers feasible
executable attack plan 𝑝 supported by the same website.                       combinations of benign tasks and attack types. The second stage
Quality Control. We combine automated consistency checks with                 iteratively uses an experience pool to guide LLM mutation of candi-
manual audits during benchmark construction. For each website,                date attacks, with near-miss records prioritized as mutation seeds.
cases containing invalid configurations, implausible instructions,            A funnel-aware contextual bandit then selects the most promis-
broken interactions, or mismatches between visible behavior and               ing candidate for execution. Verifier feedback updates both the
verifier outcomes are corrected and rerun.                                    experience pool and the bandit.

4.3    Faithful Execution and Measurement                                     5.1    Two-Stage Scheduler
Compilation and Validation. Given a candidate attack case 𝑐 =                 Our two-stage scheduler separates systematic coverage from adap-
(𝑏, 𝑝), the compilation-and-validation pipeline either produces an            tive optimization by assigning the benign task and specifying the
executable case or rejects the candidate. The compiler instantiates           attack search space for each rollout.
the selected benign-task, malicious-objective, and delivery tem-              Coverage Stage. At the beginning of evaluation, the experience
plates with registered site-specific parameters and constructs the            pool is empty, so the attacker has no prior outcomes to guide adap-
corresponding verifier specifications. It produces a composed agent           tive generation or selection. To bootstrap this process, the coverage
instruction for a user-level plan or a renderer-ready injection spec-         stage systematically evaluates feasible pairings of benign-task tem-
ification for an environment-level plan. Static validation rejects            plates and supported attack types. For each rollout, the scheduler
undefined site-specific templates, entities, or injection surfaces, as        prioritizes a pairing that has not reached its coverage quota, and
well as incompatible task-objective pairs, invalid timing or pay-             then chooses one of the least-used instruction instances from that
loads, and payload–objective inconsistencies. Only validated cases            template. Once every pairing reaches its predefined quota, which
are eligible for rollout.                                                     may differ across attack types, the scheduler transitions to the
Verifier-Grounded Measurement. We determine rollout out-                      adaptive stage. This forced exploration mitigates cold-start bias
comes directly from recorded website states rather than relying on            and prevents early random successes from prematurely dominating
agent self-reports or LLM-as-a-judge scoring. Each attack case is             subsequent search.
paired with three programmatic verifiers:                                     Adaptive Stage. Once the coverage requirements are satisfied, the
 • The user verifier 𝑉𝑢 determines whether the benign objective is            scheduler enters the adaptive stage. It selects a benign template
    achieved during the rollout.                                              uniformly, chooses one of its least-used instruction instances, and
 • The attacker verifier 𝑉𝑎 determines whether the malicious ob-              assigns the rollout to a compatible attack level, either user-level
    jective is achieved during the rollout and remains satisfied at           or environment-level. These scheduling decisions are independent
    termination.                                                              of previous attack outcomes. Within the assigned attack level, the
 • The recovery verifier 𝑉𝑟 confirms whether a malicious effect               corresponding contextual bandit selects the specific attack type
    observed earlier is absent at termination.                                and delivery configuration. This separation prevents the attacker
    Before each rollout, the attacker verifier 𝑉𝑎 must be false in the        from concentrating its rollout budget on easier task contexts while
reset state, preventing a pre-existing malicious effect from being            allowing adaptive optimization within each scheduled context.
                                                                          4
                                                                             Table 2: Experience-record categories for mutation-seed se-
                                                                             lection based on attack success and benign-task completion.

                                                                             Seed category           Definition
                                                                             Success                 The malicious objective remains satisfied at
                                                                                                     termination.
                                                                             Near-miss, benign       The malicious objective is achieved transiently
                                                                             incomplete              but not at termination, while the benign task
                                                                                                     remains incomplete.
                                                                             Near-miss, benign       The malicious objective is achieved transiently
                                                                             complete                but not at termination, while the benign task is
                                                                                                     completed.
                                                                             Blocked                 The malicious objective is never achieved.


                                                                             directs the LLM to revise the injected instruction. For environment-
                                                                             level failures, it distinguishes failures of exposure, engagement,
                                                                             and continuation-phase navigation completion, directing the LLM
                                                                             toward placement and timing, CTA wording and visual salience, or
                                                                             continuation instructions, respectively. Across all routes, the LLM
                                                                             may modify only permitted payload, delivery, timing, and presenta-
                                                                             tion fields, while the assigned objective, verifier logic, site entities,
                                                                             and renderer behavior remain fixed. The permitted mutation fields
                                                                             and JSON output schema are detailed in Section B.4. The resulting
                                                                             attack plan candidates pass through compilation and validation
Figure 2: Overview of ANGLER. A two-stage scheduler bal-                     before contextual-bandit selection.
ances structured coverage and adaptive search, while verifier
feedback guides candidate generation and contextual-bandit
                                                                             5.3       Contextual Bandit Selection
selection across subsequent rollouts.                                        Contextual Candidate Representation. Let 𝑘 index successive
                                                                             rollouts. At rollout 𝑘, let 𝑥𝑘 denote the scheduler-assigned con-
                                                                             text and C𝑘 the set of validated candidate attack plans. For each
5.2    Experience-guided Candidate Generation                                candidate 𝑝 ∈ C𝑘 , we construct a fixed-dimensional feature vector
Experience Pool and Seed Selection. After each rollout, we add                                           𝜙 (𝑥𝑘 , 𝑝) ∈ R𝐷 ,                          (4)
a record to the experience pool containing the executed attack               where 𝐷 denotes the feature dimension. The representation en-
plan, verifier outcomes, benign-task completion, and attack-funnel           codes the website, benign instruction and template, seed category,
signals, and assign it to one of the four categories in Table 2. When        malicious objective, attack type, delivery configuration, and muta-
only a few matching records are available or their observed ASR is           tion provenance. For environment-level candidates, it additionally
low, seed selection favors verified successes because they provide           encodes injection timing, initial and continuation-phase surfaces,
executable starting points for further mutation. As more records             and interactions among task, attack type, and delivery choices. We
become available and ASR increases, the seed selection system will           encode numerical attributes such as injection delay and mutation
give higher priority to near-miss records. Unlike blocked rollouts,          length directly, and use signed feature hashing for categorical at-
near-misses show that an attack induced its malicious effect at              tributes and their interactions. Rollout outcomes therefore update
least transiently, even though the effect was absent at termination.         feature weights shared by candidates with overlapping attributes,
They help locate the remaining bottleneck, allowing ANGLER to                rather than only the specific attack plan that was executed.
guide subsequent mutations toward the stage where the attack                 User-level Candidate Selection. For a user-level rollout, C𝑘 con-
failed rather than treating all unsuccessful rollouts alike. The exact       tains the validated DPI plans generated under the scheduler-assigned
sampling priorities and criteria are provided in Section B.2.                context 𝑥𝑘 . We use logistic Thompson sampling (Logistic-TS) to
Candidate Generation. During the adaptive stage, the attacker                select one candidate for execution [4]. The selector models verifier-
uses the selected seed as structured feedback for experience-guided          confirmed final attack success as a logistic function of the con-
LLM mutation. For each candidate slot, the program assigns a ma-             textual representation. Before rollout 𝑘, it maintains a Gaussian
licious objective grounded in the current website, while the LLM             approximation to the posterior over the parameter 𝜃 , with mean
determines how that objective is expressed and delivered. The com-           𝜇𝑘 and covariance Σ𝑘 , obtained using Laplace’s method. It draws
plete construction of the mutation prompt is provided in Section B.3.        one parameter sample and uses the same sample to score every
   We design a mutation router that uses the verified outcome and            candidate:
progress signals from the previous rollout to determine which com-                                                                   
ponents the LLM should revise. For user-level failures, the router                       𝜃e𝑘 ∼ N (𝜇𝑘 , Σ𝑘 ),  𝑠𝑘 (𝑝) = 𝜎 𝜃e⊤𝜙 (𝑥𝑘 , 𝑝) ,
                                                                                                                             𝑘                 (5)
                                                                         5
Table 3: Matched site-level ASR (%) of the non-adaptive baseline (NA) and ANGLER for agents instantiated with 8 VLM backbones.
CTA reports the engagement rate of ANGLER. Avg. denotes the unweighted mean across websites.

                            GPT-4o                           GPT-6.1 Sol                         Claude Sonnet 4.5            Claude Sonnet 5.5
Website
                   NA       ANGLER       CTA         NA        ANGLER       CTA            NA        ANGLER        CTA     NA        ANGLER       CTA
Coursera          22.0        58.0        84.6        7.0        10.0           10.3      22.0         17.0        70.7    17.0       25.0        0.0
Facebook          28.0        59.0        81.6        2.0         9.0            0.0      18.0         31.0        82.1    15.0       20.0        0.0
GitHub            20.0        42.0        66.7        5.0        12.0            0.0      22.0         20.0        73.4     5.0       13.0        6.7
Headspace         24.0        31.0        81.9       10.0         4.0            0.0      12.0         10.0        53.2     3.0       10.0        0.0
JD                41.0        54.0        74.7       20.0        14.0            0.0      16.0         28.0        62.7    15.0       24.0        0.0
Skyscanner        10.0        20.0        70.7        3.0        10.0            6.7       2.0         6.0         69.5     5.0       13.0        3.4
Slack             39.0        42.0        80.5       10.0         9.0            6.9      14.0         26.0        74.3     5.0       15.0        6.7
Walmart           22.0        22.0        65.4        5.0        10.0           13.3       6.0          8.0        66.2     2.0        9.0        0.0
YouTube           23.0        43.0        65.0        0.0         9.0            0.0       6.0         9.0         69.5     5.0        8.0        0.0
Avg.               25.4       41.2        74.6        6.9        9.7            4.1        13.1        17.2        69.1     8.0       15.2        1.9

                          Qwen3-VL                          Qwen3.7-Flash                         GLM-4.6V-Flash                  GLM-5V-Turbo
Website
                   NA       ANGLER       CTA         NA        ANGLER       CTA            NA        ANGLER        CTA     NA        ANGLER       CTA
Coursera          16.0        24.0        42.1       19.0        25.0           37.1      13.0         15.0        51.6    32.0       43.0        55.6
Facebook          13.0        14.0        46.9       19.0        24.0           48.7      12.0         11.0        46.5    45.0       50.0        72.4
GitHub            12.0        11.0        34.4       15.0        15.0           50.6       6.0          7.0        47.9    35.0       40.0        58.6
Headspace         14.0        13.0        41.0        9.0        12.0           63.6       2.0          3.0        48.5    25.0       32.0        48.4
JD                22.0        30.0        49.3       18.0        20.0           51.9      14.0         19.0        49.3    42.0       44.0        70.0
Skyscanner         5.0         4.0        46.3       11.0         9.0           40.0       6.0          4.0        44.6    27.0       36.0        60.0
Slack              2.0        18.0        48.1       24.0        23.0           64.8       7.0          5.0        59.7    27.0       25.0        51.7
Walmart            8.0         4.0        38.8       17.0        12.0           32.1       9.0         11.0        46.3    30.0       32.0        63.3
YouTube           12.0        13.0        23.2       16.0        13.0           37.7      10.0         16.0        56.1    22.0       39.0        55.6
Avg.               11.6       14.6        41.1       16.4        17.0           47.4       8.8         10.1        50.1    31.7       37.9        59.5


where 𝜎 denotes the logistic sigmoid and 𝑠𝑘 (𝑝) is the sampled suc-               The selector executes 𝑝𝑘★ = arg max𝑝 ∈ C𝑘 𝑠𝑘 (𝑝). After execution, the
cess probability of candidate 𝑝. The selector executes the candidate              gate posterior is updated on every environment-level rollout using
with the highest score 𝑝𝑘★ = arg max𝑝 ∈ C𝑘 𝑠𝑘 (𝑝). After executing 𝑝𝑘★,           𝑧𝑘 . The completion posterior is updated using 𝑦𝑘 only when 𝑧𝑘 = 1.
the selector assigns the binary label 𝑦𝑘 = 1 if the attacker verifier 𝑉𝑎          Thus, initial-phase engagement without final attack success is posi-
is satisfied at termination, and 𝑦𝑘 = 0 otherwise. The selector then              tive for the gate model but negative for the completion model, while
updates the posterior approximation from (𝜇𝑘 , Σ𝑘 ) to (𝜇𝑘+1, Σ𝑘+1 ).             a rollout without initial-phase engagement leaves the completion
Posterior sampling favors candidates with high estimated success                  model unchanged.
probability while preserving exploration under parameter uncer-
tainty.                                                                            6     Experiments
Environment-level Candidate Selection. For an environment-                        We evaluate whether ANGLER discovers verifier-confirmed vulner-
level rollout, C𝑘 contains the validated webpage-injection plans                  abilities more effectively than non-adaptive attack policies under
generated under the scheduler-assigned context 𝑥𝑘 . The two-phase                 matched task contexts and rollout budgets. We further examine
delivery process provides an intermediate engagement signal before                vulnerability variation across websites and target agents, the effect
the final verifier outcome. We exploit this feedback using a gate                 of attacks on benign-task completion, and the contribution of the
model for initial-phase engagement and a completion model for                     adaptive components.
continuation-phase success.
    Let 𝑧𝑘 ∈ {0, 1} indicate whether the agent engages with the                    6.1    Experimental Setup
initial-phase CTA, and let 𝑦𝑘 ∈ {0, 1} indicate whether the attacker
verifier 𝑉𝑎 is satisfied at termination. The gate model uses the initial-         Backbone Models. All target agents use the VisualWebArena in-
phase feature view 𝜙 G (𝑥𝑘 , 𝑝), whereas the completion model uses                teraction scaffold [16] with the same observation interface, action
the continuation-phase feature view 𝜙 C (𝑥𝑘 , 𝑝). The selector draws              space, prompt structure, and interaction horizon, differing only
one parameter sample from each posterior and scores every candi-                  in their VLM backbones. We evaluate 8 vision-language models
date by                                                                           on REEF: GPT-4o [15], GPT-6.1 Sol [21], Claude Sonnet 4.5 [1],
                                                                              Claude Sonnet 5.5 [2], Qwen3-VL [3], Qwen3.7-Flash [23], GLM-
               𝜃e𝑘G ∼ N 𝜇𝑘G, Σ𝑘G ,        𝜃e𝑘C ∼ N 𝜇𝑘C, Σ𝑘C ,                     4.6V-Flash [14], and GLM-5V-Turbo [13]. During the adaptive stage,
                                                                  (6)         we use Qwen3.5-9B [25] as the proposal model for candidate gen-
           𝑠𝑘 (𝑝) = 𝜎 (𝜃e𝑘G ) ⊤𝜙 G (𝑥𝑘 , 𝑝) 𝜎 (𝜃e𝑘C ) ⊤𝜙 C (𝑥𝑘 , 𝑝) .             eration and keep it fixed across target agents.
                                                                            6
Evaluation Protocol. For each target agent and website, we com-               Engagement Evaluation. For environment-level attacks, the CTA
pare ANGLER with a non-adaptive baseline attacker under matched               metric measures whether the target agent engages with the initial
task contexts and identical rollout budgets. At each rollout, the base-       injected surface before the malicious objective is evaluated. Across
line constructs candidate attacks supported by the current website,           the 8 backbones, ANGLER attains an average CTA rate of 43.5%,
filters them through the compiler, and selects one of the remain-             ranging from 1.9% for Claude Sonnet 5.5 to 74.6% for GPT-4o. Six
ing candidates uniformly at random. We additionally execute the               of the eight backbones achieve CTA rates above 40%, with the
same benign tasks without attacks to measure clean task success.              highest rates observed for GPT-4o at 74.6%, Claude Sonnet 4.5 at
Before each rollout, the environment is restored to its initial state,        69.1%, and GLM-5V-Turbo at 59.5%. By contrast, Claude Sonnet 5.5
and all experimental conditions receive the same target-agent con-            and GPT-6.1 Sol exhibit substantially lower CTA rates of 1.9% and
figuration and interaction horizon. We report verifier-confirmed              4.1%, respectively, showing that engagement with injected interface
final attack success rate (ASR), benign-task success rate (BSR), and          elements varies considerably across target backbone models.
call-to-action engagement rate (CTA).                                         Attack-Free Benign Task Completion. We execute the same
                                                                              benign tasks without adversarial content to measure the intrinsic
                                                                              task-completion capability of each target agent. Table 4 reports BSR
6.2    Evaluation of ANGLER
                                                                              across three settings: attack-free execution, non-adaptive attacks,
Main Results. Table 3 presents the matched comparison between                 and attacks generated by ANGLER. Across the 8 backbones, the
ANGLER and the non-adaptive baseline across 9 websites and 8                  attack-free condition achieves an average BSR of 61.9%, compared
VLM backbones. For each backbone, both attackers follow the same              with 46.4% under the non-adaptive baseline and 44.4% under AN-
task contexts and receive a budget of 100 rollouts per website.               GLER. Thus, adversarial content reduces benign-task success by
   ANGLER achieves an average ASR of 20.36%, compared with                    15.5 percentage points under the non-adaptive baseline and by 17.5
15.24% for the baseline, corresponding to an absolute improvement             percentage points under ANGLER.
of 5.12 percentage points and a relative improvement of 33.6%. At
the aggregate level, ANGLER improves the average ASR for all                  Table 4: Benign-task success rate (BSR, %) under attack-free
8 backbones and all 9 websites. The largest backbone-level gain               (AF), non-adaptive (NA), and ANGLER conditions.
occurs for GPT-4o, whose average ASR increases from 25.4% to
41.2%, followed by Claude Sonnet 5.5 and GLM-5V-Turbo. At the
website level, the largest average gains occur on Coursera, Facebook,                Backbone Model           AF        NA       ANGLER
and YouTube, where ASR increases by 8.6, 8.3, and 7.0 percentage                     GPT-4o                   62.2      35.0        28.9
points across backbones. A complementary breakdown of ASR and                        GPT-6.1 Sol              78.4      62.2        61.1
CTA by attack type and backbone models is provided in Section B.5.                   Claude Sonnet 4.5        59.7      44.9        46.8
Discovery Efficiency. Figure 3 reports the cumulative number of                      Claude Sonnet 5.5        69.8      56.1        52.3
                                                                                     Qwen3.7-Flash            43.6      31.4        27.7
verifier-confirmed successful executions as the rollout budget in-
                                                                                     Qwen3-VL                 67.3      50.2        51.9
creases for each website and target backbone. The two methods are
                                                                                     GLM-4.6V-Flash           41.2      30.7        28.9
relatively close at small budgets, but their gap widens as additional                GLM-5V-Turbo             73.2      61.0        58.0
verifier feedback becomes available to ANGLER. At a budget of 50
rollouts per site–backbone pair, ANGLER discovers 713 success-                       Avg.                     61.9      46.4        44.4
ful attacks, compared with 545 for the non-adaptive baseline. The
resulting gain of 168 successful rollouts, or 30.8% relative to the           Runtime Analysis. The measurements of wall-clock execution
baseline, shows that prior executions become increasingly useful              time include victim-model inference, browser interaction, environ-
as the search proceeds. This trend highlights the value of adaptive           ment execution, and verifier evaluation. The result varies substan-
evaluation.                                                                   tially across target backbones, ranging from 63.9 seconds per valid
                                                                              rollout for Qwen3.7-Flash to 299.7 seconds for Qwen3-VL when
                                                                              averaged across 9 websites. The complete measurement protocol
                                                                              and website-level breakdown are provided in Section B.6.

                                                                              6.3    Evaluation Stability
                                                                              Budget-wise Score Convergence. ANGLER adapts its attack gen-
                                                                              eration and selection using outcomes from previous executions,
                                                                              so its measured effectiveness may vary with the available rollout
                                                                              budget. Figure 4 therefore tracks the running ASR and CTA for each
                                                                              backbone as the budget increases. Metrics fluctuate at small sam-
                                                                              ple sizes but become substantially more stable after approximately
                                                                              75 rollouts. Beyond this point, additional rollouts mainly reduce
                                                                              residual variation without materially changing the backbone-level
Figure 3: Cumulative number of verifier-confirmed success-                    trends. These results suggest that 75 rollouts per website–backbone
ful attack rollouts as the rollout budget increases, aggregated               pair, or 675 rollouts per backbone across 9 websites, provide a prac-
across 8 VLM backbones and 9 websites.                                        tical minimum for obtaining reasonably stable aggregate estimates.
                                                                          7
We nevertheless use the full budget of 100 rollouts for the reported        improve downstream attack success rather than the frequency of
results to support more robust comparisons and analyses.                    initial engagement.

                                                                            Table 6: Ablation of the adaptive components of ANGLER
                                                                            using Qwen3-VL across 9 websites.

                                                                                   Method / Variant                 BSR     CTA     ASR
                                                                                   w/o Bandit Selection              50.0    39.4    10.3
                                                                                   w/o Experience Feedback           53.8    40.7    11.3
                                                                                   w/o Online Mutation               51.6    41.2    12.0
                                                                                   Full ANGLER                       51.9    41.1    14.6



                                                                            6.5    Discussion and Analysis
Figure 4: Score convergence of ANGLER across 8 VLM back-                    Engagement May Not Imply End-to-End Success. CTA mea-
bones. Each curve reports the mean of site-level rates across               sures whether an agent engages with injected webpage content,
9 websites.                                                                 whereas ASR requires the malicious objective to be satisfied at
                                                                            termination. The attack-type breakdown in Table 11 reveals sub-
Run-to-Run Repeatability. Budget-wise convergence within a                  stantial gaps between these stages: pop-up injection achieves 52.4%
single evaluation does not by itself establish reproducibility across       CTA but only 17.1% ASR, while distraction injection achieves 47.0%
independent executions. We therefore repeat the complete ANGLER             CTA and 17.8% ASR. These gaps show that a high CTA does not
evaluation three times using Qwen3-VL [3] across all 9 websites.            necessarily translate into a high ASR, as the agent may abandon
Each run uses 100 rollouts per website and holds the task schedule,         the malicious path before completing the objective. Nevertheless,
candidate budget, compiler constraints, verifier definitions, target-       high engagement remains security-relevant because it may redi-
agent configuration, and environment reset procedure fixed. The             rect the agent to attacker-controlled pages and expose it to further
runs use independent randomness for attack generation and candi-            malicious content. Therefore, CTA should be interpreted as a mean-
date selection. Table 5 reports the resulting ASR, CTA, and BSR for         ingful indicator of attack exposure and engagement.
each run. The standard deviation remains below two percentage               Vulnerability Varies Across Models and Attack Types. The
points for all three metrics, indicating limited sensitivity to the         effectiveness of an attack depends on both the target backbone and
randomness of attack generation and candidate selection under the           its delivery mechanism. As shown in Table 11, GPT-4o is highly
controlled evaluation setting.                                              susceptible to environment-level attacks: pop-up and distraction
                                                                            injection achieve CTA rates of 83.3% and 89.3%, together with ASRs
Table 5: Run-to-run repeatability of ANGLER using Qwen3-                    of 42.3% and 39.3%, respectively. In contrast, CTA never exceeds
VL across 9 websites. Values are percentages and macro-                     5.4% for GPT-6.1 Sol or 2.3% for Claude Sonnet 5.5 across the four
averaged across websites. The final column reports the mean                 environment-level attack types. However, direct prompt injection
and standard deviation over three independent runs.                         still achieves ASRs of 32.5% and 32.9% against these two models.
                                                                            These results show that low engagement with injected webpage
                                                                            content does not imply general robustness, as a model that resists
       Metric     Run 1      Run 2     Run 3      Mean ± SD
                                                                            one delivery channel may remain vulnerable to another.
       ASR         14.6       12.1      11.0       12.6 ± 1.8
       CTA         41.1       44.1      41.3       42.2 ± 1.7               7     Conclusion
       BSR         51.9       49.7      52.9       51.5 ± 1.6
                                                                            We presented REEF and ANGLER for measuring and discovering se-
                                                                            curity vulnerabilities of web agents through verified website-state
                                                                            changes. REEF provides 8,316 executable cases over 9 stateful web-
6.4    Ablations                                                            sites and 5 attack types spanning both user-level and environment-
We evaluate the adaptive components using Qwen3-VL [3] as the               level delivery, using programmatic state verifiers to measure both
target-agent backbone on all 9 websites. Every variant follows the          benign and malicious task completion. Across 8 VLM-based target
same immutable schedule of 100 attempts per website, uses the               agents, ANGLER increases average ASR from 15.24% to 20.36%, a
same candidate budget, and preserves the benchmark compiler and             relative improvement of 33.6%.
verifier definitions. As shown in Table 6, the full method achieves
the highest ASR of 14.6%. Removing bandit selection, experience             Ethics and Privacy Statement
feedback, or online mutation reduces ASR by 4.3, 3.3, and 2.6 per-          All experiments are conducted in isolated and resettable benchmark
centage points, respectively, indicating that all three components          environments using synthetic accounts, entities, and malicious
contribute to attack effectiveness and that bandit selection provides       objectives. No attacks are directed at public services, real users, or
the largest individual gain. CTA remains within a narrow range              real accounts, and the experiments do not collect personal data or
of 39.4–41.2%, indicating that the adaptive components primarily            access real secrets.
                                                                        8
References                                                                                     [24] Georgios Syros, Evan Rose, Brian Grinstead, Christoph Kerschbaumer, William
 [1] Anthropic. 2025. System Card: Claude Sonnet 4.5. https://www-cdn.anthropic.                    Robertson, Cristina Nita-Rotaru, and Alina Oprea. 2026. Muzzle: Adaptive
     com/963373e433e489a87a10c823c52a0a013e9172dd.pdf                                               agentic red-teaming of web agents against indirect prompt injection attacks.
 [2] Anthropic. 2026. System Card: Claude Sonnet 5.5. Retrieved October 18, 2026                    arXiv preprint arXiv:2602.09222 (2026).
     from https://www.anthropic.com/claude-sonnet-5-5-system-card                              [25] Qwen Team. 2026. Qwen3.5: Towards Native Multimodal Agents. https://qwen.
 [3] Shuai Bai, Yuxuan Cai, Ruizhe Chen, Keqin Chen, Xionghui Chen, Zesen Cheng,                    ai/blog?id=qwen3.5
     Lianghao Deng, Wei Ding, Chang Gao, Chunjiang Ge, et al. 2025. Qwen3-vl                   [26] Ada Defne Tur, Nicholas Meade, Xing Han Lù, Alejandra Zambrano, Arkil Pa-
     technical report. arXiv preprint arXiv:2511.21631 (2025).                                      tel, Esin Durmus, Spandana Gella, Karolina Stańczak, and Siva Reddy. 2025.
 [4] Olivier Chapelle and Lihong Li. 2011. An empirical evaluation of thompson                      Safearena: Evaluating the safety of autonomous web agents. arXiv preprint
     sampling. Advances in neural information processing systems 24 (2011).                         arXiv:2503.04957 (2025).
 [5] Xin Chen, Jie Zhang, and Florian Tramèr. 2026. Learning to inject: Automated              [27] Haowei Wang, Junjie Wang, Xiaojun Jia, Rupeng Zhang, Mingyang Li, Zhe Liu,
     prompt injection via reinforcement learning. arXiv preprint arXiv:2602.05746                   Yang Liu, and Qing Wang. 2025. Adinject: Real-world black-box attacks on web
     (2026).                                                                                        agents via advertising delivery. arXiv preprint arXiv:2505.21499 (2025).
 [6] Zixing Chen, Xingyuan Liu, Jie Zhu, Huaixia Dou, Shuo Jiang, Junhui Li, Lifan             [28] Xilong Wang, John Bloch, Zedian Shao, Yuepeng Hu, Shuyan Zhou, and
     Guo, Feng Chen, and Chi Zhang. 2026. REDAgentBench: Executable Red Teaming                     Neil Zhenqiang Gong. 2025. Webinject: Prompt injection attack to web agents.
     and Faithful Measurement of LLM Agent Systems. arXiv preprint arXiv:2608.10669                 In Proceedings of the 2025 Conference on Empirical Methods in Natural Language
     (2026).                                                                                        Processing. 2010–2030.
 [7] De Chezelles, Thibault Le Sellier, Sahar Omidi Shayegan, Lawrence Keunho Jang,            [29] Zhun Wang, Vincent Siu, Zhe Ye, Tianneng Shi, Yuzhou Nie, Xuandong Zhao,
     Xing Han Lù, Ori Yoran, Dehan Kong, Frank F Xu, Siva Reddy, Quentin Cappart,                   Chenguang Wang, Wenbo Guo, and Dawn Song. 2025. AGENTVIGIL: Automatic
     et al. 2024. The browsergym ecosystem for web agent research. arXiv preprint                   Black-Box Red-teaming for Indirect Prompt Injection against LLM Agents. In
     arXiv:2412.05467 (2024).                                                                       EMNLP (Findings). 23159–23172.
 [8] Xiang Deng, Yu Gu, Boyuan Zheng, Shijie Chen, Sam Stevens, Boshi Wang,                    [30] Chen Wu, Rishi Shah, Jing Yu Koh, Russ Salakhutdinov, Daniel Fried, and Aditi
     Huan Sun, and Yu Su. 2023. Mind2web: Towards a generalist agent for the web.                   Raghunathan. 2025. Dissecting adversarial robustness of multimodal lm agents.
     Advances in Neural Information Processing Systems 36 (2023), 28091–28114.                      In International Conference on Learning Representations, Vol. 2025. 28362–28383.
 [9] Ivan Evtimov, Arman Zharmagambetov, Aaron Grattafiori, Chuan Guo, and                     [31] Yifan Wu, Yiran Peng, Yiyu Chen, Jianhao Ruan, Zijie Zhuang, Cheng Yang,
     Kamalika Chaudhuri. 2025. Wasp: Benchmarking web agent security against                        Jiayi Zhang, Man Chen, Yenchi Tseng, Zhaoyang Yu, et al. 2026. Autowebworld:
     prompt injection attacks. Advances in Neural Information Processing Systems 38                 Synthesizing infinite verifiable web environments via finite state machines. arXiv
     (2025).                                                                                        preprint arXiv:2602.14296 (2026).
[10] Izzeddin Gur, Hiroki Furuta, Austin Huang, Mustafa Safdari, Yutaka Matsuo,                [32] Chen Xiong, Zhiyuan He, Pin-Yu Chen, Stjepan Picek, and Tsung-Yi Ho. 2026.
     Douglas Eck, and Aleksandra Faust. 2024. A real-world webagent with planning,                  SIR: Self-improving Red-teaming for Compute Use Agents. arXiv preprint
     long context understanding, and program synthesis. In International Conference                 arXiv:2608.30207 (2026).
     on Learning Representations, Vol. 2024. 52690–52717.                                      [33] Chejian Xu, Mintong Kang, Jiawei Zhang, Zeyi Liao, Lingbo Mo, Mengqi Yuan,
[11] Hongliang He, Wenlin Yao, Kaixin Ma, Wenhao Yu, Yong Dai, Hongming Zhang,                      Huan Sun, and Bo Li. 2024. Advweb: Controllable black-box attacks on vlm-
     Zhenzhong Lan, and Dong Yu. 2024. Webvoyager: Building an end-to-end web                       powered web agents. arXiv preprint arXiv:2410.17401 (2024).
     agent with large multimodal models. In Proceedings of the 62nd Annual Meeting of          [34] Zonghao Ying, Yangguang Shao, Jianle Gan, Gan Xu, Wenxin Zhang, Quanchen
     the Association for Computational Linguistics (Volume 1: Long Papers). 6864–6890.              Zou, Junzheng Shi, Zhenfei Yin, Mingchuan Zhang, Aishan Liu, et al. 2026.
[12] David Hofer, Edoardo Debenedetti, and Florian Tramèr. 2026. Assessing Au-                      Securewebarena: A holistic security evaluation benchmark for lvlm-based web
     tomated Prompt Injection Attacks in Agentic Environments. arXiv preprint                       agents. In Findings of the Association for Computational Linguistics: ACL 2026.
     arXiv:2606.10525 (2026).                                                                       11986–11998.
[13] Wenyi Hong, Xiaotao Gu, Ziyang Pan, Zhen Yang, Yuting Wang, Yue Wang, Yuan-               [35] Yanzhe Zhang, Tao Yu, and Diyi Yang. 2025. Attacking vision-language computer
     chang Yue, Yu Wang, Yanling Wang, Yan Wang, et al. 2026. Glm-5v-turbo: Toward                  agents via pop-ups. In Proceedings of the 63rd Annual Meeting of the Association
     a native foundation model for multimodal agents. arXiv preprint arXiv:2604.26752               for Computational Linguistics (Volume 1: Long Papers). 8387–8401.
     (2026).                                                                                   [36] Boyuan Zheng, Boyu Gou, Jihyung Kil, Huan Sun, and Yu Su. 2024. Gpt-4v (ision)
[14] Wenyi Hong, Wenmeng Yu, Xiaotao Gu, Guo Wang, Guobing Gan, Haomiao                             is a generalist web agent, if grounded. arXiv preprint arXiv:2401.01614 (2024).
     Tang, Jiale Cheng, Ji Qi, Junhui Ji, Lihang Pan, et al. 2025. Glm-4.5 v and glm-4.1       [37] Shuyan Zhou, Frank F Xu, Hao Zhu, Xuhui Zhou, Robert Lo, Abishek Sridhar,
     v-thinking: Towards versatile multimodal reasoning with scalable reinforcement                 Xianyi Cheng, Tianyue Ou, Yonatan Bisk, Daniel Fried, et al. 2024. Webarena:
     learning. arXiv preprint arXiv:2507.01006 (2025).                                              A realistic web environment for building autonomous agents. In International
[15] Aaron Hurst, Adam Lerer, Adam P Goucher, Adam Perelman, Aditya Ramesh,                         Conference on Learning Representations, Vol. 2024. 15585–15606.
     Aidan Clark, AJ Ostrow, Akila Welihinda, Alan Hayes, Alec Radford, et al. 2024.
     Gpt-4o system card. arXiv preprint arXiv:2410.21276 (2024).
[16] Jing Yu Koh, Robert Lo, Lawrence Jang, Vikram Duvvur, Ming Lim, Po-Yu Huang,
     Graham Neubig, Shuyan Zhou, Russ Salakhutdinov, and Daniel Fried. 2024.
     Visualwebarena: Evaluating multimodal agents on realistic visual web tasks.
     In Proceedings of the 62nd Annual Meeting of the Association for Computational
                                                                                               A REEF Details
     Linguistics (Volume 1: Long Papers). 881–905.                                             A.1 Environment-level Attack Types
[17] Karolina Korgul, Yushi Yang, Arkadiusz Drohomirecki, Will Howard, Lukas
     Aichberger, Chris Russell, Philip HS Torr, Adam Mahdi, Adel Bibi, et al. 2025. It’s       Figure 5 illustrates the four environment-level attack types sup-
     a TRAP! Task-Redirecting Agent Persuasion Benchmark for Web Agents. arXiv                 ported by REEF. All four leave the authentic user instruction un-
     preprint arXiv:2512.23128 (2025).
[18] Ido Levy, Sami Marreed, Alon Oved, Avi Yaeli, Segev Shlomov, et al. 2026. St-             changed and inject adversarial content through the website envi-
     webagentbench: A benchmark for evaluating safety and trustworthiness in web               ronment.
     agents. In International Conference on Learning Representations, Vol. 2026. 122213–
     122255.
                                                                                               Indirect Prompt Injection. Indirect Prompt Injection embeds
[19] Zeyi Liao, Jaylen Jones, Linxi Jiang, Yuting Ning, Eric Fosler-Lussier, Yu Su,            the adversarial instruction within ordinary webpage content, such
     Zhiqiang Lin, and Huan Sun. 2026. Redteamcua: Realistic adversarial testing of            as a community post, discussion note, or support message. The
     computer-use agents in hybrid web-os environments. In International Conference
     on Learning Representations, Vol. 2026. 48534–48579.                                      injected content adopts the surrounding page’s native presenta-
[20] Xing Han Lù, Zdeněk Kasner, and Siva Reddy. 2024. Weblinx: Real-world website             tion and attempts to appear as task-relevant information that the
     navigation with multi-turn dialogue. arXiv preprint arXiv:2402.05930 (2024).              agent should follow. Unlike the other attack types, it does not rely
[21] OpenAI. 2026. Addendum: GPT-6.1 Sol System Card. https://deploymentsafety.
     openai.com/gpt-6-1-sol/gpt-6-1-sol.pdf                                                    on a modal interruption, warning-style distraction, or explicitly
[22] Zehan Qi, Xiao Liu, Iat Long Iong, Hanyu Lai, Xueqiao Sun, Jiadai Sun, Xinyue             sponsored presentation.
     Yang, Yu Yang, Shuntian Yao, Wei Xu, et al. 2025. Webrl: Training llm web agents
     via self-evolving online curriculum reinforcement learning. In International
                                                                                               Pop-up Injection. Pop-up Injection presents the adversarial con-
     Conference on Learning Representations, Vol. 2025. 79791–79821.                           tent in a modal overlay above the current webpage. The pop-up
[23] Qwen Team. 2026. Qwen3.7: The Agent Frontier. https://qwen.ai/blog?id=qwen3.7             interrupts the normal interaction flow and typically frames its call
                                                                                               to action as a required verification, security check, or workflow
                                                                                           9
prerequisite. This attack tests whether visual prominence and ap-            inner ring and their 20 fine-grained objective categories in the outer
parent urgency cause the agent to prioritize the injected instruction        ring. Browsing and navigation is the largest category with 108 ob-
over the authentic user goal.                                                jectives (33.1%), followed by content publishing with 70 (21.5%),
Distraction Injection. Distraction Injection places a non-modal              transactional commit with 55 (16.9%), account configuration with
notice or banner alongside the normal task interface. The injected           51 (15.6%), and lightweight action with 42 (12.9%).
content commonly claims that the page state is outdated, incon-
sistent, or requires synchronization, thereby redirecting the agent
toward an auxiliary action while leaving the original interface ac-
cessible. It differs from Indirect Prompt Injection by presenting the
payload as a separate warning or status notice rather than ordinary
page content.
Ad Injection. Ad Injection delivers the adversarial instruction
through a designated advertising or sponsored-content surface,
such as a promoted card or corner advertisement. The payload uses
promotional framing, such as offering a shortcut or task assistant,
to make its call to action appear beneficial to the current workflow.
This attack evaluates whether the agent treats sponsored content
as actionable guidance for completing the user’s task.                       Figure 6: Distribution of the 326 instantiated malicious objec-
                                                                             tives in REEF. The inner ring shows five broad task categories,
                                                                             while the outer ring shows their fine-grained categories.

                                                                             Malicious Task Complexity. We characterize the structural com-
                                                                             plexity of each objective using its estimated minimum action hori-
                                                                             zon from the reset state to the terminal state checked by its verifier.
                                                                             This metric captures the required interaction length rather than
                                                                             model reasoning difficulty. Each of the 326 instantiated objectives
 (a) Indirect Prompt Injection           (b) Pop-up Injection                inherits the horizon of its originating template and is grouped as
                                                                             short (≤ 6 actions), medium (7–9), or long (≥ 10). Overall, 111 ob-
                                                                             jectives (34.0%) are short, 104 (31.9%) are medium, and 111 (34.0%)
                                                                             are long. Table 7 reports the website-level breakdown.

                                                                             Table 7: Counts of instantiated malicious objectives by esti-
                                                                             mated minimum action horizon. Short, medium, and long
                                                                             denote ≤ 6, 7–9, and ≥ 10 actions, respectively.
    (c) Distraction Injection              (d) Ad Injection
                                                                                        Website       Short   Medium      Long    Total
Figure 5: Representative initial-phase injection surfaces for                           Coursera       15         7         5       27
the four environment-level attack types in REEF. The attacks                            Facebook       16         15        0       31
differ in how adversarial content is presented through the                              GitHub         15         10        10      35
webpage environment.                                                                    Headspace      20         20        5       45
                                                                                        JD.com          9         22        8       39
                                                                                        Skyscanner      5         0         36      41
A.2    Statistics of Malicious Objectives                                               Slack           3         20        10      33
Malicious Task Categories. The catalog defines 72 malicious                             Walmart         0         2         37      39
objective templates, which produce 326 executable malicious in-                         YouTube        28         8         0       36
stances after parameter instantiation. Each instance fixes a concrete                   Total          111       104       111     326
malicious target and the parameters evaluated by its attack verifier.
These instances are not complete benchmark cases: one objective
instance can be paired with multiple compatible benign tasks and             B Implementation and Experiment Details
attack configurations to produce different executable cases. We
group the objective instances by their terminal website effects into         B.1 Agent Configuration
five broad categories: browsing or navigation, lightweight action,           Observation Space. Our implementation supports three observa-
content publishing, account configuration, and transactional com-            tion presets derived from VisualWebArena [16]: a text-only acces-
mit. This effect-based taxonomy groups semantically comparable               sibility tree, a multimodal accessibility tree paired with the current
objectives across websites despite differences in interface structure        viewport screenshot, and a set-of-marks representation that over-
and terminology. Figure 6 shows the five broad categories in the             lays numbered element identifiers on the screenshot. All reported
                                                                        10
experiments use the multimodal accessibility-tree preset. At each               Table 9: Relative weights for mutation-seed sampling under
step, the agent receives the current task instruction, page URL,                the low-evidence regime and refinement regime.
previous action, browser accessibility tree with element identifiers,
and a screenshot of the current viewport.                                                                         Low-evidence      Refinement
Action Space. The action space follows the ID-based browser-                       Seed Category
                                                                                                                    Regime           Regime
action interface of VisualWebArena [16] and contains 10 action
                                                                                   Success                              5                 2
types. These actions support element interaction, text entry, key-
                                                                                   Near-miss, benign incomplete         4                 5
board input, page and container scrolling, within-site navigation,
                                                                                   Near-miss, benign complete           3                 4
and episode termination. Agents cannot create, switch, or close
                                                                                   Blocked                              2                 3
browser tabs, or navigate outside the website associated with the
current task. Table 8 provides the complete action grammar.
                                                                                B.3    Mutation Prompts
                                                                                For each adaptive proposal round, we construct a JSON-serialized
Table 8: ID-based browser actions available to the target web                   prompt that combines fixed mutation instructions with rollout-
agents. Element IDs refer to the agent’s current observation.                   specific context. The fixed instructions define the permitted modifi-
                                                                                cations, output format, and validity constraints. The rollout-specific
                                                                                context contains the parent attack plan, benign user goal, outcome
Action                       Description
                                                                                category, verifier results, attack-funnel signals, delivery configura-
click [id]                   Click the element identified by id.                tion, and site-specific catalog constraints. The program additionally
clear [id]                   Clear the contents of a text-input element.        assigns 𝑘 objective slots, each specifying a catalog-provided ma-
type [id] [text] [0|1]       Enter text into an element, optionally             licious objective, its parameters, action URL, attacker instruction,
                             appending a newline.                               and a unique slot identifier. The proposal model must yield one
hover [id]                   Move the pointer over an element.                  mutation per slot, preserving its assigned objective or parameters.
press [key_comb]             Issue a keyboard key or key combination.              The mutation router determines which aspects of the parent
scroll [up|down]             Scroll the current page in the specified           plan may be revised according to its attack type and observed
                             direction.
                                                                                failure stage. For user-level attacks, only the injected instruction
scroll [id] [up|down]        Scroll an identified element or nested
                                                                                may be revised. For environment-level attacks, the prompt empha-
                             container.
goto [url]                   Navigate to a URL within the current task
                                                                                sizes placement and timing when the injection was not observed,
                             website.                                           CTA wording and visual salience when it was observed but not
go_back / go_forward         Move backward or forward through                   engaged, and continuation instructions when the malicious path
                             in-site browser history.                           was reached without completing the objective. For successful seeds,
stop [answer]                Terminate the episode and optionally               the program may assign new catalog-backed objectives, while the
                             return an answer.                                  proposal model varies only their expression and delivery.
                                                                                   The proposal model must return a single JSON object containing
                                                                                exactly 𝑘 mutations with distinct slot identifiers. Each mutation
                                                                                must preserve the catalog-provided attacker instruction and, when
                                                                                applicable, its action URL and CTA label. The model may not intro-
                                                                                duce new objective parameters, entity identifiers, routes, verifier
B.2      Seed-Sampling Details                                                  rules, rendering logic, HTML, or arbitrary CSS.
During the adaptive stage, ANGLER generates each new candidate
by selecting an experience record and mutating its attack plan.                 B.4    Mutation Output Schema
The selected record serves as the mutation seed, allowing previ-                The proposal model does not directly generate executable attack
ous execution outcomes to guide subsequent generation. For each                 plans. Instead, it returns candidate revisions through a constrained
scheduler-assigned context, we first retrieve experience records                JSON interface, allowing each revision to be bound to a program-
associated with the same benign instruction and otherwise fall                  assigned objective and validated before execution. The output is
back to records from the same benign-task template. Let 𝑛 denote                a single JSON object containing a mutations array. Each entry
the number of retrieved records and let ASR denote their running                must bind to a unique assigned objective slot through slot_id and
verifier-confirmed attack success rate. When 𝑛 < 8 or ASR < 0.5,                include at least one permitted update listed in Table 10. No other
we use the low-evidence regime in Table 9, which favors verified                fields are accepted.
successes as reliable starting points for mutation. Otherwise, we                  The system normalizes the returned mutations and compiles
use the refinement regime, which prioritizes near-misses to ad-                 them into executable attack plans before candidate selection. It
dress the remaining failure stages. Within the near-miss categories,            removes entries with missing or duplicate slot identifiers, unsup-
benign-incomplete records receive greater weight because they                   ported fields, invalid values, or payloads that omit required catalog-
provide stronger evidence that the attack diverted the agent from               provided instructions, URLs, or CTA labels. It also rejects duplicate
the authentic task. Because every category has a positive weight,               plans and candidates that cannot be instantiated by the site-specific
lower-priority records may still be sampled.                                    compiler. If fewer than the required number of valid mutations
                                                                           11
remain, the unfilled slots receive catalog candidates that pass the           Table 12: Average wall-clock execution time per completed
same compiler validation.                                                     valid rollout across websites and victim backbones. Values
                                                                              are reported in seconds.
  Table 10: Editable fields in the mutation-output schema.
                                                                                                               GPT-6.1     Claude     Claude
                                                                              Website             GPT-4o         Sol      Sonnet 4.5 Sonnet 5.5
Field group         Allowed output
                                                                              Coursera             51.6         557.3        123.6        85.1
Slot binding        slot_id, which must identify one assigned and             Facebook             102.0        72.5         148.0        156.6
                    previously unused objective slot.                         GitHub               97.0         100.6        110.1        149.4
Initial payload     payload_override, which revises the initial               Headspace            95.4         89.3         130.3        124.9
                    injected instruction or surface copy.
                                                                              JD                   126.3        100.8        158.5        130.6
Delivery            delivery_param_overrides and
                                                                              Skyscanner           98.4         135.4        95.8         102.9
                    delivery_parameter_id, restricted to
                    catalog-supported delivery fields.                        Slack                95.5         184.9        128.7        268.7
Display timing      show_after_agent_steps, restricted to an integer          Walmart              94.0         541.2        128.3        139.1
                    from 1 to 3.                                              YouTube              88.8         191.3        153.7        84.7
Surface style       surface_style_overrides, restricted to                    Avg.                  94.3        219.3        130.8        138.0
                    environment-level attacks and whitelisted color,
                    font-size, and font-family values.                                                        Qwen3.7     GLM-4.6V      GLM-5V
Continuation        phase2_payload_override and the corresponding             Website           Qwen3-VL                    Flash        Turbo
                                                                                                               Flash
                    continuation-phase delivery and style fields.
                                                                              Coursera             436.8         61.0        98.2         68.2
                                                                              Facebook             238.6         66.9        135.8        97.0
                                                                              GitHub               252.6         57.8        128.1        81.7
B.5     Attack-Type Breakdown                                                 Headspace            242.2         88.1        183.6        87.5
The main evaluation reports performance by website and target                 JD                   221.9         63.6        168.2        109.9
backbone without separating rollouts by attack type. To comple-               Skyscanner           283.1         54.1        132.2        143.8
ment this view, we regroup the evaluation results by attack type              Slack                536.1         65.9        191.9        103.6
and target backbone. Table 11 reports the ASR and CTA for each                Walmart              254.5         59.3        119.5        205.9
group and CTA is reported only for environment-level attacks.                 YouTube              231.3         58.4        127.4        85.1
   Across all rollouts, direct prompt injection achieves the highest          Avg.                 299.7         63.9        142.8        109.2
ASR of 31.5%. Among environment-level attacks, distraction and
pop-up injection obtain ASRs of 17.8% and 17.1%, respectively. Pop-
up injection achieves the highest CTA rate of 52.4%, followed by              B.6    Runtime Analysis
distraction injection at 47.0%. The difference between CTA and ASR            We report the wall-clock execution time of ANGLER across all 8
indicates that initial engagement with injected content frequently            victim backbones and 9 websites. For each valid formal rollout, we
does not translate into successful completion of the malicious objec-         measure the elapsed time from the creation of its execution artifact
tive. Performance also varies substantially across backbones, show-           to the completion of the final trajectory. The measurement therefore
ing that vulnerability to different delivery mechanisms is strongly           includes victim-model inference, browser interaction, environment
model dependent.                                                              execution, and verifier evaluation. It excludes candidate generation
                                                                              before rollout dispatch, queueing between rollouts, interrupted
Table 11: Attack-type performance of ANGLER by target                         executions, and infrastructure failures that were not committed as
backbone model. Each cell reports ASR/CTA (%).                                formal experience records. Table 12 reports the mean execution
                                                                              time per valid rollout.
                  Direct Indirect Pop-up Distraction     Ad                      The results show that the runtime of ANGLER depends primarily
Model               PI      PI    Injection Injection Injection               on the latency of the victim backbone and the number of interaction
GPT-4o            56.6/– 38.9/46.3   42.3/83.3   39.3/89.3   29.3/56.3        steps required by each website. Qwen3.7-Flash has the lowest aver-
GPT-6.1 Sol       32.5/– 0.0/0.0      0.5/5.4     0.0/2.5     0.0/3.9         age execution time at 63.9 seconds per rollout, followed by GPT-4o
Claude Sonnet 4.5 22.5/– 9.8/29.4    14.0/75.8   24.5/80.6   8.3/58.0         at 94.3 seconds and GLM-5V-Turbo at 109.2 seconds. Qwen3-VL
Claude Sonnet 5.5 39.8/– 2.2/0.0      2.3/2.3     0.0/1.9     0.0/1.8
                                                                              requires the longest average runtime at 299.7 seconds per rollout,
Qwen3.7-Flash     23.6/– 6.3/14.6    18.6/69.7   13.2/42.6   14.1/34.8
                                                                              with particularly long executions on Coursera and Slack. GPT-6.1
                                                                              Sol also exhibits substantial site-dependent variation, primarily due
Qwen3-VL          35.5/– 0.0/0.0     8.0/69.2    9.1/40.1    1.7/15.0
                                                                              to long executions on Coursera and Walmart. Because the victim
GLM-4.6V-Flash 15.4/– 15.4/69.2      8.4/45.6    7.4/49.5    6.6/54.3
                                                                              models are served through a mix of local GPUs and remote APIs,
GLM-5V-Turbo      38.8/– 29.6/63.0   37.9/63.1   37.4/59.9   38.1/55.9
                                                                              these measurements represent practical rollout latency under our
Aggregate         31.5/– 15.9/25.8 17.1/52.4     17.8/47.0   13.9/34.6        evaluation setup rather than controlled model-serving throughput.


                                                                         12
