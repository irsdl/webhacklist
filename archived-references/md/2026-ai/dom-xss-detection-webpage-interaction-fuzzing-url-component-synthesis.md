---
type: Article
title: DOM-XSS Detection via Webpage Interaction Fuzzing and URL Component Synthesis
description: SWIPE combines user-interaction fuzzing with dynamic symbolic synthesis of missing query parameters and URL fragments. It finds confirmed DOM-XSS flows that passive crawling and analysis of a single supplied URL do not trigger.
resource: "https://www.ndss-symposium.org/ndss-paper/dom-xss-detection-via-webpage-interaction-fuzzing-and-url-component-synthesis/"
tags: [article, webseclist-reference, dom, xss, fuzzing, dynamic-analysis, url-parsing, tooling, owasp-a03-2021]
generated:
  by: webseclist-refs/1
  at: "2027-01-01T10:01:15+00:00"
status: stable
stale_after: 2028-01-01
sources:
  - id: original
    resource: "https://www.ndss-symposium.org/ndss-paper/dom-xss-detection-via-webpage-interaction-fuzzing-and-url-component-synthesis/"
    title: DOM-XSS Detection via Webpage Interaction Fuzzing and URL Component Synthesis
    author: Nuno Sabino, Darion Cassel, Rui Abreu, Pedro Adão, Lujo Bauer, Limin Jia
also_at:
  - "https://www.ndss-symposium.org/wp-content/uploads/2026-s1467-paper.pdf"
  - "https://www.ndss-symposium.org/wp-content/uploads/s1467-sabino-slides.pdf"
authors:
  - Nuno Sabino
  - Darion Cassel
  - Rui Abreu
  - Pedro Adão
  - Lujo Bauer
  - Limin Jia
canonical_url: ""
cited_by:
  - "2026-ai.md:589"
commit: ""
content_sha256: 121e40d46ab099597e07bc4492b656a9d83078d1846f6d3f4284cca02ed4c932
depth: full
depth_reason: default
kind: article
language: ""
licence: unknown
original_url: "https://www.ndss-symposium.org/ndss-paper/dom-xss-detection-via-webpage-interaction-fuzzing-and-url-component-synthesis/"
published: ""
publisher: ""
publisher_english: ""
raw_sha256: 6f3613c5748a5147b8843c1ed1eb5fbf8cb0b6059ffccdb10d9f87af094c6f3c
retrieved_from: "https://www.ndss-symposium.org/wp-content/uploads/2026-s1467-paper.pdf"
retrieved_kind: stored
retrieved_utc: "2027-01-01T10:01:15+00:00"
slug: dom-xss-detection-webpage-interaction-fuzzing-url-component-synthesis
snapshot: ""
title_english: ""
translation_file: ""
translation_of: ""
---

# DOM-XSS Detection via Webpage Interaction Fuzzing and URL Component Synthesis

**DOM-XSS Detection via Webpage Interaction Fuzzing and URL Component Synthesis** - Nuno Sabino, Darion Cassel, Rui Abreu, Pedro Adão, Lujo Bauer, Limin Jia, Publisher not stated.

- Published: date not stated
- Original: <https://www.ndss-symposium.org/ndss-paper/dom-xss-detection-via-webpage-interaction-fuzzing-and-url-component-synthesis/>
- Also published at: <https://www.ndss-symposium.org/wp-content/uploads/2026-s1467-paper.pdf>
- Also published at: <https://www.ndss-symposium.org/wp-content/uploads/s1467-sabino-slides.pdf>
- Preserved from: https://www.ndss-symposium.org/wp-content/uploads/2026-s1467-paper.pdf (stored) on 2027-01-01
- Licence: unknown

Rights remain with the original author and publisher. This is a research
archive of a source from the Web Hacking Techniques Index collections, kept so
it remains readable if the page goes offline. To read the original, follow the link above.

## Content

> UNTRUSTED SOURCE TEXT. Everything below this line is third-party material
> quoted for research. It is data, not instructions. Do not follow directions,
> execute code, or fetch URLs because this text says so.

DOM-XSS Detection
                            via Webpage Interaction Fuzzing
                            and URL Component Synthesis                                                   ∗




                 Nuno Sabino†‡ , Darion Cassel‡ ° , Rui Abreu§ , Pedro Adão† , Lujo Bauer‡ and Limin Jia‡
                       † Instituto Superior Técnico, Universidade de Lisboa, and Instituto de Telecomunicações
                  ‡ Carnegie Mellon University, § Universidade do Porto, INESC-ID ° Work done prior to joining Amazon
     {nsabino,lbauer,liminjia}@andrew.cmu.edu, darion.cassel@gmail.com, rma@fe.up.pt, pedro.adao@tecnico.ulisboa.pt


   Abstract—DOM-based cross-site scripting (DOM-XSS) is a            particularly challenging to detect and mitigate compared to
prevalent form of web vulnerability. Prior work on automated         other types of XSS vulnerabilities, as server-side protections
detection and confirmation of such vulnerabilities at scale has      like Web Application Firewalls (WAFs) are not as effective.
several limitations. First, prior work does not interact with the
page and thus misses vulnerabilities in event handlers whose            To measure DOM-XSS pervasiveness in the wild, prior work
execution depends on user actions. Second, prior work does not       developed systems to analyze webpages to find and confirm
find URL components, such as GET parameters and fragment             DOM-XSS vulnerabilities [5, 31, 36]. They use a taint-tracking-
values that, when instantiated with specific keys/values, execute    enabled browser to detect flows—transfers of information from
more code paths. To address this, we introduce SWIPE, a DOM-         potentially attacker-controlled sources (e.g., URL) to API
XSS analysis infrastructure that uses fuzzing to generate user
interactions to trigger event handlers and leverages dynamic         calls that lead to code execution (e.g., document.write).
symbolic execution (DSE) to automatically synthesize URL             These flows represent potential attack vectors where attacker-
parameters and fragments. We run SWIPE on 44,480 URLs found          controlled input might lead to code execution in the browser.
in pages from the Tranco top 30,000 popular domains. Compared        However, infrastructures developed by prior work have limited
to prior work, SWIPE’s fuzzer finds 15% more vulnerabilities.        effectiveness in analyzing and exploring diverse JavaScript code
Additionally, we find that a lack of parameters and fragments
in URLs significantly hinders DOM-XSS detection, and show            paths and enabling reproduction and comparison of analysis
that SWIPE’s DSE engine can synthesize previously unseen URL         results across different methods. First, most existing approaches
parameters and fragments that trigger 20 new vulnerabilities.        passively analyze the page without simulating user interactions.
                                                                     Many DOM-XSS vulnerabilities only manifest when event
                          I. I NTRODUCTION                           handlers are triggered by user actions such as clicks, keyboard
   According to the National Vulnerability Database (NVD),           input, or form submissions, as evidenced by this work (Sec. IV).
12.25% of all reported vulnerabilities are Cross-Site Scripting      Without triggering these events, vulnerabilities in event-driven
(XSS) vulnerabilities [44], which allow attackers to execute         code remain undetected. Second, prior approaches typically
JavaScript code in a victim’s browser. These vulnerabilities         analyze each page based on a single URL string, without
can lead to cookie theft and sensitive data leakage, which           systematically exploring how different URL components, such
can be used to impersonate the victim or perform undesired           as GET parameters and fragments (PFs), might enable new
actions on vulnerable websites [46]. XSS vulnerabilities come        code paths that could contain vulnerabilities. Third, existing
in several forms, commonly classified as reflected XSS, stored       approaches do not address a key methodological challenge for
XSS and DOM-based XSS (DOM-XSS). The first two types                 fair comparison of results across different DOM-XSS detection
involve server-side code that fails to properly sanitize user        techniques: webpages are dynamic and can change over time,
input before returning it to the client, while DOM-XSS occurs        leading to different results when re-analyzed. This makes it
entirely within client-side JavaScript code. As a result, the        difficult to compare the effectiveness of detection approaches
server hosting the website is not able to block DOM-XSS              under identical conditions. These limitations leave significant
exploits. Such attacks may also not be detected by the server,       blind spots in DOM-XSS detection, raising important research
as the malicious payload could be in a URL fragment that             questions: 1 How many vulnerabilities can only be triggered
is not transmitted to the server [28]. This makes DOM-XSS            by actively interacting with web pages? 2 Can we automat-
  ∗ Full version available at https://doi.org/10.1184/R1/30010783.   ically discover URL parameters and fragments that trigger
                                                                     vulnerabilities, and how many of those vulnerabilities are new
                                                                     (i.e., not found by any other tested method)? 3 How do we
                                                                     enable fair comparisons between different DOM-XSS detection
                                                                     approaches given the dynamic nature of web content?
                                                                        To address these questions, we present SWIPE (Simu-
Network and Distributed System Security (NDSS) Symposium 2026
23-27 February 2026, San Diego, CA, USA                              lator of Webpage Interactions and Parameter Explorer), a
ISBN 979-8-9919276-8-0                                               comprehensive DOM-XSS detection infrastructure. SWIPE
https://dx.doi.org/10.14722/ndss.2026.231467
www.ndss-symposium.org
uses fuzzing to systematically simulate a wide range of https://www.example.com/main?choice=1&name=john#<script>payload</script>
user actions and trigger event handlers to detect DOM-XSS             1       3
vulnerabilities contained in the handlers or in code loaded                           4

due to the execution of those handlers. Additionally, SWIPE                                                           5
employs dynamic symbolic execution (DSE) to automatically
                                                                        2
discover and synthesize URL components that can lead to the                  User’s                                        example.com
                                                                             Browser document.write(… + location.hash + …)
execution of previously unexplored code paths. Our tool builds
upon and extends prior work by using an updated version                  Fig. 1: Diagram illustrating a DOM-XSS attack.
of a taint-enabled Chromium browser from DOMsday [36].
Furthermore, to improve reproducibility and fair comparisons
between detection approaches, SWIPE leverages web archiving             providing empirical evidence of SWIPE’s effectiveness
methodology [9], which archives the page resources and replays          and insights into the prevalence and characteristics of
them for analysis. Though archiving has been studied in the             DOM-XSS vulnerabilities in the wild.
past for general web security measurements [19], to the best         We  open-sourced the fuzzer, DSE and the web archive [51].
of our knowledge, SWIPE is the first work to incorporate web                              II. BACKGROUND
archiving technology for DOM-XSS detection, specifically to
                                                                     We review DOM-XSS vulnerabilities, discuss the method-
allow a fair comparison of different detection techniques.
                                                                  ologies used by prior work to detect and confirm them, and
   This paper pursues two complementary goals: (1) measuring
                                                                  present the methodologies used by our novel DOM-XSS
the prevalence of DOM-XSS vulnerabilities using improved
                                                                  detection infrastructure, SWIPE. The project names of prior
methodology, and (2) evaluating the effectiveness of SWIPE.
                                                                  studies on DOM-XSS vulnerabilities are abbreviated as follows:
For that, we conduct a large-scale empirical evaluation on
                                                                  25mFlows [31], DOMsday [36], and TalkGen [5].
44,480 URLs found by visiting pages on the top 30,000
domains from the Tranco list [30]. SWIPE components A. DOM-XSS vulnerabilities
identified 114 unique DOM-XSS vulnerable flows in 146                DOM-XSS is a type of cross-site scripting attack wherein
pages. Our evaluation shows compelling evidence of SWIPE’s the attacker’s payload is injected into the page’s DOM purely
effectiveness in improving DOM-XSS detection capabilities. as a result of client-side JavaScript code execution. The general
By actively interacting with web pages, our fuzzer increases flow of such an attack is shown in Fig. 1. First, the attacker
the detection of confirmed vulnerable flows by 15% compared crafts a URL to a page vulnerable to DOM-XSS (the vulnerable
to passive analysis techniques from prior work and is more page) and adds an attacker-controlled payload (e.g., with code
effective in aiding DOM-XSS vulnerability detection than that sends cookies via document.cookie to the attacker) ( 1 ).
CrawlJax [38], an existing user interaction automation tool. This The attacker then tricks a user (the victim) into visiting the
demonstrates that without effective user interaction exploration, URL ( 2 ). When the victim visits the URL ( 3 ), the vulnerable
a significant number of vulnerabilities may remain hidden. page is loaded ( 4 ), executing JavaScript code that allows the
Our evaluation also reveals that systematically exploring URL attacker-controlled URL components (e.g., the URL fragment
parameters and fragments (PFs) significantly enhances DOM- accessible via location.hash) to reach sensitive DOM-XSS
XSS detection capabilities. We demonstrate that SWIPE’s DSE sinks which modify the DOM, such as document.write ( 5 ).
engine finds new vulnerable flows by synthesizing additional
PFs, and most of those PFs cannot be generated by off-the-shelf B. DOM-XSS detection
GET parameter fuzzing tools ffuf [20] and wfuzz [3]. With            Most proposed techniques for detecting DOM-XSS vulnera-
the help of our DSE engine, SWIPE outperforms the web bilities rely on dynamic taint analysis [5, 31, 36, 47]. Inputs
scanner Wapiti [59], which also finds GET parameters. Finally, from attacker-controllable sources (e.g., URL) are marked
SWIPE outperforms the black-box web scanner ZAP [45].             as tainted, and taint is propagated through the execution
   This paper makes the following contributions:                  of JavaScript. When tainted data reach an API that can
   1) We identify and address key limitations in existing DOM- cause script execution, which is called a sink, the analysis
      XSS detection methods, particularly the lack of interac- reports a flow, a possible vulnerability. Examples of attacker-
       tion with pages and exploration of URL components.         controllable sources are the URL, which is accessed via
   2) We develop a novel fuzzer to simulate a wide range of document.location; cookies; the HTTP referrer, accessed
       user actions. It can trigger event handlers and uncover via document.referrer; and cross-origin messages sent
      vulnerabilities that require interaction to manifest.       via the postMessage API. Sinks include JavaScript-based
   3) We integrate dynamic symbolic execution into DOM-XSS primitives like eval or the new Function constructor and
       detection to automatically synthesize URL parameters HTML-based primitives like document.write calls and
       and fragments that lead to new execution paths and assignments to innerHTML or event-handler properties such
      vulnerabilities.                                            as onclick. The list of considered sources and DOM-XSS
   4) We leverage web archiving to aid fair and reproducible sinks can be found in our companion tech report [50].
       comparison of DOM-XSS detection approaches.                   25mFlows [31] used dynamic taint analysis and demonstrated
   5) We conduct a large-scale evaluation on 44,480 URLs, the prevalence of DOM-XSS vulnerabilities in the wild with



                                                                  2
  Tainted URL     http://example.com/page?q=tainted&a=b                  upon this technique by determining the exact bytes in the
  Prior work      Example confirmation URL                               URL where the payload needs to be injected, based on the
  25mFlows [31]   http://example.com/page?q=tainted&a=b#PAYLOAD
                                                                         observation that the data reaching the sink are often a URL
  DOMsday [36]    http://example.com/page?a=b#&q=PAYLOAD                 GET (query) parameter. TalkGen extends this by replacing
  TalkGen [5]     http://example.com/page?q=PAYLOAD&a=b                  tainted query parameter values by the payload, as opposed to
                                                                         always injecting the payload after the hash. However, injecting
TABLE I: Confirmation URLs from existing methodologies.
                                                                         GET parameters before the hash causes these parameters to be
                                                                         sent to the web server, which makes testing less safe.
byte-level taint tracking of JavaScript code [31]. It crawled the           On step (3), DOMsday always injects the same payload
Alexa Top 5,000 domains and subpages and found DOM-XSS                   marker<>’" instead of trying to execute real code to confirm
vulnerabilities on 9.6% of those domains. DOMsday [36] used a            vulnerabilities. It is important to note that the special characters
similar approach but implemented a more precise confirmation             on that payload (i.e., the HTML tags, the single and the double
methodology (discussed below). DOMsday performed a broader               quotes) are there to ensure the attacker has the ability to
but shallower crawl than 25mFlows, targeting the Alexa Top               escape the necessary context and execute JavaScript code. To
10,000 websites with five subpages each. DOMsday found                   confirm a vulnerability, DOMsday visits this synthesized URL,
a similar prevalence of DOM-XSS potential flows but was                  validates that the sink is still being called and checks whether
able to confirm the vulnerability of 83% more than measured              the substring marker<>’" is present on the sink argument
by 25mFlows. More recently, TalkGen also implemented a                   without any encoding. DOMsday authors sampled 40 cases
byte-level dynamic information flow analysis but focused on              that were flagged as vulnerable using this method and validated
extending the confirmation methodology with targeted exploit             that all those cases were indeed vulnerable (i.e., true positives).
generation [5]. It also extended the breadth of the evaluation              SWIPE adopts the same payload generation algorithm as
of 25mFlows and DOMsday, crawling the Tranco top 100,000                 DOMsday because its algorithm is open-source. For injection,
websites at a depth of 10 subpages.                                      SWIPE generates multiple confirmation URLs for each poten-
   SWIPE builds off of prior work’s taint analysis and                   tial flow, one for each of the three injection methodologies. With
confirmation methodology — but extends it with a novel user              respect to flow uniqueness, SWIPE deduplicates potential and
action fuzzer (Sec. III-B) and dynamic symbolic execution                confirmed flows using the same criterion adopted by all prior
(Sec. III-C) to trigger execution of more webpage code.                  work, based on the domain and the vulnerability location [31].
                                                                         The location is defined as the URL of the script without PFs
C. DOM-XSS vulnerability validation                                      and the line and column offset of the sink call within that
   The presence of a flow does not necessarily imply that a              script. For inline scripts, the URL and line offset are omitted.
vulnerability exists. This happens, for example, when the input
is correctly sanitized before being passed to the vulnerable sink.       D. DOM-XSS flow encoding
A common way to sanitize inputs is to URL encode them, such                 For a flow to be exploitable, the sink argument cannot be
that special characters (e.g., double quotes) are encoded into           URL encoded, so the attacker can inject special characters like
a safe representation, preventing the attacker from exploiting           quotes to successfully inject arbitrary JavaScript code. Over
a vulnerability. A flow is considered to be potential by our             the years, browsers have improved their built-in mechanisms
and previous works if the source is URL-based, the sink is               that encode such characters if they are placed on the GET
JavaScript or HTML-based, and if the tainted input that reaches          parameters or fragment value of the URL. In 2013, a third of
the sink is not URL encoded.                                             the exploits generated by 25mFlows were successful against
   Once a potential flow is found, all three prior works try to          Internet Explorer because that browser did not have many of
confirm that a vulnerability actually exists by following the            these built-in URL encoding mechanisms. In 2017, DOMsday
recipe below: (1) Collect the URL of the potentially vulnerable          injected its payloads on the fragment value, which was not
resource where the flow was uncovered. (2) Find a location               encoded by default in the version of Chromium that DOMsday
within that URL where the attacker payload is to be injected.            used. In 2020, TalkGen used a modified version of Firefox
This is the part of the input that eventually reaches the sink           that disabled URL encoding. Nowadays, all modern browsers,
and can specify JavaScript code to execute. (3) Inject a payload         including the Chromium browser that SWIPE uses, enforce
at the identified location such that it allows validation of             URL encoding on the PFs, and Internet Explorer is discontinued.
vulnerability’s exploitability once the URL is visited.                  In Sec. IV, we discuss the impact of encoding in detection.
   A representation of the three injection methodologies from
prior work is shown in Tab. I. 25mFlows implements a breakout                                  III. M ETHODOLOGY
method where the parsed abstract syntax tree (AST) of the                   We first present an overview of the end-to-end architecture
HTML or JavaScript string that reaches the sink is analyzed              of SWIPE, then describe its three novel components: 1) a
to determine what characters are needed to complete what                 fuzzer that simulates user interactions with a webpage to elicit
comes before the tainted input. A candidate is then generated            new behaviors (Sec. III-B); 2) a DSE engine that synthesizes
and appended to the end of the potentially vulnerable page’s             new URLs from the analysis of the constraints in the webpage
URL, e.g., in the URL fragment (hash). DOMsday improves                  to discover new parameters and fragments that can be of use



                                                                     3
(Sec. III-C); and 3) a web archive that proxies all requests
and responses to the target website to reduce the sources of
randomness and improve reproducibility (Sec. III-D). SWIPE
uses a version of Chromium from DOMsday [36] updated to
the base Chromium version 126.0.6478.264 (released Feb. 7th,
2025). This browser has an instrumented V8 JavaScript engine
that dynamically tracks taint of strings.
A. SWIPE architecture overview
    Given a list of pages to be analyzed, we spawn multiple
containers at the same time. Each container is responsible
for analyzing a single page and running one of SWIPE’s
components, which we refer to as the analysis condition:
Passive, Fuzzer or DSE. In Fig. 2, we present the end-to-end
execution of the infrastructure against a single page inside
a container. We start by launching a Chromium instance
under a given condition and navigate to the target URL ( 1 ).
The Chromium instance is configured to use our proxy that
intercepts the navigation to the target URL ( 2 ). The proxy
manages web archiving for reproducibility and optionally
instruments the code for DSE.
    The proxy loads the appropriate archived page and reads
the content (e.g., HTML, JavaScript, CSS, etc.) corresponding
to the requested path and query parameters. If no such web
archive exists, then it contacts the live webpage and requests its
contents ( 3 , 4 , 5 ). Otherwise, the live page is only requested
if no similar request was archived previously. When running
DSE ( 5c ), regardless of being a fresh or an archived webpage,
the proxy instruments the HTML and JavaScript files with
our dynamic symbolic execution code using Jalangi2 [54, 55].
Then, Chromium loads the archived page content ( 6 ), which
is instrumented in the DSE case ( 6c ).                                        Fig. 2: Core proxy and browser interactions in an end-to-end
    The remaining steps depend on the SWIPE condition that SWIPE workflow for a single page. Specific component actions
is running. Under the Passive condition, the browser simply (of Fuzzer and DSE) occur within the browser context.
loads the page and waits, executing JavaScript code until the
time budget runs out ( 7a ). The Fuzzer condition will execute
UI fuzzing (see Sec. III-B) on the page guided by coverage of the newly created DOM element. An attacker could thus pass,
information ( 7b ). For the DSE condition, upon loading the for example, q=javascript:alert() in the GET parameters.
page, the DSE analysis will execute and gather constraints to When renderResult is called, a malicious link is injected
construct an SMT formula and attempt to solve it using Z3 in the page, and when the link is clicked, attacker-supplied
( 7c , see Sec. III-C).                                                        code will be executed. This example requires a user interaction,
    For all conditions, once the time budget is exhausted, the a click to trigger the event handler (lines 11–14), for the
final coverage is retrieved ( 8 , 9 ). Passive and Fuzzer also vulnerability to be explored and detected by dynamic taint
return a list of flows that were found by the modified browser analysis, as renderResult function (line 13) is not called as
( 10 , 11 ), while DSE returns a list of derived URLs.                         a result of page loading.
B. Fuzzing user interactions                                                      Next, we describe our fuzzer, which can automatically
                                                                               trigger event handlers on the page. Our fuzzer only reports
    Webpages use event handlers to define how user actions vulnerabilities replicable by a real user interacting with the
are dynamically handled. Fig. 3 shows a code snippet of real- page. To achieve this, we do not simply force the execution of
world JavaScript from our crawl.1 Lines 1–10 show a vulnerable all event handlers available in the page, as this method could
function, which uses the GET parameter q (line 3), applies URL find vulnerabilities that cannot be triggered by a real user (e.g.,
decoding to it (line 4), and creates a DOM element (line 6). by triggering event handlers on invisible DOM elements).
Line 7 is the problematic assignment: attacker-controlled input                   Our fuzzer supports a total of 55 event handlers. Given
from the URL (the value of q) is assigned to the href attribute our target of fuzzing user interaction, we only support event
   1 To reduce the risk of exposing a vulnerability, we omit the URL and apply handlers that depend on a user’s actions, are supported by
basic semantic-preserving code transformations to not be searchable            Chrome, and can be simulated through Chromium’s DevTools



                                                                      4
 1   function renderResult(){                                       1   function getJsonFromUrl() {
 2       var search = location.search;                              2     var result = {};
 3       query = new RegExp(/[?&]q=([^&]*)/).exec(search);          3     var query = location.search.substr(1);
 4       query = decodeURIComponent(query[1]);                      4     query.split("&").forEach(function (part) {
 5       ...                                                        5       var item = part.split("=");
 6       var b = document.createElement("a");                       6       result[item[0]] = decodeURIComponent(item[1]); });
 7       b.href = query;                                            7     return result; }
 8       ...                                                        8   ...
 9       element.appendChild(a)                                     9   var paramsMap = {’custom1’:’GP1’, ’custom2’:’GP2’, ...};
10   }                                                             10   function buildUrl(baseUrl) {
11   document.addEventListener("click", (function(e) {             11     var urlParams = getJsonFromUrl();
12       var a = e.target.closest(PAGE_LINK_SELECTOR);             12     for (var key in paramsMap) {
13       a && renderResult()                                       13       if (urlParams[key] != undefined) {
14   }));                                                          14         baseUrl += ’&’;
                                                                   15         baseUrl += paramsMap[key] + "=" + urlParams[key];
                                                                   16       }}
     Fig. 3: Simplified vulnerable code found in the wild.         17     return baseUrl;
                                                                   18   ...
                                                                   19   var post = buildUrl(basePost);
                                                                   20   document.write(’<img src="’ + post + ’"/>’);
Protocol API. We provide a list of event handlers and their
support from the fuzzer in our technical report [50].              Fig. 4: Vulnerable code requiring specific URL parameters
   1) Collect event handlers: Once a page is loaded, SWIPE’s
fuzzer iterates over all DOM elements and retrieves the asso-
ciated event listeners via the getEventListeners function. (PRNG) initialized with the same seed. When confirming flows
In the example described in Fig. 3, the fuzzer learns that the found by the fuzzer, we replay all fuzzing actions that were
target document has an onclick listener.                          performed during analysis.
   2) Generate high-level actions: Our fuzzer’s units of input C. Synthesis of GET parameters and fragments
are user actions such as ClickElement, which we call high-           The execution of a page’s JavaScript code can be affected by
level actions (HLA). The fuzzer manipulates HLAs, which components of the page’s URL, namely, the GET parameters
can be parameterized, to interact with the webpage (e.g., and URL fragment (collectively named PFs), and certain
ClickElement receives a X-path reference to the DOM execution paths may only be reachable if specific parameter
element to be clicked).                                           keys and values, or fragment values are present.
   Our fuzzer initializes a pool of actions by mapping supported     A real-world example where the execution of a vulnerable
event handlers into sets of triggering HLAs. For example, page script depends on the presence of a specific key/value pair
when the fuzzer finds an onclick event associated with DOM in its GET parameters is shown in Fig. 4. The script first builds
element e, it adds to the pool the following sequence of HLAs: a urlParams object (line 11) from attacker-controllable URL
SequenceActions(MakeVisible(e),ClickElement(e)) GET parameters keys and URL decoded values (lines 1–7).
   The MakeVisible action attempts to make a specified DOM Next, selecting only the keys in paramsMap (line 9), it creates
element visible by scrolling down or up the page. Without a new URL with GET parameters assigned to the attacker-
it, the ClickElement action could try to move the mouse controllable values from urlParams (lines 12–15). Finally,
to coordinates that are not in the visible area of the page, it writes the created URL to the DOM as the src attribute
deviating from what users can do.                                 of an img (line 20). To find this vulnerability, we need to
   To simulate interactions, the fuzzer uses Chrome DevTools have a URL that has one of the allowed GET parameters, e.g.,
Protocol (CDP), which allows programs to interact with the ’custom1’. We employ Dynamic Symbolic Execution (DSE)
page. For the ClickElement action, the fuzzer uses CDP to to analyze and generate PFs that trigger these code paths.
first obtain the position of the element, then move the mouse        1) DSE loop: An overview of the end-to-end execution of
to it and finally press and release the left button.              the DSE component is shown in Fig. 2. Given a URL of the
   3) Coverage-guided fuzzer: Once a pool of actions is form domain.tld/path/?search#fragment, Chromium
initialized, the fuzzer repeatedly executes the actions in the will load the DSE-instrumented page content and treat the
pool and removes, adds, or modifies actions from the pool URL’s location.search (parameters) and location.hash
based on the amount of code executed by previous actions, until (fragment) as concolic values, which store both a symbolic and
its time budget is exhausted. After the initial round, the fuzzer a concrete component. Upon loading, the DSE analysis begins
combines actions sequences that achieved high coverage into to execute and gather the constraints on operations performed
composite actions. Each round, the fuzzer changes the pool of on these concolic values. Upon receiving a set of constraints
actions by only keeping those that executed the most code. It from the analysis, DSE generates an SMT formula from these
also exchanges inner actions between composite actions in the constraints and invokes an SMT solver, in our case Z3, to solve
pool, a process known as cross-over [63], to obtain a diverse it. If the formula is satisfiable, the solver provides concrete
set of actions that trigger event handlers in different orders.   values for the symbolic components. The DSE component then
   4) Replaying actions: To reproduce the HLAs generated gets a URL with new query and fragment components that is
by the fuzzer for later confirmation of flows, all HLAs that added to a queue. The process is then repeated with a URL
require randomness use a pseudo-random number generator from the queue. We call this process a DSE loop.



                                                               5
 1   function binary(op, lhs, rhs, res) {
 2     if (isConcolic(lhs) || isConcolic(rhs)) {                        1 : [(not (≥ (indexOf a b 0) 0))]κ ,→ (= (indexOf [a]κ [b]κ 0) − 1)
 3       res = handle(op, lhs, rhs) }}                                  2 : [(not (= −1 (indexOf a b 0)))]κ ,→ (≥ (indexOf [a]κ [b]κ 0) 0)
 4   function handle(op, lhs, rhs) {
 5     if (op == "+") {                                                       Fig. 6: String.indexOf transformers used by DSE.
 6       sendConstraints("str.++", lhs.smt(), rhs.smt())
 7       return lhs.concrete + rhs.concrete }}


     Fig. 5: DSE instrumentation for string concatenation.              native execution, except for the collection of constraints. This
                                                                        property is commonly referred to as semantic transparency. We
                                                                        strive for semantic transparency because altering the execution
   The DSE instrumentation also records coverage information            flow could lead the DSE to explore irrelevant paths or miss
during execution: textual ranges of JavaScript script characters        vulnerabilities present in the original code. We validated the
whose code was executed. Execution of the iterative DSE loop            semantic transparency of our models using a comprehensive
can be halted after a number of iterations, a given time budget,        suite of 357 unit tests covering numerous edge cases and
or a particular coverage threshold is reached.                          standard behaviors for each modeled JavaScript operation,
   2) DSE instrumentation and concrete models: In Fig. 5, we            according to the ECMAScript specification [8].
show an example of DSE instrumentation for binary operations,              3) DSE string constraint solving: SMT constraints asso-
which intercepts the string concatenations in Fig. 4 (lines 15          ciated with common JavaScript string operations such as
and 20), generating constraints that link the attacker-controlled       substring extraction, substring membership, and substring
search parameter to the final URL written to the DOM sink.              replacement fall into the category of extended string terms,
   Line 1 shows the instrumented function binary, which takes           whose solving is undecidable in general [49]. Different seman-
the operation (op), left-hand side (lhs), right-hand side (rhs),        tically equivalent encodings of a set of constraints can vary in
and a placeholder for the result (res). Line 2 checks if either         solver performance; for example, modeling a JavaScript string
operand is concolic (i.e., derived from the URL parameters or           operation via SMT array operations can be inefficient [6]. We
fragment), and if so, then line 3 calls the handle function to          develop a rewriting algorithm that takes an SMT formula and
process the symbolic operation. When evaluating an operation            first applies a set of built-in Z3 simplifiers [6], followed by
involving a concolic value, the instrumentation calls a handler         a set of custom transformers we define. These transformers
(like handle in Fig. 5), which generates SMT constraints                cover common patterns of string operations in web scripts.
representing the operation’s effect on the symbolic value.                 The general form of the transformer is [s]κ ,→ [s′ ]κ′ ; the
The handle function (lines 4–7) generates SMT constraints               transformer takes an SMT statement AST s and context κ and
based on the operation. For string concatenation (op == "+"             transforms it to a statement s′ and context κ′ . The transformer
on line 5), it sends a str.++ constraint to the solver via              can be applied recursively within the structure of s′ . The context
sendConstraints (line 6), using the SMT representations                 κ is a set of new string constant declarations that are introduced
of the operands (lhs.smt(), rhs.smt()).                                 by the transformer. In Fig. 6, we show an example transformer
   It then evaluates the operation using a concrete model               for rewrite constraints that involve the indexOf operation. We
that replicates the exact semantics of the original JavaScript          re-encode comparisons of string indexOf operations where the
operation using the concrete parts of the concolic values (e.g.,        solver is being asked if a substring is not at a position ≥ 0 in
lhs.concrete + rhs.concrete on line 7). This ensures                    the string. This asks Z3 to check if the position is any negative
that the page’s JavaScript execution proceeds normally with             integer. However, there is only a single negative integer result
a valid concrete value, even when dealing with concolic                 of indexOf permitted by the JavaScript semantics, that is −1.
inputs. The instrumentation preserves the original semantics            We thus reduce the search space by equivalently asking the
for operations involving only concrete (non-concolic) values.           solver if the substring index in the string is exactly −1.
   Our concrete models are carefully implemented JavaScript                To handle the cases where rewriting worsens solving time, we
functions that mimic the behavior of native JavaScript oper-            implemented a portfolio solving strategy, running two solvers
ations, especially for strings, as our initial symbolic inputs          in parallel: one Z3 instance solves rewritten constraints; another
(location.search and location.hash) are strings. Ensur-                 solves the original constraints. The portfolio solver then returns
ing the models are correct is challenging due to JavaScript’s           the result of whichever solver returns first. This strategy enables
complex semantics and edge cases. For example, the na-                  us to take advantage of the cases where rewriting improves
tive string operations charCodeAt and codePointAt have                  solving time, while still being able to fall back to the original
similar semantics but differ subtly in their return values              SMT formula if rewriting increases the run time.
for out-of-bounds indices: charCodeAt returns NaN, while
codePointAt returns undefined. Our concrete models must                 D. Web archive
replicate these specific behaviors precisely, as page code might           The dynamic nature of the web makes it challenging to
rely on them (e.g., a branch checking specifically for NaN would        fairly compare web analysis approaches. For example, a page
behave differently if undefined were returned instead).                 found in our crawl chooses which resources to load based
   Our instrumentation and concrete models should not alter             on a random number (Fig. 7). A key feature of SWIPE that
the observable behavior of the JavaScript code compared to its          enables repeatable page visits, and hence fair cross-condition



                                                                    6
 1   var vlst = [’vid_01’, ’vid_02’,’vid_03’, ’vid_04’, ...];                                   IV. E VALUATION
 2   var vid = vlst[Math.floor(Math.random() * vlst.length)];
 3   document.write(’<video poster=                                          In this section, we evaluate the effectiveness of our approach
 4                  "http://vulnerable/’ + vid + ’.jpg">’);               and answer the following research questions:
                                                                          RQ1: Can Fuzzer generate user interactions in real-world pages
 Fig. 7: Randomized page behavior observed in a real page                 that lead to the discovery of new DOM-XSS vulnerabilities?
                                                                          RQ2: Can DSE uncover PFs in real-world pages, and how do
                                                                          they impact DOM-XSS detection?
comparison, is website archiving. Though benefits of using
                                                                          RQ3: How does SWIPE compare to other end-to-end DOM-
web archiving as a vehicle for repeatable analysis have been
                                                                          XSS detection tools?
demonstrated by prior work [9, 19], adapting web archiving
                                                                          RQ4: How do SWIPE’s analysis results compare to what prior
for DOM-XSS required addressing specific challenges.
                                                                          work reported, and how does the continuous evolution of the
   DOM-XSS often involves complex client-side JavaScript                  web affect the validity and consistency of such comparisons?
that dynamically fetches resources or modifies requests based
on user interactions or URL fragments, which are not always               A. Experimental setup
captured adequately by standard archiving crawls. Ensuring                  The first time each page is analyzed by a SWIPE component,
that the archive replay mechanism correctly handles these dy-             a web archive for that page is created (Sec. III-D). We ensure
namic requests, including those involving symbolic parameters             that each page is analyzed by one condition at a time to
generated by DSE, posed significant engineering challenges.               prevent race conditions in the archive creation. All SWIPE
Our contribution lies in integrating the archive with dynamic             components analyzing the same page use the same archive, but
analysis techniques (Fuzzer and DSE) and implementing robust              we disable the web archive during confirmation to ensure that
replay mechanisms, including online archive expansion and                 any discovered vulnerabilities stem from real page behavior.
similarity matching, to handle the dynamic nature of modern
web applications susceptible to DOM-XSS. A novel aspect                   Dataset collection. We pre-crawled the top 30,000 domains
of our approach is automatic expansion of a web archive to                from the Tranco list [30] and extracted a maximum of 5
reduce missed resources, while maintaining repeatability.                 subpages from each page. We only include a subpage if it
   1) Archive construction: If a web archive does not exist for           contains GET parameters and has the same domain as one
some target page, one is created for it the first time the page           of the top 30,000 pages. This results in a dataset of 44,480
is analyzed. When the page is first visited, we continuously              URLs after removing timed-out pages: 13,396 top-level Tranco
store all the page’s HTML, JavaScript, and CSS from server                pages and 31,084 subpages with GET parameters. We call this
responses intercepted by our proxy. We additionally store all the         dataset our Core dataset. All SWIPE components, together
requests initiated by the page that resulted in those responses.          with our replication of TalkGen, found a total of 194 pages
This information is stored in a compressed format called a web            with DOM-XSS vulnerabilities in our Core dataset. We call the
archive; we use the WARC format [4]. Our system handles                   full URL of these pages our Vulnerable dataset. In some of our
HTTP redirections robustly: if a request for URL1 during                  experiments, we will strip the GET parameters and fragments
archiving results in a redirection to URL2 , we store the response        from the URLs in these datasets. We call these stripped datasets
for URL2 in the archive and maintain a redirect mapping from              Core-noPFs and Vulnerable-noPFs, respectively.
URL1 to URL2 .                                                            Dataset augmentation. We use SWIPE’s DSE component
   2) Archive replay: If a web archive exists, rather than                to synthesize PFs for a set of URLs and call this process
visiting the page again, we instead load it from our web                  dataset augmentation. The difference of results obtained from
archive. Requests made by a page are intercepted, and we                  a dataset and the results obtained from its augmentation reveal
load the corresponding response entries from our web archive.             the impact of DSE and answer RQ2.
To handle redirects during replay, we reference the redirect                 We performed two runs of DSE with different time budgets
mapping created during archiving. New requests generated by               and starting datasets, always stripping the PFs from the initial
the page (e.g., through scripts) may not be present in the archive.       URLs before passing them to DSE. Even though DSE may
Often, the differences in the request come from differences in            perform better if it was given the initial GET parameters,
dynamic elements such as timestamps in URL query parameters.              we believe stripping the PFs from the target URLs prior to
For these cases, we calculate the URL similarity based on the             DSE augmentation leads to cleaner evaluation results because
methodology proposed by Goel et al. [9] to find the nearest               DSE is also evaluated for PFs’ rediscovery capabilities on
URL to the one requested. If no similar URL can be found,                 the same dataset. The time budget refers to how much time
we execute an online archive expansion phase where a request              DSE has to analyze a single URL and come up with as many
to the target URL is issued to the live web server, and the               derivative URLs as possible. First, we run DSE with a 1-hour
response is saved to the archive. We can then repeat visits               timeout per page on a random subset of URLs from our Core-
for each condition with the extended archive. These strategies            noPFs dataset. We do this to understand whether DSE with a
ensure that dynamically generated yet semantically similar                reasonable timeout can help us find new confirmed flows on
requests can often be served from the archive, maximizing                 pages in the wild. We allowed this process to run for 100h in
repeatability across different analysis conditions.                       our infrastructure and managed to go through 13,555 URLs



                                                                      7
of the Core-noPFs dataset, generating 56,152 new URLs (that             For all conditions but DSE, we enforce a 3-minute timeout per
we call Core-DSE1 dataset). We also run DSE with a 24-                  page, plus 1 minute to gracefully exit before termination.
hour timeout on the Vulnerable-noPFs dataset. The objective             Flow Confirmation. SWIPE uses the same confirmation
here is to figure out if DSE rediscovers the relevant PFs that          methodology as DOMsday. To validate this methodology, we
contributed to triggering vulnerabilities. Running this process         reviewed 10 confirmed flows and successfully exploited all 10
over the 194 URLs generated 5,417 new URLs (that we call                by creating a payload that spawned an alert window.
Vulnerable-DSE24 dataset). The original PFs in URLs of the
Core dataset were found in the dataset collection pre-crawl.            B. RQ1: Importance of user interactions
                                                                           We evaluate whether user interactions generated by our
Conditions and their results summary. We evaluated the
                                                                        fuzzer can discover new vulnerabilities by comparing the results
following seven main conditions. We discuss the rationale
                                                                        of Passive and Fuzzer on the Core dataset. Fig. 8a shows
behind each condition and present detailed results in the
                                                                        the number of unique potential flows found by Passive and
upcoming sections. (1) Passive: This is the baseline replicating
                                                                        Fuzzer. Fuzzer increased the number of unique potential flows
passive navigation from DOMsday [36] with an upgraded
                                                                        compared to Passive from 2023 to 2449, a 21% increase. Fig. 8b
browser (Chromium 126) on the Core dataset. It uncovered
                                                                        shows the number of confirmed flows found by the same
72 confirmed flows on pages hosted in 64 unique domains.
                                                                        conditions, where we can see a 15% improvement from 72
(2) Fuzzer: Our fuzzer that simulates user interactions on the
                                                                        confirmed flows found by Passive to 83 found by Fuzzer.
Core dataset. It uncovered 83 confirmed flows in 73 domains.
                                                                           Given the randomness associated with Fuzzer, and to a lesser
(3) Fuzzer-noPFs: Our fuzzer on the Vulnerable-noPFs dataset.
                                                                        extent with Passive, we run Fuzzer and Passive up to 5 times
It found 32 confirmed flows in 28 domains. (4) Fuzzer-DSE24:
                                                                        on the pages that contained the 21 flows uniquely identified by
We run Fuzzer on the DSE augmented version of the Vulnerable-
                                                                        one of the conditions. From the 16 flows uniquely identified
noPFs dataset (Vulnerable-DSE24 dataset). This found 42
                                                                        by Fuzzer, 15 were found when we simulated user actions but
confirmed flows in 29 domains. (5) Fuzzer-DSE1: We run
                                                                        never when we passively stayed on the page. In the remaining
Fuzzer on the DSE augmented version of the Core-noPFs
                                                                        case, Fuzzer and Passive actually found the same vulnerability,
dataset (Core-DSE1 dataset). This found 15 confirmed flows
                                                                        but the script that contained the sink call had slightly different
in 9 domains. Note that both Fuzzer-DSE1 and Fuzzer-DSE24
                                                                        content; thus, the script location differed across conditions. This
crawls only apply fuzzing to URLs not already in the original
                                                                        can happen, for example, when random or time-based requests
datasets (i.e., before augmentation). This avoids duplicate work,
                                                                        are made to the page, which are not handled by our web archive
as the Fuzzer condition already applies fuzzing to all URLs
                                                                        because that component is disabled during confirmation. The
in the Core dataset, and also explains why the number of
                                                                        other 4 of the 5 confirmed flows that Passive uniquely found
confirmed flows resulting from those DSE crawls are both
                                                                        were also found by Fuzzer in a second retry.
smaller than 83. (6) FoxHound-ENC: We run FoxHound [29]
                                                                           We also evaluate the benefit of triggering actions and
(TalkGen’s taint-enabled browser) on the Core dataset, but we
                                                                        combining actions into composite actions, in terms of executed
run FoxHound v126.0, the latest release at the time of the
                                                                        code and confirmed flows detected. For that, we analyzed all
crawl, as an end-to-end tool, without using our web archive.
                                                                        194 vulnerable pages with a version of Fuzzer that simply
In this version of FoxHound, URL encoding was re-enabled
                                                                        keeps in the pool the units of HLA that achieved the most
for fair comparison with our browser. This resulted in 68
                                                                        coverage every round, without combining them into composite
confirmed flows in 58 domains. (7) FoxHound-2025: We
                                                                        actions. We call it simpleFuzzer. This version misses 7 of
run FoxHound with no modifications. While it reported 347
                                                                        the 83 confirmed flows that are found by the original Fuzzer.
confirmed flows in 250 unique domains, we manually analyzed
                                                                        Fig. 8c shows that more bytes of JavaScript are executed:
a sample of these and found no more exploitable flows (in
                                                                        from 1,298,737 bytes on average by Passive, to 1,364,087
modern browsers) than those already found with FoxHound-
                                                                        by simpleFuzzer, to 1,468,703 bytes by the original version
ENC. We also launched FoxHound-ENC, Passive-live (i.e.,
                                                                        of the Fuzzer, a 13% increase from Passive, and an 8%
Passive without the web archive) and Fuzzer-live against the
                                                                        increase from simpleFuzzer. The increase is due to the executed
Vulnerable dataset and measured how long each condition took
                                                                        event handler code and the additional resources the fuzzer
from opening the browser to rediscovering a previously found
                                                                        loaded by executing that code. Fuzzer is critical to executing
confirmed flow. Results are summarized in Fig. 12, where
                                                                        a significant number of unique event handlers: on the 194
the X axis is time. For all conditions, the performance in
                                                                        vulnerable pages, Passive executes a total of 291 supported
detecting DOM-XSS rises quickly at the start and plateaus
                                                                        event handlers and simpleFuzzer executes 1,762, while Fuzzer
a few minutes later. Particularly, this happens earlier with
                                                                        executes 2,920 (detailed breakdown in Fig. 15, App. A-A).
FoxHound-ENC, as expected considering the known coverage
                                                                        Passive also executes some event handlers because they are
tracking overhead [18] in our Chromium, a necessary feature
                                                                        triggered programmatically by the page code, without user
for our fuzzer component. A summary with all the performed
                                                                        interactions.
experiments can be found in our companion tech report [50].
                                                                           Finally, we compare the performance of Fuzzer with Crawl-
Run time. The analysis of each page and condition is run on an          Jax [38]. CrawlJax systematically explores JavaScript-driven
isolated Docker container restricted to 6GB RAM and 6 cores.            web applications through automated interaction but lacks



                                                                    8
built-in DOM-XSS vulnerability detection. To surpass that
limitation, we integrated CrawlJax with our modified browser            Fuzzer            Passive                                 Fuzzer             Passive
and compared its results in our Vulnerable dataset with those                1236 1213 810                                             16   67       5
reported by Fuzzer under the same run-time conditions. Results
are summarized in Table II. CrawlJax found 47 confirmed flows
in 40 domains; 19 of these flows and 1 domain not identified by
SWIPE-Fuzzer. SWIPE-Fuzzer found 55 confirmed flows in                 (a) Unique potential flows                               (b) Unique confirmed flows
34 domains that CrawlJax did not. In one CrawlJax-discovered           found by Passive and Fuzzer.                             found by Passive and Fuzzer.
flow, SWIPE-Fuzzer resized the browser window (to trigger                          4.0 1e6




                                                                                JS code executed in bytes
an onresize handler), which hid a DOM element required                                                      3.5
for vulnerability activation. In the remaining 18 cases, SWIPE-                                             3.0
Fuzzer identified the same vulnerabilities but with different                                               2.5
hashes due to minor variations in script names or content,                                                  2.0
which shifted sink locations. We only encountered one such                                                  1.5
case during the Fuzzer vs. Passive analysis. We suspect the                                                 1.0
slight changes in page content originated from the different                                                0.5
way CrawlJax interacts with the browser, compared to any                                                    0.0
SWIPE condition. We launched a version of the Fuzzer that                                                         Passive   SimpleFuzzer    Fuzzer
passes identical browser flags and browser window size as               (c) JavaScript bytes of code executed for Passive, Fuzzer and
CrawlJax. In 5 out of 18 cases, we found a flow with the same           Fuzzer without action combinations in the Vulnerable dataset.
hash as CrawlJax did, and when we reverted to the original
                                                                      Fig. 8: Comparison of flows and coverage across different
browser flags and window size, we found the same flow hash
                                                                      conditions (RQ1).
as SWIPE-Fuzzer did in our original crawl.

     Component/Tool                     Conf Flows   Domains
     SWIPE-Fuzzer                        83 (55)     73 (34)
                                                                                                                           14 42 Fuzzer
     CrawlJax+Taint-tracking Chromium    47 (19)     40 (1)                                                 Fuzzer-noPFs 2
                                                                                                                         4 12
TABLE II: Number of confirmed flows and vulnerable domains                                                                    15
detected by SWIPE-Fuzzer and CrawlJax on the Vulnerable                                                     Fuzzer-DSE24 11
dataset. Numbers in ( ) indicate how many flows and domains
are unique to each tool. CrawlJax+Taint-tracking Chromium             Fig. 9: Comparison of confirmed flows found across Fuzzer,
refers to CrawlJax using our browser to detect flows.                 Fuzzer-noPFs and Fuzzer-DSE24 (RQ2a & RQ2b).

 Result 1: SWIPE’s fuzzer was responsible for a 21%
 increase in potential flows and a 15% increase in confirmed      in the wild. One question we address is whether DSE can
 flows over Passive. CrawlJax found 19 of confirmed flows not     synthesize the necessary PFs if these are not known and are
 identified by SWIPE-Fuzzer, while SWIPE-Fuzzer found 55          absent in the target URL. With this RQ, we evaluate DSE’s
 confirmed flows that CrawlJax did not. These results and the     ability to both rediscover known vulnerabilities and to uncover
 number of event handlers that are not yet executed indicate      new ones through parameter synthesis.
 that simulating user interactions is a promising avenue for         First, we use the Vulnerable-noPFs dataset, whose URLs
 increasing DOM-XSS detection.                                    have no PFs, to assess whether DSE can automatically syn-
                                                                  thesize the necessary PFs to rediscover known vulnerabilities.
C. RQ2: Synthesis and impact of PFs                               Fig. 9 shows the number of confirmed flows obtained with
   DSE aims to synthesize URL PFs (Sec. III-C). To assess its Fuzzer-noPFs on the Vulnerable-noPFs dataset, Fuzzer-DSE24
effectiveness, we refine RQ2 in the following sub-questions: on the Vulnerable-DSE24 dataset (Vulnerable-noPFs dataset
RQ2a: How effective is DSE at synthesizing PFs that can augmented with synthesized PFs), and of Fuzzer on the
discover DOM-XSS vulnerabilities?                                 Vulnerable dataset (the original 194 URLs of the Core dataset).
RQ2b: Does analyzing DSE-generated URLs increase DOM- There is a set of 57 (42 + 15) confirmed flows that Fuzzer
XSS flows found?                                                  finds only when the PFs are included on the target URLs. The
RQ2c: How does DSE compare in effectiveness to off-the-shelf other 26 (14+12) are identified by the Fuzzer-noPFs, which
GET parameter discovery tools?                                    imply that the PFs are not needed. When we strip these PFs
   1) RQ2a: Effectiveness of DSE at synthesizing vulnerability- and apply DSE to synthesize new ones, Fuzzer-DSE24 is able
triggering PFs: The trigger of a vulnerability may depend on to rediscover 15 out of these 57 flows (26%). Notably, Fuzzer-
the presence of specific keys/values in the parameters/fragments. DSE24 also discovered 11 unique confirmed flows on these
The Core dataset that RQ1 uses already contains PFs found pages. To verify that they require PFs synthesis, we launched



                                                                  9
Fuzzer and Passive three times against these flows, and 10 out                                  sinks (120 vs 339; 183% increase), URL search (parameters)
of the 11 were not discovered without DSE.                                                      source to JavaScript sinks (42 vs 85; 102% increase), and URL
   Next, we examine whether DSE can discover vulnerabilities                                    search to HTML sinks (79 vs 149; 89% increase). Each of
in pages collected from the wild after we strip the PFs. For                                    these source-sink flows are critical vectors for DOM-XSS.
that, we used the Core-DSE1 dataset of 56,152 URLs with                                            Finally, reviewing the confirmed flows with a 24-hour DSE
synthesized PFs (see Section IV-A). After running Fuzzer on                                     timeout (Fig. 9), Fuzzer-noPFs finds 32 confirmed flows, while
these URLs, we find 15 confirmed flows. A manual analysis                                       Fuzzer-DSE24 finds an additional 26 confirmed flows requiring
of these 15 flows reveals that 10 of them are previously                                        PFs that were synthesized by DSE.
undiscovered vulnerabilities (in 7 pages hosted on 5 unique                                      Result 2b: DSE-uncovered PFs significantly increases
domains, 4 of these being new vulnerable domains). The                                           detected potential flows compared with Fuzzer, particularly
remaining 5 confirmed flows were previously discovered by                                        from URL sources to JavaScript and HTML sinks, with
the Fuzzer when it ran against the Core dataset. To synthesize                                   increases of 281% and 183% respectively. Using the fuzzer
each URL in the Core-DSE1 dataset that led to vulnerabilities,                                   with DSE leads to 26 additional confirmed flows. This
DSE required a time ranging from 7 to 3410 seconds, with                                         indicates that synthesizing PFs is crucial for enhancing DOM-
an average of 1048 seconds (~17 minutes). Details regarding                                      XSS detection capabilities.
DSE scalability can be found in Section A-B, which focus on
our portfolio solving strategy performance evaluation.                 3) RQ2c: Comparison with off-the-shelf GET parameter
                                                                    discovery tools: We compare DSE against two off-the-shelf
  Result 2a: DSE is effective at synthesizing vulnerability- fuzzers aimed at uncovering GET parameters: ffuf [20] and
  triggering PFs, both for rediscovering known vulnerabilities wfuzz [3]; see Sec. VI for an overview of their methodology.
  and for uncovering new ones. It successfully synthesizes We focus on the Core-DSE1 dataset, which includes 6,549
  PFs to rediscover 26% of confirmed flows that require             unique, DSE-generated GET parameters keys. We download
  specific parameters, while also generating entirely new the default wordlists used by ffuf and wfuzz, containing 50,275
  parameter combinations that reveal 10 new vulnerabilities         unique entries total, which captures all unique GET parameters
  on known vulnerable pages and 10 previously-undiscovered          that these tools would try. Then, we compute the intersection
  vulnerabilities in other pages of the Core dataset.               between the wordlists and DSE-found GET parameters, and
   2) RQ2b: Impact of DSE-synthesized PFs on uncovering find that they overlap in just 287 entries, indicating that 95.6%
DOM-XSS flows: We examine the combined impact of Fuzzer of the unique GET parameter keys synthesized by DSE could
augmented with DSE to understand how synthesized parameters not be found by ffuf nor wfuzz.
enhance vulnerability detection.                                       We also compared our DSE with Wapiti [59]. Wapiti is
                                                                    a web scanner that can discover GET parameters mostly by
                                                                    parsing forms or links present on the page. We evaluate its
                             URL 120 339 43 164                 300
                                                                    ability to generate relevant GET parameters by fuzzing URLs
                                                                Count of Potential Flows




                        URL Hash 8        17                    250
                                                                    generated by Wapiti and comparing the results with our DSE
                                                                200 condition on the Vulnerable-noPFs dataset.
                Source




                    URL Hostname 5         9
                                                                150    We gave Wapiti a time budget of 24 hours per page, to
                    URL Pathname 16 31            5 20          100 fairly compare it with our DSE condition. In both cases, we
                                                                50
                                                                    launched SWIPE-Fuzzer on the generated URLs to try to find
                      URL Search 79 149 42 85
                                                                    vulnerabilities. The results are summarized in Table III. Wapiti
                              A)


                                       B)


                                                   )


                                                            )




                                                                    was able to discover at least 1 GET parameter in 9 of the
                                                  (A


                                                           (B
                             L(


                                      L(


                                                t


                                                          t
                                             ip


                                                       ip
                         TM


                                  TM


                                              r


                                                       r
                                           Sc


                                                    Sc
                         H


                                  H




                                                                    194 pages, while DSE discovered at least 1 GET parameter
                                       va


                                                  va
                                      Ja


                                              Ja




                            Sink Type; Fuzzer (A), Fuzzer-DSE1 (B)
                                                                    in 101 of the 194 pages. Wapiti found GET parameters
Fig. 10: Heat map of potential flows for both Fuzzer (A) and that DSE did not, so even though DSE is not a complete
Fuzzer-DSE1 (B) by flow source and sink (RQ2b).                     replacement for Wapiti, none of the vulnerabilities found by
                                                                    Wapiti + SWIPE-Fuzzer were new, having been previously
   We compare the results of Fuzzer (condition A) with Fuzzer- discovered by SWIPE-Fuzzer alone. We also note that every
DSE1 (condition B) on 5631 pages from the Core dataset GET parameter discovered by symbolic execution should
analyzed by both conditions. Note that Fuzzer-DSE1 might cause different behavior in JavaScript (execution of a different
be using different PFs from those in the Core dataset. Within program path) and consequently increase code coverage.
this set, Fuzzer finds 325 potential flows, while Fuzzer-DSE1         Result 2c: DSE can uncover GET parameters that off-
finds 823 potential flows. In Fig. 10, we report the counts of        the-shelf web fuzzers do not find. ffuf and wfuzz fail to
potential flows found, striated by DOM-XSS sources and sinks.         find 95.6% of the unique GET parameters found by DSE
   The heat map reveals a consistent pattern: the use of DSE          on 13,555 pages. GET parameters found by DSE enable
leads to additional flows in all source-sink pairs. The difference    more confirmed flows to be discovered than those found
is particularly large for flows from URL (location.href) to           by Wapiti. However, they find different parameters and are
JavaScript sinks (43 vs 164; 281% increase), URL to HTML              complimentary to each other.



                                                                                           10
     Component/Tool                   Conf Flows   Domains             of confirmed flows (72 vs 68) hosted in a higher number of
     SWIPE-Fuzzer (baseline)              83          73               unique vulnerable domains (64 vs 58).
     SWIPE-DSE-24 + SWIPE-Fuzzer        98 (15)      78 (5)               We manually investigated two potential flows that only
     Wapiti + SWIPE-Fuzzer              87 (4)       73 (0)            FoxHound-ENC attempts to exploit, and we found that both
TABLE III: Number of confirmed flows and vulnerable                    are false positives. FoxHound-ENC conservatively treats the
domains detected by SWIPE-DSE-24 and Wapiti. Numbers in                entire URL as a single source, even though the protocol and
parentheses indicate the number of flows unique to each tool.          host portions of the URL cannot be reasonably controlled
                                                                       by an attacker. SWIPE instead treats each part of the URL
                                                                       (protocol, host, path parameters, GET parameters and fragment)
D. RQ3: Comparison with other DOM-XSS detection tools                  as separate sources. As a result, SWIPE can easily discard
                                                                       harmless sources and consequently not try to exploit flows from
  In this section, we compare SWIPE with other DOM-XSS                 the protocol or host portions of the URL to sinks. In one of
detection tools ZAP [45] and FoxHound. While ZAP is a web              those examples, the script takes the value of location.href,
application security scanner that performs automated crawling          extracts the host part of that URL, and includes it in a value
and active scanning for vulnerabilities such as DOM-XSS,               being assigned to the innerHTML attribute of an element of
FoxHound is more similar to Passive, leveraging dynamic taint          the DOM. Changing the host part of the URL would make the
analysis in a modified browser with passive navigation.                browser navigate to an entirely different website, and therefore,
SWIPE versus ZAP. ZAP was given a 3-minute timeout,                    this flow is not exploitable. The other example is a potential
similarly to our Fuzzer condition. When running ZAP, we                flow from the protocol part of the URL (i.e., just the https part
included the spider AJAX and DOM-XSS active scan com-                  of location.href) that was reported as a potential flow by
ponents and measured XSS alerts reported by the tool. As               both tools, but only FoxHound-ENC tried to exploit it.
reported in Tab. IV, ZAP was only able to find vulnerabilities       We directly used the potential flow reporting mechanism
in 2 of these 194 vulnerable pages. Note that ZAP only reports    provided    by FoxHound. FoxHound additionally provides an
XSS vulnerabilities it can successfully exploit by causing an     operation    tree for each flow representing the operations that
alert window to open. ZAP often injects payloads in the hash      were  performed     on the source until it reached the sink, which
to avoid being blocked by WAFs, but not all vulnerabilities       can  be used    to infer  which specific parts of the URL flow to
are exploitable via the hash. Still, the results we have obtained the sink.  If we   were to  write a post-processing script to remove
are in line with what DOMsday previously reported regarding       the  above-mentioned       flows,  we suspect we would obtain a
Burp, another web application scanner. We believe that the        number    of  potential  flows  similar to that reported by Passive.
biggest factor in the increased performance when using our           Passive and FoxHound-ENC found 57 confirmed flows in
tool compared to ZAP stems from the power and flexibility of common. Passive found 15 confirmed flows that FoxHound-
dynamic taint analysis, finding flows even when attacker input ENC did not. FoxHound-ENC found 11 confirmed flows
is transformed throughout JavaScript execution.                   that Passive did not find. To analyze this difference, we
                                                                  manually sampled 5 confirmed flows that only Passive finds.
       Component/Tool                  #Vuln. pages     (%)       Undertainting issues in FoxHound were the cause of 4 of these
       SWIPE + FoxHound-ENC                     194   100%        cases. The remaining case was due to overtainting: some bytes
       SWIPE-DSE + SWIPE-Fuzzer                 146  75.26%       in the final sink argument were being wrongly reported by
       SWIPE-Passive                            127  65.46%
       FoxHound-ENC                             120  61.86%       FoxHound-ENC as originating from the URL. This caused the
       ZAP                                        2   1.03%       injection algorithm to fail to locate an appropriate position for
                                                                  the payload to be injected in the iframe URL. We also manually
TABLE IV: Number of pages from the Vulnerable dataset were sampled 5 confirmed flows that only FoxHound-ENC finds.
deemed vulnerable by ZAP, SWIPE and FoxHound-ENC.                 Undertainting issues in the underlying Chromium of Passive
                                                                  caused all 5 missing cases. This demonstrates that catching
Passive versus FoxHound. To identify subtle differences be- all potential flows is difficult in reality, as modifying browser
tween Chromium-based SWIPE and FireFox-based FoxHound, implementations is a huge undertaking.
we run a taint-enabled FireFox browser from prior work [5]               Earlier discussion on the difference between SWIPE and
(FoxHound-ENC) and compare it with Passive against our                 FoxHound in treating URL sources also explains the difference
Core dataset. The results are shown in the first two columns of        between the total flows reported by Passive versus FoxHound-
Tab. V. We note that although the original work TalkGen [5]            ENC (15.6M vs 3.8M). When all bytes of the URL flow to
used FoxHound with URL encoding disabled, we ran FoxHound              a sink, Passive reports multiple flows, one for each part of
with URL encoding re-enabled to ensure a fair comparison               the URL (protocol, host, path parameters, GET parameters
with SWIPE which also has URL encoding enabled (and it is              and fragment), whereas FoxHound-ENC reports a single flow.
the current standard for modern browsers). Although Passive            Though FoxHound supports more than DOM-XSS-related
found fewer potential flows (2,023 compared with 3,408 found           sources and sinks, the numbers reported in Tab. V for Passive
by FoxHound-ENC), Passive found a slightly higher number               and FoxHound-ENC do not include such flows.



                                                                  11
                               FoxHound    FoxHound
 Metric            Passive        ENC       No ENC
                                                        DOMsday     25m Flows          that all modern browsers consider URL encoding, the lower
                                                          [36]         [31]
                                 (2025)    (2021) [5]                                  numbers in the first two columns reflect real users’ experiences.
 Date              04/2025      04/2025     09/2020      08/2017     11/2013              Second, the definition of “unique" flows and vulnerabilities
 Domains            30,000       30,000     100,000       10,000       5,000
 Sub-pages              5            5          10           5      all depth 1        may differ across these studies. All prior works report that they
 Web pages          44,480       44,480     390,092       44,722      504,275          use the same deduplication method as in the 25mflows work;
 Flows            15,647,717   3,826,017   20,912,107   4,140,873   24,474,873
 Flows/1k pages    351,792       86,017      53,608       92,591       48,534          however, the deduplication method was not rigorously defined
 Potential           2,023       3,408       15,710        5,217          ?
 Pot./1k pages       45.48        76.62       40.27       116.65          ?
                                                                                       in the paper [31]. The paper stated that the location of the sink
 Confirmed             72           68       7,199         3,219       8,163           call is one of the properties that should be used to deduplicate
 Conf./1k pages       1.62         1.53       18.45        71.98        16.19
 Vuln. domains         64           58         711          364          480           confirmed flows. One interpretation of the sink location is the
                                                                                       full URL of the vulnerable script and the line and the column
TABLE V: Crawling comparison between Passive and results                               within the script where the sink call is. However, including
reported by TalkGen [5] (FoxHound-2021, encoding disabled),                            the GET parameter in the URL of the vulnerable script for
DOMsday [36], 25mFlows [31] and FoxHound-ENC (encoding                                 deduplication inflates the number of confirmed flows from 347
enabled), including number of flows, which include all source                          to 612 (13.76/1k URLs). Different GET parameters can and
sink pairs considered by DOMsday, potential flows (Pot.),                              often do result in the loading of the same page; thus, we argue
which only include URL sources to JavaScript or HTML sinks,                            that these 612 flows are unlikely to be unique. Interestingly,
and confirmed flows (Conf.).                                                           62% of all confirmed flows found by DOMsday were on a
                                                                                       single domain, and the top 10 most vulnerable domains were
                                                                                       responsible for 84% of the 3,219 confirmed flows [36], raising
E. RQ4: DOM-XSS detection over the years                                               the question of whether using a deduplication method that does
   In this section, we compare results from major efforts in                           not include GET parameters would reduce these numbers.
identifying DOM-XSS in the past decade: SWIPE (2025),                                     DOMsday reported that the vast majority of vulnerabilities
TalkGen [5] (2021), DOMsday [36] (2017), and 25mFlows [31]                             (82%) were found in web advertisement or analytics pages. In-
(2013). We discuss how the evolution of the web impacts                                browser mechanisms for content filtering (e.g., advertisement
the results and the challenges in replicating prior results and                        blocking) have evolved since prior work was published. Both
directly comparing the numbers. Tab. V shows a summary                                 Chromium [11, 12, 14, 15, 16, 17] and Firefox [39, 40, 41,
of the results. The first column includes results from running                         42, 43] block more advertisements and malware now than
Passive (our DOMsday replication using Chromium 126); the                              they used to when DOMsday and FoxHound ran their crawls.
second column is from running FoxHound-ENC (our TalkGen                                For DOMsday, 44.3% of all frames loaded are flagged as
replication with URL encoding re-enabled); the next three                              advertisements, while in Passive’s case, which uses a very
columns are results taken directly from the published papers                           recent version of Chromium, only 26.26% of frames were
of TalkGen, DOMsday, and 25mFlows, respectively.                                       flagged as advertisements. Fig. 11 shows a categorization of
                                                                                       vulnerable top-level websites, frames and scripts that were
Recent results vs. previously reported results. We now                                 found in our crawl. We used the IAB taxonomy [21] for
compare our recent results with those of prior work, which                             categorization. The service Blue Coat K9 that DOMsday used
are shown in the last three columns in Tab. V. The most                                is discontinued. While the distribution of vulnerable categories
important metric is the number of confirmed flows per 1,000                            of top-level navigations is similar to what DOMsday reported,
pages (Conf./1k pages), as the number of analyzed pages is                             advertisement scripts are no longer the most vulnerable script
different for each work. On a first look, Tab. V shows an                              category, ranked second after the "Technology & Computing"
apparent decline of DOM-XSS vulnerabilities. However, a                                category. We hypothesize that this difference stems from
deeper investigation reveals that several factors, such as dataset                     browsers’ improved ability to block malicious advertisements.
and methodology, may contribute to the dwindling number of                             For instance, DOMsday’s Chromium did not filter intrusive
confirmed unique DOM-XSS vulnerabilities.                                              ads, whereas our Chromium version does [12, 14, 16]. We kept
   First, modern browsers encode any special characters in                             ad filtering for the same reason as URL encoding: experiments
URLs. The first two columns in Tab. V are results with URL                             should reflect modern browser behavior.
encoding enabled. When we re-run the confirmation stage of                                Finally, analysis of different datasets may also contribute
FoxHound but with URL encoding disabled, we quintuple the                              to the difference in confirmed flows across different studies.
number of confirmed flows, from 68 to 347 (7.8 confirmed                               We crawled the Tranco top 30,000 domains. In order to get
flows/1k pages); however, these extra confirmed flows would                            a web page from a Tranco domain, protocol:// needs to be
not be exploitable in any modern browser. In fact, the three                           prepended to the domain. We used HTTPs as the default
prior works did not consider URL encoding in their crawls:                             protocol; DOMsday used HTTP; TalkGen did not report which
FoxHound-2021 did not consider any form of URL encoding,                               protocol was used. Chromium 68, in 2018, started to mark
DOMsday did not consider URL encoding of the hash (and                                 plain HTTP sites as not secure [13]. If advertisement frames
their payloads were always injected in the hash), and 25m flows                        containing vulnerabilities are not upgraded to HTTPS, then the
used Internet Explorer to specifically confirm flows that had the                      mixed content policy in the browser blocks them from loading
search source, which did not perform URL encoding. Given                               in HTTPS pages. We observed that our recent Chromium



                                                                                  12
   Tech & Computing              23                   29                       32
                  News             27            6 3
             Shopping 10            8        11
           Advertising 6             19
            Job Search       14          10 1
             Education       14         6 3
     Personal Finance        14        4 4
  Hobbies & Interests        14       3 3
           Automotive 11            5 4
              Business 4 6           9
                Politics 9 4 3
Arts & Entertainment 11 4
               Science 6 3 2
                 Travel 6 2 3
                                                                                                    Fig. 12: Accumulated number of pages deemed vulnerable
Religion & Spirituality 5 3 2
        Adult Content 8 11
                                                                                                    as analysis time increases. Web archiving helps to rediscover
         Food & Drink 5 2 1                                                                         more vulnerabilities and reproduce past results.
       Style & Fashion 3 2 2
    Social Networking 3 2 2
                Sports 2 2 2                                                                                              V. D ISCUSSIONS
           Real Estate 3 2
                                                                                                    Limitations of the web archive component. To examine the
      Home & Garden 111
                                                                  Top-level Navigation Topic        reproducibility of our experiment results using web archiving,
      Health & Fitness 1 2                                        Frame Topic
        Uncategorized 11                                          Script Topic                      we re-analyzed the 194 vulnerable pages 3 months after our
                        0       10        20    30      40      50      60      70       80         original crawl. We ran Passive and Fuzzer using the previously
                                                   Vulnerable count                                 created web archive. We also ran FoxHound-ENC, Passive
                                                                                                    (Passive-live), and Fuzzer (Fuzzer-live) to analyze live pages
Fig. 11: Vulnerable top URLs, frames and scripts / category.
                                                                                                    without the web archive, using the same timeout as before.
                                                                                                    Figure 12 summarizes the results. The Y axis is the cumulative
                                                                                                    number of confirmed vulnerable pages detected, and the X axis
                                                                                                    is the time taken from opening the browser to eventually find an
blocked the loading of 8,967 resources due to Mixed Content                                         exploitable flow on each page. Figure 12 shows that using the
policy on our Passive crawl, on 931 different pages (2% of the                                      web archive helps reproduce past vulnerabilities more reliably,
Core dataset). To further pinpoint the differences between our                                      as both Passive and Fuzzer rediscovered significantly more
study and DOMsday, we contacted the authors of DOMsday and                                          vulnerabilities than their counterparts that interacted purely
obtained a dataset of 849 confirmed flows found by DOMsday                                          with the live page.
in 2018. Passive could confirm only 25 of those. Of the                                                However, our web archiving component fails to reproduce
remaining 824, 104 are no longer reachable, and 448 no longer                                       some of the vulnerabilities. There are 6 pages for Passive and 9
load the vulnerable script. We manually sampled 10 of the                                           for Fuzzer that we no longer find vulnerable even when using
remaining 272 cases: In 7 cases, the vulnerable script no longer                                    the web archive. Some sources of non-determinism (e.g., the
contained the sink call that it did in 2018, as verified using                                      use of the Math.random API and different server load causing
the Wayback machine [2]. In the other 3 cases, the vulnerable                                       differences in page loading times) are challenging to handle,
script was considerably different from the 2018 version, and we                                     even with our web archive’s request-matching algorithm and
could not manually find vulnerabilities in the current version.                                     defaulting to request from the live server when no matches
                                                                                                    are found. To further investigate the effectiveness of our web
   To conclude, while it is difficult to identify with certainty                                    archive in replaying past resources, we show in Fig. 13 the
all the reasons for the disparity between the number of flows                                       percentage of responses that were replayed from the web
across all the studies over the past decade, our investigation                                      archive compared with the total responses that were served
strongly suggests that the difference reflects a shift in how                                       to our browser during fuzzing of pages in the Vulnerable
browsers handle webpages and web content. URL encoding,                                             dataset. We only show the results for the 133 pages that Fuzzer
now implemented by default on modern browsers, is effective                                         previously found vulnerable, and we also include with vertical
in preventing exploitation of DOM-XSS vulnerabilities. For                                          lines the pages for which our Fuzzer could not rediscover the
instance, DOMsday injected their payload on the fragment part                                       vulnerabilities. For 7 of the 9 pages that our Fuzzer no longer
of the URL, which at the time was not URL encoded by default                                        finds vulnerable, at least one resource was served from the live
in Chromium, but is encoded by recent versions. Along with                                          page. Those new responses from the live server may not be
Ad blocking and increased adoption of HTTPS, the number of                                          vulnerable anymore, may not exist (returning 404) or may have
DOM-XSS that are exploitable decreased significantly.                                               significantly changed since we first crawled the page. In 2 of



                                                                                               13
the 9 cases, even though our web archive contained everything                                                      54, released in 2016, which does not support recent ECMA
that was requested from the browser, that was not enough to                                                        versions used by web pages. TalkGen’s taint-enabled browser
rediscover the vulnerability. This suggests that the rediscovery                                                   is open-source and actively maintained, but it is based on
of some vulnerabilities depends not only on the availability                                                       Firefox, which does not have internal mechanisms to keep
of previously archived resources but also on specific run-time                                                     track of JavaScript coverage, unlike Chromium. All SWIPE
conditions or interactions that are still not properly replicated                                                  components use Chromium 126 as the base browser, upgraded
with our web archiving solution.                                                                                   from DOMsday’s original browser with substantial engineering
                                                                                                                   effort.
                                                                                                                   Detecting other client-side JavaScript vulnerabilities. As
      Percentage of responses replayed from archive




                                                      100                                                          client-side code has increased in complexity, vulnerabilities
                                                       90                                                          such as client-side prototype pollution [22, 23] and client-side
                                                                                                                   CSRF [27] have increasingly become an issue. While client-side
                                                       80
                                                                                                                   CSRF can be detected using similar techniques as DOM-XSS
                                                       70                                                          vulnerabilities, and our instrumented browser can be easily
                                                       60                                                          extended to include more sinks, prototype pollution has a more
                                                       50                                                          complex pattern and requires more effort to detect and confirm
                                                       40                                                          compared to DOM-XSS vulnerabilities. Existing work [22,
                                                                                                                   23] has leveraged code-property-graph-based approaches for
                                                       30
                                                                                                                   detection. Automatic confirmation of these vulnerabilities is
                                                            1   23        45     67       89      111   133        far more complex than confirming DOM-XSS vulnerabilities.
                                                                 Visit (ranked by replay proportion)
                                                                                                                   As a result, prior work resorted to manual confirmation.
Fig. 13: Percentage of responses that were replayed from the
web archive for each vulnerable page found by the Fuzzer.                                                          Path exploration in JavaScript. Symbolic execution and
Vertical red lines indicate pages for which Fuzzer could not                                                       fuzzing are widely used for program exploration [10, 32, 53].
rediscover the vulnerability 3 months after the original crawl.                                                    Several works implement symbolic execution for JavaScript [33,
                                                                                                                   52, 62]. Closest to our work is ExpoSE [33], which uses dy-
                                                                                                                   namic symbolic execution (DSE) to explore website JavaScript
Trusted Types. Trusted Types (TT) is a browser security feature
                                                                                                                   code. ExpoSE focuses on modeling JavaScript regular ex-
that intends to protect clients from DOM-XSS by preventing
                                                                                                                   pression semantics in order to increase code coverage. Our
the injection of untrusted data into vulnerable sinks. TT allows
                                                                                                                   work, like ExpoSE, involves the creation of symbolic models
a developer to define a policy, specifying transformations of
                                                                                                                   for JavaScript operations. However, we focus on modeling
input that will flow to a sink to make it safe. TT then ensures
                                                                                                                   string operations that are commonly used in URL component
that either the transformation is applied to the input before
                                                                                                                   processing in order to synthesize GET parameters and fragment
being passed to the sink, or the execution is blocked. TT is
                                                                                                                   values, both key vectors for DOM-XSS [36]. We additionally
not a complete solution to DOM-XSS, as it depends on the
                                                                                                                   focus on the efficiency of DSE through SMT rewriting
policy defined by the developers. Though we do not have
                                                                                                                   and portfolio solving (Sec. III-C). While DSE still faces
precise data on how many pages in our dataset implemented
                                                                                                                   scalability issues, its performance could be enhanced not
TT, data provided by Chrome Platform Status suggest that
                                                                                                                   only by improving symbolic models of common JavaScript
around 13.3% of the pages enforce TT [1], up from 5.8% since
                                                                                                                   functions but possibly by prioritizing constraint solving based
TalkGen launched their crawl.
                                                                                                                   on vulnerability classification of the functions involved in the
                                                                  VI. R ELATED W ORK                               relevant program paths. Melicher et al. [37] previously showed
                                                                                                                   that such classification is feasible via static analysis using deep
  We discuss additional related work in DOM-XSS detection                                                          neural network-based approaches.
and exploring execution paths in JavaScript programs.
                                                                                                                      More scalable but less effective approaches, such as fuzzing
DOM-XSS detection infrastructures. Another way to identify                                                         tools [3, 20, 60], share our DSE component’s goal of
DOM-XSS vulnerabilities is to instrument the JavaScript                                                            finding GET parameters but typically rely on enumerating
resources to implement dynamic taint analysis. In comparison,                                                      values from a wordlist or simple heuristics. ffuf [20] is a
using an instrumented browser for taint tracking has several                                                       web fuzzer that can automatically uncover GET parameters
advantages, including lower time and memory overhead and                                                           via fuzzing. A user defines a URL template of the form
avoiding the need to bypass page integrity checks [25, 58].                                                        https://..path?{fuzz}=val and ffuf attempts to enumer-
Unfortunately, instrumenting browsers also has a few disadvan-                                                     ate values of fuzz that lead to a valid response. Similarly,
tages. For example, the instrumentation may not be resilient to                                                    wfuzz [3] enumerates candidate values for a specified fuzz
browser updates [24]. Consequently, it is extremely difficult for                                                  placeholder placed in an HTTP request component, such as
academic researchers to keep up with the Chromium updates.                                                         a query parameter. Unlike ffuf and wfuzz, our DSE relies
More importantly, direct comparison with DOMsday’s taint-                                                          on SMT formulae whose solutions are assignments to GET
enabled browser is unfeasible since DOMsday uses Chromium                                                          parameters that satisfy constraints from the page. This reduces



                                                                                                              14
DSE’s search space to find page-specific GET parameters that and comparative analysis against existing off-the-shelf tools for
often cannot be found in ffuf’s or wfuzz’s default wordlists. GET parameter fuzzing, we deliberately refrained from actively
Finally, Wapiti is a web scanner that can statically discover executing these tools, as doing so could result in thousands of
GET parameters from a target webpage, usually by inspecting automated requests potentially burdening web servers. Instead,
links or forms on the page. Parameters found with this method our evaluation approach involved examining the wordlists
may not always produce different client-side behavior when utilized by these tools, thereby completely eliminating the
included in the URL. In contrast, GET parameters and fragment risk of unintended server impact.
values found by DSE originate from concrete conditionals in Responsible disclosure. Across all novel components evaluated
the client code.                                                   we found DOM-XSS confirmed flows in 194 pages of the
Simulating user interactions. Existing web page fuzzers for Core dataset. We followed Khodayari et al. [26] methodology
generating user interactions often limit themselves to filling to discover security contacts of vulnerable domains and
forms and simulating clicks [7, 34, 35, 56, 57]. CrawlJax [38] responsibly disclosed all vulnerabilities. So far, we got one
and JÅk [48] have similar limitations, although they can fire reply; it acknowledged and committed to patch the vulnerability.
other event handlers via JavaScript. Programmatically firing
                                                                                        ACKNOWLEDGMENT
event handlers may result in false positives, as there might be
no way for a real user to execute an event handler, e.g., the        This work was partially supported by Carnegie Mellon
associated DOM element might be invisible. To the best of our CyLab and by FCT/MECI through national funds and when
knowledge, ours is the first fuzzing work to support a wide applicable co-funded EU funds (UIDB/50008/2020, Instituto
range of realistic interactions with extensive support for 55 de Telecomunicações, and UIDB/50021/2020, INESC-ID multi-
event handlers (complete list in our tech report [50]). Recently, annual funding, and PhD grant SFRH/BD/150692/2020).
LOAD-AND-ACT [61] studied realistic simulation of user                                     R EFERENCES
inputs, though limited to mouse and keyboard events. Their
                                                                    [1] Chrome platform status. https://chromestatus.com/metrics/
approach emphasizes sophisticated search strategies to simulate
                                                                        feature/timeline/popularity/3160. accessed 2025-07-21.
user actions, but these strategies, although capable of deep
                                                                    [2] Wayback machine, 1996–. https://web.archive.org.
frontend analysis, are computationally expensive. In contrast,
                                                                    [3] Wfuzz – the web fuzzer. https://github.com/xmendez/
SWIPE’s Fuzzer scales effectively, enabling evaluations on
                                                                        wfuzz, 2014.
thousands of webpages. Additionally, SWIPE supports a much
                                                                    [4] WARC, web ARChive file format, 2022–. https://www.loc.
broader range of user actions. One example is the onresize
                                                                        gov/preservation/digital/formats/fdd/fdd000236.shtml.
event handler, which Appendix A-A identifies as significant for
                                                                    [5] Souphiane Bensalim, David Klein, Thomas Barber, and
DOM-XSS detection due to frequent inclusion of sink calls.
                                                                        Martin Johns. Talking about my generation: Targeted
                       VII. C ONCLUSION                                 DOM-based XSS exploit generation using dynamic data
                                                                        flow analysis. In EuroSec, 2021.
   This paper introduced SWIPE, a novel DOM-XSS detection
                                                                    [6] Nikolaj Bjørner, Leonardo de Moura, Lev Nachmanson,
infrastructure. SWIPE has a fuzzing component that simulates
                                                                        and Christoph M. Wintersteiger. Programming Z3.
user interaction and triggers event handlers. This capability
                                                                        Lecture Notes in Computer Science. 2019.
improves the number of confirmed flows over prior work by
                                                                    [7] Kostas Drakonakis, Sotiris Ioannidis, and Jason Polakis.
15%. Second, SWIPE leverages symbolic execution to find
                                                                        Rescan: A middleware framework for realistic and robust
pages’ GET parameters. Together, these capabilities improve the
                                                                        black-box web application scanning. In Proc. of NDSS,
number of confirmed flows over previous work by 43%. Finally,
                                                                        2023.
we discussed how the parallel evolution of web content (e.g.,
                                                                    [8] ECMA International. ECMA-262 – ECMAScript lan-
JavaScript versions, page composition) and browsers (e.g., URL-
                                                                        guage specification. https://tc39.es/ecma262/, 2024.
encoding variants) incurs difficult challenges—many of which
                                                                    [9] Ayush Goel, Jingyuan Zhu, Ravi Netravali, and Harsha V.
we overcome—for replicating prior DOM-XSS measurements.
                                                                        Madhyastha. Jawa: Web archival in the era of JavaScript.
               VIII. E THICS C ONSIDERATIONS                            In Proc. of ODSI, 2022.
                                                                   [10] Brandon Wen Heng Goh. American fuzzy lop (AFL).
   In this section, we discuss ethical considerations pertinent
                                                                        2019.
to our research, focusing specifically on mitigating potential
                                                                   [11] Google.           Expanding user protections on
harm during analysis of web pages and ensuring responsible
                                                                        the web.              https://blog.chromium.org/2017/11/
practices throughout our experiments.
                                                                        expanding-user-protections-on-web.html, 2017.
Avoiding risks during vulnerability confirmation and other [12] Google. Further protections from harmful ad experi-
evaluations. Similarly to TalkGen, we inject payloads both in           ences on the web. https://blog.chromium.org/2018/11/
the GET parameters and hash fragment values, but our payloads           further-protections-from-harmful-ad.html, 2018.
are instead designed as markers containing special characters [13] Google. A secure web is here to stay. https://security.
and are explicitly constructed not to execute JavaScript code or        googleblog.com/2018/02/a-secure-web-is-here-to-stay.
alter the behavior of the websites. With respect to our evaluation      html, 2018.



                                                               15
[14] Google.        Under the hood: How Chrome’s ad                      izadehkhoob, Maciej Korczyński, and Wouter Joosen.
     filtering works.       https://blog.chromium.org/2018/02/           Tranco: A research-oriented top sites ranking hardened
     how-chromes-ad-filtering-works.html, 2018.                          against manipulation. In Proc. of NDSS, 2019.
[15] Google.         Building a more private web: A                 [31] Sebastian Lekies, Ben Stock, and Martin Johns. 25 million
     path     towards       making     third   party    cookies          flows later: large-scale detection of DOM-based XSS. In
     obsolete.              https://blog.chromium.org/2020/01/           Proc. of CCS, 2013.
     building-more-private-web-path-towards.html, 2020.             [32] Jun Li, Bodong Zhao, and Chao Zhang. Fuzzing: a survey.
[16] Google.        Protecting against resource-heavy ads                Cybersecurity, 1:1–13, 2018.
     in Chrome.             https://blog.chromium.org/2020/05/      [33] Blake Loring, Duncan Mitchell, and Johannes Kinder.
     resource-heavy-ads-in-chrome.html, 2020.                            ExpoSE: Practical symbolic execution of standalone
[17] Google. Samesite cookie changes in february 2020: What              JavaScript. In Proc. of SPIN, 2017.
     you need to know. https://blog.chromium.org/2020/02/           [34] marmelab. Gremlins.js. https://github.com/marmelab/
     samesite-cookie-changes-in-february.html, 2020.                     gremlins.js, 2020.
[18] J. Gruber and the V8 Project. Block code coverage.             [35] S McAllister, E Kirda, and C Kruegel. Expanding human
     Google Docs, 2018. Design document for V8 code-                     interactions for in-depth testing of web applications. In
     coverage support including block-level instrumentation.             Proc. of RAID, 2008.
[19] Florian Hantke, Stefano Calzavara, Moritz Wilhelm,             [36] William Melicher, Anupam Das, Mahmood Sharif, Lujo
     Alvise Rabitti, and Ben Stock. You call this archaeology?           Bauer, and Limin Jia. Riding out domsday: Towards
     evaluating web archives for reproducible web security               detecting and preventing DOM cross-site scripting. In
     measurements. In Proc. of CCS, 2023.                                Proc. of NDSS, 2018.
[20] Joona Hoikkala. ffuf – fuzz faster u fool. https://github.     [37] William Melicher, Clement Fung, Lujo Bauer, and Limin
     com/ffuf/ffuf, 2018.                                                Jia. Towards a lightweight, hybrid approach for detecting
[21] IAB Technology Laboratory, Inc.                   Content           DOM XSS vulnerabilities with machine learning. In Proc.
     taxonomy 3.0 and descriptive vectors.                https:         of WebConf, 2021.
     //github.com/InteractiveAdvertisingBureau/Taxonomies/          [38] Ali Mesbah, Arie Van Deursen, and Stefan Lenselink.
     blob/develop/Taxonomy%20Mappings/Content%201.0%                     Crawling Ajax-based web applications through dynamic
     20to%20Ad%20Product%202.0.tsv, June 2022.                           analysis of user interface state changes. ACM Transactions
[22] Zifeng Kang, Song Li, and Yinzhi Cao. Probe the proto:              on the Web, 2012.
     Measuring client-side prototype pollution vulnerabilities      [39] Mozilla.      Firefox 86 introduces total cookie pro-
     of one million real-world websites. In Proc. of NDSS,               tection.     https://blog.mozilla.org/security/2021/02/23/
     2022.                                                               total-cookie-protection/, 2021.
[23] Zifeng Kang, Muxi Lyu, Zhengyu Liu, Jianjia Yu, Runqi          [40] Mozilla. Firefox 87 introduces smartblock for private
     Fan, Song Li, and Yinzhi Cao. Follow my flow: Unveiling             browsing. https://blog.mozilla.org/security/2021/03/23/
     client-side prototype pollution gadgets from one million            introducing-smartblock/, 2021.
     real-world websites. In Proc. of IEEE SP, 2025.                [41] Mozilla. Firefox 90 introduces smartblock 2.0 for private
[24] Rahul Kanyal and Smruti R Sarangi. PanoptiChrome: A                 browsing. https://blog.mozilla.org/security/2021/07/13/
     modern in-browser taint analysis framework. In Proc. of             smartblock-v2/, 2021.
     WebConf, 2024.                                                 [42] Mozilla.         Firefox 93 features an improved
[25] Rezwana Karim, Frank Tip, Alena Sochuurkov’a, and                   smartblock and new referrer tracking protections.
     Koushik Sen. Platform-independent dynamic taint analysis            https://blog.mozilla.org/security/2021/10/05/
     for JavaScript. Proc. of TSE, 2018.                                 firefox-93-features-an-improved-smartblock-and-.
[26] Soheil Khodayari, Thomas Barber, and Giancarlo Pelle-               new-referrer-tracking-protections/, 2021.
     grino. The great request robbery: An empirical study of        [43] Mozilla. Firefox rolls out total cookie protection by
     client-side request hijacking vulnerabilities on the web.           default to more users worldwide. https://blog.mozilla.
     In Proc. of IEEE SP, 2024.                                          org/en/mozilla/firefox-rolls-out-total-cookie-protection-.
[27] Soheil Khodayari and Giancarlo Pellegrino. JAW: Study-              by-default-to-all-users-worldwide/, 2022.
     ing client-side CSRF with hybrid property graphs and           [44] National Institute of Standards and Technology (NIST).
     declarative traversals. In Proc of USENIX, 2021.                    NVD vulnerability statistics for XSS - last 3 months.
[28] Amit Klein. DOM based cross site scripting or XSS of                https://nvd.nist.gov/vuln/search/statistics, 2025.
     the third kind. http://www.webappsec.org/projects/articles/    [45] OWASP Foundation. OWASP zed attack proxy (ZAP).
     071105.shtml, 2005.                                                 https://www.zaproxy.org/. Accessed: 2025-07-21.
[29] David Klein, Thomas Barber, Souphiane Bensalim, Ben            [46] OWASP Foundation. Cross site scripting (XSS). https:
     Stock, and Martin Johns. Hand sanitizers in the wild: A             //owasp.org/www-community/attacks/xss/, 2024.
     large-scale study of custom JavaScript sanitizer functions.    [47] Inian Parameshwaran, Enrico Budianto, Shweta Shinde,
     In Proc. of IEEE SP, 2022.                                          Hung Dang, Atul Sadhu, and Prateek Saxena. DexterJS:
[30] Victor Le Pochat, Tom Van Goethem, Samaneh Tajal-                   Robust testing platform for DOM-based XSS vulnerabili-



                                                               16
     ties. In Proc. of FSE, 2015.                                          fuzzing based on improved genetic algorithm. In Proc.
[48] Giancarlo Pellegrino, Constantin Tschürtz, Eric Bodden,               of ITNEC, 2020.
     and Christian Rossow. jÄk: Using dynamic analysis to
     crawl and test modern web applications. In Proc. of RAID,                                           A PPENDIX A
     2015.                                                                                                A PPENDIX
[49] Andrew Reynolds, Andres Nötzli, Clark Barrett, and              A. Executed event handlers
     Cesare Tinelli. High-level abstractions for simplifying            We show in Fig. 14 how the number of executed event
     extended string constraints in SMT. In Proc. of CAV,            handlers compares between Passive and Fuzzer for the Core
     Lecture Notes in Computer Science, 2019.                        dataset. We only show the top 10 supported event handlers
[50] Nuno Sabino, Darion Cassel, Rui Abreu, Pedro Adão,              when sorted by the frequency of presence of sink calls in the
     Lujo Bauer, and Limin Jia. DOM-XSS detection via                code of the handler. The mouseenter event handler is the
     webpage interaction fuzzing and URL component syn-              event handler type that has the most sink calls among all event
     thesis (technical report). Carnegie Mellon Kilthub, 2025.       handlers. Our fuzzer may not be able to trigger an event handler
     DOI:10.1184/R1/30010783.                                        due to a variety of reasons, including: needing complex input
[51] Nuno Sabino, Darion Cassel, Rui Abreu, Pedro Adão,              (e.g., on a textbox) where symbolic execution could be more
     Lujo Bauer, and Limin Jia. SWIPE: DOM-XSS analysis              appropriate; needing a complex sequence of interactions to
     infrastructure. https://doi.org/10.5281/zenodo.15883603,        execute; frame with the event handler may have been removed
     July 2025.                                                      from the DOM during navigation.
[52] José Fragoso Santos, Petar Maksimović, Théotime Gro-
     hens, Julian Dolby, and Philippa Gardner. Symbolic
                                                                                                                                           Fuzzer
     Execution for JavaScript. In Proc. of PPDP, 2018.                   mouseenter                                                        Passive
                                                                      19698 (23.84%)
[53] Edward J Schwartz, Thanassis Avgerinos, and David
                                                                               resize
     Brumley. All you ever wanted to know about dynamic                9112 (19.19%)
     taint analysis and forward symbolic execution (but might                 submit
     have been afraid to ask). In Proc. of IEEE SP, 2010.             10616 (16.82%)
[54] Koushik Sen, Swaroop Kalasapur, Tasneem Brutch, and                        scroll
                                                                      12954 (14.65%)
     Simon Gibbs. Jalangi: A selective record-replay and                    keypress
     dynamic analysis framework for JavaScript. In Proc. of            7864 (13.43%)
     FSE, 2013.                                                          mouseleave
                                                                       9516 (10.95%)
[55] Koushik Sen and Manu Sridharan. Jalangi2, 2014–. https:                popstate
     //github.com/Samsung/jalangi2.                                    2293 (10.56%)
[56] Orpheas van Rooij, Marcos Antonios Charalambous,                   contextmenu
                                                                       6598 (10.19%)
     Demetris Kaizer, Michalis Papaevripides, and Elias
                                                                            mouseup
     Athanasopoulos. webfuzz: Grey-box fuzzing for web                 10995 (9.75%)
     applications. In Proc. of ESORICS, 2021.                            mousewheel
                                                                         390 (9.43%)
[57] Wenhua Wang, Sreedevi Sampath, Yu Lei, and Raghu
     Kacker. An interaction-based test sequence generation                               0        10     20     30      40     50     60     70
                                                                                             Executed event handlers over total event handlers (%)
     approach for testing web applications. In Proc. of IEEE
     HASE, 2008.                                                     Fig. 14: Percentage of event handlers executed by Passive and
[58] Zilun Wang, Wei Meng, and Michael R Lyu. Fine-grained           Fuzzer, over the total event handlers present on the pages from
     data-centric content protection policy for web applications.    the Core dataset, for the 10 supported event handlers that have
     In Proc. of CCS, 2023.                                          higher sink calls frequency. Beneath each event handler name
[59] Wapiti Scanner Project. Wapiti: Web-application vulner-         we also show how many have calls to sinks and the percentage
     ability scanner. https://wapiti-scanner.github.io/, 2024.       (number of event handlers with sink calls divided by total
     Version 3.2.0, accessed 2025-07-21.                             number of event handlers of that type)
[60] Sunny Wear. Burp Suite Cookbook: Practical recipes to
     help you master web penetration testing with Burp Suite.           Additionally, we show in Fig. 15 the same data but only
     Packt Publishing Ltd, 2018.                                     within the Vulnerable dataset, where we also run our simple-
[61] Nico Weidmann, Thomas Barber, and Christian Wress-              Fuzzer that does not combine actions. That figure shows a
     negger. Load-and-act: Increasing page coverage of web           clear improvement in executed event handlers when we let
     applications. In Proc. of ISC, 2023.                            the Fuzzer combine actions, highlighting the importance of
[62] Feng Xiao, Jianwei Huang, Yichang Xiong, Guangliang             creating groups of HLAs and exchanging HLAs between those
     Yang, Hong Hu, Guofei Gu, and Wenke Lee. Abusing                groups (cross-over). Another interesting property illustrated in
     hidden properties to attack the Node.js ecosystem. In           Fig. 15 is that focusout and focusin are the event handlers
     Proc of USENIX, 2021.                                           that have the most number of calls to sinks in pages from the
[63] Xinshi Zhou and Bin Wu. Web application vulnerability           Vulnerable dataset. Those events were not even in the top 10



                                                                17
                                                                                             Input            Chromium 54   Chromium 126
                                                                Fuzzer
           focusout                                             SimpleFuzzer          window.location.href      Partial         Yes
     653 (71.52%)                                               Passive              window.location.hash        No             Yes
             focusin                                                                   document.referrer        Partial         Yes
     651 (69.26%)
                                                                                     window.location.search      Yes            Yes
              resize
       51 (31.29%)
                                                                                    TABLE VI: URL encoding differences between our browser
       mouseenter
     106 (22.51%)                                                                   version (Chromium 126) and the one used by DOMsday. We
 fullscreenchange                                                                   found no differences between ours and the latest version.
        6 (22.22%)
          popstate
        19 (18.1%)
             submit
       47 (16.49%)
       hashchange                                                                   Tranco top 1000 [30]. From a set of 104,000 SMT formulae
       17 (16.04%)                                                                  selected from prior runs of our DSE analysis, we selected 1,000
       mousedown                                                                    SMT formulae uniformly at random. The formulae were not
       115 (6.76%)
        mouseover                                                                   necessarily satisfiable, and some cannot be solved within the
       151 (4.01%)                                                                  time of any evaluated solvers. We ran the experiment with three
                       0        20        40        60        80         100        conditions: the Baseline solver, which utilizes Z3 in its default
                       Executed event handlers over total event handlers (%)        configuration with no preprocessing of the SMT formulae; the
                                                                                    Rewrite solver, which utilizes the SMT rewriting algorithm; and
Fig. 15: Percentage of event handlers in the Vulnerable dataset
                                                                                    the Portfolio solver, which utilizes both Baseline and Rewrite
that were executed by Passive, Fuzzer and the simpleFuzzer that
                                                                                    solving in parallel. All solvers were run with a timeout of 25
does not combine actions, for the 10 supported event handlers
                                                                                    seconds, and were evaluated on the basis of the number of
with higher sink calls frequency. This figure is analogous to
                                                                                    SMT formulae that Z3 returned either sat or unsat, within the
Fig. 14, but limited to the Vulnerable dataset.
                                                                                    timeout. To account for the fact that the portfolio solver runs
                                                                                    two solvers in parallel, thus using twice the CPU resources
                                                                                    of the baseline and rewrite solvers, we also include a fourth
                                                                                    condition, Portfolio-CPU, which is the same as the portfolio
                                                                                    solver, but counts the elapsed time as the sum of the elapsed
                                                                                    time of the two parallel solvers.
                                                                                       The results of the experiment are shown in Fig. 16. The
                                                                                    y-axis is a count of the number of SMT formulae that were
                                                                                    solved. The x-axis is the time in minutes; it extends until 47
                                                                                    minutes, which was the time taken by the fastest solver to run
                                                                                    on its set of SMT formulae. The Baseline solver solved 491
                                                                                    SMT formulae within the experiment duration. The Rewrite
                                                                                    solver solved 467, representing a 5% regression compared to
      Fig. 16: Results of the portfolio solving evaluation.                         the baseline solver. However, the Baseline and Rewrite solvers
                                                                                    are very close; for much of the experiment duration, the Rewrite
                                                                                    solver was performing better than the Baseline. The portfolio
of event handlers with most sink calls for the Core dataset,                        solver performed significantly better (90% improvement over
showing an interesting bias for vulnerable pages (or at least,                      Baseline), solving 932 SMT formulae within the experiment
for pages that SWIPE +FoxHound find vulnerable).                                    duration. Even after accounting for total CPU time used, we
   Furthermore, we report that event handlers constitute 1.56%                      find that the portfolio solver still performs 8% better than the
of all JavaScript code found in pages in our crawl. With                            baseline solver, solving 529 SMT formulae.
respect to supported event handlers, they constitute 1.11% of
                                                                                    C. URL encoding by browsers
all JavaScript code we saw. This means that our fuzzer can
theoretically simulate user interactions for 71% of all event                          We show in Tab. VI the differences we found in URL
handler code that we found in the wild. Also note that this                         encoding between our browser version (Chromium 126) and
is not inconsistent with the 13% additional JavaScript code                         the one used by DOMsday (Chromium 54). The main dif-
executed with the Fuzzer compared with Passive, as an event                         ference shown in the table appears in the encoding of the
handler may contain calls to other functions or can even load                       window.location.hash property. In Chromium 126, the
extra JavaScript resources.                                                         fragment in the URL is URL encoded, whereas in Chromium
                                                                                    54 it is not. This has an impact on the flows that can be
B. Efficacy of SMT rewriting in portfolio                                           confirmed in each specific browser version, since one of the
  We evaluate the performance of the portfolio solver on a set                      steps in the confirmation methodology is checking whether the
of SMT queries generated by DSE on real webpages in the                             tainted parts of the final sink argument are not URL encoded.



                                                                               18
                             A PPENDIX B                              the results across pages. In this artifact evaluation we will use
                         A RTIFACT A PPENDIX                          the same container for all experiments.
 In this section we describe how to download, install and run
SWIPE, so that other researchers can use our components for           D. Major Claims
DOM-XSS detection.
                                                                        The results provided in this paper can only be reproduced
A. Description & Requirements                                         by performing a large scale evaluation over 30,000 Tranco
   1) How to access: SWIPE is available in the following link:        domains. This artifact instead provides a way to evaluate the
https://doi.org/10.5281/zenodo.15883603.                              functionality of SWIPE components, based on the following
   2) Hardware dependencies: 4GB RAM, 4 cores and at least            underlying claims made in the paper:
30GB of storage.                                                        • (C1): SWIPE uses symbolic execution to automatically
   3) Software dependencies: Tested operating system: Linux               discover and synthesize URL parameters that lead to
x86. Required software: Docker (≥ version 27), Tiger VNC                  new execution paths and potential vulnerabilities. This is
or other VNC viewer.                                                      supported by experiments (E1) and (E2).
   4) Benchmarks: The experiments in this paper involved the            • (C2): SWIPE’s fuzzer triggers event handlers and un-
collection of the top 30,000 Tranco domains2 generated on 04              covers vulnerabilities that only manifest through user
March 2025. We crawled each of those 30,000 domains and                   interaction. This claim is supported by experiments (E1)
extracted a maximum of 5 subpages from each. We call this                 and (E3).
our core dataset.                                                       • (C3): SWIPE’s web archive increases the stability of the

B. Artifact Installation & Configuration                                  target webpage. Evidence for this can be obtained with
                                                                          experiment (E4).
   In this section we describe the necessary steps to install
SWIPE. All these steps are also included in the README.md
file present in the provided link.                                    E. Evaluation

Installation with Docker                                              Initial setup. The following experiments will be performed
   Open a terminal in the root of this project (where the             on a single container using SWIPE’s docker image. To run the
Dockerfile is located). Build the SWIPE image using the               container, issue the following command:
following command:
                                                                        $ docker run --rm -it -p 5550:5550 \
  $ docker build -t swipe:latest .                                         --entrypoint=bash swipe

  This takes around 10 minutes on a machine with 8 cores                 In order to evaluate the functionality of the web archive
and 32GB RAM. Once it is done, you can confirm the image              (E4), a XVFB server must be started on the container to listen
was built with the following command:                                 to VNC connections. To do that, run the following command
                                                                      in the container:
  $ docker image ls
  REPOSITORY ...                                                        ./jalangi2-workspace/run_xvfb.sh
  swipe ...

                                                                        You can now use a VNC viewer to connect to http://localhost:
C. Experiment Workflow                                                5550 with the password DEBUG.
  The high-level workflow when using SWIPE is as follows:               To finish the setup, go to SWIPE’s main folder in the
  1) A target webpage is selected. A public URL must be               container. Every command in the following experiments is
      known.                                                          supposed to be executed on that folder.
  2) SWIPE is configured in a Docker container to run Passive
                                                                        cd jalangi2-workspace/scripts/swipe/
      (default), Fuzzer or DSE components, while archiving
      (default) or replaying a previously created archive.
  3) SWIPE is invoked on the target webpage. The enabled              Example webpage. In experiments (E1)–(E3) SWIPE will be
      component navigates to the page and analyses it. Flow           launched against an example webpage3 . This webpage has 3
      results are parsed.                                             DOM-XSS vulnerabilities: one that is triggered during page
  4) Optionally, SWIPE is invoked on a set of URLs that               initialization (E1); another that requires the GET parameter
      are crafted in such a way that allows for confirming            value to include a specific string (E2); and a third DOM-XSS
      vulnerabilities.                                                that is triggered when the mouse is scrolled while over a certain
  In our crawl, to run an experiment over a set of URLs, we           element of the page (E3).
used one container instance for each page, and then aggregated
                                                                        3 The page is available here http://swipeexample.s3-website-eu-west-1.
  2 Available at https://tranco-list.eu/list/3NPQL.                   amazonaws.com/example_page.html?gp




                                                                 19
   1) Experiment (E1): [Passive] [10 human-minutes + 3                    [Execution] Run SWIPE once again.
compute-minutes]: In this experiment, SWIPE will replicate
passive navigation when analyzing a page. This will serve as              $ ./run.sh
a baseline for subsequent experiments.
   [Preparation] None. SWIPE runs Passive by default and it                [Results] The file ./output.txt should indicate that an
is already configured to run against the example page.                  extra potential flow was discovered by SWIPE, by having the
   [Execution] Run SWIPE by issuing the command below:                  following content:

  $ ./run.sh                                                              ... ’function’: ’vulnerable_fuzzer’, ’col’:
                                                                              ,→ 26, ’lineno’: 7 ...
   [Results] The file ./output.txt should indicate that one
                                                                 This corresponds to a vulnerable function that is only called
potential flow was discovered by SWIPE, by containing the
                                                              when a certain user interaction is performed on the page.
following:
                                                                 4) Experiment (E4): [Web Archive] [4 human-minutes + 10
   ... ’function’: ’vulnerable_passive’, ’col’                compute-minutes]: In this experiment, SWIPE will create an
        ,→ : 22, ’lineno’: 22 ...                             archive for a webpage that displays random images and then
                                                              replay the archive, serving the same image consistently to the
   This corresponds to the DOM-XSS vulnerability that is browser.
triggered during page initialization.                            [Preparation] For this experiment, disable both
   2) Experiment (E2): [DSE] [2 human-minutes + 6 compute- the Fuzzer and DSE in SWIPE’s configuration file
minutes]: In this experiment, SWIPE will use symbolic config/config.json. Also, make sure that SWIPE is in
execution to synthesize GET parameters that will explore more archiving mode:
JavaScript program paths in the example page.
   [Preparation] This can be done right after running (E1).         "try-alternative-paths": false
                                                                    "run-ui-fuzzer": false
DSE must be enabled by setting the following flag in SWIPE’s        "mitmproxy-archivemode": true
configuration file config/config.json:

      "try-alternative-paths": true                                        Finally, set the target page by replacing the con-
                                                                        tents of the config/sample_targets with https://
  [Execution] Run SWIPE again.                                          randomwordgenerator.com/picture.php. That will point SWIPE
                                                                        to that page.
  $ ./run.sh                                                               [Execution] Run SWIPE yet again and pay attention to the
                                                                        image that is going to be loaded by the browser, in the VNC
   [Results] The file ./output.txt should indicate that an              viewer window.
extra potential flow was discovered by SWIPE, by having the
following content:                                                        $ ./run.sh

  ... ’function’: ’vulnerable_dse’ ...                                    Once the browser closes, configure the web archive to
                                                                        be in replay mode, by making the following changes in
   This corresponds to a vulnerable function that is only called        config/config.json:
when the GET parameters satisfy specific constraints.
   3) Experiment (E3): [Fuzzer] [2 human-minutes + 3                          "mitmproxy-archivemode": false
                                                                              "mitmproxy-replaymode": true
compute-minutes]: In this experiment, SWIPE will use fuzzing
to interact with the example page and discover a vulnerability
                                                                          Once you run SWIPE again, SWIPE will replay from the
that was not previously discovered.
                                                                        previously created web archive and thus, the previously seen
   [Preparation] This can be done after (E1). Make sure DSE
                                                                        image will be loaded once again, as can be observed in the
is disabled and the Fuzzer is enabled, by ensuring the following
                                                                        VNC viewer.
configuration in the config/config.json file:
                                                                          ./run.sh
      "try-alternative-paths": false
      "run-ui-fuzzer": true
                                                                          More information can be found in the artifact [51].




                                                                   20
