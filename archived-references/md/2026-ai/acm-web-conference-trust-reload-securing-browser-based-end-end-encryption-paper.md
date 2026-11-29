---
type: Whitepaper
title: "Trust on Reload: Securing Browser-Based End-to-End Encryption (Paper)"
description: The paper analyzes five browser code-integrity tools and documents gaps involving headers, service workers and unverified resources. CodeSeal verifies signed page responses before use and delegates resource enforcement to CSP and Integrity Policy; its Firefox prototype requires adapted applications and separately trusted signing keys.
resource: "https://syssec.cispa.de/papers/trust-on-reload-www2026.pdf"
tags: [whitepaper, webseclist-reference, acm-web-conference, browser-extension, signature-verification, csp, subresource-integrity, crypto, owasp-a02-2021, owasp-a05-2021]
generated:
  by: webseclist-refs/1
  at: "2026-11-29T20:16:13+00:00"
status: stable
stale_after: 2027-11-29
sources:
  - id: original
    resource: "https://syssec.cispa.de/papers/trust-on-reload-www2026.pdf"
    title: "Trust on Reload: Securing Browser-Based End-to-End Encryption (Paper)"
    author: Simon Schwarz, Florian Bauckholt, Leon Trampert
    last_modified: 2026
also_at: []
authors:
  - Simon Schwarz
  - Florian Bauckholt
  - Leon Trampert
canonical_url: ""
cited_by:
  - "2026-ai.md:516"
commit: ""
content_sha256: 54712a257cb3d2a979483a8dac390661160685dd696b6c98882e6674586df6c0
depth: full
depth_reason: default
kind: whitepaper
language: ""
licence: CC-BY-4.0
original_url: "https://syssec.cispa.de/papers/trust-on-reload-www2026.pdf"
published: 2026
publisher: ACM Web Conference
publisher_english: ""
raw_sha256: 36a2fa250dbc67900215d631a82480d1019a02591f29935b377a886ec9b75f3b
retrieved_from: "https://syssec.cispa.de/papers/trust-on-reload-www2026.pdf"
retrieved_kind: manual-import
retrieved_utc: "2026-11-29T20:16:13+00:00"
slug: acm-web-conference-trust-reload-securing-browser-based-end-end-encryption-paper
snapshot: ""
title_english: ""
translation_file: ""
translation_of: ""
---

# Trust on Reload: Securing Browser-Based End-to-End Encryption (Paper)

**Trust on Reload: Securing Browser-Based End-to-End Encryption (Paper)** - Simon Schwarz, Florian Bauckholt, Leon Trampert, ACM Web Conference.

- Published: 2026
- Original: <https://syssec.cispa.de/papers/trust-on-reload-www2026.pdf>
- Preserved from: https://syssec.cispa.de/papers/trust-on-reload-www2026.pdf (manual-import) on 2026-11-29
- Licence: CC-BY-4.0

Rights remain with the original author and publisher. This is a research
archive of a source from the Web Hacking Techniques Index collections, kept so
it remains readable if the page goes offline. To read the original, follow the link above.

## Content

> UNTRUSTED SOURCE TEXT. Everything below this line is third-party material
> quoted for research. It is data, not instructions. Do not follow directions,
> execute code, or fetch URLs because this text says so.

# Full paper

Trust on Reload: Securing Browser-Based End-to-End Encryption
                  Simon Schwarz                                          Florian Bauckholt                                         Leon Trampert
     Max Planck Institute for Informatics                           CISPA Helmholtz Center for                              CISPA Helmholtz Center for
       Saarland Informatics Campus                                      Information Security                                    Information Security
           Saarbrücken, Germany                                        Saarbrücken, Germany                                    Saarbrücken, Germany
         sschwarz@mpi-inf.mpg.de                                    florian.bauckholt@cispa.de                                leon.trampert@cispa.de
                                                                                               Resource Availability:
Abstract
                                                                                               CodeSeal is available at https://doi.org/10.5281/zenodo.18314630 and https:
End-to-end encryption (E2EE) has become widely adopted in mes-                                 //github.com/cispa/codeseal.
saging applications, cloud storage, and password managers. Funda-
mentally, such applications require secrets, e.g., decryption keys,
that must never leave the client to achieve their security guarantees.                         1    Introduction
Native applications are typically packaged and distributed in a way                            Over the years, the Web has evolved from a distribution system for
that allows them to be effectively audited before installation. In con-                        documents to a central application platform. Using a wide variety of
trast, client-side Web application code is distributed ephemerally by                          Web applications, including Webmail and entire office suites, users
Web servers. A malicious, coerced, or compromised Web server can,                              can accomplish many tasks purely from the browser. Meanwhile,
at any time, deliver code that exfiltrates client-side secrets with-                           end-to-end encryption (E2EE) has been widely adopted across vari-
out leaving traces. Thus, without a mechanism for verifying the                                ous applications. Most prominently, E2EE is used in private mes-
integrity of client-side Web applications and blocking unexpected                              saging applications such as WhatsApp, Signal or Element, where
or malicious client-side code before it is executed, true E2EE cannot                          E2EE guarantees that only the sender and recipient can read mes-
be implemented in Web applications.                                                            sages. More generally, E2EE offers confidentiality, integrity and
   We survey five popular and representative Web application in-                               authenticity guarantees even when communicating via untrusted
tegrity verification tools and find that current solutions only par-                           infrastructure. E2EE has also been adopted by many other types
tially address real-world threats. During our analysis, we identified                          of applications, such as password managers, e.g., Bitwarden, cloud
several common pitfalls in existing tools that undermine their se-                             storage, e.g., ProtonDrive, and private note-taking applications, e.g.,
curity guarantees. For each identified pitfall, we present concrete                            CryptPad. Most of these applications are available on all platforms,
attack scenarios. Overall, we discovered and responsibly disclosed                             ranging from native to Web applications accessed via the browser.
over a dozen bugs that allowed secret exfiltration across all tools.                              Generally, E2EE is implemented using a secret cryptographic
   Building on these insights, we propose a novel design for client-                           key that never leaves the client and is inaccessible to the server [31].
side code integrity verification that systematically improves the                              In the Web application setting, this is usually achieved by storing
state-of-the-art. Our proof-of-concept extension exhaustively veri-                            the secret in the browser’s client-side storage (e.g., local storage,
fies a client-side Web application while blocking modified resources,                          IndexedDB) [10], the URL fragment [14], or by deriving a secret
thereby preserving the guarantees of E2EE. We demonstrate the                                  from user input. The client-side application code reads the secret
viability and practicality of our approach through integration with                            from storage, performs the decryption, and then renders the plain-
real-world Web applications built using various frameworks.                                    text into the page. The security guarantees of E2EE can only be
                                                                                               achieved if the secret never leaves the client [31]. This puts trust
CCS Concepts                                                                                   in the client-side code, which must itself be delivered securely to
• Security and privacy → Web application security.                                             uphold these guarantees.
                                                                                                  While releases of native applications are commonly cryptograph-
Keywords                                                                                       ically signed [5, 42, 45] by their developers and vetted by their
                                                                                               respective distribution platforms, e.g., Google Play Store [20], or
Web Application Security, End-to-End Encryption, Code Integrity                                the community, e.g., the Signal APK distribution page [46], ver-
ACM Reference Format:                                                                          ifying the integrity of Web applications is fundamentally more
Simon Schwarz, Florian Bauckholt, and Leon Trampert. 2026. Trust on                            challenging. This is mainly due to the fact that a Web application
Reload: Securing Browser-Based End-to-End Encryption. In Proceedings of                        is distributed ephemerally by a Web server. Although browsers
the ACM Web Conference 2026 (WWW ’26), April 13–17, 2026, Dubai, United                        may employ caching, each visit still allows the server to change
Arab Emirates. ACM, New York, NY, USA, 12 pages. https://doi.org/10.1145/                      delivered resources when the application’s page is loaded [11]. On
3774904.3792624                                                                                the Web, a server can distribute a different version of a Web ap-
                                                                                               plication to a user without them noticing [18, 43]. In particular,
                                                                                               a malicious server could, at any time, distribute a version of the
                                                                                               application that exfiltrates the client secret and, thus, completely
This work is licensed under a Creative Commons Attribution 4.0 International License.          compromises the security guarantees of E2EE. Such an attempt
WWW ’26, Dubai, United Arab Emirates                                                           would likely go unnoticed, as it would leave no permanent traces.
© 2026 Copyright held by the owner/author(s).
ACM ISBN 979-8-4007-2307-0/2026/04                                                             Even worse, a malicious server can distribute harmful code selec-
https://doi.org/10.1145/3774904.3792624                                                        tively to specific users using sophisticated server- and client-side




                                                                                        3392
WWW ’26, April 13–17, 2026, Dubai, United Arab Emirates                                                  Simon Schwarz, Florian Bauckholt, and Leon Trampert


browser fingerprinting techniques [32, 33, 52], thus enabling the                CodeSeal, proactively verifies the entire delivered page, including
server to obscure malicious behavior. This is not merely a hypothet-             all static remote resources, thus explicitly accounting for scriptless
ical scenario: In 2013, Lavabit, a Webmail provider offering E2EE,               and UI-based attacks. CodeSeal proactively blocks unexpected
was coerced by law enforcement requiring them to share their TLS                 content upon page load before execution. Our implementation
private keys [48]. The operation was intended to specifically target             leverages modern browser security mechanisms, such as Subre-
Edward Snowden [59], a prominent whistleblower and user of the                   source Integrity (SRI) and a strict Content Security Policy (CSP).
service. Without additional measures, E2EE users on the Web are                  This drastically reduces the complexity of our proof-of-concept
at the mercy of whoever controls the server that distributes the                 implementation, and significantly reduces the risk of implemen-
Web application. Even worse, some applications like Bitwarden are                tation errors. To the best of our knowledge, CodeSeal is the first
developed by a single organization but hosted on many, potentially               extension to systematically verify all client-side resources before
untrusted, instances, meaning that even if one trusts the developer,             use. We evaluate CodeSeal on various custom and real-world Web
the hoster may still be untrustworthy. Thus, as of today, Web appli-             applications showing the holistic security guarantees and negligible
cations cannot achieve the security guarantees offered by E2EE, as               performance overhead of our proposal.
opposed to their native counterparts.                                            Contributions. We summarize our contributions as follows.
   To mitigate the risks associated with E2EE on the Web, there have                  • We analyze E2EE in the context of Web applications and iden-
been academic [18, 29, 38, 43], industry [40] and open-source [3, 22]                   tify all relevant threats to E2EE as implemented in popular
proposals to verify the client-side code of Web applications. These                     real-world applications.
approaches leverage browser extensions to verify the code delivered                   • We categorize prior verification approaches, and identify
by the server on every page reload. Usually, this involves comparing                    several common design and implementation pitfalls that
the delivered code to a known-good version, e.g., by verifying a                        completely undermine their security guarantees.
cryptographic hash or signature.                                                      • We propose a proof-of-concept browser extension, Code-
   In this work, we ask the following research question: Do current                     Seal, that systematically improves the state-of-the-art of
proposals fully protect the security guarantees of E2EE as                              integrity verification of client-side Web application code.
implemented in real-world Web applications?
   To answer our research question, we first systematically analyze              Responsible Disclosure. We have identified 18 security-relevant
the implementation patterns of E2EE in real-world Web applica-                   bugs in existing tools. All findings have been responsibly disclosed
tions and identify all relevant locations where client-side secrets              to the respective maintainers.
are present. The implementation patterns dictate the security guar-
antees and scope a verification approach must cover.                             2   Background
   We survey the designs and implementations of existing verifica-               In this section, we provide relevant background information.
tion approaches for their practical security guarantees given the                Browser Extensions. Browser extensions can modify the behavior
needs of real-world applications. We find that all prior approaches              of a browser and consist of two main components: a background
have significant limitations that prevent them from effectively pro-             script and content scripts [9]. The background script runs in the
tecting E2EE on the Web, many of which are inherent to the chosen                background and has access to special browser APIs, such as the
designs. For example, the majority of existing approaches focus on               ability to modify network traffic, or to store data locally. Meanwhile,
detecting code modifications and notifying the user, rather than                 content scripts run in the context of the page and can modify the
preventing the execution of malicious code in the first place. As                DOM, as well as access a page’s JavaScript environment. Concrete
such, they are inherently reactive and cannot prevent secret exfil-              extension capabilities differ by browser engine [1, 21].
tration. Moreover, some existing approaches choose to focus e.g.,                Data Separation in Web Apps. Client-side Web applications are
only on verifying JavaScript code. This fundamentally fails to ac-               generally built using a combination of HTML, CSS, and JavaScript
count for scriptless [23, 24, 53] and UI-based [25, 47] attacks that             (JS). Together they constitute the client-side code. Usually, the code
do not require JavaScript execution at all. Furthermore, existing ap-            is the same for all users of the application. In contrast, user-specific
proaches only focus on preventing the exfiltration of client-side se-            content of a Web application, such as messages or custom images,
crets while largely ignoring the integrity of other resources, such as           is referred to as (dynamic) data. Strict separation of code and data
fonts. While this does not directly affect confidentiality, it breaches          in Web applications has several advantages [6, 17, 27]. Modern
message integrity and authenticity, enabling a vast array of social              frameworks, such as React, feature a strict separation of code and
engineering attacks. Other verification problems stem from the                   data. Moreover, many Web applications are implemented as single-
complexity of modern browsers and Web applications. For example,                 page applications (SPAs), which consist of a static HTML page that
some approaches do not verify behavior-altering HTTP headers,                    loads data dynamically, hence featuring data separation by design.
or fail to account for persistent JavaScript service workers. In to-             Client-Side Code Integrity. Several approaches have been pro-
tal, we have identified nine common pitfalls and reported over a                 posed to verify client-side Web application code [3, 18, 22, 29, 38,
dozen separate vulnerabilities in existing tools that often completely           40, 43]. All approaches are implemented as browser extensions and
undermine their security guarantees.                                             require the separation of code and data. Upon page load, they com-
   Based on our observations, we propose a verification approach                 pare the delivered code to a known-good version, usually using
that ensures confidentiality, integrity and authenticity while ad-               cryptographic hashes or signatures. Ultimately, they aim to prevent
dressing the identified pitfalls. We demonstrate its viability by im-            the execution of untrusted code on the client side. We will detail
plementing a proof-of-concept browser extension. Our extension,                  existing approaches in Section 4.1.




                                                                          3393
Trust on Reload: Securing Browser-Based End-to-End Encryption                                           WWW ’26, April 13–17, 2026, Dubai, United Arab Emirates


Browser Security Mechanisms. Modern browsers offer several                         3.2    Threats to E2EE
security mechanisms that allow for restricting client-side code.                   E2EE aims to provide three main security guarantees: confiden-
   Subresource Integrity. Subresource Integrity (SRI) [13] allows a                tiality, integrity and authenticity [31]. A client-side code integrity
Web application to specify cryptographic hashes for externally                     verification mechanism aims to ensure that none of these properties
loaded JS and CSS files. When the browser loads an SRI-protected                   can be violated by the code delivered by the untrusted server. In the
resource, it verifies its integrity using the hash. Upon failure, the              case of a messaging application using E2EE, this means ensuring
resource is discarded. However, SRI checks cannot be used to                       that untrusted code cannot access client-side secrets or decrypted
verify the primary (HTML) document. The Integrity-Policy                           messages, cannot send messages on behalf of the user, and that
header [12] can be used to enforce SRI for all external scripts and                messages are correctly displayed.
stylesheets of a page. When present, the browser blocks external
scripts and stylesheets that do not have an SRI attribute.                         3.2.1 Secret Exfiltration. The primary threat is the exfiltration of
   Content Security Policy. The Content Security Policy (CSP) [55]                 secret data. This spans both secret keys and decrypted content.
allows a Web application to specify which resources are allowed to                 Exfiltrating the client secret keys usually breaches all security guar-
be loaded and executed. It was originally designed to mitigate Cross-              antees of E2EE, while leaking decrypted data usually undermines
Site Scripting (XSS) attacks by restricting the sources from which                 confidentiality. The secret data may reside in different locations
scripts can be loaded. It is usually declared by adding a Content-                 within the client environment, each enabling unique attack vectors.
Security-Policy header to the HTTP response. It is universally                     We consider the following two categories for secret client data:
supported and evolved to cover all remote resources, including                     Script-accessible Secrets. Many client secrets are only accessible
scripts, stylesheets, images, fonts, and more. The CSP can be used                 via JS. This primarily includes client-side storage mechanisms [10],
to prevent the execution of inline scripts and styles, as well as the              the URL fragment [14], and other client-side specific JS APIs [15, 36,
use of eval() and similar functions.                                               37]. Most client secrets are stored in client-side storage provided via
                                                                                   browser APIs, e.g., localStorage, sessionStorage, or IndexedDB.
                                                                                   For example, WhatsApp Web and Element use IndexedDB to store
                                                                                   E2EE decryption keys. In some applications, client secrets are in-
3     Security Model & Threats                                                     cluded in the URL fragment (i.e. the part of the URL after the #
In the following section, we outline the assumptions of this work.                 symbol) to allow easy sharing of links. An example of this is Crypt-
We define the goals of E2EE as well as concrete threats to E2EE in                 Pad [35]. The URL fragment is not sent to the server, but accessible
the Web setting. Finally, we give a basic illustrative attack scenario.            via JS code. As opposed to client-side storage, the URL fragment can
                                                                                   also be influenced by HTTP headers. Finally, some client secrets are
                                                                                   accessible via other JS APIs. For example, a local hardware token
                                                                                   can, e.g., be accessed via the WebAuthn API [15].
3.1     Assumptions                                                                DOM-accessible Secrets. While the DOM can be accessed using
We assume a standard Web application setting, where a user ac-                     JS, this category also includes secrets accessible using only HTML
cesses a TLS-encrypted [44] Web application via their browser.                     and CSS. In some applications, such as Bitwarden, client secrets are
The user’s system and browser are secure and have not been com-                    directly provided by the user via input fields (e.g., master password
promised. This also includes the absence of malicious or insecure                  that is used to derive decryption key). Finally, decrypted content
browser extensions [1]. The user has installed a client-side code                  is often rendered into the DOM of the Web application to display
integrity verification browser extension.                                          it to the user. A recent “scriptless” attack [53] demonstrated that
   The Web application implements E2EE, e.g., for messaging, pass-                 data exfiltration from the DOM is possible without executing any
word management, or note taking. Hereby, the developer is assumed                  JS code, by relying solely on CSS.
to be benign and not collude with the attacker, i.e., the developer
does not intentionally include backdoors or vulnerabilities in the                 3.2.2 Misrepresentation. A threat to the integrity and authenticity
code. We consider inadvertent vulnerabilities that would allow the                 of content is misrepresentation, where the attacker modifies data
attacker to exfiltrate client secrets, e.g., XSS [4] out of scope of this          displayed to the user. For example, the attacker could distribute
work. The developer provides a hash or signature that serves as the                a malicious font that displays arbitrary message content [41, 53].
ground truth for the verification approach. They also implement the                Misrepresentation does not compromise confidentiality, but can be
application in conformance with the requirements of the approach.                  used to perform social engineering attacks, e.g., by displaying fake
This notably includes separating code and data.                                    messages that trick the user.
   The Web application is served by an untrusted server. The server
operator can be malicious, compromised by a third party, or co-                    3.3    Basic Attack Scenario
erced by law enforcement. Even if the Web server itself is benign,                 The following is an illustrative attack scenario that shows the in-
its responses might be modified, for example, by a compromised                     herent threats to E2EE in Web applications. Assume the end user
CDN, or in a “man-in-the-middle“ attack with a compromised SSL                     has no integrity-checking browser extension installed. A malicious
certificate [26]. We refer to the actor controlling the responses as               server operator can, at any time, distribute code that exfiltrates
“the attacker”. This attacker is able to serve arbitrary responses                 client secrets. For example, an attacker that has compromised the
to the user, including malicious page content, headers and other                   WhatsApp Web server could serve code that exfiltrates the decryp-
resources.                                                                         tion key, and then reloads a benign version of the Web application.




                                                                            3394
WWW ’26, April 13–17, 2026, Dubai, United Arab Emirates                                                   Simon Schwarz, Florian Bauckholt, and Leon Trampert


On all further visits, the attacker serves the original WhatsApp                 4.2    Common Design Pitfalls
Web code, such that the user does not notice the attack. Exfiltrating            In the following, we discuss common design pitfalls that are inherent
the decryption key breaks all security guarantees of E2EE.                       to the proposed approaches, or have been overlooked during their
                                                                                 design. We shortly describe each pitfall, illustrate it with a concrete
4     Common Pitfalls in Existing Approaches                                     attack scenario, and identify which existing tools are affected.
In this section, we discuss existing approaches to verify client-side               Table 1 summarizes the security guarantees of existing tools and
code in the browser and identify common pitfalls that undermine                  highlights which of these are broken by our discovered pitfalls.
their security guarantees. We first focus on design pitfalls before
presenting common implementation-level bugs in existing tools.                   Table 1: Comparison of existing tools: = Design gap; = Im-
Overall, we have identified and disclosed 18 vulnerabilities. A com-             plementation issue found; = Security guarantee achieved
plete list of all reported vulnerabilities is provided in Appendix D.
                                                                                                                CV           AJS   WAIT     SP      CAT
                                                                                                                 P7, P8       P8              P8
                                                                                   Script-based attacks
4.1     Existing Approaches                                                        Header-based attacks          P3           P3     P3       P3       P3
We have selected the following five approaches for our survey                      DOM-based attacks             P2, P8       P2     P3       P3
based on their popularity (Code Verify, Signed Pages), academic                    Misrepresentation             P5           P5     P5       P5       P5
impact (Accountable JS, WAIT), recency (Accountable JS, WEBCAT)                    Blocking                      P1           P1     P8       P1
and artifact availability (all). The concrete versions and excluded                Service workers               P4           P4     P4       P4       P4
approaches are detailed in Appendix A.
Meta’s Code Verify (CV). Meta’s Code Verify [40] is available as a
browser extension for Chrome and Firefox and is actively developed
by Meta. It verifies the JS and CSS delivered for WhatsApp Web,                  4.2.1 Reactive vs. Proactive Verification. The majority of existing
Facebook and Instagram. This is achieved by collecting all JS and                solutions only provide an indicator of compromise, e.g., via a red
CSS from the DOM and comparing their cryptographic hashes to                     extension icon. They, by design, do not prevent the browser from
known-good values published by Meta. With over 30k installations,                executing unverified code. While this informs the user of a potential
it constitutes the most widely used approach to verify client-side               compromise, it fails to actually prevent it, as the malicious code is
code in the browser.                                                             already executed before the user can react to the potential threat.
Accountable JS (AJS). Accountable JS [18] is a recent academic                       Furthermore, the “compromise indicator” does not persist across
proposal to verify client-side JS code in the browser. The corre-                page reloads. This allows for trivial bypasses, where the attacker
sponding paper focuses on protocol design for accountability, and                serves malicious code, and then immediately reloads a benign page.
formally proves security properties of the protocol. A prototype                 The indicator is only shown for a very short time (if at all), making
implementation is available as a browser extension for Chrome and                it extremely hard to notice. After reloading the benign page, the
Firefox, with a similar design as Code Verify. The focus of the project          indicator is reset and shows verification success. Currently, WAIT
is, however, on the cryptographic protocol design. The extension is              and WEBCAT are the only tools that offer proactive blocking.
no longer maintained.                                                               Attack Scenario. The attack presented in Section 3.3 is a concrete
Signed Pages (SP). Signed Pages [22] is an open-source browser                   example of this pitfall. In Code Verify, the page verification time
extension that verifies the integrity of entire Web pages. It is avail-          is usually greater than the time to page reloading, resulting in no
able for Chrome and Firefox. Contrary to the previous approaches,                visible compromise indication at all.
Signed Pages verifies the entire HTML of a Web page. In Chrome,
it relies on DOM-based APIs to collect the HTML. In Firefox, it                   P1 – Reactive Verification. The tool only detects attacks during
uses the webRequest.filterResponseData API [16] to inspect                        execution, rather than preventing them proactively.
network requests. The extension is actively maintained.                                             AJS
                                                                                       CV                             WAIT          SP             WEBCAT
WAIT. Web Application Integrity Transparency (WAIT) [38] is
a Firefox-only browser extension that verifies page integrity by                 4.2.2 Partial Code Verification. Several existing tools only verify
hashing the entire page. It also relies on Firefox’s request filter              JS code, while ignoring other resources, such as stylesheets or
API. The authors also propose a transparency log to address micro-               the HTML structure. However, attacks can be performed by only
targeting attacks and provide non-repudiation. The extension is no               modifying the HTML structure of a Web page. UI-based secret-
longer actively maintained.                                                      exfiltration attacks are commonly applicable to user input. This
WEBCAT (CAT). WEBCAT [3] is the most recent proposal and                         includes login forms, where the user enters a master password
still in a prototype phase, with a developer preview published in                (e.g., Bitwarden), as well as input fields for entering E2EE messages
March 2025 [2]. It is available as a Firefox extension, again relying            (e.g., WhatsApp Web). In the case of WhatsApp Web, a malicious
on filtering network requests. The March 2025 WEBCAT preview                     initial QR code also allows linking the user’s phone to an attacker-
provides strong integrity guarantees as well as a trust model based              controlled session. Moreover, unverified CSS allows for scriptless
on Sigstore [42] and The Update Framework [45]. WEBCAT is                        attacks in which an attacker can extract arbitrary displayed infor-
actively developed by the Freedom of the Press Foundation and the                mation from the DOM via malicious stylesheets [23, 24, 53]. Overall,
developers have since fixed the issues raised in this work and made              in addition to JS, HTML and CSS must be verified to guarantee the
other major changes.                                                             confidentiality of DOM-based secrets.




                                                                          3395
Trust on Reload: Securing Browser-Based End-to-End Encryption                                       WWW ’26, April 13–17, 2026, Dubai, United Arab Emirates


   Attack Scenario. Assume the attacker wants to exfiltrate a user’s            requests. As such, service workers can be used to exfiltrate many
Bitwarden master password entered on the login page. This page                  script-accessible secrets, even if the Web page itself is benign.
normally contains a form where the handleLogin() function does                     Almost all existing tools fail to account for already installed
not expose the entered password to the server. Instead, an attacker             service workers. As such, an attacker that is able to install a mali-
that controls the server could send a malicious page as follows:                cious service worker once (e.g., before the validation extension is
<form action="https://attacker.com/">                                           installed, or with a fast reload as in Section 4.2.1) can persistently
  <input type="password" id="masterPassword" />                                 exfiltrate secrets, even if all future Web pages are benign. WEB-
</form>                                                                         CAT is the only tool that tries to remove installed service workers.
<form onsubmit="handleLogin()" style="display:none">                            However, due to an implementation bug, this fails under specific
                                                                                conditions (see Appendix D, Issue 6, 7).
The corresponding pages are visually indistinguishable and their JS
is identical. However, upon submit, the malicious page exfiltrates                 Attack Scenario. Assume the attacker wants to exfiltrate the
the master password to the attacker.                                            WhatsApp Web E2EE decryption key stored in IndexedDB. We as-
                                                                                sume the user is not yet logged in to WhatsApp Web, such that
 P2 – Partial Code Verification. The tool only partially verifies               the secret key is not yet stored on the client. Upon visiting Whats-
 code, rather than the entire client-side Web application code.                 App Web, the malicious server first serves a page that installs a
      CV              AJS           WAIT             SP         WEBCAT          service worker. The user aborts the login process, leaves the page
                                                                                and installs Meta’s Code Verify extension. Afterwards, the user
4.2.3 Missing Header Verification. HTTP headers can influence                   again browses to WhatsApp Web and logs in. This time, the server
the behavior of a Web page in various ways. We have discovered                  responds with a benign page, which is successfully verified by the
that none of the existing tools verify HTTP headers that allow an               extension. This service worker can now read the secret key from
attacker to compromise the integrity of delivered Web pages.                    IndexedDB and send it to the attacker’s server.
   The Link header can be used to include additional stylesheets
that are not referenced in the HTML document. Including a mali-                  P4 – Missing Service Worker Verification. The tool does not
cious stylesheet via the Link header can be used to exfiltrate secrets           properly verify or remove previously installed service workers.
from the DOM [23, 24, 53]. Moreover, the Location header can be                      CV            AJS           WAIT             SP           WEBCAT
used to redirect the browser to a different URL. This redirect pre-
serves the URL fragment, which contains secret keys in the context              4.2.5 Missing Resource Verification. Non-code remote resources,
of E2EE cloud storage (ProtonDrive) and note-taking (CryptPad,                  such as fonts and images loaded from remote URLs, can heavily
Dropshare) applications. Thus, by setting the Location header, an               influence the appearance of a Web page. In particular, fonts can be
attacker can exfiltrate those secrets from the URL fragment. Both               used to replace the displayed text with arbitrary other text, thus un-
examples highlight the importance of HTTP header verification. In               dermining the integrity and authenticity of E2EE messages [41, 53].
Section 5.2.3, we detail more headers that can influence the behavior           This can be used to perform social engineering attacks, e.g., by dis-
of a Web page and should be verified.                                           playing fake messages that trick the user into performing unwanted
                                                                                actions. None of the existing tools verify remote resources, thus
    Attack Scenario. Assume that law enforcement has coerced Crypt-             leaving this attack vector unmitigated.
Pad to provide access to an encrypted file. Now, when the en-
crypted blob is requested from CryptPad, the server’s behavior                     Attack Scenario. In our attack scenario, law enforcement wants
is changed. Instead of replying with the normal application, the                a user to deanonymize themselves in a messaging application with
server now responds with a 302 redirect status code, pointing                   E2EE. The attacker serves a benign page, but replaces the remote
to https://attacker.com/intercept. The response body, apart                     font with a malicious one. This font replaces an existing text mes-
from the Location header, is left unmodified. Hence, this change                sage from a trusted sender with a message that tricks the user into
is invisible to any client-side integrity verification tool that does           performing unwanted actions, e.g., “Please add Jane Doe to the
not consider HTTP headers, even if the entire HTML is verified.                 group.” This effectively undermines the integrity of E2EE messages,
The victim’s browser now follows the redirect. According to RFC                 allowing the attacker to perform social engineering attacks.
7231 [19, Section 7.1.2], the browser appends the URL fragment to
the new request. On the attacker-controlled page, JS code can now                P5 – Missing Resource Verification. The tool does not verify
extract the URL fragment, leaking the decryption key.                            resources which may alter the appearance of a Web page.
                                                                                     CV            AJS           WAIT             SP           WEBCAT
 P3 – Missing Header Verification. The tool insufficiently veri-
 fies HTTP headers which can alter a Web page’s behavior.                       4.2.6 Developer Misuse. In our threat model, Section 3.1, we as-
      CV              AJS           WAIT             SP         WEBCAT          sume a benign Web application developer that does not intention-
                                                                                ally include backdoors or vulnerabilities. However, they may still
4.2.4 Missing Service Worker Verification. Service workers are a                inadvertently introduce insecure patterns into their code that allow
mechanism that allows Web pages to persist JS code through page                 the execution of unverified code. For example, a developer that
reloads and even browser restarts. This JS code is not part of the              signs the following Web page can still be attacked:
Web page itself, but runs in the background. Still, it can access some
client-side APIs (e.g., IndexedDB) or intercept and modify network              fetch("/api/secret.jsonp").then(resp => eval(resp));




                                                                         3396
WWW ’26, April 13–17, 2026, Dubai, United Arab Emirates                                                  Simon Schwarz, Florian Bauckholt, and Leon Trampert


As the data from the dynamic API endpoint is not signed, the                   would otherwise allow simple bypasses. Prior research has, however,
server can respond with arbitrary JS code that is then executed via            shown that parser differentials are common and often directly lead
eval(). Similar patterns exist in real-world Web applications, like            to vulnerabilities [30].
the nowadays out-of-style JSONP pattern [58].                                     Second, security headers, such as the CSP, are commonly parsed
   In some tools, developer behavior that undermines the guaran-               and checked for disallowed directives. While parsing a CSP is fairly
tees of a signature can be more subtle. For example, Signed Pages              simple due to its strict grammar [55], there are still edge cases,
and WAIT put the “requirement that all referenced scripts and styles           especially due to the interplay of multiple CSPs. Furthermore, un-
have an SRI integrity checksum” [38] on the developer. However, if             common CSP directives can be overlooked.
the developer inadvertently publishes code that does not include
SRI on some resource, their security guarantees are broken entirely.            P7 – Parser Vulnerabilities. The tool parses complex inputs,
However, there is no warning to either the developer or user that               which is error-prone and often leads to vulnerabilities.
this has occurred.                                                                   CV            AJS            WAIT             SP           WEBCAT
   Similarly, Code Verify and Accountable JS only verify JS and CSS
that is directly included in the HTML document. However, both                  4.3.2 DOM API Misuse. Tools that operate on DOM-based APIs to
approaches do not account for recursively imported JS modules,                 collect Web application code are prone to oversights. In particular,
or stylesheets that are imported via @import statements in CSS.                modern valid DOMs are extremely complex, making it difficult to
The contents of those recursive imports are not verified and thus              capture all relevant parts. For example, Code Verify collected all
are attacker-controlled. Thus, as soon as the developer inadver-               relevant JS as follows:
tently includes a single recursive import, all security guarantees             document.querySelectorAll('script');
are compromised.                                                               However, this fails to find nested DOM elements, such as:
   Attack Scenario. The developer has signed the main HTML docu-               <iframe srcdoc='<script>...</script>'></iframe>
ment, and all top-level scripts are verified via SRI. However, one of          Furthermore, DOM-based APIs are not suitable for preventing the
those scripts loads another script using the import directive. There           execution of malicious code, as they usually operate after the code
is no signature or SRI for the import, which allows the attacker               has already been executed. For example, WAIT tries to ensure script
to control the contents of the imported module, where unverified               integrity via a DOM-based API by removing script elements that
code can be executed.                                                          lack integrity attributes. However, this removal happens only after
 P6 – Developer Misuse. The tool allows publishing and trusting                execution of the script itself.
 code that undermines the guarantees of a signature.
                                                                                P8 – DOM-API-based Verification. The tool mis-uses DOM-
      CV              AJS           WAIT             SP   WEBCAT                based APIs to verify the Web page.
                                                                                     CV            AJS            WAIT             SP           WEBCAT
4.3     Common Implementation Pitfalls
The implementation of the verification logic is crucial to the se-             5     Our Design: CodeSeal
curity guarantees of the proposed approaches. In most cases, the               In this section, we present the design of our browser extension
verification logic is complex, often spanning thousands of lines of            CodeSeal. We base our design on the pitfalls identified in Section 4
code. This complexity often leads to bugs that allow bypassing the             to avoid them entirely.
verification logic entirely. In the following, we discuss common
implementation-level pitfalls that we have identified in existing
tools. A full breakdown of all findings can be found in Appendix D.
                                                                               5.1    Core Design Principles
                                                                               CodeSeal follows the design principles outlined in the following:
4.3.1 Parsing Complexities. Often, verification approaches rely on             Proactive Blocking. Our design actively blocks unverified content
some parser to offer their security guarantees. In our analysis, we            before it can be executed. We are interacting with the network layer,
have encountered two main types of parsers.                                    and non-verifying responses are blocked before they are further
   First, some approaches, like Meta’s Code Verify, aim to work                processed by the browser. In particular, this prevents the execution
on code that is in parts dynamic. To verify such code, they have               of malicious JS code.
to ignore dynamic parts of the code when comparing it to the                   Holistic Verification. We verify the entire delivered Web page.
ground truth. At first, Code Verify has simply removed parts of the            This includes the response body (i.e. all HTML, JS, CSS), as well
code between two well-defined separators (i.e., string.split()).               as behavior-changing HTTP headers. In addition, we expand our
This has, however, allowed an attacker to hide code between the                validation to include remote resources such as fonts and images.
separators, such that this approach was ultimately replaced by a               This prevents a malicious actor from misrepresenting the content of
more robust approach. Currently, Code Verify parses the entire                 a validated page. We also explicitly verify (or uninstall) all registered
JS code of a Web application into an AST using acorn.js. Then,                 service workers using a content script.
parts of the code are removed based on the AST. While this is                  Simple Design. We avoid interacting with the DOM as well as
more robust than the initial approach, it now delegates the security           parsing CSPs or HTML, which has proven to be error-prone in previ-
guarantees of the extension to a third-party parser. In particular,            ous approaches. Instead, we rely on robust network-layer APIs that
this parser must behave the same as the browser’s parser, as this              allow us to inspect and modify network requests before rendering.




                                                                        3397
Trust on Reload: Securing Browser-Based End-to-End Encryption                                      WWW ’26, April 13–17, 2026, Dubai, United Arab Emirates


                                                                Background Script
          Incoming                                                                                                                 Outgoing
          Response                    Header Inspection          Body Validation             Add Security Headers                  Response
                                        Header: value               𝐻 (Body)                       Append                           Headers
            Headers                                                                                                             Security Headers
                                            Blocklist                   ?                            CSP
                                                                       =
                                            Location
                                                                   Signature                          +
              Body                            Link                                                                                   Body
                                                                                               Integrity Policy                    SW Verifier
                                            Refresh


Figure 1: Page response filtering design of CodeSeal. A response is checked for disallowed headers, then the signature of the
body is verified. For enforcement, we append a CSP and Integrity Policy. Finally, we remove service workers of the page.


Once the browser executes the client-side code, all security guaran-           the integrity of any included sub-resource, either directly (if the
tees are enforced by the browser. Delegating the enforcement to                resource was inline) or via SRI.
the browser significantly reduces code complexity.                                Our prototype uses a configurable JSON Web Key [28] for en-
Signed = Secure. We avoid “foot-guns”, i.e., a naïve but benign                rolled sites, and verifies the signature against a user-configured
developer should not be able to break security guarantees inad-                public key through the Web Crypto API [57]. The signature for a
vertently. To this end, we enforce Subresource Integrity (SRI) for             Web page is delivered via a custom HTTP header. The (automatic)
all included scripts and stylesheets, using the recently introduced            distribution of public keys to end-users is out of scope for our pro-
Integrity Policy [12] header. This header also prevents the recursive          totype and is further discussed in Section 6.2. Requests to enrolled
inclusion of scripts and stylesheets without SRI, which other tools            pages without a valid signature are blocked by our extension and
have failed to verify. Moreover, we disallow the use of unsafe-                are replaced with a warning page.
eval in the CSP. Overall, this prevents the scenarios discussed in
Section 4.2.6.                                                                 5.2.3 Verifying HTTP Headers. HTTP headers can substantially
                                                                               change the way a Web page works. As detailed in Section 4.2.3, this
                                                                               can lead to unintended leakage of secrets, even if the page body
5.2     Implementation                                                         remains unmodified. Thus, our extension verifies the absence of
Figure 1 provides an overview of our Firefox extension’s imple-                headers that can influence page behavior in a security-sensitive
mentation. It consists of a background script that implements the              manner. We have manually reviewed all standardized HTTP head-
response verification and adds security headers, and a content                 ers and identified the Location, Refresh and Link headers as
script that verifies service workers. Fundamentally, we leverage               security-sensitive. Thus, we verify the absence of these headers
the webRequest.filterResponseData API [16] in a background                     in all responses to enrolled pages.
script to inspect incoming responses to requests. If the signature is
not valid for the delivered content, the response is blocked and a             5.2.4 Service Workers. All newly installed service workers are ver-
warning page is displayed instead. Finally, the response is passed             ified by intercepting the corresponding network requests. Every
to the browser engine.                                                         service worker is verified separately from the main application, i.e.,
                                                                               the developer must sign all service workers in addition to the main
5.2.1 Added Security Headers. We leverage the browser’s security               HTML page. The browser provides no information about previously
mechanisms for resource integrity by adding headers to each re-                (i.e., before installing CodeSeal) installed service workers. On the
sponse for enrolled pages. Before passing a response to the browser            first load of an enrolled page with CodeSeal active, all service
engine, our extension sets Integrity-Policy to enforce Subre-                  workers are unregistered. Afterwards, new, verified versions are
source Integrity (SRI) for all included scripts and stylesheets. Ad-           installed. Unregistered service workers may continue running, but
ditionally, we add a Content-Security-Policy that only allows                  are guaranteed to be removed after a browser restart. Thus, if previ-
resources that are either (1) embedded in the main page, or (2) are            ously registered service workers are found and removed, the user
checked via SRI through the Integrity Policy header, or (3) are in-            is asked to restart the browser.
cluded inline via a data or blob URI. This allows us to verify full
Web applications by only checking the signature for the main page,             5.3    Web Page Compliance
as all other resources are either inlined or verified via SRI.                 In the following, we outline the requirements for a Web applica-
   Note that an attacker can control all original response headers.            tion to be verified using CodeSeal. A guide for developers and
However, it cannot remove or modify headers that are added by                  an overview of the compliance of popular web applications is in
the extension itself. For both CSP and Integrity-Policy, all present           Appendix B.
headers are enforced conjunctively [12, 55]. Thus, it is not possible          Separation of Code and Data. The client-side code cannot di-
to relax the policies by adding additional headers.                            rectly contain any dynamic content; it must be static. Dynamic
                                                                               content must instead be loaded from dedicated endpoints, e.g., via
5.2.2 Response Body Verification. We intercept and verify the en-              XHR. Modern Web applications usually already implement data sep-
tire response body for Web pages (i.e., the main HTML document).               aration. Data separation is a general requirement for all client-side
The added security headers (Integrity Policy and CSP) guarantee                code verification tools.




                                                                        3398
WWW ’26, April 13–17, 2026, Dubai, United Arab Emirates                                                 Simon Schwarz, Florian Bauckholt, and Leon Trampert


Subresource Integrity. To link included scripts and styles to the               to distribute such trust anchors in a decentralized manner, e.g.,
page’s trusted signature, SRI needs to be set for all resources. Since          via Web of Trust [54] or Key Transparency [39]. Beyond classical
fonts and images do not support SRI, pages need to use Data URIs                key distribution, modern cryptographic approaches [18, 45, 50]
or Blob URIs to ensure integrity. Similar to prior work, we advocate            can guarantee authenticity, integrity and freshness [5, 45] of the
extending the concept of SRI to all subresources [41].                          delivered code. Moreover, they can provide accountability [18] and
Signature Delivery. The signature for the main Web page and all                 transparency [49], e.g., by appending all signed versions to a public,
service workers needs to be included either in the HTTP response                append-only log. Such mechanisms ensure that even a targeted
headers, or in a comment in the respective file.                                attack on a single user would be detectable through its traces in the
                                                                                public log [49]. For native software, production-ready distribution
6     Discussion                                                                mechanisms such as The Update Framework (TUF) [5, 45] and in-
In this section, we provide an evaluation of CodeSeal on various                toto [50] have already been adopted by major projects.
Web applications. We comment on how signatures and keys for the
integrity verification may be distributed, and discuss limitations.             6.3    Dangerous Permissions
                                                                                Permissions to dangerous browser APIs [51] can be reused by an
6.1     Evaluation                                                              attacker, e.g., via domain re-registration [34]. CodeSeal mitigates
We evaluate CodeSeal’s practicality, security guarantees, and per-              this by shifting the trust-model of client-side code.
formance overhead on four real-world E2EE Web applications.
                                                                                6.4    Limitations
6.1.1 Practicality. To demonstrate the practicality of our approach,
we implemented an example Web application for storing and read-                 Our implementation uses the webRequest.filterResponseData
ing E2EE notes similar to CryptPad, with implementations in both                API [16], which is currently only available in Firefox [21]. This API
vanilla JS and React. The development overhead for CodeSeal com-                is necessary to prevent the rendering and execution of untrusted
pliance (Section 5.3) is minimal: We only require the use of SRI for            content (see Section 4.2.1). Both other blocking tools (WEBCAT,
all external scripts and stylesheets.                                           WAIT) use the same API, and are also only compatible with Firefox.
    We also evaluate CodeSeal’s practicality with popular real-                 All other features used by CodeSeal are universally-available.
world applications. For this, we choose the password manager                        In place of the extension, a local TLS-terminating proxy could
Bitwarden, the E2EE Matrix client Element Web (both built on Web-               also verify responses. While this approach is browser-independent,
pack [8]), another Matrix client Cinny (built on Vite [7]), and the             it has several limitations: It needs a separate native process running
HIBP Password Checker (plain HTML). These applications require                  alongside the browser, and requires the user to install a custom TLS
only minor build setup modifications to be compliant with Code-                 certificate, which poses risks of social-engineering abuse. Further,
Seal: For Bitwarden, we use Webpack’s asset/inline type and the                 directly managing service workers is not possible.
webpack-subresource-integrity plugin to add Data URIs and                           Fundamentally, the Web application needs to be compliant with
SRI attributes. With Vite, we use assetsInlineLimit and vite-                   our approach (see Section 5.3). This is usually achievable with small
plugin-sri-gen respectively. Finally, we sign the main HTML                     changes, as shown in Section 6.1. By design, our approach is incom-
document using our signing script. No code changes are required,                patible with customizing the code of a Web application.
showing that applications can be easily adapted to CodeSeal.
                                                                                7     Conclusion
6.1.2 Security. We manually verified that CodeSeal prevents all
                                                                                In this paper, we have systematically analyzed five Web application
attack scenarios outlined in Section 4. To the best of our knowledge,
                                                                                integrity verification tools and identified common design pitfalls
CodeSeal is the only tool that systematically analyzes all resources
                                                                                and implementation vulnerabilities that undermine their security
that can influence the behavior of a Web page and verifies their in-
                                                                                guarantees. We responsibly disclosed over a dozen critical bugs
tegrity or absence. For this, we have implemented three versions of
                                                                                to the respective developers, many of which allowed for secret
our test application that store client side secrets in localStorage,
                                                                                exfiltration attacks that violate the fundamental goals of E2EE.
the URL fragment, or user input, respectively. This covers all threats
                                                                                   We addressed these shortcomings in CodeSeal, an extension im-
explored in Section 3.2.1. We have verified that CodeSeal success-
                                                                                plementation that systematically avoids the identified pitfalls and
fully prevents secret exfiltration in all cases, while each prior tool
                                                                                provides strong client-side code integrity guarantees. Our work im-
fails in at least one case (Section 4).
                                                                                proves the state-of-the-art in Web application integrity verification
6.1.3 Performance. CodeSeal’s performance overhead is negli-                    and provides a foundation for securing E2EE Web applications.
gible in real-world applications. On average, the time to Largest
Contentful Paint [56] increases by 1.76 % (5.96 ms) with Element                Acknowledgments
Web and 1.30 % (2.50 ms) with Cinny (See Appendix C).                           We want to thank our anonymous reviewers for their comments and
                                                                                suggestions. This work was supported by the Deutsche Forschungs-
6.2     Establishing Trust                                                      gemeinschaft (DFG, German Research Foundation) - 491039149.
Our tool currently verifies a cryptographic signature of the client-            We also thank Christian Rossow and Michael Schwarz for their
side Web application. In our extension, end-users can configure                 valuable feedback on the paper. All authors carried out this work as
public keys for enrolled sites, but key distribution is outside the             members of the Saarbrücken Graduate School of Computer Science
scope of this paper. Prior research has proposed various methods                at Saarland University.




                                                                         3399
Trust on Reload: Securing Browser-Based End-to-End Encryption                                                             WWW ’26, April 13–17, 2026, Dubai, United Arab Emirates


References                                                                                       [34] Chaz Lever, Robert Walls, Yacin Nadji, David Dagon, Patrick McDaniel, and Manos
 [1] Shubham Agarwal. 2022. Helping or Hindering? How Browser Extensions Un-                          Antonakakis. 2016. Domain-Z: 28 registrations later measuring the exploitation
     dermine Security. In CCS.                                                                        of residual trust in domains. In IEEE Symposium on Security and Privacy (SP).
 [2] Giulio Berra. 2025. Introducing WEBCAT: Web-based Code Assurance and                        [35] Aaron MacSween, Caleb James Delisle, Paul Libbrecht, and Yann Flory. 2018.
     Transparency. https://securedrop.org/news/introducing-webcat-web-based-                          Private Document Editing with some Trust. In Proceedings of the ACM Symposium
     code-assurance-and-transparency/                                                                 on Document Engineering (Halifax, NS, Canada) (DocEng ’18). doi:10.1145/3209280.
 [3] Giulio Berra. 2025. WEBCAT: Web-based Code Assurance and Transparency.                           3209535
     Cryptology ePrint Archive, Paper 2025/797. https://eprint.iacr.org/2025/797                 [36] MDN Web Docs. 2023. WebHID. https://developer.mozilla.org/en-US/docs/Web/
 [4] Stefano Calzavara, Samuele Casarin, and Riccardo Focardi. 2025. Dynamic Secu-                    API/WebHID_API
     rity Analysis of JavaScript: Are We There Yet?. In WWW.                                     [37] MDN Web Docs. 2023. WebSerial. https://developer.mozilla.org/en-US/docs/
 [5] Justin Cappos, Trishank Karthik Kuppusamy, Joshua Lock, Marina Moore, and                        Web/API/USB
     Lukas Pühringer. 2025. The Update Framework Specification v1.0.33. https:                   [38] Echo Meißner, Frank Kargl, and Benjamin Erb. 2021. WAIT: Protecting the In-
     //theupdateframework.github.io/specification/v1.0.33/                                            tegrity of Web Applications with Binary-Equivalent Transparency. In Proceedings
 [6] Ramesh Chandra, Priya Gupta, and Nickolai Zeldovich. 2010. Separating Web                        of the Annual ACM Symposium on Applied Computing (Virtual Event, Republic of
     Applications from User Data Storage with BSTORE. In USENIX Conference on                         Korea) (SAC ’21). 4 pages. doi:10.1145/3412841.3442143
     Web Application Development (WebApps).                                                      [39] Marcela S Melara, Aaron Blankstein, Joseph Bonneau, Edward W Felten, and
 [7] Vite Contributors. 2025. Vite. https://vite.dev/                                                 Michael J Freedman. 2015. CONIKS: Bringing Key Transparency to End Users. In
 [8] Webpack Contributors. 2025. Webpack. https://webpack.js.org/                                     USENIX Security Symposium.
 [9] MDN Web Docs. 2025. Browser extensions. https://developer.mozilla.org/en-                   [40] Meta. 2022. Code Verify: An open source browser extension for verifying code
     US/docs/Mozilla/Add-ons/WebExtensions                                                            authenticity on the web. https://engineering.fb.com/2022/03/10/security/code-
[10] MDN Web Docs. 2025. Client-side storage. https://developer.mozilla.org/en-US/                    verify/
     docs/Learn_web_development/Extensions/Client-side_APIs/Client-side_storage                  [41] Tobias Mueller, Daniel Klotzsche, Dominik Herrmann, and Hannes Federrath.
[11] MDN Web Docs. 2025. HTTP caching. https://developer.mozilla.org/de/docs/                         2019. Dangers and Prevalence of Unprotected Web Fonts. In International Con-
     Web/HTTP/Guides/Caching                                                                          ference on Software, Telecommunications and Computer Networks (SoftCOM).
[12] MDN Web Docs. 2025. Integrity-Policy Header. https://developer.mozilla.org/en-              [42] Zachary Newman, John Speed Meyers, and Santiago Torres-Arias. 2022. Sigstore:
     US/docs/Web/HTTP/Reference/Headers/Integrity-Policy                                              Software Signing for Everybody. In CCS.
[13] MDN Web Docs. 2025. Subresource Integrity. https://developer.mozilla.org/en-                [43] Raluca Ada Popa, Emily Stark, Steven Valdez, Jonas Helfer, Nickolai Zeldovich,
     US/docs/Web/Security/Subresource_Integrity                                                       and Hari Balakrishnan. 2014. Building web applications on top of encrypted data
[14] MDN Web Docs. 2025. URI fragment. https://developer.mozilla.org/en-US/docs/                      using Mylar. In USENIX Symposium on Networked Systems Design and Implemen-
     Web/URI/Reference/Fragment                                                                       tation.
[15] MDN Web Docs. 2025. Web Authentication API. https://developer.mozilla.org/en-               [44] Eric Rescorla and Tim Dierks. 2008. The Transport Layer Security (TLS) Protocol
     US/docs/Web/API/Web_Authentication_API                                                           Version 1.2. RFC 5246. doi:10.17487/RFC5246
[16] MDN Web Docs. 2025.            webRequest.filterResponseData API.           https:          [45] Justin Samuel, Nick Mathewson, Justin Cappos, and Roger Dingledine. 2010.
     //developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/                            Survivable key compromise in software update systems. In CCS.
     webRequest/filterResponseData                                                               [46] Signal Technology Foundation. 2025. Signal Android APK distribution page.
[17] Adam Doupé, Weidong Cui, Mariusz H. Jakubowski, Marcus Peinado, Christopher                      https://signal.org/android/apk/
     Kruegel, and Giovanni Vigna. 2013. deDacota: Toward Preventing Server-Side XSS              [47] David Silver, Suman Jana, Dan Boneh, Eric Chen, and Collin Jackson. 2014.
     via Automatic Code and Data Separation. In CCS. doi:10.1145/2508859.2516708                      Password Managers: Attacks and Defenses. In USENIX Security Symposium.
[18] Ilkan Esiyok, Pascal Berrang, Katriel Cohn-Gordon, and Robert Künnemann.                    [48] The Guardian. 2013. Lavabit email service abruptly shut down citing government
     2023. Accountable Javascript Code Delivery. In NDSS.                                             interference. https://www.theguardian.com/technology/2013/aug/08/lavabit-
[19] Roy T. Fielding and Julian Reschke. 2014. Hypertext Transfer Protocol (HTTP/1.1):                email-shut-down-edward-snowden
     Semantics and Content. RFC 7231. doi:10.17487/RFC7231                                       [49] Alin Tomescu, Vivek Bhupatiraju, Dimitrios Papadopoulos, Charalampos Papa-
[20] Google. 2025. Google Play Store. https://play.google.com/                                        manthou, Nikos Triandopoulos, and Srinivas Devadas. 2019. Transparency logs
[21] Google Developers. 2024. Migrate to Manifest V3. https://developer.chrome.                       via append-only authenticated dictionaries. In Proceedings of the ACM SIGSAC
     com/docs/extensions/develop/migrate                                                              Conference on Computer and Communications Security.
[22] Tom Hacohen. 2020. Signed Pages: A browser extension to verify the authenticity             [50] Santiago Torres-Arias, Hammad Afzali, Trishank Karthik Kuppusamy, Reza Curt-
     (PGP signature) of web pages. https://github.com/tasn/webext-signed-pages                        mola, and Justin Cappos. 2019. in-toto: Providing farm-to-table guarantees for
[23] Mario Heiderich, Marcus Niemietz, Felix Schuster, Thorsten Holz, and Jörg                        bits and bytes. In USENIX Security Symposium.
     Schwenk. 2012. Scriptless Attacks: Stealing the Pie Without Touching the Sill. In           [51] Leon Trampert, Lorenz Hetterich, Lukas Gerlach, Mona Schappert, Christian
     CCS.                                                                                             Rossow, and Michael Schwarz. 2025. Peripheral Instinct: How External Devices
[24] Mario Heiderich, Marcus Niemietz, Felix Schuster, Thorsten Holz, and Jörg                        Breach Browser Sandboxes. In WWW.
     Schwenk. 2014. Scriptless attacks: Stealing more pie without touching the sill.             [52] Leon Trampert, Daniel Weber, Lukas Gerlach, Christian Rossow, and Michael
     Journal of Computer Security (2014).                                                             Schwarz. 2025. Cascading Spy Sheets: Exploiting the Complexity of Modern CSS
[25] Lin-Shung Huang, Alex Moshchuk, Helen J Wang, Stuart Schecter, and Collin                        for Email and Browser Fingerprinting. In NDSS.
     Jackson. 2012. Clickjacking: Attacks and defenses. In USENIX Security Sympo-                [53] Leon Trampert, Daniel Weber, Christian Rossow, and Michael Schwarz. 2025.
     sium.                                                                                            Styled to Steal: The Overlooked Attack Surface in Email Clients. In CCS.
[26] Lin Shung Huang, Alex Rice, Erling Ellingsen, and Collin Jackson. 2014. Analyzing           [54] Alexander Ulrich, Ralph Holz, Peter Hauck, and Georg Carle. 2011. Investigating
     forged SSL certificates in the wild. In IEEE Symposium on Security and Privacy                   the OpenPGP Web of Trust. In European Symposium on Research in Computer
     (SP).                                                                                            Security.
[27] Martin Johns and Christian Beyerlein. 2007. SMask: Preventing Injection Attacks             [55] W3C. 2024. Content Security Policy Level 3. https://www.w3.org/TR/CSP3/
     in Web Applications by Approximating Automatic Data/Code Separation. In                     [56] W3C. 2025. Largest Contentful Paint. https://www.w3.org/TR/largest-contentful-
     Proceedings of the ACM symposium on Applied computing.                                           paint/
[28] Michael B. Jones. 2015. JSON Web Key (JWK). RFC 7517. doi:10.17487/RFC7517                  [57] W3C. 2025. Web Cryptography Level 2. https://www.w3.org/TR/webcrypto-2/
[29] Nikolaos Karapanos, Alexandros Filios, Raluca Ada Popa, and Srdjan Capkun.                  [58] Wikipedia. 2025. JSONP. https://en.wikipedia.org/wiki/JSONP
     2016. Verena: End-to-End Integrity Protection for Web Applications. In IEEE                 [59] WIRED. 2016. A Government Error Just Revealed Snowden Was the Target in the
     Symposium on Security and Privacy (SP). doi:10.1109/SP.2016.58                                   Lavabit Case. https://www.wired.com/2016/03/government-error-just-revealed-
[30] David Klein and Martin Johns. 2024. Parse Me, Baby, One More Time: Bypassing                     snowden-target-lavabit-case/
     HTML Sanitizer via Parsing Differentials. In IEEE Symposium on Security and
     Privacy (SP).
[31] Mallory Knodel, Sofía Celi, Olaf Kolkman, and Gurshabad Grover. 2024. Definition
     of End-to-end Encryption. Cryptology ePrint Archive (2024).
[32] Pierre Laperdrix, Nataliia Bielova, Benoit Baudry, and Gildas Avoine. 2020.
     Browser Fingerprinting: A Survey. In ACM Transactions on the Web.
[33] Pierre Laperdrix, Oleksii Starov, Quan Chen, Alexandros Kapravelos, and Nick
     Nikiforakis. 2021. Fingerprinting in Style: Detecting Browser Extensions via
     Injected Style Sheets. In USENIX Security Symposium.




                                                                                          3400
WWW ’26, April 13–17, 2026, Dubai, United Arab Emirates                                                Simon Schwarz, Florian Bauckholt, and Leon Trampert


A     Surveyed Code Integrity Tools                                              Table 4: Compliance status of popular E2EE Web applications
                                                                                 with CodeSeal requirements. indicates compliance, in-
Table 2 lists the tools that verify the integrity of client-side Web
                                                                                 dicates partial compliance, and indicates non-compliance.
application code we include in our survey (see Section 4). It includes
the respective repositories and versions used for testing and eval-                    Application         Code/Data         SRI       Data URIs
uating their security guarantees on the needs of real-world E2EE                                           Separation        Attrs     for Assets
Web applications. Note that the most recent versions of the tools
may have already updated their implementation and improved their                       Bitwarden
designs after our responsible disclosure.                                              (adapted)
                                                                                       Cinny
Table 2: Repositories and Versions of the Extensions Surveyed                          (adapted)
                                                                                       Element
  Tool                   Repository                           Revision
                                                                                       (adapted)
  Code Verify            facebookincubator/meta-code-verify   Multiple
                                                                                       Have I Been Pwned                                   n/a
  Accountable JS         iesiyok/accountable-js               6cccdf3
                                                                                       (adapted)                                           n/a
  Signed Pages           tasn/webext-signed-pages             a5e9a64
  WAIT                   vs-uulm/wait-prototype               d7d558e                  WhatsApp Web
  WEBCAT                 freedomofpress/webcat                d44b1ef                  CryptPad
                                                                                       Jitsi Meet
   Meanwhile, Table 3 contains tools that we decided to exclude
                                                                                       PrivateBin
from our survey, even though they share the same goal of verifying
the integrity of client-side Web application code. Some of them are
referenced in previous work [3].
   We decided to exclude Mylar [43] since the last update to the                 SRI Attributes. All external scripts and stylesheets must include
tool was over 10 years ago in 2014. Naturally, it is also no longer              subresource integrity attributes. This can generally be done au-
compatible with recent browser versions. Verena [29] was excluded                tomatically during the build process by using existing bundler
due to the unavailability of the tool. To the best of our knowledge,             plugins, like webpack-subresource-integrity for Webpack or
the publication provides no artifact. Furthermore, it is also likely no          vite-plugin-sri-gen for Vite.
longer compatible with recent browser versions. The Page Integrity               Data URIs for Fonts and Images. Since fonts and images do not
project was excluded as it has been discontinued and is no longer                support SRI, they must be embedded using Data URIs or Blob URIs.
available online.                                                                This can also often be automated by the bundler during the build
                                                                                 process, e.g., using asset/inline modules in Webpack.
         Table 3: Extensions Excluded from the Survey
                                                                                 B.2     Compliance Status of Popular Applications
 Tool                Link                            Reason
                                                                                 Table 4 shows the compliance status of popular Web applications
 Mylar [43]          css.csail.mit.edu/mylar/        Last update 2014 &          with respect to CodeSeal’s requirements.
                                                     Incompatibility                The table shows that most popular E2EE applications already
 Verena [29]         -                               Unavailable                 implement code and data separation, which is a fundamental re-
 Page Integrity      pageintegrity.net (Archive)     Discontinued                quirement for E2EE applications. However, SRI attributes are often
                                                                                 missing or only partially implemented (for some but not all re-
                                                                                 sources), and none of the surveyed applications currently use Data
                                                                                 URIs for all assets. However, compared to achieving code and data
B     Web Application Compliance                                                 separation, adopting SRI and Data URIs is often straightforward
This section provides concrete action items for Web developers to                using existing build tools and plugins. We have demonstrated this
make their applications compliant with CodeSeal. Based on our                    with Bitwarden, Cinny, Element and Have I Been Pwned, which we
evaluation of real-world applications (Section 6.1), most Web appli-             successfully adapted to be fully compliant with only minor changes
cations implementing E2EE can be adapted with minor changes.                     (Section 6.1).

B.1      Developer Guide                                                         C     Performance Evaluation
Making a Web Application compliant with CodeSeal requires the                    Figure 2 shows the performance impact of request verification in
following steps. Note that this omits the final step, signature gener-           CodeSeal. We measure the Largest Contentful Paint (LCP) on an
ation and delivery, as it is beyond the scope of this paper.                     adapted and signed version of the Bitwarden Web client, Cinny Ma-
Separation of Code and Data. First, ensure that the client-side                  trix client, and Element Web client, and Have I Been Pwned Appli-
code is static and does not contain dynamic content. All dynamic                 cation with and without verification. Page verification with Code-
content (e.g., user data, messages, decrypted content) must be                   Seal shows mean overheads between 1.30 % and 7.98 % (1.38 ms to
loaded from API endpoints via XHR or the Fetch API.                              25.56 ms), as shown in Table 5.




                                                                          3401
Trust on Reload: Securing Browser-Based End-to-End Encryption                                                     WWW ’26, April 13–17, 2026, Dubai, United Arab Emirates


   We also evaluate the memory usage of the browser with and                                      Table 5: Performance statistics for LCP measurements
without verification active and find no statistically significant dif-
                                                                                                      Target              Kind        Samples          LCP (ms)
ference.
                                                                                                                       Baseline                     318.96 ± 31.98
C.1                                  Signature Verification and Hashing                             Bitwarden           Active           50         344.52 ± 26.95
The inherent additional cost stems from hashing the main page body                                                     Overhead                    +25.56 (+7.98 %)
and verifying the embedded signature. We measure this operation                                                        Baseline                     191.80 ± 13.73
specifically and log how many bytes were verified: For Cinny, this                                    Cinny             Active           50         194.30 ± 14.83
is only 3875 bytes of main page HTML, taking around 1ms. For                                                           Overhead                     +2.50 (+1.30 %)
Bitwarden, CodeSeal verifies the main page HTML and a 2.1 MB
WebAssembly module in around 7ms.                                                                                      Baseline                     395.78 ± 31.47
                                                                                                     Element            Active           50         401.74 ± 30.31
                                                                                                                       Overhead                     +5.96 (+1.76 %)
                                                                                                                       Baseline                      64.98 ± 7.66
                                     500                                                        Have I Been Pwned       Active           50          66.36 ± 5.45
     Largest Contentful Paint (ms)




                                                                                                                       Overhead                     +1.38 (+2.12 %)
                                     400


                                     300                                                      D    Discovered Vulnerabilities
                                                                                              In Table 6 we provide more details on the vulnerabilities we have
                                     200                                                      discovered across all different integrity verification tools that we
                                                                                              include in our survey (see Section 4). For each vulnerability, we
                                                Baseline                                      state which tools were affected, provide a short description of the
                                     100
                                                CodeSeal active                               vulnerability, and map them to their respective pitfalls as catego-
                                           Bitwarden   Cinny      Element Web   HIBP
                                                                                              rized in Section 4, if applicable. We have responsibly disclosed all
                                                                                              vulnerabilities to the respective maintainers.
Figure 2: Comparison of the Largest Contentful Paint over-
head on popular E2EE Web applications with and without
CodeSeal verification.




                                                                                       3402
WWW ’26, April 13–17, 2026, Dubai, United Arab Emirates                                                     Simon Schwarz, Florian Bauckholt, and Leon Trampert


Table 6: Vulnerabilities discovered in the code integrity tools surveyed in Section 4. For each vulnerability, we also state the
respective pitfall, if applicable.

       #    Tool                           Pitfall        Description
            Code Verify
       1    Accountable JS                 P1             The tool does not block the execution of unverified code.
            Signed Pages
            Code Verify                                   The tool does not verify the response HTML.
       2                                   P2
            Accountable JS                                The tool verifies only JS, not CSS and HTML.
            Code Verify
            Accountable JS
       3                                   P3             The tool does not verify stylesheets imported via the Link header.
            Signed Pages
            WAIT
            Accountable JS
            Signed Pages                                  The tool does not verify the HTTP Location header. It directly allows leaking the URL
       4                                   P3
            WAIT                                          fragment.
            WEBCAT
            Code Verify
            Accountable JS                                The tool does not verify or remove service workers which have been installed prior to
       5                                   P4
            Signed Pages                                  the tool.
            WAIT
                                                          The tool fails to remove service workers under specific conditions: To remove service
       6    WEBCAT                         P4             workers, it injects custom JS “hooks” into all externally sourced JS. Those hooks are
                                                          not executed if all JS is delivered in-line.
                                                          The tool de-registers Service Workers on all page visits. Due to the asynchronous
       7    WEBCAT                         P4             Service Worker lifecycle, this does not guarantee that the Service Worker is already
                                                          removed when the user visits the page.
       8    All tools                      P5             The tools do not verify remote resources, such as fonts and images.
                                                          Due to multiple parser errors, the tool allows untrusted code in parts of the JS that
       9    Code Verify                    P7             are assumed to contain only data. This data is explicitly excluded from the verification.
                                                          (Found and reported as three separate bugs)
                                                          The tool employs a regular expression to parse hostnames from URLs. This regex fails
      10    Accountable JS                 P7
                                                          to normalize hostnames before checking for equality.
            Code Verify
      11    Accountable JS                 P8             The tool does not verify DOM elements nested via <iframe srcdoc>.
            WAIT
      12    Code Verify                    P8             The tool does not verify JS within <math> tags.
      13    Accountable JS                 P8             The tool does not verify all inline event handlers.
                                                          In Chrome, the tool uses the DOM API to verify the overall DOM after the <body>
      14    Signed Pages                   P8             DOM element is completed. With chunked requests, a <script> tag after the <body>
                                                          can be injected, which is not verified.
                                                          The tool finds and removes all JS and CSS resources that do not have a SRI attribute set.
      15    WAIT                           P8
                                                          However, the deleted JS is executed prior to removal.
                                                          The tool incorrectly verifies the number of present signatures, allowing to re-use the
      16    WAIT                           Other
                                                          same signature multiple times.
                                                          The tool has a time-of-check to time-of-use (TOCTOU) vulnerability while verifying
      17    Code Verify                    Other          the integrity of remote resources. It first fetches a resource and verifies it. Then the
                                                          browser fetches the resource again and executes it.
      18    Signed Pages                   Other          In Firefox, the tool only verifies the first chunk of a chunked HTTP response.




                                                                              3403
