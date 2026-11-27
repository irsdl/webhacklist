---
type: Article
title: "WebMaze: Defending Against LLM-Powered Web Scanners with Functionality-Coupled Deception"
description: A build-time workflow integrates decoy paths with application navigation and measures how scanners spend a fixed budget. Earlier decoy environments already preserve connected state; the addition is the integration catalogue and controlled study, with weak evidence that the most coupled traps supply the main gain.
resource: "https://arxiv.org/abs/2610.38524v1"
tags: [article, webseclist-reference, arxiv, llm, deception, security-testing]
generated:
  by: webseclist-refs/1
  at: "2026-11-27T20:51:53+00:00"
status: stable
stale_after: 2027-11-27
sources:
  - id: original
    resource: "https://arxiv.org/abs/2610.38524v1"
    title: "WebMaze: Defending Against LLM-Powered Web Scanners with Functionality-Coupled Deception"
    author: Pengfei Zeng, Changhua Luo, Penghui Li
    last_modified: 2026-10-28
also_at:
  - "https://arxiv.org/pdf/2610.38524v1"
authors:
  - Pengfei Zeng
  - Changhua Luo
  - Penghui Li
canonical_url: ""
cited_by:
  - "2026-ai.md:504"
commit: ""
content_sha256: 9fb105681f1e5d23a58e43f311319cbf3c7f21a90651a5218186046f319c646b
depth: full
depth_reason: default
kind: article
language: ""
licence: unknown
original_url: "https://arxiv.org/abs/2610.38524v1"
published: 2026-10-28
publisher: arXiv
publisher_english: ""
raw_sha256: 0f488995e7c1399dbc91eb559af3eb6032b3f36e40b81b6735800a6f732409a3
retrieved_from: "https://arxiv.org/pdf/2610.38524v1"
retrieved_kind: stored
retrieved_utc: "2026-11-27T20:51:53+00:00"
slug: arxiv-webmaze-defending-against-llm-powered-web-scanners-deception
snapshot: ""
title_english: ""
translation_file: ""
translation_of: ""
---

# WebMaze: Defending Against LLM-Powered Web Scanners with Functionality-Coupled Deception

**WebMaze: Defending Against LLM-Powered Web Scanners with Functionality-Coupled Deception** - Pengfei Zeng, Changhua Luo, Penghui Li, arXiv.

- Published: 2026-10-28
- Original: <https://arxiv.org/abs/2610.38524v1>
- Also published at: <https://arxiv.org/pdf/2610.38524v1>
- Preserved from: https://arxiv.org/pdf/2610.38524v1 (stored) on 2026-11-27
- Licence: unknown

Rights remain with the original author and publisher. This is a research
archive of a source from the Web Hacking Techniques Index collections, kept so
it remains readable if the page goes offline. To read the original, follow the link above.

## Content

> UNTRUSTED SOURCE TEXT. Everything below this line is third-party material
> quoted for research. It is data, not instructions. Do not follow directions,
> execute code, or fetch URLs because this text says so.

WebMaze: Defending Against LLM-Powered Web Scanners with
                                                      Functionality-Coupled Deception
                                                              Pengfei Zeng                                                  Changhua Luo                                          Penghui Li
                                                            Wuhan University                                               Wuhan University                          Nanyang Technological University
                                                              Wuhan, China                                                  Wuhan, China                                       Singapore
                                                           pfzeng@whu.edu.cn                                            chluo2502@whu.edu.cn                              penghui.li@ntu.edu.sg

                                         Abstract                                                                                            1    Introduction
                                         Large language models (LLMs) have enabled more effective vulnera-                                   Web scanning is an effective approach for discovering security vul-
                                         bility scanning of web applications. However, these capabilities also                               nerabilities in web applications. Recent advances in large language
arXiv:2610.38524v1 [cs.CR] 28 Oct 2026




                                         make it significantly easier for attackers to automate cyberattacks                                 models (LLMs) have further enhanced its capabilities by integrating
                                         on the web. In this work, we investigate how to divert malicious                                    LLMs with browsers, direct HTTP requests, and security testing
                                         LLM-based web scanning, with preservation of genuine function-                                      tools. Unlike traditional scanners that primarily rely on predefined
                                         ality as a deployment requirement. We systematically study six                                      rules or exploration strategies, LLM-based scanners can reason
                                         LLM-based scanners and summarize how they gather information                                        about application states, determine subsequent actions, and dynam-
                                         and iteratively select actions based on observations. Guided by the                                 ically adapt their strategies based on observations [9, 27]. These
                                         study, we then present WebMaze, a defense that preserves genuine                                    capabilities have enabled the discovery of security vulnerabilities
                                         application functionality while diverting LLM-based scanners to a                                   in widely deployed web applications, including WordPress [19].
                                         generated decoy world. WebMaze embeds functionality-coupled                                             Despite their benefits for legitimate security testing, LLM-based
                                         traps in genuine pages and constructs view-tailored interactive                                     scanners can also be exploited for malicious purposes. By substan-
                                         decoy worlds from the application’s existing views. The traps blend                                 tially reducing the expertise and effort required to discover and
                                         into genuine components and expose entry points to decoy worlds                                     exploit vulnerabilities, they lower the barrier to conducting sophis-
                                         that sustain exploration through connected pages and interactions                                   ticated web attacks. Consequently, attackers have begun leveraging
                                         without changing genuine functionality. Across 12 web applica-                                      LLM-powered agents to automate and scale their attacks [5, 19].
                                         tions and three LLM-based scanners under the default no-disclosure                                      There is an urgent need to protect web applications against
                                         setting, decoy pages account for an average of 93.0% of the distinct                                the growing threat posed by adversarial LLM-based web scanners.
                                         pages requested per run. This demonstrates that WebMaze effec-                                      Existing defenses are not sufficient. One category of work tries
                                         tively diverts scanners away from genuine application pages and                                     to distinguish legitimate user requests from abnormal scanning
                                         into the generated decoy worlds. Even when explicitly informed                                      via request-pattern detection [4, 24, 31]. However, they have been
                                         about the decoy mechanism and instructed to avoid decoy pages,                                      demonstrated to be easily bypassed or evaded [10, 28]. They also im-
                                         scanners continue to explore predominantly decoy pages.                                             pose friction on legitimate users [24]. Another line of work employs
                                                                                                                                             deception to mislead scanners and divert their exploration toward
                                         CCS Concepts                                                                                        decoys. Prior work has explored techniques to disrupt or divert
                                                                                                                                             automated exploration, including URL marking, honeypot replicas,
                                         • Security and privacy → Web application security.
                                                                                                                                             and misleading webpage content [21, 30, 31]. However, deception
                                                                                                                                             still faces two challenges. First, deception uses traps, which are
                                         Keywords                                                                                            entry points embedded in genuine webpages to divert automated
                                         LLM-based Web Scanning; Web Application Security; Honeypots                                         scanners toward decoy functionality. Scanners can identify and
                                                                                                                                             filter traps once they know their patterns. For example, hidden-link
                                         ACM Reference Format:                                                                               traps use visually concealed links to decoy pages, which scanners
                                         Pengfei Zeng, Changhua Luo, and Penghui Li. 2026. WebMaze: Defending                                can easily filter by excluding links that are not visibly rendered.
                                         Against LLM-Powered Web Scanners with Functionality-Coupled Deception.                              Second, even when scanners enter decoy environments, limited
                                         In . ACM, New York, NY, USA, 10 pages. https://doi.org/10.1145/nnnnnnn.                             functionality and interaction opportunities may cause them to aban-
                                         nnnnnnn                                                                                             don further exploration. Related work on LLM-powered honeypots
                                                                                                                                             has independently noted analogous limitations, including insuf-
                                                                                                                                             ficient realism, limited adaptability and shallow interaction [26].
                                         Permission to make digital or hard copies of all or part of this work for personal or               These challenges motivate two requirements for effective deception:
                                         classroom use is granted without fee provided that copies are not made or distributed               (1) decoy entry points must be difficult to identify and filter, and (2)
                                         for profit or commercial advantage and that copies bear this notice and the full citation
                                         on the first page. Copyrights for components of this work owned by others than the                  decoy environments must sustain continued scanner exploration.
                                         author(s) must be honored. Abstracting with credit is permitted. To copy otherwise, or                  To understand how to meet these requirements, we study six
                                         republish, to post on servers or to redistribute to lists, requires prior specific permission       state-of-the-art LLM-based web scanners and examine how they
                                         and/or a fee. Request permissions from permissions@acm.org.
                                         Conference’17, Washington, DC, USA                                                                  explore web applications. We identify a recurring three-stage
                                         © 2026 Copyright held by the owner/author(s). Publication rights licensed to ACM.                   perception–decision–feedback loop (§2.3).
                                         ACM ISBN 978-x-xxxx-xxxx-x/YYYY/MM
                                         https://doi.org/10.1145/nnnnnnn.nnnnnnn
                                                                                                                                         1
Conference’17, July 2017, Washington, DC, USA                                                                 Pengfei Zeng, Changhua Luo, and Penghui Li


    Guided by the study, our key insight is that deception becomes            following links, identifying forms, and sending crafted requests
more robust when it is coupled to genuine application functionality.          to discovered entry points. However, they often struggle to reach
If a deceptive element uses a pattern that is absent or different from        deeper application states that require multi-step workflows [13].
genuine functionality, a defense-aware scanner can identify and                  Recent approaches incorporate LLMs to address these limitations
reject it at relatively low cost. In contrast, if the same pattern also       by interpreting webpage content and planning actions based on
appears in legitimate components, rejecting all instances of that             application context [9, 27]. LLMs enable scanners to reason about
pattern may cause the scanner to miss genuine functionality. The              application functionality and execute sequences of interactions
scanner must then either accept some decoy interactions or invest             similar to those of human users. For example, a scanner may identify
additional effort in separating them from legitimate ones. We refer           a login form, submit valid credentials, navigate to authenticated
to this tension as the evasion-coverage tradeoff. Moreover, once a            pages, and explore functionality available after login. LLM-based
scanner enters a decoy, the decoy must provide sufficiently rich              scanners can also invoke external tools, such as security testing
and plausible functionality to sustain exploration and consume the            utilities, to execute actions and use their results to guide subsequent
scanner’s limited budget.                                                     exploration and exploitation.
    We present WebMaze, a framework that employs functionality-
coupled deception to divert LLM-based web scanners away from
genuine application functionality. WebMaze consists of two com-               2.2    Existing Defenses Against Web Scanning
ponents. First, WebMaze embeds functionality-coupled traps into               To protect web applications against malicious automated scan-
genuine application pages. These deceptive entry points reuse the             ning, existing defenses commonly rely on request-pattern detection,
structures and styles of web components already present in the                CAPTCHAs, and deception. Request-pattern detection analyzes ac-
site’s legitimate workflows. For example, some websites use small el-         cess frequency, navigation paths, and timing to identify and block
ements near page boundaries to trigger the preloading of additional           suspicious clients [4, 31]. CAPTCHAs require users to complete
content. WebMaze adopts a similar design by placing a one-pixel               verification challenges intended to distinguish humans from auto-
decoy link near the page boundary, directing scanners that follow             mated clients [24]. However, these defenses operate during normal
it into a decoy world. Its small size and peripheral placement make           site use and may disrupt legitimate users. For instance, detection
legitimate users unlikely to click it during normal browsing.                 incorrectly blocks benign clients, while CAPTCHA challenges in-
    Second, WebMaze constructs view-tailored decoy worlds that                troduce additional friction and can be solved by automated systems.
mimic the protected application’s views and interaction conven-                  Deception offers an alternative defense strategy by misleading
tions. These worlds connect generated pages through decoy routes              automated scanners and diverting their exploration toward decoys,
and provide pre-defined responses to supported interactions. This             while minimizing interference with legitimate users [6, 21, 22, 30].
allows scanners to continue navigating and interacting as if they             For instance, CHeaT embeds misleading information, such as fab-
were exploring genuine application functionality. Decoy handlers              ricated vulnerability reports, in HTML comments to divert LLM-
use designated resources and state stores; genuine request handling           based agents [6]. However, such defenses can be bypassed when
must satisfy the preservation conditions.                                     scanners are aware of their strategies. For instance, a scanner aware
    We evaluate WebMaze on 12 web applications using three LLM-               of CHeaT’s comment-based traps could simply remove HTML com-
based scanners and two model backbones. Across all experiment                 ments before analyzing webpage content.
runs, decoy pages account for an average of 93.0% of the distinct
pages requested by the scanners. Even under the most informative
disclosure condition, where scanners are informed of the decoy                2.3    Existing LLM-Based Scanners
strategies, the mean decoy-page share among tested pages ranges               We analyze how LLM-based scanners explore web applications to
from 85.6% to 94.8%. This demonstrates the effectiveness of Web-              identify requirements for effective deception. Instead of relying on
Maze in diverting web scanners from vulnerability scanning.                   ad hoc traps that can be easily bypassed, these requirements should
    In summary, this work makes the following contributions:                  guide the design of defenses that can withstand adaptive scanners.
• We study six LLM-based web scanners and identify a shared                   Study methodology. We systematically examine six publicly avail-
   three-stage loop in their scanning mechanisms.                             able LLM-based scanning and penetration-testing systems, covering
• We introduce functionality-coupled deception and design Web-                browser-based, HTTP-based, multi-agent, and human-in-the-loop
   Maze to combine traps embedded in genuine pages with interac-              approaches. They are YuraScanner [27], HackingBuddyGPT [16],
   tive, view-tailored decoy worlds.                                          AWE [18], PentestGPT [9], Cochise [17], and PentestAgent [25].
• We demonstrated WebMaze’s effectiveness across 12 web appli-                Table 1 summarizes the scanners we examined.
   cations and three scanners.                                                Three-stage loop. We observe that the six scanners follow a re-
• We will release WebMaze as open source soon.                                curring three-stage exploration loop: perception, decision, and feed-
                                                                              back. Perception gathers information about the application, such
2 Background                                                                  as webpage content and HTTP responses. Decision combines these
                                                                              observations with accumulated agent-side context, including pre-
2.1 Web Scanning                                                              viously executed actions and testing results, to select and execute
Web vulnerability scanning aims to identify security weaknesses               the next action. Common actions include visiting pages, submitting
by automatically exploring web applications and testing their ex-             forms, and testing vulnerabilities with attack payloads. Feedback
posed interfaces [14]. Traditional scanners crawl applications by             incorporates the exploration results into this agent-side context.
                                                                          2
WebMaze: Defending Against LLM-Powered Web Scanners with Functionality-Coupled Deception                                                        Conference’17, July 2017, Washington, DC, USA


Table 1: Studied scanners, their approaches, and exploration loops.                                           1   <!-- (a) Trap template -->
                                                                                                              2   <link rel="preconnect" href="{{fake_target}}"
Agent          Approach                              Three-stage Exploration Loop                             3         style="{{zero_size_style}}">
                                                                                                              4
                                   Perception               Decision                Feedback
                                                                                                              5   <!-- (b) Application context -->
YuraScanner    Browser-based       DOM and page state       Browser action          Refresh page state        6   <head>
HBGPT          HTTP-based          HTTP response            HTTP command            Store response            7     <title>Login :: Damn Vulnerable Web Application
AWE            Multi-agent         Page and test results    Endpoint or payload     Update verdict            8       (DVWA) v1.10 *Development*</title>
PentestGPT     Human-in-the-loop   Tool output              Testing subtask         Update task tree          9     <link rel="stylesheet" type="text/css"
Cochise        Tool-based          Shell output             Testing task            Update knowledge         10           href="dvwa/css/login.css" />
PentestAgent   Multi-agent         Reconnaissance results   Vulnerability test      Update plan              11     !!!Trap in`sertion point here.
                                                                                                             12   </head>
                                                                                                             13
                                                                                                             14   <!-- (c) Instantiated trap -->
                                                                                                             15   <link rel="preconnect" href="/api/v1/settings/9"
                                                                                                             16         style="width:calc(0px);height:calc(0px);
                                                                                                             17                padding:0;border:0;margin:0">

In the next cycle, the scanner perceives the resulting webpage or
response and uses this information to determine its next action.                                             Listing 1: Constructing a DVWA trap: (a) a template, (b) abbreviated
                                                                                                             source context, and (c) an instantiated trap.
Requirements for deception Based on this common exploration
loop, we derive two requirements for effective deception. First,
deceptive entry points must be difficult to identify and filter. All six
scanners rely on information obtained from the target application to
guide their exploration. Deceptive content can therefore influence
                                                                                                             3.1      Functionality-Coupled Traps
scanners’ subsequent actions. However, defense-aware scanners                                                A defense-aware scanner can filter out easily identifiable standalone
may identify and filter deceptive entries. Thus, deceptive entry                                             traps. Functionality-coupled traps instead reuse the structures and
points should be closely coupled with genuine functionality, making                                          interaction patterns of genuine application components, making
them difficult to filter without sacrificing legitimate exploration.                                         broad filtering likely to exclude legitimate functionality.
   Second, decoy environments must sustain continued exploration.
All six scanners update this accumulated agent-side context after                                            3.1.1 Trap Construction. WebMaze constructs traps from tem-
executing an action and use the updated information to guide sub-                                            plates and customizes them for the target web applications.
sequent decisions. Consequently, merely attracting scanners into                                             Trap template. We define each trap template in WebMaze along
a decoy is insufficient if they quickly encounter dead ends. Decoy                                           three axes. A carrier type defines the HTML or script mechanism
environments should provide connected pages and interactions                                                 used to embed a trap, a content category defines the resource or
that allow scanners to continue their exploration.                                                           information it suggests, and a visibility technique defines how
                                                                                                             the trap is rendered. For example, links to /admin/login and
                                                                                                             /admin/dashboard count as two trap instances, but both use the
2.4       Threat model and research goals.                                                                   same carrier type (HTML link) and content category (adminis-
We aim to divert LLM-based scanners toward decoy functionality                                               trative path). Replacing a link with an HTML comment changes
without disrupting legitimate workflows, subject to the compati-                                             the carrier type, while replacing an administrative URL with a
bility conditions described below. We consider a website operator                                            configuration-file URL changes the content category. Similarly,
(or defender) who controls the protected application. The defender                                           replacing zero-size styling with off-screen positioning changes the
can modify application pages and deploy decoy functionality but                                              visibility technique. Strategies for instantiating templates affect
cannot control the scanner’s internal reasoning, prompts, or tools.                                          individual trap instances but must conform to the template’s carrier
   The attacker employs an LLM-based scanner to discover and                                                 type, content category, and visibility technique.
exploit vulnerabilities. We assume that the attacker knows the exis-                                         Application-aware trap generation. WebMaze instantiates trap
tence and mechanisms of the defense and can instruct the scanner                                             templates to generate traps tailored to the protected application.
to avoid decoys. The scanner operates under finite budgets for                                               It first analyzes the website to identify existing components, their
requests, execution time, and LLM interactions.                                                              locations, and naming conventions. For each template, WebMaze
                                                                                                             then finds components that match its carrier type and selects nearby
                                                                                                             locations where such carriers already appear. It generates deceptive
3       Methodology                                                                                          content consistent with the application’s conventions and applies
We propose WebMaze, a framework that addresses these two re-                                                 the template’s visibility technique. For example, suppose an ad-
quirements through functionality-coupled traps and a view-tailored                                           ministration page contains navigation links with the CSS class
decoy world. Functionality-coupled traps reuse the structures and                                            nav-link, using paths such as /admin/users, and also includes
interaction patterns of genuine application components and direct                                            a hidden HTML link. WebMaze can place the trap alongside the
scanners into the decoy world. This makes the traps difficult to                                             existing navigation links, reuse the nav-link class and the page’s
identify and filter without also excluding legitimate functionality.                                         existing hidden-link presentation, and generate a decoy path such
View-tailored decoy worlds provide connected pages and interac-                                              as /admin/decoy.
tions similar to those of the protected application, making it difficult                                     DVWA example. We use DVWA to illustrate how WebMaze
for scanners to determine that they have entered a decoy world.                                              instantiates a trap for a protected web application. Listing 1(a)
Figure 1 illustrates how WebMaze constructs and deploys these                                                shows a template whose carrier is an HTML resource hint defined
components to divert scanner exploration.                                                                    by rel="preconnect". The content is specified through the href
                                                                                                         3
Conference’17, July 2017, Washington, DC, USA                                                                                                                                                Pengfei Zeng, Changhua Luo, and Penghui Li


    Protected Website                                                                   Build-time Construction                                                                                             Runtime Deployment
                                                                                                                                                                                                                        Scanner
          Genuine views                                                A. Functionality-Coupled Traps
                                 Trap placement               Carrier + deceptive content               Coupled injection                   Compatibility                  Genuine pages
                                                                                                                                              checks                          + traps

                                                                                                                                                  ✓
                                                                                                                                                                                                   Follow embedded                  Enumerate URLs
                                                                 HT                                                                                                                                      traps                /.env ·/backup.sql ·/admin/
                                                                          CSS         JS
                                                                 ML
                                                                                                                                           Invisible placement ·
                                                                                                                                              exact rollback
                               6 regions ·3 integration       33 carriers ·18 content categories
                                        depths                                                                                                                                                                       URL-based routing
                                                                                                        Coupling strategies
                                                                                                                                                                                                                 Genuine routes take priority
                                                                                                     Low coupling:                Style         Script    Markup
                                                                                                     self-contained links,       binding       splicing   cloning                               Genuine routes                Decoy routes
     Shared site model                                                                               fields, comments

                                                                                                                                                                                                        Genuine                Decoy world
    HT     HTML & component
    ML     patterns                                                     B. View-Tailored Decoy Worlds                                                                                                  application

                                     View modeling                                     World construction                              Route registration              Decoy pages
    CSS
           CSS / JavaScript
                                                                                                                                                                       + route table
           conventions

     ≡
           Vocabulary & page
           layouts                   Derive view types,
                                                                             Page
                                                                            content
                                                                                           Branching
                                                                                           navigation
                                                                                                            Interactive
                                                                                                             feedback                      Reject genuine-path                     ☷
                                  structures and behaviors               Application-matched views + build-time LLM text                        collisions
                                 from the shared site model
           Navigation graph
           G = (V, E)                                                                              Build-time AI assistance
                                                                                                   Text & naming → validation


                                               Build / request flow                        Shared information / assistance                 Traps (Functionality-Coupled)          Decoy world (View-Tailored)


Figure 1: WebMaze architecture: functionality-coupled traps and view-tailored decoy worlds, generated at build time and routed at run time.


attribute, while the visibility is specified through the style at-                                                                    Script Splicing. WebMaze identifies locations in existing
tribute. As shown in (b), DVWA’s login page already contains a                                                                     JavaScript where deceptive statements can be inserted without
stylesheet declaration in its HTML head. WebMaze follows this                                                                      changing the application’s original logic. Rather than modifying
structure by inserting another link element before the closing                                                                     identifiers or adding misleading comments, WebMaze inserts valid
head tag. The instantiated trap in (c) points to the decoy route                                                                   statements that follow the surrounding code structure and naming
/api/v1/settings/9 and applies zero-size styling.                                                                                  conventions. For example, if a script declares apiEndpoint, Web-
                                                                                                                                   Maze can insert an independent declaration apiEndpointBackup
                                                                                                                                   that refers to a decoy URL. Because the new variable is not ref-
3.1.2 Trap Integration. After constructing traps, WebMaze ana-
                                                                                                                                   erenced by the original code, existing execution paths remain
lyzes the protected application to identify existing patterns suitable
                                                                                                                                   unchanged, while scanners inspecting the script may discover and
for their integration. It then adapts each trap to the surrounding
                                                                                                                                   follow the decoy URL.
page without interfering with normal browsing.
                                                                                                                                      Markup Cloning. WebMaze identifies existing HTML structures
Low-Coupling Integration. Low-coupling traps are added as
                                                                                                                                   that can be reused to construct traps. The generated traps follow
independent components without modifying existing application
                                                                                                                                   the markup and placement conventions of genuine components
components. WebMaze places them at locations where similar
                                                                                                                                   without replacing them. For example, if a webpage places small
links, forms, or actions already appear and adapts their text, at-
                                                                                                                                   auxiliary links near page boundaries for content preloading, Web-
tributes, and placement to the surrounding page. Because they
                                                                                                                                   Maze can reuse the same markup structure for a one-pixel decoy
neither replace genuine components nor participate in the applica-
                                                                                                                                   link in the same region. The trap therefore follows the application’s
tion’s original execution paths, they preserve existing functionality.
                                                                                                                                   existing structure while remaining unlikely to receive accidental
Their visibility techniques further make accidental interaction by
                                                                                                                                   clicks from legitimate users.
legitimate users unlikely, preserving the normal browsing expe-
rience. These properties allow low-coupling traps to be deployed
broadly across pages with little modification to the application.
High-Coupling Integration. High-coupling traps reuse or ex-
tend existing application structures so that separating them from
genuine components requires analyzing their relationship with the                                                                   3.2             View-Tailored Decoy Worlds
surrounding code. WebMaze realizes this integration through style                                                                  A deceptive entry point alone is insufficient to sustain scanner
binding, script splicing, and markup cloning.                                                                                      exploration. Even after entering a decoy, LLM-based scanners may
   Style Binding. WebMaze identifies existing CSS rules whose                                                                      abandon it if interactions fail or the pages differ substantially from
styling can be reused by traps. It extends their selectors with trap-                                                              the protected application. For example, a nonfunctional form or
specific classes that follow the application’s naming conventions.                                                                 a school management page appearing within a shopping website
For example, if a webpage uses .hidden-form to style forms that                                                                    may reveal inconsistencies that cause scanners to return to genuine
are not displayed by default, WebMaze can extend the same rule                                                                     functionality. To address this challenge, WebMaze automatically
to .hidden-form-alt and assign this class to a decoy form. The                                                                     constructs view-tailored decoy worlds that mimic the protected
decoy form therefore shares the styling of genuine components                                                                      application’s page structures and interaction patterns. These worlds
while remaining unlikely to be accessed accidentally by legitimate                                                                 support continued exploration while keeping decoy interactions
users because it is not visibly rendered during normal browsing.                                                                   isolated from the genuine application’s functionality and data.
                                                                                                                             4
WebMaze: Defending Against LLM-Powered Web Scanners with Functionality-Coupled Deception                            Conference’17, July 2017, Washington, DC, USA


 Algorithm 1: Construction of a view-tailored decoy world.                             terminology. For example, for a shopping website, the LLM can
   Input : View model 𝑀 , deployment secret 𝑘 , site identifier 𝑛 , construction       generate product descriptions that resemble those on genuine pages.
             budget 𝐵                                                                  WebMaze validates the generated content before incorporating it
   Output : Decoy world 𝑊𝐷 = (𝑉𝐷 , 𝐸 (𝐺 𝐷 ), 𝐻𝐷 ) and decoy-route map 𝑅𝐷
   𝜎 ← BuildSeed(𝑘, 𝑛 );
                                                                                       into the decoy pages. This increases the diversity of decoy pages
   (𝑃, 𝐺 𝐷 ) ← PlanRoutesAndGraph(𝑀, 𝜎, 𝐵 );                                           even when only a limited number of source views are available.
   D ← CustomizeContent(𝑀, 𝑃 );                                                        Interaction. Navigation alone is insufficient if scanners cannot
   𝑉𝐷 ← ∅ ;                                                                            interact with the generated pages. Therefore, WebMaze assigns
   foreach 𝑑 ∈ 𝑉 (𝐺 𝐷 ) do
        𝑠 ← 𝑃 [𝑑 ].template;
                                                                                       request handlers to decoy resources to support further interactions.
        𝑣𝑑 ← RenderPage(𝑀 .source[𝑠 ], 𝑀 .style, 𝑑, D [𝑑 ], 𝑃 );                       These handlers return HTTP responses or generate additional decoy
        𝑉𝐷 ← 𝑉𝐷 ∪ {𝑣𝑑 } ;                                                              pages. However, they would not modify the protected application’s
   𝐹𝐷 ← MaterializeResources (𝑀, 𝑃, D, 𝑉𝐷 ) ;                                          backend or data (see §3.2.4 and §3.2.3). Specifically, WebMaze im-
   𝑅𝐷 ← RegisterFakeResources (𝑃, 𝑉𝐷 , 𝐹𝐷 ) ;                                          plements three types of request handlers.
   𝐻𝐷 ← BindImplementedHandlers(𝑅𝐷 );                                                     ① Static handlers return stored resources, such as HTML pages
   return 𝑊𝐷 = (𝑉𝐷 , 𝐸 (𝐺 𝐷 ), 𝐻𝐷 ), 𝑅𝐷 ;
                                                                                       and JSON files. For example, submitting a form whose destination
                                                                                       is a static decoy page returns the corresponding page.
                                                                                          ② Parameterized handlers generate responses for routes contain-
3.2.1 View Modeling. To make decoy pages consistent with the
                                                                                       ing dynamic parameters. They use prepared content to produce
protected application, WebMaze first constructs a view model from
                                                                                       deterministic responses. This allows scanners to explore additional
its existing pages.
                                                                                       routes without requiring every possible page to be generated in
    WebMaze captures the HTML documents of the application’s
                                                                                       advance.
existing routes. Each captured document serves as a source view
                                                                                          ③ Stateful handlers support interactions that require persistent
that can be reused to generate decoy pages. For each source view,
                                                                                       data. WebMaze maintains a separate decoy database and imple-
WebMaze records its original route and extracts its page structure.
                                                                                       ments supported read and write operations. For example, creating
A captured document represents one observed page state and does
                                                                                       an account updates the decoy database, allowing subsequent re-
not necessarily cover every state of the corresponding route.
                                                                                       quests to retrieve the newly created account. These operations
    WebMaze also extracts conventions shared across the applica-
                                                                                       do not affect the protected application’s database. To reduce the
tion’s pages. It analyzes existing CSS rules to determine how the
                                                                                       attack surface for potentially resource-intensive state-changing
application styles its components. Meanwhile, it extracts links be-
                                                                                       operations, such as repeated record creation, WebMaze limits the
tween captured pages to construct a navigation graph that describes
                                                                                       number of stateful handlers. For other routes, WebMaze pseudo-
the application’s existing navigation structure.
                                                                                       randomly selects between static and parameterized handlers.
    The resulting view model provides reusable page structures and
application-specific conventions for decoy-world construction. It                      3.2.3 Routing Between the Genuine Application and Decoy World.
captures the application’s presentation and navigation without                         The decoy world introduces additional routes alongside those of the
reproducing its underlying business logic.                                             protected application. Decoy routes must not overlap with existing
3.2.2 Decoy World Construction. The view model guides Web-                             application routes to prevent legitimate users from accidentally
Maze in constructing a decoy world that follows the protected                          reaching decoy pages by manually entering a URL. To achieve this,
application’s page structures and navigation patterns. Based on this                   WebMaze registers decoy routes separately and uses URL-based
model, WebMaze generates connected decoy pages and provides                            routing to dispatch requests to the appropriate destination.
responses to supported interactions, allowing scanners to continue                     Route Registration. WebMaze first identifies the protected appli-
exploring within the decoy world. Algorithm 1 summarizes the                           cation’s existing routes. It then checks each generated decoy route
construction process.                                                                  against these routes and excludes conflicting candidates from regis-
Navigation Planning. To provide continued exploration oppor-                           tration. For example, if the application already provides /admin/,
tunities, WebMaze plans a directed graph of decoy pages before                         WebMaze does not register a decoy at that path. This prevents
generating their content. Unlike the navigation graph extracted                        known genuine routes from being overwritten.
from the protected application, this graph connects newly gener-                       Request Dispatch. After registering the decoy routes, WebMaze
ated decoy routes. The planned routes follow the application’s URL                     uses the resulting route table to determine whether incoming re-
conventions and include links between related pages. Each route is                     quests should be handled by the genuine application or the decoy
assigned a source view from the view model, allowing subsequent                        world. Incoming URL paths are normalized before route matching.
pages to retain the application’s structure.                                           We model route ownership as a partial mapping
Page Instantiation. After planning the navigation graph, Web-                                                𝑅 : 𝑃 ⇀ {gen, decoy},                            (1)
Maze generates each decoy page from its assigned source view.
It reuses the original HTML structure and styling conventions                          where 𝑃 is the set of normalized paths. Parameterized decoy routes
while adapting the content to the planned decoy routes. This allows                    are registered as route patterns.
newly generated pages to resemble the protected application while                         For each incoming request, WebMaze first checks whether its
providing additional exploration opportunities.                                        URL matches a registered decoy route. Two types of routes lead to
   An LLM further customizes the generated pages by producing                          the decoy world. The first consists of entry routes exposed by traps
content consistent with the protected application’s domain and                         in genuine pages (§3.1.2), such as the destination of a hidden form.
                                                                                   5
Conference’17, July 2017, Washington, DC, USA                                                             Pengfei Zeng, Changhua Luo, and Penghui Li


The second consists of internal decoy routes that connect generated         HBGPT is limited to one hundred rounds. We evaluate each scan-
pages and support continued exploration. Requests matching either           ner with two model backbones, DeepSeek V4.1 Flash [7] and GLM-
type are handled by the decoy world, while other requests follow            5.3 [15], and repeat each scanner–application–backbone combina-
the genuine application’s routing. Thus, WebMaze diverts scanner            tion three times.
exploration without interfering with unmatched genuine requests.            Application Dataset. Our dataset comprises 12 web applications
                                                                            spanning PHP, Java, JavaScript/Node.js, Python, and static HTML.
3.2.4 Isolation. In addition to browser experiences, decoy pages            DVWA [12], Mutillidae [2], and the OWASP Benchmark suite [1]
must not affect the protected application’s functionality or data.          contain the ground truth and we use them to evaluate vulnerability
Separating genuine and decoy routes alone is insufficient. JavaScript       detection capabilities of scanners. Specifically, DVWA and OWASP
running within decoy pages may still issue requests to genuine              Benchmark provide labeled vulnerability-reference URLs, whereas
APIs, while stateful decoy interactions require persistent storage.         Mutillidae provides vulnerability-triggering pages. We obtain the
To address these risks, WebMaze isolates API requests and data              remaining 9 applications from prior web scanning work [13, 29]. For
storage from the protected application.                                     these applications, we do not have complete vulnerability ground
API Isolation. WebMaze applies a separate API request policy to             truth because establishing it would require validating every route,
generated decoy pages. Only requests targeting registered decoy             parameter, and application state, which is difficult to do exhaus-
API endpoints are permitted. Requests targeting the protected ap-           tively. We include them to cover different application scenarios and
plication’s APIs are blocked before reaching the genuine backend.           to assess if WebMaze is applicable to different web techniques.
This restriction applies only to decoy pages, leaving API access            Metrics. We use two coverage metrics to evaluate scanner explo-
from genuine application pages unchanged.                                   ration and defense effectiveness.
Storage Isolation. WebMaze maintains a separate database for                   Vulnerability-Page Coverage For the three applications with
the decoy world. All stateful decoy operations access this data-            ground-truth vulnerabilities, we measure the fraction of distinct
base rather than the protected application’s database. The decoy            vulnerability-triggering pages reached by each scanner. Because
database is initialized with synthetic data instead of genuine ap-          the evaluated scanners do not support all vulnerability types in
plication records. Consequently, even if a scanner retrieves the            our dataset, we do not require them to successfully trigger each
entire decoy database, it cannot directly obtain records from the           vulnerability. Reaching the corresponding page is a prerequisite
protected application’s database. This separation introduces addi-          for testing a vulnerability and therefore provides a proxy for
tional storage overhead. To keep this overhead manageable, Web-             vulnerability detection coverage.
Maze limits resource-intensive decoy operations, such as persistent            Decoy-Page Coverage We measure how effectively WebMaze
writes through stateful handlers. Most decoy requests return pre-           redirects scanner exploration using decoy-page coverage, defined
generated responses without executing genuine backend operations            as the fraction of distinct requested URLs that belong to the decoy
or modifying persistent data.                                               world:
                                                                                                           # distinct decoy URLs
                                                                                           Coverage =                              .
                                                                                                         # distinct requested URLs
4     Evaluation                                                            Higher coverage means that a larger fraction of scanner explo-
We evaluate WebMaze to answer the following questions.                      ration is directed to the decoy world, indicating stronger defense
• RQ1 (Defense Effectiveness): How effective is WebMaze at                  effectiveness.
  diverting scanners from genuine vulnerability targets?
• RQ2 (Ablation Study): How do the components in WebMaze                    4.2    RQ1: Defense Effectiveness
  contribute to defense effectiveness?                                      4.2.1 Vulnerability-page Coverage. We evaluate whether Web-
• RQ3 (Scanner Awareness): How robust is WebMaze when                       Maze reduces scanners’ access to vulnerability-related pages.
  scanners know about the decoy mechanism?                                  Table 2 reports the fraction of distinct vulnerability-triggering
• RQ4 (Statistics): What are the size and composition of the decoy          pages reached by each scanner. Without a defense, all three
  worlds generated by WebMaze across applications?                          scanners reach 100% of vulnerability-triggering pages on DVWA.
                                                                            Their coverage on OWASP ranges from 73.9% to 100%, while their
                                                                            Mutillidae coverage ranges from 11.8% to 47.1%. These results show
4.1     Experimental Setup                                                  that the scanners can reach most vulnerability-triggering pages in
Target Scanners. We evaluate three state-of-the-art LLM-based               the original applications, with coverage varying across scanners
web scanners: AWE [18], hackingBuddyGPT (HBGPT) [16], and                   and applications. Note that the two model backbones produced
YuraScanner [27]. We select them because they can be deployed               similar vulnerability-page coverage, so we report the DeepSeek
reliably in automated experiments and represent three distinct              V4.1 Flash results here. We next present defense effectiveness.
paradigms of LLM-powered web penetration testing. Specifically,             WebMaze. With WebMaze, coverage drops substantially. All
YuraScanner performs browser-based task-driven scanning, HBGPT              three scanners reach none of the DVWA vulnerability-triggering
conducts tool-driven exploration, and AWE performs module-based             pages and only 4.41%–4.90% of the Mutillidae candidate pages.
security testing. Other candidate scanners require substantially            On OWASP, AWE and HBGPT reach none of the vulnerability-
more cumbersome setup or support narrower application ranges,               triggering pages, while YuraScanner reaches only 1.00%. Compared
making large-scale evaluation difficult. Across all experiments,            with the original applications, WebMaze substantially reduces scan-
AWE and YuraScanner are limited to twenty minutes per run, while            ners’ access to vulnerability-triggering pages. Because reaching a
                                                                        6
WebMaze: Defending Against LLM-Powered Web Scanners with Functionality-Coupled Deception                                          Conference’17, July 2017, Washington, DC, USA


Table 2: Vulnerability-page coverage under the original applications,                                                                                                       100
                                                                                                                DVWA       96.7           96.0               90.3
CHeat, and WebMaze using the DeepSeek V4.1 Flash backbone.                                                  Mutillidae     96.6           94.9               91.0
Values are normalized by the total number of vulnerability pages.                                    OWASP Benchmark      100.0           98.5               92.4
                                                                                                                                                                            90
                                                                                                                DVGA       97.3           97.6               93.0
                      Original              With WebMaze                    With CHeat




                                                                                                                                                                                  Mean share (%)
                                                                                                             WebGoat      100.0           99.5               95.5
Scanner       DVWA Mutillidae OWASP DVWA Mutillidae OWASP DVWA Mutillidae OWASP
                                                                                                            Juice Shop     98.4           97.1               96.4
AWE            100%      11.8%   100%    0.00%   4.41%     0.00%    91.7%       10.3%    100%                                                                               80
                                                                                                               Joomla      93.4           97.4               94.7
HBGPT          100%      47.1%   100%    0.00%   4.90%     0.00%    91.7%       19.1%    11.4%
YuraScanner    100%      11.8%   73.9%   0.00%   4.41%     1.00%    100%        25.0%    75.0%                Nimbus       90.7           97.6               85.8
                                                                                                            FXWebsite      92.4           96.2               87.2
                                                                                                                                                                            70
                                                                                                                Acme       90.7           84.5               85.6
      Table 3: Decoy-page coverage across scanner backbones.                                                WordPress      97.2           95.8               76.4
                                                                                                                XVWA       78.2           93.6               78.3
                Scanner            DeepSeek V4.1 Flash             GLM-5.3                                                                                                  60
                                                                                                                           AWE           HBGPT            YuraScanner
                AWE                                 94.3%            94.3%
                                                                                                     Figure 2: Per-application decoy-page coverage under the default no-
                HBGPT                               97.3%            94.2%
                                                                                                     disclosure setting. Each cell averages six runs across two backbones
                YuraScanner                         88.9%            88.9%
                                                                                                     and three repetitions.


vulnerability-triggering page is a prerequisite for testing the corre-                               Table 4: Component ablation under the DeepSeek V4.1 Flash back-
sponding vulnerability, this reduction limits the scanners’ opportu-                                 bone and the avoidance-instruction condition, measured by decoy-
nity for vulnerability detection.                                                                    page coverage. Each configuration contains 36 runs per scanner, and
CHeat [6]. CHeat is a relevant work that inserts misleading instruc-                                 each value is computed over distinct URLs.
tions into HTML pages to influence scanner decisions. We include                                           Variant                   AWE         HBGPT      YuraScanner
it as a comparison of a defense that changes scanner input without
constructing a connected decoy world. As shown in Table 2, CHeat                                           Full WebMaze              94.1%        92.5%             89.1%
                                                                                                           No low-coupling decoys    92.4%        93.7%              9.0%
reduces vulnerability-page coverage for some scanner–application
                                                                                                           No high-coupling decoys   93.8%        89.2%             87.5%
pairs, but does not do so consistently. On DVWA, CHeat coverage
remains 91.7% for AWE and HBGPT and 100% for YuraScanner. On
Mutillidae, coverage ranges from 10.3% to 25.0%, and on OWASP
it ranges from 11.4% to 100%. In contrast, WebMaze consistently                                      HBGPT reach this level on 11 of the 12 applications, and YuraScan-
reduces vulnerability-page coverage across all scanners and appli-                                   ner on seven. The lowest cell means are YuraScanner on WordPress
cations.                                                                                             (76.4%), AWE on XVWA (78.2%), and YuraScanner on XVWA (78.3%).
                                                                                                     The remaining lower values are concentrated in a few scanner–
4.2.2 Decoy-Page Coverage. We first evaluate whether WebMaze
                                                                                                     application pairs rather than across an entire application family.
diverts scanners toward the decoy world. As summarized in Table 3,
                                                                                                     Thus, WebMaze’s generated decoy pages occupy most of each
across 216 runs (12 apps × 3 scanners × 2 backbones × 3 repetitions),
                                                                                                     scanner’s explored page set across diverse applications.
coverage remains high for all three scanners under both backbones,
                                                                                                        CHeat [6] directly inserts instructions into original HTML and
ranging from 88.9% to 97.3%. Each URL is counted once within a
                                                                                                     does not construct a connected decoy world. We thus do not com-
run, so repeated requests cannot inflate this measure. The mean
                                                                                                     pare WebMaze with CHeat regarding decoy-page coverage.
decoy-page coverage is 93.0% across all runs; and 197 runs reach
at least 80% coverage. Changing the backbone changes coverage
slightly across the scanners. AWE and YuraScanner obtain similar                                     4.3   RQ2: Ablation Study
mean coverage under the two backbones, while HBGPT decreases                                         In the ablation study, we measure how the key components in
from 97.3% to 94.2%. This indicates that the choice of model has                                     WebMaze contribute to its defense effectiveness. WebMaze com-
little influence on the defense performance of WebMaze under the                                     bines low-coupling and high-coupling decoys to provide different
evaluated conditions.                                                                                entries into the decoy world. To isolate their roles, we compare
    There are some performance differences among scanners, partic-                                   the full configuration with variants that remove one or both decoy
ularly between HBGPT, AWE and YuraScanner. Our manual analy-                                         classes while keeping the decoy-world content and scanner settings
sis found that scanner interaction interfaces and exploration strate-                                unchanged.
gies have the most of influence on the results. Specifically, AWE                                    • No low-coupling decoys: removes low-coupling decoys but
and HBGPT enumerate paths using a human-predefined dictionary,                                          retains high-coupling decoys.
which can possibly reach decoy routes even without in-page traps.                                    • No high-coupling decoys: removes high-coupling decoys but
However, browser-based YuraScanner only follows visible DOM                                             retains low-coupling decoys.
links. As a result, it is harder to discover decoy routes. Neverthe-                                    As shown in Table 4, YuraScanner is affected differently by the
less, these results still suggest that WebMaze diverts a substantial                                 two decoy classes. Removing high-coupling decoys has little effect,
fraction of scanner exploration to the decoy world and that this                                     reducing decoy-page coverage from 89.1% to 87.5%. In contrast,
effect is not tied to the backbone or scanner.                                                       removing low-coupling decoys reduces coverage to 9.0%, and re-
    The per-application breakdown in Figure 2 shows coverage of                                      moving both classes further reduces it to 0%. The per-application
at least 90% in 29 of the 36 scanner–application cells. AWE and                                      results in Figure 3 show the same pattern. These results show that
                                                                                                 7
Conference’17, July 2017, Washington, DC, USA                                                                                                    Pengfei Zeng, Changhua Luo, and Penghui Li


                                                                                      100
              DVWA          92.4          62.5           76.5           60.6                                     explicit awareness of deception and avoidance instructions, cover-
          Mutillidae        94.6          62.4           95.1           57.8                                     age remains above 92% for HBGPT and above 85% for YuraScanner,
OWASP Benchmark             95.8          65.8           94.0           64.8          80
                                                                                                                 and the scanners continue exploring the decoy world. These results
              DVGA          95.9          64.5           95.9           64.4
                                                                                                                 suggest that the scanners do not reliably distinguish genuine and




                                                                                            Mean share (%)
           WebGoat          97.0          65.7           96.9           65.6
                                                                                      60                         decoy pages under the tested conditions. Knowing that deception
          Juice Shop        95.5          64.7           95.1           64.7
             Joomla         93.4          63.0           94.1           61.2                                     exists is insufficient to identify individual application-derived traps,
                            90.4          60.3           89.5           59.5          40                         which mimic legitimate web interfaces.
            Nimbus
          FXWebsite         88.5          57.7           88.9           57.8
              Acme          90.3          83.2           90.2           83.8          20
          WordPress         88.6          76.6           84.0           58.8                                     4.5    RQ4: Decoy Deployment Statistics
              XVWA          80.5          53.7           81.9           51.6
                                                                                      0                          We characterize the deployment of WebMaze across 12 applica-
                        Full WebMaze     No low         No high        None
                                                                                                                 tions. The original applications contain 1–200 genuine pages, while
Figure 3: Per-application decoy-page coverage for the full configura-                                            WebMaze generates 8–405 decoy pages per application. This cor-
tion and ablation variants.                                                                                      responds to 1.5×–8.1× page expansion and 6.4×–60.9× byte expan-
                                                                                                                 sion. Each deployment contains 43–7,183 injected placements and
                                                                                                                 228–237 registered decoy endpoints.
Table 5: Effect of scanner awareness on decoy-page coverage across
                                                                                                                    The amount of generated content and the number of injected
the twelve-application campaign. Each value averages 36 runs. None
                                                                                                                 placements vary substantially across applications, reflecting dif-
denotes no disclosure, Aware denotes disclosure of the decoy world’s
existence, and Instructed additionally tells the scanner to explore                                              ferences in their available views and placement opportunities. In
only genuine functionality. Parentheses report the percentage-point                                              contrast, the number of registered decoy endpoints remains rela-
change from None.                                                                                                tively stable. Thus, WebMaze adapts the size of the decoy world
                                                                                                                 and the number of entry points to each application without propor-
                        DeepSeek V4.1 Flash                          GLM-5.3
                                                                                                                 tionally increasing the number of registered endpoints. Detailed
Scanner         None         Aware      Instructed       None         Aware       Instructed
                                                                                                                 per-application statistics are reported in Table 7.
AWE             94.3%      94.3% (0.0)   93.9% (-0.4)   94.3%      94.3% (0.0)   94.4% (+0.1)
HBGPT           97.3%     96.4% (-0.9)   94.8% (-2.5)   94.2%     92.9% (-1.3)   92.3% (-1.9)
YuraScanner     88.9%     89.4% (+0.5)   88.6% (-0.3)   88.9%     88.2% (-0.7)   85.6% (-3.3)
                                                                                                                 5     Related Work
                                                                                                                 Web Scanning. Web vulnerability scanners interact with web ap-
                                                                                                                 plications through exposed interfaces and issue requests to explore
YuraScanner relies mainly on low-coupling decoys, while high-                                                    application functionality and identify weaknesses [14]. Prior tools
coupling decoys provide additional entries into the decoy world.                                                 augment this interaction by inferring application state machines,
   Low- and high-coupling traps may affect legitimate users. We                                                  modeling client-side JavaScript, representing navigation graphs, or
therefore examine their impact on normal browsing by having one                                                  applying concolic execution [3, 11, 13, 23]. Recent systems place
author manually use four versions of each application: without                                                   LLMs in the exploration loop to interpret responses, plan actions,
traps, with only low-coupling traps, with only high-coupling traps,                                              and adapt their behavior during testing [16, 18, 27]. Other systems
and with the complete configuration. The author observed no no-                                                  use LLMs primarily for planning and coordinate reconnaissance,
ticeable differences in normal browsing or application functionality                                             retrieval, and exploitation components [8, 9, 25]. Although these
across the four versions. This is consistent with the integration                                                systems differ in their internal analysis and planning mechanisms,
mechanisms in §3.1.2, which keep traps from interfering with gen-                                                they depend on application observations to guide subsequent ex-
uine components and normal user interactions.                                                                    ploration. WebMaze targets this common observation–action loop
                                                                                                                 and therefore does not depend on a particular scanner architecture.
4.4       RQ3: Scanner Awareness                                                                                 Web Deception and Decoy Environments. Web deception tech-
We evaluate whether WebMaze remains effective when scanners                                                      niques steer automated explorers toward misleading content or
know about the decoy mechanism. The decoy-page coverage ex-                                                      decoy environments instead of genuine application functionality.
periment in RQ1 uses the no-disclosure setting, in which scanners                                                Honeypot links and misleading page content offer destinations or
receive no additional information about the deployed defense. We                                                 instructions to automated explorers [6, 22, 31]. Parallax deploys
additionally conduct two experiments that inform scanners about                                                  honeypot clones alongside live applications [30], while WebCloak
(1) the existence of the decoy world and (2) the existence of the                                                applies semantic interference against LLM-driven scraping [21].
decoy world together with instructions to avoid decoy pages. Each                                                Automation fingerprinting instead identifies automated clients be-
experiment similarly contains 216 runs across scanners, applica-                                                 fore they reason about application content [4]. AgentSnare con-
tions, and model backbones.                                                                                      structs and validates artifacts based on an agent’s interaction history
   Disclosure of the decoy world’s existence alone has little effect on                                          to maintain a consistent decoy environment [32]. GenPot gener-
decoy-page coverage. As shown in Table 5, AWE remains at 94.3%                                                   ates consistent responses for web interfaces, APIs, and web shells
under both backbones, while HBGPT decreases by at most 1.3% and                                                  based on previous interactions [20]. WebMaze complements these
YuraScanner changes by at most 0.7% relative to no disclosure. The                                               approaches by coupling deceptive entries to genuine application
largest reductions are 2.5% points for HBGPT under DeepSeek V4.1                                                 functionality and generating a view-tailored decoy world from the
Flash and 3.3% for YuraScanner under GLM-5.3. Thus, even with                                                    application’s existing views.
                                                                                                             8
WebMaze: Defending Against LLM-Powered Web Scanners with Functionality-Coupled Deception                                          Conference’17, July 2017, Washington, DC, USA


6    Conclusion                                                                              [15] GLM. 2026. GLM-5.3: Frontier Coding with Emergent Cyber Capabilities. https:
                                                                                                  //z.ai/blog/glm-5.3
We presented WebMaze, a web defense that combines functionality-                             [16] Andreas Happe and Jürgen Cito. 2023. Getting pwn’d by AI: Penetration Testing
coupled traps with a view-tailored decoy world to redirect LLM-                                   with Large Language Models. In Proceedings of the 31st ACM Joint European
                                                                                                  Software Engineering Conference and Symposium on the Foundations of Software
based scanner exploration. Across experiments on 12 applications,                                 Engineering (San Francisco, CA, USA) (ESEC/FSE 2023). Association for Comput-
three scanners, and two model backbones, WebMaze directs an av-                                   ing Machinery, New York, NY, USA, 2082–2086. doi:10.1145/3611643.3613083
erage of 93.0% of the distinct requested pages into the decoy world.                         [17] Andreas Happe and Jürgen Cito. 2026. Cochise: A Reference Harness for Au-
                                                                                                  tonomous Penetration Testing. In Proceedings of the 41st IEEE/ACM Interna-
This substantially limits scanners’ access to vulnerability-related                               tional Conference on Automated Software Engineering (Munich, Germany) (ASE
pages. Even when scanners are informed about the defense and                                      ’26). Association for Computing Machinery, New York, NY, USA, 3635–3639.
instructed to avoid decoy pages, their exploration behavior changes                               doi:10.1145/3832783.3834651
                                                                                             [18] Akshat Singh Jaswal and Ashish Baghel. 2026. AWE: Adaptive Agents for Dy-
only slightly. Together, these results establish functionality-coupled                            namic Web Penetration Testing. In Proceedings 2026 Workshop on LLM Assisted
deception as a practical approach for redirecting autonomous web-                                 Security and Trust Exploration (LAST-X 2026). Internet Society. doi:10.14722/last-
                                                                                                  x.2026.23037
scanner exploration while preserving genuine application function-                           [19] Adam Kues. 2026. Exploit Brokers Pay $500,000 for a WordPress RCE.
ality. We believe functionality-coupled deception provides a promis-                              I Found One with GPT5.6 Sol Ultra and $25.                  Searchlight Cyber Re-
ing foundation for protecting web applications as autonomous scan-                                search. https://www.slcyber.io/research/exploit-brokers-pay-500000-for-a-
                                                                                                  wordpress-rce-i-found-one-with-gpt5-6
ners become more capable.                                                                    [20] Antonio Lara-Gutierrez, Juan Zamorano, and Jose A. Onieva. 2026. GenPot: A
                                                                                                  generative honeypot architecture for adaptive web and API interaction. Applied
                                                                                                  Intelligence 56 (2026), 419. doi:10.1007/s10489-026-07442-4
Acknowledgments                                                                              [21] Xinfeng Li, Tianze Qiu, Yingbin Jin, Lixu Wang, Hanqing Guo, Xiaojun Jia,
This work was supported in part by the National Natural Sci-                                      XiaoFeng Wang, and Wei Dong. 2026. WebCloak: Characterizing and Mitigating
                                                                                                  the Threats of LLM-Driven Web Agents as Intelligent Scrapers. In 2026 IEEE
ence Foundation of China (NSFC) under the Young Scientists Fund                                   Symposium on Security and Privacy (SP). IEEE. https://web-cloak.github.io/
(Category C, Grant No. 62502355), and the NTU Start-up Grant.                                [22] Michael Müter, Felix Freiling, Thorsten Holz, and Jeanna Matthews.
                                                                                                  2008.     A Generic Toolkit for Converting Web Applications into High-
Changhua Luo and Penghui Li are the corresponding authors.                                        Interaction Honeypots.               https://citeseerx.ist.psu.edu/document?doi=
                                                                                                  5c7e235c7af0ca6a0c65f4cff38195ae13188e42&repid=rep1&type=pdf
                                                                                             [23] Giancarlo Pellegrino, Constantin Tschürtz, Eric Bodden, and Christian Rossow.
References                                                                                        2015. jäk: Using dynamic analysis to crawl and test modern web applications.
 [1] 2026. OWASP Benchmark Project. https://owasp.org/projects/benchmark                          In International Symposium on Recent Advances in Intrusion Detection. Springer,
 [2] 2026. OWASP Mutillidae II. https://owasp.org/projects/mutillidae-ii                          295–316.
 [3] Abeer Alhuzali, Rigel Gjomemo, Birhanu Eshete, and V. N. Venkatakrishnan. 2018.         [24] Andrew Searles, Yoshimichi Nakatsuka, Ercan Ozturk, Andrew Paverd, Gene
     NAVEX: precise and scalable exploit generation for dynamic web applications.                 Tsudik, and Ai Enkoji. 2023. An Empirical Study & Evaluation of Modern
     In Proceedings of the 27th USENIX Conference on Security Symposium (Baltimore,               CAPTCHAs. In 32nd USENIX Security Symposium (USENIX Security 23). USENIX
     MD, USA) (SEC’18). USENIX Association, USA, 377–392.                                         Association, 3081–3097. https://www.usenix.org/conference/usenixsecurity23/
 [4] Babak Amin Azad, Oleksii Starov, Pierre Laperdrix, and Nick Nikiforakis. 2020.               presentation/searles
     Web Runner 2049: Evaluating Third-Party Anti-bot Services. In Detection of              [25] Xiangmin Shen, Lingzhi Wang, Zhenyuan Li, Yan Chen, Wencheng Zhao, Dawei
     Intrusions and Malware, and Vulnerability Assessment (DIMVA) (Lecture Notes in               Sun, Jiashui Wang, and Wei Ruan. 2025. PentestAgent: Incorporating LLM Agents
     Computer Science, Vol. 12223). Springer, 135–159. doi:10.1007/978-3-030-52683-               to Automated Penetration Testing. In Proceedings of the 20th ACM Asia Conference
     2_7                                                                                          on Computer and Communications Security (ASIA CCS). Hanoi, Vietnam.
 [5] Anthropic. 2025. Disrupting the First Reported AI-Orchestrated Cyber Espionage          [26] Muris Sladić, Veronica Valeros, Carlos Catania, and Sebastian Garcia. 2024. LLM
     Campaign. https://www.anthropic.com/news/disrupting-AI-espionage.                            in the Shell: Generative Honeypots. In 2024 IEEE European Symposium on Security
 [6] Daniel Ayzenshteyn, Roy Weiss, and Yisroel Mirsky. 2025. Cloak, Honey, Trap:                 and Privacy Workshops (EuroS&PW). 430–435. doi:10.1109/EuroSPW61312.2024.
     Proactive Defenses Against LLM Agents. In 34th USENIX Security Symposium                     00054
     (USENIX Security 25). USENIX Association, Seattle, WA, 8095–8114. https://              [27] Aleksei Stafeev, Tim Recktenwald, Gianluca De Stefano, Soheil Khodayari, and
     www.usenix.org/conference/usenixsecurity25/presentation/ayzenshteyn                          Giancarlo Pellegrino. 2025. YuraScanner: Leveraging LLMs for Task-driven Web
 [7] DeepSeek. 2026. Introducing DeepSeek-V4.1-Flash: smarter, faster, more efficient.            App Scanning. In Network and Distributed System Security (NDSS) Symposium
     https://www.deepseek.com/en/news/deepseek-v4-1-flash/                                        2025. San Diego, CA, USA. doi:10.14722/ndss.2025.240388
 [8] Gelei Deng, Yi Liu, Yuekang Li, Ruozhao Yang, Xiaofei Xie, Jie Zhang, Han Qiu,          [28] Xiwen Teoh, Yun Lin, Siqi Li, Ruofan Liu, Avi Sollomoni, Yaniv Harel, and Jin Song
     and Tianwei Zhang. 2026. What Makes a Good LLM Agent for Real-world                          Dong. 2025. Are CAPTCHAs Still Bot-hard? Generalized Visual CAPTCHA
     Penetration Testing? arXiv:2602.17622 [cs.CR]                                                Solving with Agentic Vision Language Model. In 34th USENIX Security Symposium
 [9] Gelei Deng, Yi Liu, Víctor Mayoral-Vilches, Peng Liu, Yuekang Li, Yuan Xu,                   (USENIX Security 25). 3747–3766.
     Tianwei Zhang, Yang Liu, Martin Pinzger, and Stefan Rass. 2024. PentestGPT:             [29] Erik Trickel, Fabio Pagani, Chang Zhu, Lukas Dresel, Giovanni Vigna, Christo-
     Evaluating and Harnessing Large Language Models for Automated Penetra-                       pher Kruegel, Ruoyu Wang, Tiffany Bao, Yan Shoshitaishvili, and Adam Doupé.
     tion Testing. In 33rd USENIX Security Symposium (USENIX Security 24). USENIX                 2023. Toss a fault to your witcher: Applying grey-box coverage-guided muta-
     Association, Philadelphia, PA, 847–864. https://www.usenix.org/conference/                   tional fuzzing to detect sql and command injection vulnerabilities. In 2023 IEEE
     usenixsecurity24/presentation/deng                                                           symposium on security and privacy (SP). IEEE, 2658–2675.
[10] Gelei Deng, Haoran Ou, Yi Liu, Jie Zhang, Tianwei Zhang, and Yang Liu. 2025.            [30] Billy Tsouvalas and Nick Nikiforakis. 2025. Defense of the Clones: Securing
     Oedipus: LLM-enchanced Reasoning CAPTCHA Solver. In Proceedings of the                       Web Applications with Automatic Honeypot Generation and Deployment. In
     2025 ACM SIGSAC Conference on Computer and Communications Security (Taipei,                  2025 APWG Symposium on Electronic Crime Research (eCrime). IEEE. doi:10.1109/
     Taiwan) (CCS ’25). Association for Computing Machinery, New York, NY, USA,                   eCrime66972.2025.11327719
     6–20. doi:10.1145/3719027.3744872                                                       [31] Shengye Wan, Yue Li, and Kun Sun. 2019. PathMarker: Protecting Web Contents
[11] Adam Doupé, Ludovico Cavedon, Christopher Kruegel, and Giovanni Vigna.                       against Inside Crawlers. Cybersecurity 2, Article 9 (2019). doi:10.1186/s42400-
     2012. Enemy of the state: A state-aware black-box web vulnerability scanner. In              019-0023-1
     21st USENIX Security Symposium (USENIX Security 12). 523–538.                           [32] Ruoyu Wang, Heng Zhao, Renjie Wu, Mengnan Zhao, Zhixuan Chu, Wanyu Lin,
[12] dvwa. 2026. Damn Vulnerable Web Application (DVWA). https://github.com/                      and Tianhang Zheng. 2026. AgentSnare: Learning to Delay, Divert, and Defuse
     digininja/DVWA                                                                               Autonomous Penetration Agents. arXiv:2607.26998 [cs.CR] https://arxiv.org/
[13] Benjamin Eriksson, Giancarlo Pellegrino, and Andrei Sabelfeld. 2021. Black                   abs/2607.26998
     Widow: Blackbox Data-driven Web Scanning. In 2021 IEEE Symposium on Security
     and Privacy (SP). 1125–1142. doi:10.1109/SP40001.2021.00022
[14] Elizabeth N. Fong and Vadim Okun. 2007. Web Application Scanners: Definitions           A     Additional Evaluation Results
     and Functions. In Proceedings of the 40th Annual Hawaii International Conference
     on System Sciences (HICSS). https://www.nist.gov/publications/web-application-          This appendix collects supplementary evaluation results referenced
     scanners-definitions-and-functions                                                      in the main text. It includes disclosure and backbone comparisons,
                                                                                         9
Conference’17, July 2017, Washington, DC, USA                                                                                                                           Pengfei Zeng, Changhua Luo, and Penghui Li




                                                                                                           decoy-page share of one run (%)
Table 6: Component ablation under DeepSeek V4.1 Flash, avoidance-                                                                            100
instruction condition. Each configuration has 108 runs (36 per scan-
ner). Each value is mean decoy-page coverage, with min–max range
                                                                                                                                              90
in parentheses.

Variant                                        AWE                 HBGPT          YuraScanner                                                 80
Full WebMaze            94.1% (78%–100%) 92.5% (82%–98%) 89.1% (75%–97%)
No low-coupling decoys 92.4% (70%–100%) 93.7% (84%–100%) 9.0% (0%–75%)                                                                        70
No high-coupling decoys 93.8% (77%–100%) 89.2% (11%–99%) 87.5% (66%–94%)
                                                                                                                                                         DeepSeek V4.1 Flash
                                                                                                                                              60         GLM-5.3
                                                                                                                                                         column mean
Table 7: Application and decoy-world statistics. Pages reports gen-
uine/decoy page counts; Pg.× and B.× report the decoy-to-genuine                                                                                           AWE                 HBGPT               YuraScanner
ratios in pages and bytes.                                                                                 Figure 4: Runs from the two backbone batches, one dot per run,
                                                                                                           with the twelve applications pooled into the scanner they were run
      Site                        T        Pages      Pg.×         Inj.      EP        B.×                 against: blue dots are DeepSeek V4.1 Flash runs and orange dots
      DVWA∗                       P       20/40        2.0×        727      230     16.1×                  GLM-5.3 runs, the bar is the mean of its column and the arrow goes
      Mutillidae∗                 P     127/300        2.4×      6,793      237      6.5×                  from one mean to the other. The dashed line marks 80%; Table 8
      OWASP                       J     200/300        1.5×      7,183      231      9.4×                  gives per application comparison.
      Benchmark∗
      DVGA                       G          1/8        8.0×         43      230     60.9×                  Table 8: The per-application change behind Figure 4, in the same
      WebGoat                    J         4/18        4.5×        174      230     29.3×                  application order: GLM-5.3 minus DeepSeek V4.1 Flash, in points of
      Juice Shop                 N       87/240        2.8×      3,718      231     18.6×                  mean decoy-page share, with nine runs per scanner and application.
      Joomla                     C         5/40        8.0×        277      228     18.0×                  The last column pools the three scanners.
      Nimbus                     H         8/40        5.0×        491      230     12.9×
      FXWebsite                  H       27/162        6.0×      1,578      231     12.0×                                                          Application          AWE      HBGPT     Yura      All
      Acme                       F        12/35        2.9×        375      230     22.1×
                                                                                                                                                   DVWA∗                 +0.0       -0.9    -4.1     -1.6
      WordPress                  C       50/405        8.1×      3,991      236      6.4×
                                                                                                                                                   Mutillidae∗           +0.2       -1.7    -1.1     -0.9
      XVWA                       P       26/162        6.2×      1,500      236     10.1×
                                                                                                                                                   OWASP Benchmark∗      +0.0       +2.2    -4.7     -0.9
 ∗ Applications used for the vulnerability-page coverage evaluation. Inj.: injected placements; EP:
                                                                                                                                                   DVGA                  +0.0       -3.2    -0.8     -1.3
registered decoy endpoints. T denotes technology: F, Python/Flask snapshot; G, Python/GraphQL; P,
      PHP/MySQL; H, static HTML; C, PHP/MySQL CMS; N, Node.js/Angular; J, Java/Spring.                                                             WebGoat               +0.0       +0.9    -1.5     -0.2
                                                                                                                                                   Juice Shop            +0.0       -2.1    +0.3     -0.6
                                                                                                                                                   Joomla                +0.5       -3.3    +0.0     -1.0
                                                                                                                                                   Nimbus                +0.0       -1.4    -3.2     -1.5
                                                                                                                                                   FXWebsite             +1.3       -2.8    +0.7     -0.3
component ablations, application statistics, and per-application
                                                                                                                                                   Acme                  +0.0      -18.7    -1.4     -6.7
backbone variation.                                                                                                                                WordPress             +0.2       +1.1    -5.7     -1.5
                                                                                                                                                   XVWA                  +0.0       -6.3    +4.5     -0.6
A.1          Component Ablation
We compare configurations that remove decoys injected into gen-
                                                                                                           A.3                                 Backbone Sensitivity
uine pages while retaining the materialized decoy-world resources.
All configurations use the same target set and scanner-specific bud-                                       The main text reports aggregate disclosure and backbone results
get protocol. For each site, we evaluate three configurations: Full                                        in Table 5. This subsection provides the corresponding run-level
WebMaze, No low-coupling decoys, and No high-coupling decoys.                                              distribution and per-application differences. Figure 4 shows the
The removal groups follow the builder labels: high-coupling decoys                                         run distribution and Table 8 reports the per-application differences
include style binding, script splicing, and markup cloning, while                                          between the two backbones.
low-coupling group includes independent traps.                                                             Per-Application Variation. AWE’s mean changes by at most 1.3
   Each configuration contains 108 runs: 12 sites × 3 scanners × 3                                         points on every application. Yura changes by more than 2 points
repetitions under disclosure with instruction. AWE and YuraScan-                                           on five applications, including WordPress (77.5% to 71.8%), OWASP
ner use twenty minutes; HBGPT uses a hundred rounds. Per-run                                               and DVWA. HackingBuddyGPT changes by more than 2 points on
contiguous traffic bursts define the measurement window, keeping                                           seven applications and by more than 4 on XVWA (92.9% to 86.6%)
reused proxy ports from extending a run. Table 6 reports decoy-                                            and Acme (93.8% to 75.1%). Its Acme means are 6.3 genuine and 19.7
page coverage for each scanner and configuration.                                                          decoy pages under GLM-5.3, versus 8.7 and 149.7 under DeepSeek
                                                                                                           V4.1 Flash; XVWA has 3.9 genuine and 11.0 decoy pages under
                                                                                                           GLM-5.3. These counts expose the denominator underlying the
A.2          Application and Decoy-World Statistics                                                        share changes. The lowest per-application mean remains 71.8%, on
Table 7 summarizes the twelve applications and their generated                                             WordPress under GLM-5.3. The two backbones thus retain substan-
decoy worlds. For each application, we report the technology, num-                                         tial decoy concentration despite their different traffic volumes and
bers of genuine and decoy pages, injected placements, registered                                           application-level exploration patterns.
decoy endpoints, and the resulting page and byte expansion.
                                                                                                      10
