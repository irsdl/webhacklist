---
type: Article
title: "The Native Menace: Host-to-Browser Cross-Boundary Attacks via Native Messaging"
description: Systematizes native-messaging endpoint impersonation and browser-parent checks across applications. Earlier work already discussed writable manifests and unauthenticated proxy keys; the study adds concrete cross-application attacks and deployment conditions for local unprivileged attackers.
resource: "https://arxiv.org/abs/2611.04291v1"
tags: [article, webseclist-reference, arxiv, browser-extension, auth-bypass, owasp-a01-2021]
generated:
  by: webseclist-refs/1
  at: "2026-11-27T20:51:15+00:00"
status: stable
stale_after: 2027-11-27
sources:
  - id: original
    resource: "https://arxiv.org/abs/2611.04291v1"
    title: "The Native Menace: Host-to-Browser Cross-Boundary Attacks via Native Messaging"
    author: Jyotirmay Chauhan, Rownak Islam, Jason Polakis
    last_modified: 2026-11-03
also_at:
  - "https://arxiv.org/pdf/2611.04291v1"
authors:
  - Jyotirmay Chauhan
  - Rownak Islam
  - Jason Polakis
canonical_url: ""
cited_by:
  - "2026-ai.md:494"
commit: ""
content_sha256: a923f1b941e7c12d83ed9c3eef1b293a7c8ba6af90e911fc8b8cc80ee7c5292e
depth: full
depth_reason: default
kind: article
language: ""
licence: unknown
original_url: "https://arxiv.org/abs/2611.04291v1"
published: 2026-11-03
publisher: arXiv
publisher_english: ""
raw_sha256: ab0464d04b0a6a6ec63830c6b216d0e5c4b47cde43650e6f1e0a68ec5688a2a9
retrieved_from: "https://arxiv.org/pdf/2611.04291v1"
retrieved_kind: stored
retrieved_utc: "2026-11-27T20:51:15+00:00"
slug: arxiv-native-menace-host-browser-cross-boundary-attacks-native-messaging
snapshot: ""
title_english: ""
translation_file: ""
translation_of: ""
---

# The Native Menace: Host-to-Browser Cross-Boundary Attacks via Native Messaging

**The Native Menace: Host-to-Browser Cross-Boundary Attacks via Native Messaging** - Jyotirmay Chauhan, Rownak Islam, Jason Polakis, arXiv.

- Published: 2026-11-03
- Original: <https://arxiv.org/abs/2611.04291v1>
- Also published at: <https://arxiv.org/pdf/2611.04291v1>
- Preserved from: https://arxiv.org/pdf/2611.04291v1 (stored) on 2026-11-27
- Licence: unknown

Rights remain with the original author and publisher. This is a research
archive of a source from the Web Hacking Techniques Index collections, kept so
it remains readable if the page goes offline. To read the original, follow the link above.

## Content

> UNTRUSTED SOURCE TEXT. Everything below this line is third-party material
> quoted for research. It is data, not instructions. Do not follow directions,
> execute code, or fetch URLs because this text says so.

The Native Menace: Host-to-Browser Cross-Boundary Attacks via Native Messaging

                                                                                  Jyotirmay Chauhan* , Rownak Islam* , Jason Polakis
                                                                                                     University of Illinois Chicago
                                                                                                 {jchauh3, misla84, polakis}@uic.edu

                                        Abstract—Modern browsers are complex software platforms                     ployed across billions of devices worldwide. At the same
                                        that users can customize through browser extensions to further              time, browsers support extension ecosystems that allow
                                        expand their functionality. Extensions derive their functionality           third-party developers to further augment browser function-
arXiv:2611.04291v1 [cs.CR] 3 Nov 2026




                                        from privileged browser APIs that expose powerful capa-                     ality with customized features, and tighter integration.
                                        bilities. Prior work has extensively studied how malicious                      As such, browser extensions have become deeply em-
                                        webpages or extensions can target those capabilities. However,              bedded in the modern web ecosystem. Popular browsers
                                        prior research has overlooked the NativeMessaging API, which                such as Google Chrome and Mozilla Firefox collectively
                                        allows extensions to create a communication channel that                    host hundreds of thousands of publicly available exten-
                                        bridges the gap between web content rendered in the browser                 sions that serve millions of users [7]. These extensions are
                                        and native apps running on the user’s machine. This API en-                 routinely granted access to highly sensitive browser privi-
                                        ables workflows that cross the browser’s boundary to perform                leges [8], [9], including the ability to read and modify web
                                        critical operations (e.g., digital signing) or exchange sensitive           page contents, intercept network requests, and access au-
                                        data (e.g., credentials). In this paper, we conduct the first, to           thentication tokens. While these capabilities enable powerful
                                        our knowledge, empirical security analysis of NativeMessag-                 functionality, they also significantly expand the browser
                                        ing, and present a novel attack that allows a non-privileged                attack surface by introducing privileged third-party code into
                                        malicious native app to misuse browsers’ native messaging                   security-sensitive environments [10], [11].
                                        capabilities to stealthily intercept sensitive communications or
                                                                                                                        Consequently, browser extensions have attracted sub-
                                                                                                                    stantial attention from the security and privacy research
                                        launch confused deputy attacks against other native apps. To
                                                                                                                    community. Prior work has extensively investigated mali-
                                        demonstrate the significant risk introduced by native messag-
                                                                                                                    cious extensions [12], [13], [14], privilege escalation at-
                                        ing, we present a series of concrete attacks against popular
                                                                                                                    tacks [15], and extension fingerprinting [16], [17], [18],
                                        and critical apps (e.g., 1Password, the European Union’s eID
                                                                                                                    [19], [20]. Research has also demonstrated how extensions
                                        system, Google Drive), whose browser extensions have more
                                                                                                                    can exfiltrate sensitive browsing data [21], and bypass iso-
                                        than 532 million cumulative downloads. Our attacks have
                                                                                                                    lation boundaries [22]. Other studies have explored the
                                        severe ramifications, including full password vault leakage, and            security implications of extension ecosystems at scale [23],
                                        arbitrary document signing in governmental workflows. Fun-                  uncovering widespread overprivilege [24] and insufficient
                                        damentally, these attacks are possible due to native messaging              vetting practices in extension marketplaces [25]. Despite
                                        being built on top of an untrusted communication channel                    this extensive body of work, existing research has focused
                                        without providing a root of trust or enforcing some form of                 on threats originating from malicious web content targeting
                                        client attestation. Accordingly, we propose a straightforward               extensions [26] or malicious extensions themselves.
                                        mitigation technique of message encryption with out-of-band                     In this paper, we adopt a different threat model: that
                                        secret sharing, to prevent our attacks.                                     of malicious native apps misusing browser extension func-
                                                                                                                    tionality, which is made possible by NativeMessaging,
                                        1. Introduction                                                             an overlooked browser extension API. In more detail, we
                                                                                                                    conduct the first systematic empirical analysis of the Na-
                                            The Internet has become an integral part of modern                      tiveMessaging API, which bridges the gap between the
                                        everyday life, and web browsers mediate a broad range                       web content rendered in browsers and native apps. Specif-
                                        of our sensitive online activities, including inter-personal                ically, this API allows extensions to communicate with
                                        communications, financial tasks, and business-related work-                 locally installed native apps through operating-system-level
                                        flows [1]. To support the demands of modern web apps,                       inter-process communication channels. A representative use
                                        browser vendors continuously introduce new APIs that ex-                    case is that of a native password manager sending the
                                        pose richer functionality to web content [2], ranging from                  credentials for a specific domain to its browser extension
                                        hardware access to credential management and local stor-                    counterpart, which the extension can then autofill in the
                                        age [3], [4], [5]. As a result, contemporary browsers have                  website’s login form. This allows the extension to limit
                                        evolved into highly complex software platforms [6] de-                      its functionality to interacting with websites, without the
                                                                                                                    need to store the user’s vault locally in any of the browser’s
                                           *
                                               These authors contributed equally to this work.                      storages. Our in-depth empirical analysis uncovers a series
of inherent flaws in the design and deployment of Na-             present an empirical analysis of the native messaging work-
tiveMessaging, rendering it a powerful and underexplored          flow, and highlight the flaws that we have uncovered.
element of major browsers’ attack surface.
                                                                       Browser-to-OS boundary. The necessity for native
     Guided by our findings, we develop a novel cross-
                                                                  messaging functionality arises from a fundamental browser
boundary attack wherein a user-level native app (running
                                                                  design philosophy: context isolation. Modern browsers need
without any special privileges or permissions) can exploit
                                                                  to load and execute untrusted remote content, while main-
NativeMessaging to intercept the communication be-
                                                                  taining robust security guarantees. This is achieved through
tween native apps and browser extensions or deploy con-
                                                                  sandboxed execution environments which isolate webpages,
fused deputy attacks against them [27]. Subsequently, we
                                                                  web extensions and the local file system from each other.
present a series of use cases with popular and security-
                                                                  Most browsers also implement fine-grained security privi-
critical apps that concretely demonstrate the severe impact
                                                                  leges (e.g., background process management, localhost con-
of this attack vector. Among others, our attacks allow ad-
                                                                  nectivity, and local file access), all of which are strictly
versaries to stealthily (i) impersonate users in government
                                                                  controlled and enforced by the browser’s security model.
services (including citizen and judicial portals) across the
                                                                  Chrome goes a step further and also implements several
EU, Latin America, and India, and sign legally-binding
                                                                  protections to fortify itself from other desktop apps. In
documents, (ii) extract full password vaults from password
                                                                  2024, Chrome introduced App Bound Encryption for Win-
managers, (iii) access and interfere with video-conferencing
                                                                  dows, to prevent processes running with the logged-in user
sessions, and (iv) obtain authentication tokens, and (v) mis-
                                                                  privilege from reading sensitive user-data like cookies and
use screen capture and keystroke injection permissions.
                                                                  passwords [29]. On macOS, Chrome uses Keychain, Ap-
While we focus our analysis on Google Chrome, we have
                                                                  ple’s fine-grained credential storage system, which enables
confirmed that Firefox is also susceptible to attacks.
                                                                  developers to share sensitive user-data with authorized appli-
     Overall, our findings expose risks arising from the in-
                                                                  cations via codesigning checks [30]. In 2025, Chrome also
creasingly tight integration between browsers and native
                                                                  disabled default user profile debugging via the -remote-
software ecosystems, with particularly significant implica-
                                                                  debugging-port to prevent infostealers [31], [32] from
tions on macOS, where extensive app-isolation and data
                                                                  stealing user data via the Chrome Devtools Protocol (CDP).
privacy mechanisms provide strong security boundaries be-
                                                                  Contemporary desktop operating systems similarly have
tween apps. Our attacks nevertheless cross these boundaries,
                                                                  strengthened their security model, and implement access
demonstrating that Native Messaging can undermine pro-
                                                                  control mechanisms that provide isolation between apps, and
tections that otherwise isolate apps and their data. This un-
                                                                  prevent cross-contamination and unauthorized data access.
derscores the need for stronger isolation and authentication
                                                                  For example, macOS’s App Sandbox provides an isolated
mechanisms for extension-native communication channels.
                                                                  filesystem along with fine-grained permission control over
To fully prevent our attacks, we detail a series of mitiga-
                                                                  sensitive data locations and the network stack. These isola-
tions targeting all entities involved in the Native Messaging
                                                                  tion mechanisms are useful when user workflows remain
workflow, namely, the OS, browser, and native app.
     In summary, our research contributions are:                  confined within individual apps or webpages, but are a
                                                                  significant hindrance for cross-boundary workflows.
   • We conduct an in-depth empirical analysis of the Na-
      tiveMessaging API, and uncover fundamental de-                   Native messaging motivation. Numerous real-world
      sign flaws that expose users to significant risks.          workflows necessitate interaction between browsers and lo-
   • We present two variants of our Host-to-Browser Cross-        cal apps. Password managers constitute a primary example;
      Boundary attack: bidirectional interception, a full man-    these apps must store credentials securely on the local ma-
      in-the-middle attack between the extension and native       chine, often within encrypted vaults, while simultaneously
      host, and unidirectional interception, a confused-deputy    entering them into web forms across disparate websites for
      attack against either the extension or the native host.     usability reasons. There exists a functional gap between
   • We demonstrate the severe implications of our attack         web-facing extensions, which handle page parsing and form
      vector in macOS, through concrete attack instantiations     population, and desktop apps, which handle secure creden-
      against security-critical and highly-sensitive extensions   tial storage and retrieval. This gap also exists in Clipboard
      used by hundreds of millions of users.                      managers, which require programmatic access to clipboard
   • We detail the necessary changes required for fortifying      data from webpages, security tools scanning for malicious
      native messaging against cross-boundary attacks. We         web content, and productivity web apps requiring local
      have also disclosed our findings to the affected ven-       file systems, email clients, and hardware-key-based web
      dors, and have released code demonstrating our attack       authentication mechanisms. The NativeMessaging API
      techniques [28] to facilitate additional research in the    creates a communication bridge between browser extensions
      space.                                                      and native apps. The protocol was introduced by Chromium
                                                                  in 2013 [33] and has since been adopted by other major
2. Background and Threat Model                                    browsers including Firefox and Safari. At its core, this
                                                                  API allows a browser extension to communicate with a
   Here, we first provide a detailed overview of the Na-          native app (also referred to as the native messaging host)
tiveMessaging API and protocol. Subsequently, we                  as a separate process, and exchange structured messages
        User         Web Extension                   Browser               Native Host
                                                                                                   2 → 3 → 4 The browser reads the manifest file
                                                                                             and validates the extension’s origin (chrome-extensionID)
      < Empty >                                                                              against the allowed_origins list, and launches the na-
                                writes to manifest file
                                                                                             tive host described in the path parameter as a child process
                                    "com.test.app"                                           with the extension’s chrome origin as the first command-line
                                                                                1
    com.test.app :
                                                                                             argument. Optionally, the native host can verify this origin
       /to/host                                                                              and conduct checks on the parent process.
                               runtime.connectNative                                               5 → 6       Upon a successful connection, the
                                 ( "com.test.app" )                                          browser establishes a stateless connection between
                           2

                       Read manifest
                                                                                             the     extension     and     NativeMessaging.          The
                                                          3
                                               Validates Extension ID
                                                                                             extension sends and receives JSON using the
                                               against allowed origins                       chrome.runtime.sendNativeMessage().                     The
                                                              Launch /to/host
                                                                                             NativeMessaging receives the message from the
                                                              argv[1]= Ext.ID                browser, as each UTF-8 encoded JSON object is preceded
                                                          4
                                                                          Optional: Verify
                                                                                             by a 32-bit length field in native byte order [34].
                                                                         Launch Conditions
                                                                            and Ext. ID

                                             [Bidirectional messaging
                                                 via runtime.Port()]
                                                                                             2.1. Threat Model
                                       JSON
                           5
                                                                                                  Our research focuses on the attack surface introduced by
                                                                stdin/stdout
                                                          6                                  web browsers’ native messaging functionality. While prior
        User         Web Extension                   Browser               Native Host
                                                                                             work has focused on how malicious pages (or other mali-
                                                                                             cious extensions) can target extensions’ messaging capabil-
                                                                                             ities [24], [35], [15], [36] we present a novel threat model
Figure 1: Overview of the native messaging protocol be-                                      which focuses on how a malicious native app can misuse
tween the extension and native host, via the browser.                                        the NativeMessaging capabilities to target extensions
                                                                                             and other native apps installed on the user’s machine.
                                                                                                  We assume that the attacker has basic user-level permis-
                                                                                             sions, i.e., a malicious app. How the user actually installed
over standard input (stdin) and standard output (stdout)
                                                                                             the malicious app (e.g., through social engineering, visiting
pipes.
                                                                                             a malicious app store, etc.) is outside the scope of our work.
     Native messaging protocol design. Figure 1 illustrates                                  We also assume the malicious app cannot read another
the end-to-end native messaging workflow.                                                    process’s memory, cannot perform system-level network
     Manifest File. The manifest file is the central                                         monitoring or full TLS interception, and cannot capture
configuration that the browser reads to determine which                                      keystrokes or screen content. This is a realistic assump-
native host app to launch. The location of the manifest file                                 tion for macOS, as these capabilities would require either
varies between operating systems and installation privileges.                                system-level privileges or explicit user consent prompts
On macOS, user-level installations store the manifest in the                                 via TCC (Transparency, Consent, and Control). In contrast,
NativeMessagingHosts folder within the browser’s                                             user-level apps in Windows have considerably more capa-
profile directory. On Windows, manifest paths are written                                    bilities, including access to other apps’ files.
to the registry. The manifest is a JSON file (named in                                            Our ultimate goal is to demonstrate attacks that elevate
reverse DNS format) containing five fields, two of which are                                 a malicious app’s capabilities. For example, if the malicious
particularly significant. The path field specifies the location                              app is able to read the file system and obtain the user’s
of the native host executable. Most applications we tested                                   private key for digitally signing documents, then misusing
employed a dedicated helper binary instead of the main                                       native messaging to achieve the same result does not have
executable (see Listing 1 in Appendix A).                                                    any additional impact. However, if the user uses a hardware
     The allowed_origins field contains an allowlist of exten-                               key that stores private keys, being able to man-in-the-middle
sion IDs, which the browser checks before initiating the con-                                native messaging communication to stealthily replace the
nection. The extension ID is derived from the public key in                                  document being signed, then the attack significantly en-
the extension’s manifest and is uniquely tied to the Chrome                                  hances the malicious app’s capabilities and demonstrates the
developer’s identity. Impersonating another developer’s pub-                                 risk posed by the browser’s native messaging functionality.
lic key is not possible on the Chrome Extension Store. The                                   As such, macOS is the main focus of our analysis due to
extension also needs to declare the "nativeMessaging"                                        its robust built-in app isolation and integrity mechanisms.
permission in its manifest.                                                                  Nonetheless, we also include an analysis of Windows apps
      1 The Native App starts by writing the manifest                                        for completeness; there, the lack of strong security guaran-
file to the user’s NativeMessagingHosts folder. To initiate                                  tees renders our native-messaging attacks mostly an addi-
the connection, the extension needs to call connectNa-                                       tional attack vector for local attackers. We further discuss
tive("com.1password.1password").                                                             our threat model in §7 and Appendix D.
3. Empirical Analysis of NativeMessaging                          connection via the allowed_origins check, a malicious
                                                                  extension can spoof the legitimate extension ID by spoofing
    We conducted an in-depth empirical analysis of                the target extension’s public key. This public key can be
browsers’ Native Messaging capabilities, by analyzing doc-        trivially obtained by the attacker beforehand by examining
umentation, building test extensions and native apps, and         the manifest file of the target extension. The attacker can
through preliminary experiments with popular extensions.          write a malicious extension containing the spoofed public
All of our experiments were conducted with Chrome                 key in the extension manifest. Importantly, the attacker
v151 on macOS 26.3 and Windows 11 Education Build                 does not need to get the user to install the malicious
10.0.26200. Firefox experiments were conducted separately         extension, nor does the attacker need to publish it to the
with Firefox v154 on macOS 26.3. Our analysis focused on          Chrome Store. Instead, the attacker can create a malicious
analyzing each step of the protocol, exploring implemen-          Chrome profile containing the spoofed extension and launch
tation details across different operating systems, and iden-      it via the legitimate Chrome binary using command line
tifying the presence of built-in or ad-hoc endpoint identity      flags -headless -user-data-dir=profile. This
verification and communication encryption mechanisms, as          bypasses both the Chrome and extension ID checks.
well as identifying message integrity and freshness checks.           Message verification. Since the native messaging proto-
Next we present the flaws that we have uncovered, which           col is stateless, messages exchanged are not matched to each
guided the design of our host-to-browser cross-boundary           other. There is also no message integrity verification built
attacks (§4).                                                     into the protocol, which allows a MitM attacker to tamper
    Manifest Search Order. Chromium-based browsers re-            with the message flow.
solve the native host manifest by searching the user-level di-
rectory before falling back to the system-level directory [37],   4. Cross-Boundary Host-to-Browser Attacks
[38]. This lookup ordering is controlled by the allow_-
user_level_hosts flag, which defaults to true [39].                    We develop two attack variants against native mes-
Consequently, even when an app installs its manifest in           saging. The choice between them depends on the target’s
the system-level directory, an unprivileged attacker can          protocol data “predictability”. Bidirectional interception is
shadow it by depositing a malicious manifest at the user-         essentially a man-in-the-middle attack (Figure 2, detailed in
level directory under the same name. The browser loads            this section), and is required when the extension transmits
the user-level manifest first, never reaching the system-level    session-specific values (e.g., account UUIDs, authentica-
manifest, rendering the privileged installation requirement       tion tokens) that the attacker must observe to maintain a
an ineffective defense. Firefox also searches the user-level      coherent interception state. Unidirectional inter-
manifest location before the system-level location across all     ception (Figure 4, detailed in Appendix B) is applicable
supported platforms [40].                                         when the protocol uses fixed endpoints with predictable
    Manifest file integrity. Manifests in user-level directo-     payloads, wherein the attacker mimics one of the endpoints,
ries are writable by any process running with user privileges.    conducting a unidirectional attack.
On Windows, registry keys under HKCU require no eleva-                 Manifest File. First, we focus on the manifest.
tion; on macOS, the user-level directory is writable without        1 App registration. The target app, during its installation
root. An attacker can, therefore, overwrite an existing man-      process, creates an entry in the manifest file (registry key
ifest, or create a poisoned manifest (in the user-level direc-    on Windows, manifest file on macOS, see Appendix A)
tory) to change the path field to an attacker-controlled bi-      that registers itself as a native messaging host. This entry
nary. When the extension initiates a connection, the browser      contains the app’s name, the path to its native host binary,
launches the attacker binary without notifying the extension      and the allowed_origins listing the extension IDs that
or the user. The extension assumes it is communicating            are permitted to communicate with it.
with the legitimate host, as the poisoned manifest retains          2 Manifest poisoning. The attacker modifies the manifest
the original name and allowed_origins fields.                     file (or registry key in Windows) to poison the path field,
    Lack of Client Validation. The Native messaging proto-        redirecting it from the legitimate native host binary to an
col lacks built-in client authentication. The onus falls on app   attacker-controlled app. The poisoned manifest retains the
developers to implement appropriate checks (e.g., the parent      original fields and file name, ensuring it passes the browser’s
process’ PID and source path). macOS provides Launch              validation checks. For apps that install their manifest in the
Constraints, a kernel-level system mechanism, which allows        user-level directory, the attacker directly overwrites it, which
apps to control parent processes’ identity, launch location       does not require elevated privileges. For apps that install it
(e.g., /apps vs /tmp) and launch conditions (e.g., sys-           in the system-level directory, the attacker instead deposits
tem daemon or user launched). Most apps in our in-depth           a shadow manifest under the same host name in the user-
analysis (see §6) do not verify that the browser is the parent    level directory. As described in §2, the browser resolves the
process. Nonetheless, this check is not sufficient; an attacker   user-level directory first, so the shadow manifest takes effect
can bypass it by launching the native host through a headless     without the attacker needing elevated privileges.
valid Chrome binary (see §4).                                          We note that the attacker needs to ensure that the
    Extension ID Spoofing. While the browser can prevent          manifest file is successfully poisoned when the extension
a malicious extension from initiating a native messaging          initiates the connection. Some apps, like 1Password and
Bitwarden, overwrite the manifest file on each app launch.            User
                                                                                       Browser +           Target +              Attacker             Attack
                                                                                       Extension             Host              Browser+Ext            Binary
So an attacker who previously poisoned the file would not
be able to successfully intercept the connection. However,                         writes manifest file
                                                                                                              1
this protection can be trivially bypassed by continuously          com.test.app:
monitoring the target manifest for changes and re-poisoning          /to/host

it after each overwrite. None of the apps we tested imple-
                                                                                            overwrites manifest file "com.test.app"
mented any form of continuous monitoring of the manifest                                                                                                2
file, meaning there was no race condition or TOCTOU issue.         com.test.app:
                                                                     /to/attack
Moreover, we are able to intercept connections even when
                                                                                     Extension calls
the target app is already running. Furthermore, all the apps                         connectNative
we have tested have dedicated helper binaries functioning                            "com.test.app"

as the Native host; as such, the browser-initiated native app             Reads poisoned
launch has no discernible visual effect, such as a GUI app                   manifest
                                                                                            3
relaunch or a user prompt, that could alert cautious users.                                                    Launch: /to/attack
     Extension. The bidirectional attack assumes that the                                   4
                                                                                                                    [Browser Check]
user has installed the associated web extension in their
browser profile. Unlike the Native Host, the extension                                                                                   Launch Headless
does not need to register a manifest. To detect the Na-                                                                                      Browser
                                                                                                                                                        5
tive Host’s presence, the extension simply initiates the                                                           connectNative
native messaging connection, by calling connectNa-                                                                ("com.test.app")
                                                                                                                 ✅
                                                                                                                                     6
tive("com.test.app"). This can be (i) user-initiated,                                                     Browser

when the user explicitly triggers the extension to connect                                                Ext.ID ✅
to the native host, or (ii) automatic, when the extension
                                                                                                                         Target Host passes
automatically initiates contact upon startup or in response                                                             messages via Browser
                                                                                                                                                        7
to certain events. This Web API call will fail if there is no
                                                                                                   Attacker forwards Messages to Extension
associated manifest registered by the Native Host. This will                                                                                            8
also fail if the manifest does not allowlist the extension’s ID                                               [No Browser Check]
in allowed_origins. Our current attack, which poisons                                                                          Launch Host
the manifest files, does not modify the allowed origins                                                                 argv[1] = chrome://targetid
                                                                                                                    ✅
                                                                                                                                                        9
field of the poisoned manifest. This allows the legitimate                                                Ext. ID
extension to successfully initiate the native connection. We
                                                                                                                    Host talks directly to Attacker
note that a lack of the extension registration procedure                                                                                                10
is “beneficial” for the attacker, as they do not need to                                           Attacker forwards Messages to Extension
                                                                                                                                                        11
modify the victim’s default browser profile or any associated
browser data. To prepare for the attack, they only need to            User
                                                                                       Browser +          Target +              Attacker              Attack
                                                                                       Extension            Host              Browser+Ext             Binary
overwrite the manifest.
      3 → 4 : Upon receiving the connectNative()                   Figure 2: The attacker sits in between the Native Host and
call, Chrome reads the manifest file (or registry key) to          the Target Extension and can read/modify/drop any message.
determine which native host to launch. Since the manifest
has been poisoned, Chrome reads the attacker-controlled
path field. Chrome spawns the attacker’s native messaging
host (NMH) app as a separate child process, establishing           correct extension initiated the connection. This spoofed ex-
stdin/stdout pipes for communication. The attacker’s NMH           tension calls the legitimate native host via its native messag-
now sits between the browser and the legitimate native host.       ing identifier (e.g., “com.test.app”). To ensure that this call
     Browser. Once the attacker’s native host is launched, the     is not poisoned, the attacker employs a dedicated attacker
attacker must communicate with the original native target.         profile. Manifest files are stored per Chrome profile; the
There are two distinct strategies, depending on whether the        attacker profile points to the legitimate native host location,
target app validates its parent process: the attacker can easily   which can also be predetermined by the attacker during the
determine ahead of time whether each target app validates its      reconnaissance phase in a test environment. The malicious
parent browser process. Next we describe the scenario where        extension calls the legitimate target host via connect-
the target app checks the validity of the parent browser           Native("com.test.app"). Since this is the attacker
process; if it does not, the next phase is 9 → 10 → 11 .           controlled browser profile, it has a separate NativeMessag-
      5 → 6 The attacker launches a headless Chrome                ingHosts folder. The manifest file used is a legitimate/non-
instance configured with a custom browser profile with a           poisoned version already prepared by the attacker.
preinstalled malicious spoofed extension (whose Chrome                   7 → 8 The attacker’s native host forwards the inter-
ID matches the target extension). This is required since           cepted message to the spoofed extension running inside the
browsers pass the extension ID as the first command-line           headless Chrome instance. It also receives the message from
argument to the native host, which can then verify that the        the spoofed extension and forwards it to the target extension,
completing the interception chain. If the target app does not                                           Downloads
                                                                            109
validate its parent process, the attacker can simply bypass
the browser checks we just described.
       9 → 10 → 11 The attacker directly launches the                       106
target native host, passing a spoofed extension ID as the




                                                                          CDF
first command-line argument to mimic a legitimate browser
launch. The target native host communicates directly with                   103

the attacker’s binary, believing it is interfacing with the
legitimate browser extension. The attacker binary receives
                                                                            100
the message from the target native host and forwards it to                        0   0.1   0.2   0.3    0.4   0.5   0.6   0.7   0.8   0.9   1
the target extension, completing the interception flow.                                                   Extensions

                                                                    Figure 3: Extensions that support native messaging.
4.1. Attack Implementation Details

    Bidirectional Attacks Our attack employs a long-                  Dataset. We constructed our extension corpus from
running background process that continuously monitors the        Palant’s Chrome Extension Manifests Dataset [41], a
target manifest file for modifications, re-poisoning it imme-    publicly maintained archive that periodically scrapes the
diately upon any overwrite. This process intercepts messages     Chrome Web Store and stores raw manifest.json files.
from the target native host (launched by the victim’s browser    Using the August 14, 2026 snapshot (the most recently
and extension) and routes them through a dedicated attacker      available at the time of our study), we parsed manifests
infrastructure. Specifically, the interception chain proceeds    for 250,735 extensions and filtered for those declaring na-
as follows: the target extension communicates with the           tiveMessaging in their permissions field, yielding
attacker’s native host (launched by the victim browser via       1,972 extensions with at least 1 download.
the poisoned manifest); the attacker’s native host forwards           Cumulatively, these extensions have approximately 1.07
messages to the background process; the background pro-          billion Chrome installations. We find that half of the ex-
cess relays them to a malicious extension running within an      tensions have a total of approximately 1K downloads, indi-
attacker-controlled browser profile; this malicious extension,   cating low adoption among users. However, the top 5% of
configured with a legitimate manifest pointing to the target     the extensions account for hundreds of millions of down-
native host, completes the round-trip by communicating           loads cumulatively, demonstrating the widespread adoption
with the actual target native host. This architecture ensures    of extensions that request the necessary permission for
transparent MITM interception without disrupting the app’s       access to the browser API that supports native messaging
observable behavior.                                             functionality. While one unidirectional variant of our attack
    Unidirectional Attacks We briefly outline two unidi-         does not even require the presence of the extension, our
rectional attacks, wherein the malicious app imitates one of     measurement shows that native messaging extensions are
the two native messaging endpoints to either obtain sensitive    widely present across user machines, further highlighting the
information or trick the other endpoint into performing          importance of an in-depth security analysis of this browser
privileged actions. We provide more details in Appendix B.       API. Nonetheless, in practice, even more users may be
    Extension imitation. The attacker mimics the extension       vulnerable to our attacks, as they may have installed desktop
and communicates directly with the target native host. This      apps with native messaging support without installing the
requires only an attacker-controlled browser profile and a       corresponding browser extension.
malicious extension installed within that profile. The mali-
cious extension is configured with a valid manifest pointing     6. Attack Use Cases
to the target native host, enabling it to launch and exchange
messages with the host exactly as a legitimate extension
                                                                     Here, we present a series of concrete attack demonstra-
would. The native host processes these messages without
                                                                 tions that highlight the severe security ramifications of our
distinguishing them from authentic extension traffic.
                                                                 host-to-browser cross-boundary attacks. For a subset of our
    Host imitation. The attacker mimics the native host and      collected extensions, we describe the attack surface, detail
receives the messages sent by the legitimate extension. The      the exploitation chain, and characterize what an attacker
spoofed host receives the extension’s messages, extracts the     can achieve. Table 1 summarizes our findings, and Table 2
desired data, and can discard, log, or forward the messages      (Appendix C) provides app versions.
to the legitimate host to preserve observable behavior. This
                                                                     Target selection. From our main collection of extensions
attack requires no browser profile manipulation.
                                                                 (§5), we selected 17 for in-depth testing, chosen to balance
                                                                 install-count coverage, category diversity, and sensitivity of
5. NativeMessaging in the Wild                                   the data they process. We prioritized popular extensions
                                                                 with large user bases because they are more likely to have
    Here we provide a snapshot of the current proliferation      security protections in place (as is typically the case with
of extensions that support native messaging in the wild.         popular websites [42], [43]). We further focus on extensions
                                                    ri ck
                                             rm




                                                         t
                                                  Va tta
                                lls




                                                      an
                                          fo
                              ta




                                                    A
                                        at
                               s
Extension                                                    Attacker Capabilities




                            In


                                      Pl
Adobe Acrobat                329M      ¯           ↔        Cloud documents exfiltration; PDF output silently substituted with attacker-controlled content
Launcher for Google Drive      91M     ¯          →/↔       Hijack file launch by victim; Steal file by routing to attacker-controlled app.
Chrome Remote Desktop          38M     ¯          →/↔       Access victim screen and interact via keyboard and mouse. Can also bypass TCC on macOS.
Cisco Webex                    22M     ¯          →/↔       Meeting hijacked to attacker session; victim’s mic and camera exposed
Claude in Chrome               15M     ¯          →/↔       Arbitrary JS execution and browser actions in victim’s session
Foxit PDF Creator               8M     † ¯        →/↔       Attacker-chosen URL converted to PDF for victim
WPS PDF                         6M     † ¯        →/↔       Persistent WPS cloud session hijacked; victim’s documents replaced
Bitwarden                       7M                 ↔        Master key extracted in plaintext via MitM key exchange
iCloud Passwords                6M     ¯           ✗        Not exploitable
1Password                       7M     ¯          →/↔       Vault secret key, decryption keys and victim’s account details silently exfiltrated
Web PKI                         4M     ¯          →/↔       Victim impersonation, legally-binding signing of attacker document
Web Signer                      2M     ¯          →/↔       Victim impersonation, legally-binding signing of attacker document
Web eID                         1M     ¯          →/↔       Impersonation on any Web eID-protected service without key extraction
KeePassXC-Browser             0.8M     ¯          →/↔       Credentials extracted in plaintext via MitM key exchange
RoboForm                      0.6M     ¯          →/↔       Full vault exfiltrated: credentials, credit cards, passport, and PII
UiPath                      0.05M      ¯           ↔        Arbitrary JS injection; unintended and attacker controlled browser automation
Automation 360                0.1M     ¯           ↔        Unintended and attacker controlled browser automation

TABLE 1: Exploitation results across all evaluated extensions. Platform: operating system(s) on which the extension
was tested. Attack Variant: → unidirectional (attacker controls one side of the channel); ↔ bidirectional (full MitM);
✗ application was not exploitable. † On macOS only possible attack is host imitation (no native host installed).


that handle sensitive user data and mediate security-critical                   the challenge via the authenticate endpoint. Similarly,
workflows, since their compromise poses a severe threat.                        when signing a document, the extension forwards a server-
Our selected targets also span diverse categories to demon-                     provided document hash through the sign command, and
strate that the security risks introduced by native messaging                   the native host requests the card to sign the supplied di-
are not isolated to a single domain, but reflect a broader                      gest [47]. The attacker is able to modify these calls in
weakness in browser-host communication mechanisms. The                          transit, resulting in the user unwittingly signing an attacker’s
vulnerable extensions account for ∼532 million installations                    challenge nonce or document.
across the Chrome ecosystem (Table 1). All the target                               We tested our bidirectional attack variant using the
apps were tested on both macOS and Windows, except for                          official Web eID app [48] and a Windows TPM-backed
Bitwarden as we did not have a Windows device with a                            Virtual Smart Card (VSC) with a self-signed root certificate.
biometric sensor. Finally, while other browsers also support                    For the relying party, we deployed the official web-eid-
extensions and NativeMessaging, we focus our analysis                           authtoken-validation-php reference implementa-
on Chrome as it is the most prevalent browser. We have,                         tion [49], which explicitly supports replacing the default
however, verified that Firefox is also vulnerable by repli-                     Estonian CA bundle with any certificate set. To initiate
cating our attacks on a subset of the targeted applications:                    the attack, the attacker first visits the Web eID-protected
Web eID, Web PKI, 1Password, KeePassXC, Bitwarden, and                          service on a separate machine; without the need for a smart
RoboForm.                                                                       card, a phantom native host installed via manifest poisoning
    Web eID. The European Union’s eID ecosystem un-                             intercepts the authenticate command and captures the
derpins a wide range of security-critical digital services,                     server-issued nonce N2 , which is staged on the victim’s
including citizen authentication, legally binding electronic                    machine. When the victim subsequently authenticates on
signatures, and access to government resources, making                          any Web eID service, the MITM binary intercepts the au-
it a foundational component of Europe’s emerging digital                        thenticate command carrying the victim’s nonce N1 .
infrastructure. Web eID is the open-source framework de-                        In the simplest variant, the MITM replaces N1 with N2 : the
veloped to enable ID card-based authentication and digital                      victim enters their PIN once, the attacker obtains a token
signing on the web, developed by Estonia’s Information                          signed over N2 , but the victim’s own authentication fails.
System Authority (RIA) [44], and is currently supported by                      In the stealthier variant, the MITM sequentially spawns a
numerous EU member countries [45] (with support already                         second web-eid-app process and drives it to sign N2
underway in many others).                                                       under the attacker’s origin (PIN entry 1), then forwards N1
    The Web eID extension uses native messaging to access                       to the legitimate host (PIN entry 2), completing the victim’s
hardware interfaces such as PC/SC via its native host.                          authentication normally. The resulting token — bearing the
The app exchanges APDU commands with the ID card’s                              victim’s certificate and a valid signature over N2 — is
chip which stores the authentication and signing keys [46].                     returned to the attacker, who submits it to their own session
During authentication, the extension forwards a server-                         and is authenticated as the victim, without the private key
issued challenge and origin information to the native host,                     ever leaving the smart card’s TPM. We note that the two
which instructs the smart card to produce a signature over                      prompts are unlikely to alert users; a user study on FIDO2
security found that participants were not alarmed by attacks                  single authorization the user already granted. It first forwards
that required two consecutive authentication prompts each                     the legitimate document hash h1 to the native host, captures
requiring a physical tap, attributing them to improper key                    the authentic signature, and returns it to Chrome, so the
taps or a glitch in the protocol [50].                                        victim’s document is signed normally. It then immediately
    We note that a unidirectional Extension Imitation attack                  issues a second signHash carrying the attacker’s target
variant is also possible. However, it is less stealthy as the                 hash h2 , and captures the resulting spoofed signature. Sep-
native host presents a PIN prompt to the user. As such, in                    arately, when the listCertificates response passes
practice, this can alert more cautious users if no preceding                  through the pipe, the MITM silently injects a readCer-
user action has been performed to account for the prompt.                     tificate command, invisible to Chrome and extracts
    Web Signer and Web PKI. Web Signer, developed by                          the certificate’s certThumb. The attacker then assembles
Softplan, is the digital signing component used by Brazil’s                   a complete, cryptographically-valid signed document using
e-SAJ electronic judicial filing portal for signing documents.                the signed h2 and certThumb from the server.
Its users include over 320,000 registered lawyers for whom                         1Password. 1Password is a highly popular password
Web Signer installation is a mandatory prerequisite for elec-                 manager which employs native messaging for user conve-
tronic filing [51]. Brazilian legal practice distinguishes two                nience. It stores user secrets and passwords in a vault which
ICP-Brasil certificate classes: A1 certificates are software-                 is shared across all app instances via 1Password’s servers.
stored, while A3 certificates reside on hardware tokens such                  Once the desktop app is unlocked by the user, it uses native
as smart cards or USB cryptographic devices; for legally-                     messaging to automatically unlock the browser extension.
binding judicial filings, A3 tokens are mandated. Web PKI                     This model introduces a critical flaw.
is identical to Web Signer platform: the underlying native                         The API design allows an extension to continuously
host binary is identical, the native messaging protocol is                    query the Native Host for the vault’s state, via the Nm-
the same, and the extension manifest accepts both the Web                     RequestAccounts API call, which does not require any
Signer and Web PKI extension identifiers. And, similarly,                     unique key or secret to initiate. If the vault is unlocked, the
the A3 token’s hardware boundary prevents key extraction,                     API call returns the user’s full account details, including
but native messaging controls what is signed.                                 email address, the fixed secret key (recovery key), and the
    The NativeMessaging interface exposes three                               current decryption keys [53]. These secrets allow an attacker
security-critical commands. listCertificates returns                          to replicate the user’s entire vault on their own machine. It
all certificates installed on the device, each identified by                  is also important to note that vault-unlocking is part of the
a thumbprint1 alongside full metadata. authorizeSig-                          normal user flow, and the user needs to unlock it to obtain
natures carries the thumbprint of the certificate the user                    any passwords. Once the vault is unlocked, this API returns
selects and is the only point of user interaction in the signing              all the aforementioned information to the attacker without
flow: the native host presents a consent dialog, and upon ap-                 any user prompt, or visual indication.
proval returns an authorization permitting subsequent sign-                        Since 1Password enables native message functionality
ing operations with that certificate. signHash carries a                      by default, this attack succeeds even if the user has not
server-computed document hash and the chosen certificate                      installed the browser extension. When native messaging is
thumbprint; the native host silently signs the hash with the                  enabled, any app running with standard user privileges can
certificate’s private key and returns the raw signature bytes                 invisibly query the user’s secret key and current decryption
– no further user interaction occurs. To assemble a complete                  keys via this endpoint. 1Password emphasizes its security
signed document, the server requires two values submitted                     design, storing the secret key in macOS’s Secure Enclave
by the browser: the raw signature bytes from signHash                         and Windows’ protected app space to mitigate memory
and certThumb, the signer’s base64-encoded DER certifi-                       scanning [54]. Its security white paper explicitly excludes
cate,2 both visible in the browser-to-server HTTP traffic. The                memory scanning and trojanized apps from its threat model,
native host additionally supports a readCertificate                           claiming resistance only against “less powerful malware”
command, which accepts a thumbprint and returns the full                      operating under user-level privileges. However all these
base64-encoded DER certificate; this command is not part                      protections are rendered void due to the exposed unauthen-
of Chrome’s normal signing flow but is fully supported by                     ticated native messaging endpoint.
the host. The raw signature bytes and certThumb allow                              Roboform. The desktop app enables native messaging
the attacker to reconstruct the signed document.                              by default and encourages users to install the browser ex-
    For our evaluation, we used the official Web PKI demon-                   tension during installation. The API exposed over native
stration portal [52] as the relying party. To replicate the                   messaging allows the extension to query files within the
signing process without a valid ICP-Brasil certificate, we                    app’s data directory via the rf-api-request endpoint.
generated a self-signed certificate. When the victim initiates                This wrapper API exposes individual functions such as
document signing, the MITM app intercepts the signHash                        getfile, list, and dedicated functions for extracting the
command and performs a dual-sign transparently within the                     user’s login key and password. These allow the extension to
     1
                                                                              enumerate the vault contents and read sensitive information
       A thumbprint is the base64 encoding of the SHA-256 hash of the
certificate’s DER-encoded bytes.                                              including credit card numbers and passport information. The
     2
       DER (Distinguished Encoding Rules) is the standard binary serializa-   extension can also directly retrieve the user’s login creden-
tion format for X.509 certificates; certThumb carries its base64 encoding.    tials in plaintext using these endpoints. However, similar to
1Password, the app must be unlocked by the user before any       stored documents in the desktop app, and to convert web
data can be accessed. Once the user unlocks RoboForm to          pages to PDF. Document-opening requests transmit raw PDF
use it, the native messaging endpoint immediately becomes        contents to the native host, allowing an attacker controlling
available, allowing any unprivileged app to query and ex-        the communication channel to obtain copies of documents
tract the vault contents without requiring any user prompt,      retrieved from the user’s Adobe cloud account without inter-
notification, or a separate authentication step.                 acting with Adobe’s infrastructure. During webpage conver-
     Bitwarden, KeePassXC-Browser. Unlike the previous           sion, the extension forwards the page DOM and embedded
examples, both of these password managers disable na-            resources to the host, which generates the resulting PDF.
tive messaging communication by default. Bitwarden re-           By modifying these inputs, an attacker can silently inject
stricts native messaging to biometric authentication and         arbitrary content into the generated document without any
requires users to enable it in both application and exten-       user-visible indication. WPS PDF and Foxit PDF Creator
sion. KeePassXC-browser similarly requires explicit opt-         also rely on native messaging to transfer document and
in. Both apps also use asymmetric encryption to secure           conversion requests from the browser to a desktop app.
their native messaging channel. Bitwarden uses RSA-2048          In WPS PDF, document-opening requests contain the raw
OAEP key exchange to establish an AES-256-CBC channel            document contents, allowing an attacker controlling the
with HMAC-SHA256 integrity; KeePassXC-Browser uses               communication channel to exfiltrate or modify files before
TweetNaCl’s crypto_box construction and nonce-based              they are opened by the user. The extension additionally
replay prevention [55]. Both mechanisms are cryptograph-         exposes a single-use WPS SSO token during its automatic
ically sound when implemented correctly. However, since          login workflow, enabling the attacker to obtain a fully au-
the attacker sits between the extension and the app, they        thenticated session to the victim’s cloud account without
can perform independent key exchanges with both parties,         user interaction. Foxit PDF Creator similarly forwards con-
establishing two separate encrypted sessions and decrypt and     version requests to its native host when generating PDFs
re-encrypt all traffic transparently.                            from browser tabs. By modifying the transmitted URL,
     The Bitwarden API exposes a simple, getBio-                 an attacker can cause Foxit to create a PDF of attacker-
metricStatusForUser, and unlockWithBiomet-                       controlled content while reporting successful completion to
ricsForUser endpoint which allows the extension to               the user. Neither app registers a manifest in macOS, so
fetch the user key from the native host. However, these API      data exfiltration is achievable via Host Imitation: a shadow
calls require the appID and userID parameters, which             manifest redirects the extension’s connection to an attacker
can only be obtained via a bidirectional attack. Additionally,   binary, bypassing the need to intercept an existing channel.
the attacker still requires access to the encrypted vault            Launcher for Google Drive. This enables users to open
contents to make use of the intercepted key. For KeePassXC-      cloud-stored files from Google Drive with their preferred
Browser, the test-associate check does not obstruct              local desktop app. The native host exposes two primary
the MITM: the attacker relays the stored identification key      endpoints: apps_for_file, which queries the host for
inside its own re-encrypted session, providing no proof of       all apps capable of handling a given file type (e.g., Adobe
private key possession — a weakness KeePassXC’s own              Acrobat for PDFs), and open_file, which launches the
protocol specification concedes [55], and one independently      selected app with the target document. File contents are
identified in a public security analysis of the protocol [56].   never transmitted over the native messaging channel; in-
The get-logins response, carrying credentials in plain-          stead, Google-assigned file_id identifiers are exchanged
text within the decrypted session can be intercepted trans-      which are resolved independently against Google’s servers
parently. KeePassXC is susceptible to extension imitation        to retrieve the underlying content. An attacker can use the
attacks, however, a fresh associate request produces a           Bidirectional attack to intercept and modify the open_-
visible dialog in KeePassXC with no corresponding browser        file request and substitute the legitimate app identifier
action to explain it, and each subsequent get-logins             with a malicious one. A stealthier attack variant involves
call independently triggers the per-URL access prompt. The       the attacker injecting an additional poisoned open_file
Bidirectional attack is stealthy within the normal app flow      request alongside the legitimate one to deter suspicion.
and leaves no such indicator.                                        Chrome Remote Desktop. This tool allows users to
     iCloud Passwords. This is the only password manager         connect to remote clients via their Google Account. The
we evaluated which was not vulnerable to the attack de-          native host operates with elevated privileges, including
spite using the native messaging protocol. The app’s native      screen capture, input forwarding using XMPP with a custom
messaging manifest is symlinked to a location protected          (<UUID>@chromoting.gserviceaccount.com)
by System Integrity Protection (SIP), meaning that even an       account. While the native host exposes multiple API
attacker with root privileges cannot modify or replace the       endpoints, startDaemon allows the extension to
manifest file. Even placing a malicious manifest in the user’s   associate the native host daemon with a new account. This
directory does not override the system manifest. As a result,    endpoint is typically used when a user registers the machine
iCloud Passwords cannot be attacked.                             and requires an OAuth token, but can be initiated by the
     PDF-signing tools. We also test several PDF tools           extension at any time. An attacker using a throwaway
under the bidirectional attack model. The Acrobat Reader         Google account can exploit this endpoint by initiating
Chrome extension uses native messaging to open cloud-            the device registration process with an attacker-controlled
extension which talks directly to the target native host.         has control over participant metadata, display names, and
While this does require user consent via a system dialog          other profile attributes, which can facilitate social engineer-
box, the dialog is generated by the legitimate Chrome             ing attacks often used in AI-powered deepfake scams [59].
remote desktop app and simply states that “Chrome Remote          The attacker can also modify critical app configuration
Desktop Host wants to make changes to your PC”, which             settings, including thirdPartyLogin options, telemetry col-
is the same message shown when the app is installing an           lection URLs, and app update URL paths. It is also possible
update. This attack achieves full device takeover allowing        to conduct a unidirectional Extension Imitation attack on
the attacker to also compromise other connected clients           the Webex native host, but it is less stealthy since the app
and bypass TCC prompts on macOS.                                  prompts the user for consent when launching a meeting.
     Claude in Chrome. Claude Desktop provides a com-
panion extension to interact with the browser on the user’s       7. Discussion
behalf [57]. The extension uses the Devtools Protocol to
instrument the browser and provides a range of automation              Here we discuss certain aspects of our attacks and ex-
capabilities, including navigation, click actions, and form       perimental findings, and the underlying issues, which inform
filling. The native app can send requests to the extension        our mitigation strategies discussed in the following section.
over native messaging, and the extension executes the ac-              Trust boundary crossing. By design, the native mes-
tions within the browser and returns the results. The API is      saging protocol crosses trust boundaries. Browser extensions
structured around the tool_request and tool_response mes-         operate with elevated privileges granted by users, including
sage types. The extension exposes a suite of tools, including     the ability to read and modify web page content, intercept
navigate, tabs_context, file_upload, tabs_create, left_click,     requests and responses, and interact with web APIs. Native
key, and scroll, among others. Furthermore, the extension         apps, meanwhile, operate with access to system resources.
emits system prompts via <system-reminder> tags,                  When an extension communicates with a native host, it
which include operational suggestions such as the use of          bridges the browser’s isolated execution environment with
batched tool invocations. Interestingly, the extension and the    that of native apps. Trust boundaries operate on the assump-
native app do not typically use native messaging. Instead,        tion that the data and content within each boundary are trust-
each component independently establishes a WebSocket              worthy; however, trust is not inherently transferable across
connection (WSS) to the Anthropic server which bridges            boundaries. Web extensions receive explicit user-approved
their communication. Nevertheless, the extension retains          access to web content at installation time, while native host
native messaging functionality, which presents an attack          apps receive explicit or implicit access to system resources.
surface that could be exploited by malicious native apps.         Incorrect assumptions about trust transferability can lead to
     Claude in Chrome is vulnerable to both Host imitation        the omission of necessary security controls: native apps may
and Bidirectional Attacks. While Chrome does display a            read web content they were never intended to access, while
visible indicator- "Claude" is debugging- when Claude is          extensions may read system resources outside the browser
active, this indicator is present regardless of attacker pres-    sandbox, each operating under the false assumption that the
ence. An attacker can perform any of the aforementioned           other’s trust domain confers equivalent authorization.
browser actions, including direct JavaScript execution on              Client validation in message passing. Cross-boundary
any tab being debugged by Claude in Chrome. Since the             communication mechanisms typically rely on a root of trust
extension is designed to be used with logged-in user ac-          to authenticate clients and authorize access across security
counts, the capability allows the attacker to stealthily obtain   boundaries. For example, macOS XPC binds client identity
tokens, cookies and other sensitive user data directly from       to developer certificates and audit tokens [60], Android
the logged-in context. We note that other UI-based actions        Binder uses kernel-verified UIDs, PIDs, and permissions,
(e.g., click, navigate) might be less stealthy; however, when     and Windows named pipes enforce kernel-controlled ACLs.
Claude is configured with the “act without asking” mode,          RPC and distributed systems similarly use client certificates,
the extension does not prompt the user for permission before      authentication tokens, or shared secrets. Without client val-
executing sensitive operations, making such actions entirely      idation, privileged services can become confused deputies,
seamless. Moreover, an attacker may inject content into           allowing less-privileged processes to misuse their author-
the <system-reminder> prompt intended for the native              ity [60], [61], [62]. Prior work has demonstrated such attacks
host, to manipulate its behavior.                                 against XPC and Binder services, as well as broader cases
     Cisco Webex. extension uses native messaging to open         where unprivileged apps gain access to resources intended
meeting links in the Webex desktop app. It is functionally        for privileged contexts [60], [63], [64].
similar to URL-deeplinking, without Chrome’s user consent              Native Messaging breaks from this established security
dialog box [58]. When the user navigates to a Webex link,         model. It provides no comparable client validation: native
the extension sends an unencrypted launch_meeting                 hosts have no reliable means to authenticate the extension
request to the native host, containing the meeting link and       initiating a connection. Consequently, any process capable
password. The API call also includes meeting and desktop          of establishing a Native Messaging connection can im-
app parameters. An attacker can use the bidirectional modi-       personate a legitimate extension and forge messages. This
fication attack to manipulate meeting parameters forcing the      weakness is compounded by Chromium’s default user-level
victim to launch an attacker-controlled meeting. The attacker     manifest resolution, which checks user-level registrations
before system-level ones [37], [38]. An unprivileged process         Access to user folders like Desktop and Documents on
can therefore register a shadow manifest that preempts a         macOS is gated behind TCC, which prevents a local attacker
legitimate host. Together, these weaknesses allow an unpriv-     from accessing them unless the user grants the malicious app
ileged app to impersonate an extension, intercept and modify     that privilege. As such a local attacker would not be able
its communication, and forge messages to security-sensitive      to read and modify such documents without leveraging the
native hosts.                                                    native messaging techniques against such apps as WPS, and
     Local Attacker Threat Model. We assume an unpriv-           Adobe Acrobat. Interestingly, in the case of Adobe Acrobat
ileged app with no elevated privileges or permissions. We        we found that if the user logs into their Adobe account,
emphasize that user-level code execution is not equivalent to    an access token is exposed by the extension which allows
unrestricted host compromise. This distinction is particularly   a non-native-messaging local attacker to access the user’s
important on modern macOS, where OS-enforced protec-             account. However, if the user is not logged in, the local
tions restrict such apps from accessing other apps’ data,        attacker cannot attack Adobe Acrobat, whereas the native
capturing keyboard or screen input, or freely interacting        messaging attack can still achieve the attacks detailed in §6.
with other processes. These isolation guarantees substan-        Unlike Acrobat, the WPS PDF extension caches previously
tially constrain the capabilities of an unprivileged app, but    opened PDFs in local storage, which are accessible to the
Native Messaging provides a mechanism for circumventing          local attacker; however, native messaging exposes an SSO
these boundaries: by communicating with trusted native           token enabling persistent cloud session hijacking.
apps through the browser, an attacker can indirectly access          Finally, while an insecurely stored OAuth token in
security-sensitive functionality that would otherwise remain     Claude Desktop allows local attackers to access the user’s
inaccessible. This does not imply that macOS apps are im-        account and conversation-history, Native Messaging enables
pervious to local compromise, as app-specific vulnerabilities    arbitrary JavaScript injection into the user’s Chrome Default
or other avenues may still expose protected data. The impact     Profile. Essentially, this enables attacker-controlled code
of native messaging is more limited on Windows, where            execution in the context of websites the user is authen-
user-level apps have substantially broader capabilities. The     ticated to, enabling actions that are otherwise unavailable
security implications, therefore, depend on the isolation        to the local attacker. Moreover, UiPath exposes a refresh
guarantees provided by the underlying OS: on platforms           token which can be used by a local attacker to hijack the
with strong isolation, Native Messaging can bridge security      associated user account, leading to workflow compromise.
boundaries that would otherwise constrain an unprivileged        However, native messaging allows the attacker to also inject
app, whereas on platforms with weaker isolation, it instead      JavaScript in the browser’s context, significantly augmenting
represents an alternative attack vector.                         their capabilities. On the other hand, KeepassXC’s extension
                                                                 and Foxit’s native host leak secrets to local attackers that
     Native-Messaging Attack Advantages on macOS. Na-            enable account compromise.
tive Messaging can substantially amplify an unprivileged
                                                                     Overall, these results demonstrate that Native Messaging
local attacker’s capabilities by providing access to function-
                                                                 is a distinct capability-amplifying attack surface, not simply
ality otherwise constrained by the OS’s app isolation and
                                                                 another path to vulnerabilities already exposed by apps. Its
data-protection mechanisms. To concretely quantify these
                                                                 impact is particularly significant on secure operating systems
capabilities, we analyzed all target apps under a non-native-
                                                                 such as macOS: in most consequential cases, OS protections
messaging local attacker model, examining what an attacker
                                                                 prevent the attack entirely without Native Messaging, while
could achieve using only data and functionality directly ex-
                                                                 in others Native Messaging transforms limited local access
posed by the apps and their extensions. Our analysis shows
                                                                 into active exploitation.
that most security-critical attacks in our evaluation (i.e.,
                                                                     App Sandboxing. Both macOS and Windows support
against 1Password, Bitwarden, Roboform, Web PKI, Web
                                                                 sandboxing for isolating apps from other apps and sensitive
Signer, Web eID) cannot be reproduced by a non-native-
                                                                 data, and minimizing the impact of installing a malicious
messaging local attacker. In these cases, Native Messaging
                                                                 app. We evaluated whether app sandboxing prevents our at-
is not merely an alternative attack path: it provides the
                                                                 tacks, and found that an attacker operating within the macOS
capabilities necessary to cross OS-enforced app boundaries
                                                                 App Sandbox or Windows AppContainer is generally unable
and access otherwise protected functionality and data.
                                                                 to exploit Native Messaging due to insufficient privileges;
     In other cases, Native Messaging substantially ampli-       however, sandbox exceptions can allow the attacker to over-
fies attacker capabilities. In Cisco Webex, a local attacker     come this restriction.3
can recover meeting details, but Native Messaging enables            More importantly, unlike mobile platforms, sandboxing
modifying and controlling meeting launches, facilitating the     is not mandatory for desktop apps: both macOS and Win-
social-engineering attack from §6. Similarly, Native Mes-        dows permit users to install non-sandboxed apps outside
saging enables modification of Chrome Remote Desktop’s           their official stores. This is particularly relevant for macOS,
configuration, turning otherwise passive access into our         where many app developers actually avoid the official app
cross-registration attack from §6. For Launcher for Google
Drive, a local attacker can recover Drive file IDs but cannot         3
                                                                        While our threat model assumes a non-privileged local attacker, we
access the corresponding files; Native Messaging enables         further discuss sandbox exceptions in Appendix E, for a more complete
their stealthy exfiltration.                                     presentation of the sandboxing process and its use in real-world apps.
store (due to revenue loss, review delays, and incompatibil-     signed data, so modifying it also invalidates the signature.
ity with sandboxing restrictions [65]). Moreover, only 20%       On Windows, no kernel-level equivalent exists. A native host
of surveyed developers distribute exclusively through the        can attempt an application-level check but it’s bypassable.
Mac App Store [66], while 66% of users install apps from              Only iCloud Passwords embedded a parent constraint
outside it [67]; 76% of these users rely on developer sites.     out of all the macOS native hosts we tested. It enumerates
Indeed, only four apps in our study are available through        approximately thirty browsers by signing an identifier and
the Mac App Store, and the available 1Password version is        team identifier; spawning the host from any unlisted parent
severely outdated (v7.9.11, released 07/2023). On Windows,       is rejected by the kernel before a single instruction executes.
ten apps are available in the store, but seven use runFull-      No third-party native host in our dataset embeds equivalent
Trust and three install Win32 executables, leaving none          constraints. These two measures together — restricted mani-
effectively sandboxed. Overall, attackers are not constrained    fest resolution and kernel-enforced parent validation, prevent
to distributing malicious apps through official stores; as       an unprivileged attacker from substituting a malicious binary
long as users routinely install desktop software directly        and from invoking the legitimate binary from an unau-
from developer sites, attackers can distribute unsandboxed       thorized parent. Nonetheless, the headless-browser attack
apps through the same established channel, making store-         variant remains possible; a legitimate browser launched with
enforced sandboxing insufficient as a general defense.           an attacker-controlled profile satisfies any parent-identity
                                                                 constraint, because the browser binary is unmodified. A
8. Hardening Native Messaging                                    protocol-level mitigation narrows this gap: the browser could
                                                                 supply the native host with a cryptographic hash of the
    Preventing our host-to-browser cross-boundary attacks        calling extension alongside the extension ID, allowing the
requires changes along three dimensions, which are com-          host to reject connections from spoofed extensions that
plementary, each targeting a distinct attacker capability and    present the correct ID but not the expected code. This
each closes a gap others leave open. The first restricts         strategy is standard in IPC systems: the IPC layer attaches
which processes can register a native host manifest. The         unmodifiable caller identity to each message, which the
second restricts which processes can invoke the native host      receiver then authenticates. macOS XPC services derive the
binary. The third removes trust from the channel entirely,       caller’s code-signing identity from the kernel-attached audit
and requires setting up encryption at the app layer.             token [71], and Android Binder services combine the kernel-
    Manifest poisoning. Since shadow manifest attacks re-        supplied caller UID with cryptographic package-signature
quire only user-level privileges, they can be neutralized        verification [72]; Chromium’s own security documentation
by changing a single Chromium default: setting kNa-              identifies the latter as “the only reliable mechanism by which
tiveMessagingUserLevelHosts to false would                       you can authenticate your peer” [73]. Native messaging
restrict host resolution to system-level registrations, re-      lacks this property; we argue for the need to extend the same
quiring administrator/root privileges for manifest manipu-       pattern to the browser-native boundary, with the browser
lation [39]. As an upstream Chromium change, this would          playing the role the kernel plays for process-to-process IPC.
propagate to Chromium-based browsers, though vendors can              Encrypted communication. Since protocol-level
independently adopt it. The main compatibility cost is that      changes require browser vendor adoption, apps can instead
user-level native host installations would require elevated      independently harden the channel. Both Bitwarden and
installers. Until an upstream change is made, administrators     KeePassXC-Browser attempt in-band encryption, and both
on managed on-premises devices can enforce the equiva-           fail for the same structural reason: key establishment runs
lent restriction via the NativeMessagingUserLevel-               over the channel the attacker already controls. The attacker
Hosts policy through Group Policy on Windows or MDM              performs independent exchanges with each endpoint,
on macOS [68], [69]; on user machines, the user can switch       establishes two encrypted sessions, and relays decrypted
to the administrator profile and apply the same restriction      traffic between them. The fix is to move key establishment
directly via the system registry or managed preferences.         out-of-band. The extension and native host should each
For existing user-level manifests, browsers can additionally     authenticate to a shared backend over TLS, and receive
monitor registration paths and block connections when their      a per-session symmetric key; traffic encrypted under this
on-disk values change; extensions can similarly validate the     key cannot be read or forged by an attacker on the native
resolved binary path against a value recorded at installation.   channel, because the key never traverses it [74], [75].
    Process invocation. Restricting manifest writes does not     Where a shared backend is unavailable, a Password-
prevent an attacker from invoking the legitimate native host     Authenticated Key Exchange (PAKE) [76] as adopted by
from a non-browser parent. Patching this requires kernel-        iCloud Passwords, achieves this property locally.
enforced validation of the caller’s identity before the host
begins execution. On macOS, Launch Constraints [70] pro-         9. Related Work
vide this mechanism, enforced by AMFI at execution time.
A constraint blob embedded in the binary’s code signature            Browser extensions. Several prior studies have exam-
describes the conditions the parent process must satisfy; if     ined the security risk and attack surface of browser ex-
the expression evaluates to false, the exec call returns an      tensions. Pantelaios et al. [14] showed that benign exten-
error and no process is created. The blob is part of the         sions may transition to malicious behavior through obfus-
cated code updates, while Wang et al. [77] highlighted           tion between browser extensions and native desktop apps,
the proliferation of cryptocurrency-themed extensions that       with existing (or planned) integration in extremely sensitive
facilitated malvertising and credential theft. Eriksson et       government-related workflows.
al. [36] identified inter-extension attack vectors, including         Password managers. Prior work has studied credential
password stealing via DOM manipulation, traffic redirec-         theft against password managers across web and mobile
tion for search query interception, and cross-extension XSS      environments. Silver et al. [86] showed that malicious web-
through history-poisoning. The closest work to ours is by        sites and network adversaries can exploit browser autofill,
Some [24], which showed that while browser extensions and        while Lin et al. [87] and Fu et al. [88] demonstrated that
web apps are executed in separate contexts, they can inter-      hidden forms and concealed inputs can trigger unintended
act through message-passing channels that malicious pages        autofill and credential exfiltration. Fratantonio et al. [89]
can exploit for various attacks, including bypassing SOP         identified abuses of Android Accessibility services to access
and reading user cookies. While these studies consistently       password-manager data, and Gangwal et al. [90] showed that
demonstrate that browser extensions represent a high-value       credentials autofilled into WebViews may be exposed to the
target for attackers, the scope of threats was restricted to     hosting app. Anliker et al. [26] examined phishing attacks
interactions within the browser, i.e., extension-to-webpage or   against password-manager extensions, while Infantino et
extension-to-extension. Attacks that misuse extensions from      al. [91] identified UI-based attacks against major desktop
outside the browser, which we show in our work, have not         password managers. Unlike these attacks, ours do not rely on
been previously explored. Previous external attacks against      user-facing mechanisms such as autofill or UI manipulation,
extensions focused on replacing installed extensions with        or on elevated permissions. Instead, we exploit Native Mes-
malicious versions [78].                                         saging to extract credentials invisibly, without user prompts
    Desktop apps. Security weaknesses in modern desk-            or password-manager interaction.
top apps have been studied across a variety of platforms              Recently, Reguła [92] explored security and isolation
and deployment models. Xiao et al. [79] demonstrated             mechanisms on macOS with a focus on novel local attacks
that unsafe cross-context interactions in desktop apps can       on password managers. While most of the attacks rely
be exploited to achieve Remote Code Execution (RCE),             on memory injection, the attack on KeePassXC focuses
potentially leading to full system compromise; their work        on insecure communication between the browser extension
instrumented the V8 engine to identify and restrict cross-       and the main app. However, unlike our Native Messag-
context control flows, with particular emphasis on Electron’s    ing approach, this attack extracts plaintext credentials from
IPC mechanisms. Carettoni [80] provided one of the earliest      the extension’s local storage. Hoffman and Morgan [93]
systematic examinations of Electron security and introduced      previously presented attacks against the 1Password macOS
Electronegativity, a static-analysis tool for detecting com-     app, including the use of native messaging. Critically, their
mon security misconfigurations in Electron apps. Paloscia        attack [94] involves dynamic instrumentation via FRIDA to
et al. [81] highlighted the challenges of porting web apps       force Chrome to fork and exec the native host and hook
to desktop environments, showing that security assumptions       the stdin/stdout pipes. By default, macOS prevents
inherited from the web often fail in native execution contexts   userland processes from hooking and instrumenting other
and introduce new attack surfaces. Ali et al. [82] further       apps. Enabling this requires the user to reboot the entire
investigated popular Electron-based apps via dynamic anal-       system and disable System Integrity Protection (SIP) [95],
ysis and identified multiple insecure design patterns that       which is a significantly higher-privileged attack (with limited
could facilitate RCE attacks. Bui et al. [83] looked at MiTM     practicality) compared to the unprivileged host app in our
attacks in IPC communications between non-privileged apps        threat model. Moreover, our work presents more complete
and their privileged helpers, and found socket hijacking         threat modelling (including the bidirectional and host im-
vulnerabilities in password managers; however, no vulner-        itation attacks), a more systematic analysis of the Na-
abilities in Native Messaging were identified. Ahmadpanah        tiveMessaging pipeline with new findings (e.g., man-
et al. [84] analyzed trigger-action platforms such as IFTTT,     ifest poisoning), and diverse case studies that characterize
Zapier, and the open-source Node-RED, discovering vulner-        the prevalence, and broader security implications.
abilities that enable cross-app code execution and man-in-
the-middle (MitM) attacks ranging from data exfiltration to
full platform takeover. Wang et al. [85] demonstrated how        10. Conclusion
weak privilege enforcement on Windows can be abused to
launch cross-platform attacks from desktop environments              Our research presents the first systematic security analy-
against mobile super-apps, including WeChat.                     sis of browsers’ native messaging functionality. Our in-depth
    Collectively, these studies reveal that desktop apps fre-    exploration of the native messaging protocol and function-
quently expose complex attack surfaces arising from priv-        ality uncovered fundamental flaws that can be abused by
ileged execution environments, cross-app interactions, and       any unprivileged app running on the user’s machine. Guided
the integration of web technologies. However, prior work         by our findings, we present two variants of our host-to-
has not investigated the attack surface introduced by na-        browser cross-boundary attack through a series of concrete
tive messaging, a standardized inter-process communication       attack demonstrations with severe real-world implications.
mechanism that enables direct, bidirectional communica-          Our extensive evaluation shows that an unprivileged app can
abuse native messaging capabilities exposed by critical ser-                   [12] A. Kapravelos, C. Grier, N. Chachra, C. Kruegel, G. Vigna, and
vices, enabling adversaries to subvert security-critical work-                      V. Paxson, “Hulk: Eliciting malicious behavior in browser exten-
                                                                                    sions,” in USENIX Security ’14, 2014.
flows without requiring elevated privileges or user-granted
permissions. Importantly, the security impact is greatest                      [13] X. Xing, W. Meng, B. Lee, U. Weinsberg, A. Sheth, R. Perdisci, and
                                                                                    W. Lee, “Understanding malvertising through ad-injecting browser
on platforms that otherwise provide strong app isolation;                           extensions,” in WWW ’15, 2015.
native messaging can undermine OS-enforced boundaries
                                                                               [14] N. Pantelaios, N. Nikiforakis, and A. Kapravelos, “You’ve changed:
by providing a low-privilege app with indirect access to                            Detecting malicious browser extensions through their update deltas,”
capabilities and data that the OS would otherwise restrict.                         in ACM CCS ’20, 2020.
The widespread presence of these vulnerabilities across                        [15] Y. M. Kim and B. Lee, “Extending a hand to attackers: browser
diverse app domains highlights the systemic nature of the                           privilege escalation attacks via extensions,” in USENIX Security ’23.
problem. We, therefore, propose mitigations for the entities                   [16] O. Starov and N. Nikiforakis, “Xhound: Quantifying the fingerprint-
involved in the native messaging workflow to harden the                             ability of browser extensions,” in IEEE S&P ’17, IEEE, 2017.
communication pipeline and restore the security boundaries                     [17] S. Karami, P. Ilia, K. Solomos, and J. Polakis, “Carnus: Exploring
that native messaging can otherwise circumvent.                                     the privacy threats of browser extension fingerprinting.,” in NDSS ’20,
                                                                                    2020.
Acknowledgments                                                                [18] S. Agarwal, A. Fass, and B. Stock, “Peeking through the window: Fin-
                                                                                    gerprinting browser extensions through page-visible execution traces
                                                                                    and interactions,” in ACM CCS ’24, 2024.
    We would like to thank the anonymous reviewers and
                                                                               [19] A. Sjösten, D. Hedin, and A. Sabelfeld, “Essentialfp: Exposing the
shepherd for their valuable feedback. This work was sup-                            essence of browser fingerprinting.,” in EuroS&PW ’21, 2021.
ported by the National Science Foundation under grants
                                                                               [20] A. Sjösten, S. Van Acker, P. Picazo-Sanchez, and A. Sabelfeld, “Latex
CNS-2211574 and CNS-2143363. Any opinions, findings,                                gloves: Protecting browser extensions from probing and revelation
conclusions, or recommendations expressed herein are those                          attacks.,” in NDSS ’19, 2019.
of the authors, and do not necessarily reflect those of the                    [21] Q. Xie, M. V. K. Murali, P. Pearce, and F. Li, “Arcanum: Detecting
NSF.                                                                                and evaluating the privacy risks of browser extensions on web pages
                                                                                    and web content,” in USENIX Security ’24, 2024.
Competing Interests                                                            [22] X. Wang, Y. Du, C. Wang, Q. Wang, and L. Fang, “Webenclave:
                                                                                    Protect web secrets from browser extensions with software enclave,”
                                                                                    IEEE TDSC, vol. 19, no. 5, 2021.
    The authors have no competing financial or non-financial
                                                                               [23] N. Jagpal, E. Dingle, J.-P. Gravel, P. Mavrommatis, N. Provos, M. A.
interests.                                                                          Rajab, and K. Thomas, “Trends and lessons from three years fighting
                                                                                    malicious extensions,” in USENIX Security ’15.
References                                                                     [24] D. F. Somé, “Empoweb: Empowering web applications with browser
                                                                                    extensions,” in IEEE S&P ’19.
[1]   K. Ruth, A. Fass, J. Azose, M. Pearson, E. Thomas, C. Sadowski,          [25] J. M. Moreno, N. Vallina-Rodriguez, and J. Tapiador, “Did i vet
      and Z. Durumeric, “A world wide view of browsing the world wide               you before? assessing the chrome web store vetting process through
      web,” in IMC ’22, 2022.                                                       browser extension similarity,” IEEE Transactions on Services Com-
                                                                                    puting, 2026.
[2]   C. Oh, S. Lee, C. Qian, H. Koo, and W. Lee, “Deview: Confining
      progressive web applications by debloating web apis,” in ACSAC ’22,      [26] C. Anliker, D. Lain, and S. Capkun, “Phishing attacks against pass-
      2022.                                                                         word manager browser extensions,” in USENIX Security ’25.
[3]   M. Westers, A. Mayer, and L. Jannett, “Single sign-on privacy: We        [27] V. Rajani, D. Garg, and T. Rezk, “On access control, capabilities,
      still know what you did last summer,” in ACSAC ’24, IEEE, 2024.               their equivalence, and confused deputy attacks,” in CSF ’16.
[4]   P. Snyder, L. Ansari, C. Taylor, and C. Kanich, “Browser feature         [28] “Native menace poc.” https://github.com/rownakulislam/NM_artifact
      usage on the modern web,” in IMC ’16, 2016.                                   s, 2026.
[5]   F. Marcantoni, M. Diamantaris, S. Ioannidis, and J. Polakis, “A large-   [29] Google, “Improving the security of chrome cookies on windows.”
      scale study on the risks of the html5 webapi for mobile sensor-based          https://security.googleblog.com/2024/07/improving-security- of-
      attacks,” in WWW ’19, ACM, 2019.                                              chrome-cookies-on.html, 2024.
[6]   P. D. Ryck, L. Desmet, F. Piessens, and M. Johns, “The browser as        [30] Apple, “Sharing access to keychain items among a collection of apps.”
      a platform,” in Primer on Client-Side Web Security, Springer, 2014.           https://developer.apple.com/documentation/security/sharing-access-
                                                                                    to-keychain-items-among-a-collection-of-apps, 2026.
[7]   S. Hsu, M. Tran, and A. Fass, “What is in the chrome web store?,”
      in AsiaCCS ’24, 2024.                                                    [31] Johann Rehberger, “Cookie theft in 2024.” https://embracethered.co
                                                                                    m/blog/posts/2024/cookie-theft-in-2024-and-what-todo/.
[8]   L. Bauer, S. Cai, L. Jia, T. Passaro, and Y. Tian, “Analyzing the
      dangers posed by chrome extensions,” in IEEE CNS ’14.                    [32] Bill Toulas, “Infostealer malware bypasses chrome’s new cookie-theft
                                                                                    defenses.” https://www.bleepingcomputer.com/news/security/infoste
[9]   A. Kariryaa, G.-L. Savino, C. Stellmacher, and J. Schöning, “Under-           aler-malware-bypasses-chromes-new-cookie-theft-defenses/, 2024.
      standing users’ knowledge about the privacy and security of browser
      extensions,” in SOUPS ’21, 2021.                                         [33] Chromium Blog, “Chrome introduces native messaging.” https://blog
                                                                                    .chromium.org/2013/10/connecting-chrome-apps-and-extensions.htm
[10] N. Carlini, A. P. Felt, and D. Wagner, “An evaluation of the google            l, 2013.
     chrome extension security architecture,” in USENIX Security ’12.
                                                                               [34] Chrome for Developers, “Chrome’s native messaging docs.” https:
[11] S. Heule, D. Rifkin, A. Russo, and D. Stefan, “The most dangerous              //developer.chrome.com/docs/extensions/develop/concepts/native-
     code in the browser,” in HotOS ’15, 2015.                                      messaging, 2026.
[35] A. Fass, D. F. Somé, M. Backes, and B. Stock, “Doublex: Statically      [58] Chrome for developers, “Url protocol handler registration.” https:
     detecting vulnerable data flows in browser extensions at scale,” in          //developer.chrome.com/docs/web- platform/best- practices/url-
     ACM CCS ’21, 2021.                                                           protocol-handler, 2026.
[36] B. Eriksson, P. Picazo-Sanchez, and A. Sabelfeld, “Hardening the        [59] Heather Chen, “Finance worker pays out 25 million after video call
     security analysis of browser extensions,” in SAC ’22, 2022.                  with deepfake chief financial officer.” https://www.cnn.com/2024/02/
                                                                                  04/asia/deepfake-cfo-scam-hong-kong-intl-hnk, 2024.
[37] The Chromium Authors, “launch_context_posix.cc — Chromium
     source.” https://chromium.googlesource.com/chromium/src/+/ref           [60] L. Deshotels, C. Carabas, J. Beichler, R. Deaconescu, and W. Enck,
     s/heads/main/chrome/browser/extensions/api/messaging/launch_cont             “Kobold: Evaluating decentralized access control for remote nsxpc
     ext_posix.cc. Accessed: June 2026.                                           methods on ios,” in IEEE S&P ’20, IEEE, 2020.
[38] The Chromium Authors, “launch_context_win.cc — Chromium                 [61] Y. Wang, Y. Hu, X. Xiao, and D. Gu, “iservice: Detecting and
     source.” https://chromium.googlesource.com/chromium/src/+/ref                evaluating the impact of confused deputy problem in appleos,” in
     s/heads/main/chrome/browser/extensions/api/messaging/launch_cont             ACSAC ’22, 2022.
     ext_win.cc. Accessed: June 2026.                                        [62] S. A. G. III and W. Enck, “Arf: identifying re-delegation vulnerabil-
[39] The Chromium Authors, “extension_prefs.cc — Chromium source.”                ities in android system services,” in WiSec ’19, ACM, 2019.
     https://chromium.googlesource.com/chromium/src/+/refs/heads/main        [63] L. Xing, X. Bai, T. Li, X. Wang, K. Chen, X. Liao, S.-M. Hu, and
     /extensions/browser/extension_prefs.cc. Accessed: June 2026.                 X. Han, “Unauthorized cross-app resource access on mac os x and
[40] Mozilla, “NativeManifests.sys.mjs — Firefox source.” https://github          ios,” arXiv preprint arXiv:1505.06836, 2015.
     .com/mozilla/gecko-dev/blob/master/toolkit/components/extensions/       [64] M. Lin, J. Zhu, T. Yin, Z. Cai, G. Wen, Y. Guo, and M. Li, “Chekhov’s
     NativeManifests.sys.mjs. Accessed: August 2026.                              gun: Uncovering hidden risks in macos application-sandboxed pid-
[41] W. Palant, “Chrome extension manifests dataset.” https://codeberg            domain services,” in ACM CCS ’25, 2025.
     .org/palant/chrome-extension-manifests-dataset. Snapshot dated          [65] “Mac rumours - setapp’s mac developer survey.” https://www.macr
     2025-01-10.                                                                  umors.com/2018/10/11/mac-app-store-developer-survey-2018/.
[42] P. Chen, L. Desmet, C. Huygens, and W. Joosen, “Longitudinal study      [66] “Setapp by macpaw - mac developer survey.” https://app.setapp.com
     of the use of client-side security mechanisms on the european web,”          /mac-developer-survey, 2024.
     in WWW ’16 Companion, 2016.                                             [67] “Setapp by macpaw - mac user survey.” https://insights.setapp.com/
[43] D. Vansteenhuyse, V. Le Pochat, G. Franken, and L. Desmet, “One              reports/mac-users-download-apps-outside-mas-statistics, 2026.
     does not simply score a website: Evaluating website security scoring    [68] The Chromium Authors, “NativeMessagingUserLevelHosts policy
     algorithms,” in EuroS&PW ’25, IEEE, 2025.                                    definition — Chromium source.” https://chromium.googlesource.
[44] Estonian Information System Authority (RIA), “Web eID.” https:               com/chromium/src/+/refs/heads/main/components/policy/resources/t
     //www.ria.ee/en/state-information-system/electronic-identity-eid-            emplates/policy_definitions/NativeMessaging/NativeMessagingUser
     and-trust-services/end-user-applications-eid, 2026.                          LevelHosts.yaml. Accessed: June 2026.
[45] ID.ee, “Web eID.” https://www.id.ee/en/article/web-eid/, 2026.          [69] Google, “NativeMessagingUserLevelHosts — Chrome enterprise pol-
                                                                                  icy.” https://chromeenterprise.google/policies/native-messaging-user-
[46] K. Krips, M. Oruaas, A. Pankova, and J. Willemson, “Analysis of              level-hosts/. Accessed: June 2026.
     planned architectural changes in Open-eID,” Tech. Rep. T-176-1,
     Cybernetica AS and Estonian Information System Authority, 2020.         [70] Apple Inc., “Defining launch environment and library constraints.”
                                                                                  https://developer.apple.com/documentation/security/defining-launch-
[47] RIA, “Web eID application.” https://github.com/web-eid/web-eid-              environment-and-library-constraints. Accessed: June 2026.
     app, 2026.
                                                                             [71] Apple Inc., “SecTaskCreateWithAuditToken — security
[48] RIA, “Web eID test application.” https://web-eid.eu/, 2026.                  framework.” https://developer.apple.com/documentation/security
[49] Web eID, “Web eID authentication token validation library for PHP.”          /1401168-sectaskcreatewithaudittoken. Accessed: June 2026.
     https://github.com/web- eid/web- eid- authtoken- validation- php.       [72] Google LLC, “PackageManager.hasSigningCertificate()
     Accessed: 2026.                                                              — android developer documentation.” https://developer.android.com/
                                                                                  reference/android/content/pm/PackageManager#hasSigningCertificat
[50] T. K. Yadav and K. E. Seamons, “A security and usability analysis
                                                                                  e(java.lang.String,byte[],int). Accessed: June 2026.
     of local attacks against FIDO2,” in NDSS ’24.
                                                                             [73] The Chromium Authors, “Android IPC security considerations.” https:
[51] Projuris, “Peticionamento eletrônico no e-SAJ do TJSP: como instalar         //chromium.googlesource.com/chromium/src.git/+/refs/heads/main/d
     o web signer.” https://www.projuris.com.br/blog/plugin-web-signer-           ocs/security/android-ipc.md. Accessed: June 2026.
     peticionamento-eletronico/, 2026.
                                                                             [74] W. Diffie, P. C. Van Oorschot, and M. J. Wiener, “Authentication
[52] Lacuna Software, “Web PKI demos.” https://demos.lacunasoftware.c             and authenticated key exchanges,” Designs, Codes and cryptography,
     om/, 2026.                                                                   vol. 2, no. 2, 1992.
[53] 1Password White Paper, “Malicious processes on your device.” https:     [75] T. Dierks and E. Rescorla, “The transport layer security (tls) protocol
     //agilebits.github.io/security-design/leopard.html#malicious-processe        version 1.2,” tech. rep., 2008.
     s-on-your-devices, 2026.
                                                                             [76] S. M. Bellovin and M. Merritt, “Encrypted key exchange: Password-
[54] 1Password, “Unlocked vault security.” support.1password.com/devi             based protocols secure against dictionary attacks,” 1992.
     ce-unlock-security, 2026.
                                                                             [77] K. Wang, Y. Ling, Y. Zhang, Z. Yu, H. Wang, G. Bai, B. C. Ooi, and
[55] KeePassXC Contributors, “KeePassXC-Browser protocol specifica-               J. S. Dong, “Characterizing cryptocurrency-themed malicious browser
     tion.” https://github.com/keepassxreboot/keepassxc-browser/blob              extensions,” Proc. ACM Meas. Anal. Comput. Syst., vol. 6, Dec. 2022.
     /develop/keepassxc-protocol.md, 2026.
                                                                             [78] M. Ter Louw, J. S. Lim, and V. N. Venkatakrishnan, “Enhancing web
[56] W. Palant, “What goal does the protocol encryption serve?.” https:           browser security against malware extensions,” Journal in Computer
     //github.com/keepassxreboot/keepassxc-browser/issues/1884, 2023.             Virology, vol. 4, no. 3, 2008.
     GitHub issue #1884, keepassxc-browser.
                                                                             [79] F. Xiao, Z. Yang, J. Allen, G. Yang, G. Williams, and W. Lee,
[57] Anthropic, “Claude for chrome.” https://claude.com/claude- for-              “Understanding and mitigating remote code execution vulnerabilities
     chrome, 2026.                                                                in cross-platform ecosystem,” in ACM CCS ’22, 2022.
[80] Luca Carettoni, BlackHat, “Electronegativity - a study of electron              {"name": "com.1password.1password",
                                                                                  "description": "1Password BrowserSupport",
     security.” https://infocondb.org/con/black-hat/black-hat-usa-2017/ele        "path": "/apps/1Password.app/Contents/Library/LoginItems/1Password Browser
     ctronegativity-a-study-of-electron-security, 2017.                          ,→ Helper.app/Contents/MacOS/1Password-BrowserSupport",
                                                                                  "type": "stdio",
                                                                                  "allowed_origins": [
[81] C. Paloscia, K. Solomos, M. M. Ali, and J. Polakis, “Lost in                    "chrome-extension://aeblfdkhhhdcdjpifhhbdiojplfjncoa/"
     translation: Exploring the risks of web-to-cross-platform application        ]}

     migration,” Proceedings on Privacy Enhancing Technologies, 2025.
[82] M. M. Ali, M. Ghasemisharif, C. Kanich, and J. Polakis, “Rise of                           Listing 1: 1Password manifest file.
     inspectron: Automated black-box auditing of cross-platform electron
     apps,” in USENIX Security ’24, 2024.
[83] T. Bui, S. P. Rao, M. Antikainen, V. M. Bojan, and T. Aura, “{Man-         The default value of the key contains an absolute path to
     in-the-Machine}: Exploiting {Ill-Secured} communication inside the         the Native Messaging manifest.
     computer,” in USENIX Security ’18, 2018.
                                                                                    macOS: The manifest file is stored at two locations
[84] M. M. Ahmadpanah, D. Hedin, M. Balliu, L. E. Olsson, and                   depending on user privileges:
     A. Sabelfeld, “{SandTrap}: Securing {JavaScript-driven}{Trigger-
                                                                                   • ~/Library/ApplicationSupport/Google/Chrome/Nat
     Action} platforms,” in USENIX Security ’21, 2021.
                                                                                       iveMessagingHosts (current user’s location)
[85] C. Wang, Y. Zhang, and Z. Lin, “Rootfree attacks: Exploiting mobile           •   /Library/Google/Chrome/NativeMessagingHosts
     platform’s super apps from desktop,” in AsiaCCS ’24, 2024.                        (system-wide location)
[86] D. Silver, S. Jana, D. Boneh, E. Chen, and C. Jackson, “Password           Most of the apps we tested install their manifest file in the
     managers: Attacks and defenses,” in USENIX Security ’14, 2014.             user-level directory. Some security-sensitive apps install in
[87] X. Lin, P. Ilia, and J. Polakis, “Fill in the blanks: Empirical analysis   the system-wide directory, since it requires root privileges
     of the privacy threats of browser form autofill,” in ACM CCS ’20.          for macOS and administrator privileges for Windows.
[88] Y. Fu and D. Wang, “Leaky autofill: An empirical study on the privacy
     threat of password managers’ autofill functionality,” in ACSAC ’24,        A.2. Example manifest file
     IEEE, 2024.
[89] Y. Fratantonio, C. Qian, S. P. Chung, and W. Lee, “Cloak and dagger:           Listing 1 shows 1Password’s manifest file, which points
     from two permissions to complete control of the ui feedback loop,”
     in IEEE S&P ’17, IEEE, 2017.                                               to the dedicated helper binary for handling native messaging.
[90] A. Gangwal, S. Singh, and A. Srivastava, “Autospill: Credential
     leakage from mobile password managers,” in CODASPY ’23, 2023.              Appendix B.
[91] A. Infantino, M. M. Ali, K. Solomos, and J. Polakis, “Vault raider:        Unidirectional Attacks
     Stealthy ui-based attacks against password managers in desktop en-
     vironments,” in NDSS ’26, 2026.
                                                                                     Figure 4 details the unidirectional version of our cross-
[92] Wojciech Reguła, “Broken isolation - draining your credentials from        boundary host-to-browser attack. The benefit of this attack
     popular macos password managers.” https://objectivebythesea.org/v7         is that the adversary can also target users that only have
     /talks/OBTS_v7_wRegula.pdf, 2026.
                                                                                one of the two target components installed on their machine
[93] C. M. Jeffrey Hofmann, “Discovering and exploiting local attacks           (i.e., only the extension or only the native app). The diagram
     against the 1password macos desktop application.” Presentation at
     DEF CON, August 2024.                                                      presents two distinct variants of the unidirectional attack:
                                                                                       A Extension Imitation Attack: The attacker com-
[94] Jeffery Hofmann, “1password exploits.” https://github.com/morganc
     3/1password-exploits/blob/main/frida/nmh.js, 2026.                         municates directly with the native messaging host by im-
                                                                                personating a legitimate extension. The user does not need
[95] Apple, “Disabling and enabling system integrity protection.” https://
     developer.apple.com/documentation/security/disabling-and-enabling-         to have the legitimate extension for this attack to work.
     system-integrity-protection, 2026.                                                1 : If the native messaging host doesn’t check their
                                                                                parent process, the attacker can directly spawn the native
Appendix A.                                                                     host as a child process. Extension ID checks implemented
                                                                                on the host can be bypassed by passing the spoofed ID as
Manifest File Details                                                           the first command-line argument when launching it.
                                                                                       2 → 3 → 4 : If the native messaging host per-
   Here we provide additional details about the native                          forms parent process validation, the attacker launches a
messaging manifest file.                                                        headless Chrome instance containing a malicious spoofed
                                                                                extension. Extension ID matches that of the legitimate ex-
A.1. Manifest File Location                                                     tension. The extension then launches the native messaging
                                                                                host via the legitimate Chrome binary thereby bypassing the
    Windows: During installation, apps create a registry key                    parent process validation check. The spoofed extension’s ID
at one of these paths:                                                          is passed via Chrome to the native messaging host bypassing
   • HKEY_CURRENT_USER\Software\Google\Chrome\Nativ                             any host-side checks.
     eMessagingHosts                                                                 In both cases, the attacker is able to communicate di-
   • HKEY_CURRENT_USER\Software\Wow6432Node\Google\
     Chrome\NativeMessagingHosts
                                                                                rectly with the host.
   • HKEY_LOCAL_MACHINE\SOFTWARE\Google\Chrome\Nati                                    B Host Imitation Attack: The Attacker communi-
     veMessagingHosts                                                           cates directly with the browser extension by impersonating
                                                                                           TABLE 2: Tested versions of extensions and native hosts.
                     Browser +            Target +              Attacker          Attack
   User
                     Extension              Host              Browser+Ext         Binary   ? extension version; _ native host version.
                              [Extension Imitation Attack]
                                                                                                                             Windows                     macOS
    A
                                                                                                                      ?              _               ?           _
                                                           Launch Host
                                                      Send Messages Directly               Adobe Acrobat           26.8.2.1       26.1.21771.0    26.5.2.3      7.0
                                                                                     1
                                                                                           App Launcher for Drive     3.10          126.0.5.0        3.10     126.0
                                                      [If Browser Check]
                                                                                           Chrome Remote Desktop       2.1       149.0.7827.18        2.1  147.0.7727.3
                                                                                           Cisco Webex                2.0.4 10056.4506.2025.1214     2.0.4 46.5.0.35006
                                                                      Launch Browser 2
                                                                                           Claude in Chrome          1.0.75            1.0.0        1.0.75  1.11187.4
                                                  connectNative() 3                        Foxit PDF Creator       12.1.0.0       12.1.0.25862    12.1.0.0      —
                                         Browser     ✅                                     WPS PDF
                                                                                           iCloud Passwords
                                                                                                                      1.4.0
                                                                                                                      3.3.0
                                                                                                                                2025.1.1.10517
                                                                                                                                      15.9.0
                                                                                                                                                  1.0.0.55
                                                                                                                                                     3.2.0
                                                                                                                                                                —
                                                                                                                                                                2.4
                                                                                           Bitwarden                   —                —         2026.2.0   2026.2.1
                                                      Messages via Browser           4     1Password              8.12.22.17       8.12.22.17    8.12.22.17 8.12.22.17
                                 [Host Imitation Attack]                                   Web PKI                   2.17.5          2.14.2.0       2.17.5    2.14.2
                                                                                           Web Signer                2.17.1          2.11.1.0       2.17.1    2.12.1
                                                                                 B         Web eID                    2.3.0         2.9.0.927        2.3.0     2.8.0
                 writes manifest file         5
                                                                                           RoboForm                 9.9.6.0           9.9.4.6      9.9.6.0     9.9.4
   Original                                                                                KeePassXC-Browser         1.10.2           2.7.12        1.10.2    2.7.12
                                                                                           UiPath                   26.10.1    25.10.178.58789     26.10.1 8.0.12.6609
                                   overwrites manifest file                          6     Automation 360           4.3.0.0    1.5.0.253321140     4.3.2.0      —
  Poisoned

          Reads manifest 7
                                                                                                Native Host Tampering. Local Attackers may attempt
                          8              Launch Malicious Native Host
                                                                                           to modify other user apps (e.g., password managers) in an
                          9               Send / Receive Messages                          attempt to steal data or keyboard input. They can achieve
                     Browser +             Target +             Attacker          Attack   this by tampering with the target’s app’s binary file on disk
    User
                     Extension               Host             Browser+Ext         Binary   or dynamically injecting code at runtime. Windows does
                                                                                           not provide the same level of memory protection as ma-
Figure 4: (A) Extension Imitation Attack: The attacker only                                cOS, so on Windows local attackers can tamper with other
attacks the Native Host by pretending to be the Extension.                                 native apps through process hollowing or dll injection. In
(B) Host Imitation Attack: The attacker only attacks the                                   contrast, macOS by default verifies the app bundle integrity
Target Extension by pretending to be the Native Host.                                      at runtime and allows app developers to enforce runtime
                                                                                           restrictions preventing any processes, even root-owned ones,
                                                                                           from modifying or reading app memory.
a legitimate native messaging host. This attack works even
                                                                                                Extension Tampering. Chrome implements safeguards
if no native messaging host is ever installed by the user.
                                                                                           to mitigate the damage which can be caused by a local at-
      5 → 6 : The attacker either creates or overwrites
                                                                                           tacker. For example, a local attacker cannot directly modify
the target app’s manifest with a poisoned path pointing to
                                                                                           the extension files to achieve JavaScript execution in the
attacker-controlled binary.
                                                                                           context of the Default User profile. Chrome implements an
      7 → 8 → 9 : Once the extension call connect-
                                                                                           integrity check on Extensions downloaded via the Chrome
Native, the browser launches the attacker binary which
                                                                                           Web Store which prevents a local attacker from trivially
can then communicate with the extension via the browser.
                                                                                           modifying the extension code stored on disk. Any modifi-
                                                                                           cation to the extension code triggers a corruption warning
Appendix C.                                                                                from Chrome and disables the extension altogether. The
Tested Extensions and Native Hosts                                                         user is presented with a choice to repair the extension
                                                                                           which reverts any modifications made by the attacker. Sim-
    Table 2 provides information and the specific version                                  ilarly, an attacker cannot add a new extension by directly
tested for each component.                                                                 modifying Chrome’s Default profile. Prior Chrome versions
                                                                                           allowed loading arbitrary extensions from disk via -load-
Appendix D.                                                                                extension flag but this was deprecated due to misuse.
Local Attacker Capabilities                                                                Adding an extension now requires enabling developer mode
                                                                                           via GUI and manually loading in the extension from disk,
    Next we provide additional details about the capabilities                              which is beyond the capabilities of a user-privileged attacker
of a local attacker.                                                                       on macOS.
    Filesystem Access. Windows does not prevent user-level                                      However, while native messaging is intended to offload
processes from accessing other apps’ data. macOS is far                                    sensitive functionality and data to the native apps (e.g., the
more restrictive; TCC protects sensitive resources, and App                                app storing the password vault and the extension simply aut-
Containers (tied to Apple Developer Team IDs and enforced                                  ofilling it in the webpage) certain extensions may still store
by SIP) secure data even for non-sandboxed apps. Moreover,                                 sensitive data. If the extension stores it in an unencrypted
native hosts can also store sensitive data in the macOS                                    form, that would be readable by other local apps. In prac-
keychain which is also not accessible by other apps.                                       tice, security-critical apps typically do not store sensitive
data unencrypted. E.g., password manager extensions that         synthetic or personally owned data. No actual end users
include the password vault, prompt the user for their Master     were targeted, contacted, or otherwise implicated in our
Password, and pass that through a key derivation function to     experimental procedures. All data collection and analysis
calculate the key used to decrypt sensitive data in memory,      was performed in a controlled, environment to ensure that no
thereby preventing local attackers from accessing it.            third-party data was accessed without explicit authorization.
                                                                      Beneficence. Our research involves several stakeholder
Appendix E.                                                      groups, each of whom stands to benefit from the findings
Sandboxing Exceptions                                            and recommendations presented in this work, as we discuss
                                                                 next. Browser Vendors. Our empirical evaluation focuses
    Since strict sandboxing often prevents legitimate apps       primarily on Google Chrome. Nonetheless, the design flaws
from operating normally, both Windows and macOS imple-           we identify may not be isolated to a single browser, as they
ment a mechanism for exceptions for necessary capabilities       likely extend to other Chromium-based browsers and poten-
which can be granted to apps.                                    tially other browsers as well. Our findings reveal significant
    For            example,             in           macOS       architectural shortcomings in the native messaging security
com.apple.security.temporary-                                    model that warrant a comprehensive redesign. As such, our
exception.files.home-relative-path.read-                         research is beneficial to browser vendors as it provides the
write, is required to access the NativeMessag-                   blueprint for them to incorporate additional mechanisms to
ingHosts directory. Apps distributed via the App                 mitigate our attacks. Application Developers. Our research
Store which use native messaging contain exceptions,             highlights a previously unknown attack vector that enables
giving the sandboxed apps access to native messaging             unauthorized access to sensitive user data through the native
manifest directories across all major browsers. Malicious        messaging protocol. As application developers bear respon-
apps published through the App store that have been              sibility for securing their applications against such threats,
provided with this exception are able to overwrite               we have initiated disclosure with the developers of the
legitimate manifests and create fake ones, allowing them         applications evaluated in this study. Similarly, application
to mount Host Imitation Attacks against target extensions.       developers that want to incorporate native messaging, will
However, mounting Extension Imitation or the full                benefit from our research as it will allow them to secure their
MITM attack would require more sandbox exceptions or             apps against the attacks we present. End Users. By exposing
broader permissions. The Windows App store is far more           the security deficiencies inherent in the native messaging
lax, allowing apps to completely forgo sandboxing, by            protocol, our research aims to raise awareness of the risks
requesting the runFullTrust capability. 7 of the apps in         embedded in the products that end users rely upon daily. We
our experiments were granted this capability. In summary,        believe that informed users are better positioned to make
while attackers can request exceptions to overcome the           decisions about which applications to install. Our findings
limitations of sandboxing, in practice attackers can simply      may empower users to exercise greater caution when inter-
choose to avoid the official app stores given desktop users’     acting with applications that leverage native messaging, and
tendency to install apps directly from websites.                 to advocate for stronger privacy protections from vendors
                                                                 and developers.
Appendix F.                                                           Responsible Disclosure. We adhere to responsible dis-
                                                                 closure practices throughout this research. For each app, we
Ethics Considerations                                            parsed their official websites or public repositories to iden-
                                                                 tify the appropriate disclosure mechanisms. From browser
    Purpose and Impact of Research. The native mes-              vendors, Google, Mozilla, Microsoft Edge, Opera, and Vi-
saging protocol, which enables bidirectional communica-          valdi were contacted. Google and Mozilla explicitly con-
tion between web browsers and native host applications,          sider user-level local attackers outside their browser threat
remains a significantly understudied component of modern         models;4 Google closed all reports on this basis, including
browser architectures. Despite a lack of academic scrutiny,      those for Chrome Remote Desktop and Launcher for Google
the protocol is widely deployed across popular browsers          Drive. Edge attributed the issue to upstream Chromium,
and serves as a critical infrastructure layer for numerous       and Opera and Vivaldi did not commit to changes. These
productivity, security, and utility applications. Our research   responses reflect the long-standing practice of treating user-
is motivated by the imperative to secure user data in this       level local attackers as out of scope. However, this assump-
under-protected communication channel. We find that the          tion is increasingly outdated as OS security has evolved,
native messaging protocol suffers from significant flaws         particularly on macOS, with stronger app integrity guaran-
that, if left unaddressed, enable severe attacks. Given the      tees and restrictions on user-level apps’ access to sensitive
massive user base of applications leveraging this protocol,      resources such as other apps’ files, keyboard input, and
our findings carry significant real-world impact for end-user    screen data. Treating local execution as equivalent to un-
privacy and security.                                            restricted host compromise overlooks these boundaries and
    Experimental Conduct. All experiments described in
this paper were conducted exclusively on the researchers’
own machines, using isolated test browser profiles and              4
                                                                        https://issues.chromium.org/issues/40080979
risks leaving cross-app attack vectors, such as those enabled    Appendix G.
by native messaging, systematically understudied.                Meta-Review
     Feedback from the targeted apps varied considerably.
The Estonian Information System Authority (RIA) (admin-              The following meta-review was prepared by the program
istrator of Web eID) acknowledged the attack surface and         committee for the 2027 IEEE Symposium on Security and
after considerable communication proposed a vendor-neutral       Privacy (S&P) as part of the review process as detailed in
security framework as a longer-term desired direction. Sev-      the call for papers.
eral vendors confirmed the attacks and implemented or pur-
sued mitigations: Foxit deployed HMAC-SHA256 message
integrity and anti-replay protections; Anthropic confirmed       G.1. Summary
the issue was previously reported and is tracked for re-
mediation; and RoboForm is exploring potential changes.              This paper presents a new privilege escalation attack
1Password, Bitwarden, and KeePassXC also engaged with            that abuses the Native Messaging API to target commu-
the reports and assessed the implications for their threat       nication between browser extensions and their native host
models but did not commit to any changes. Cisco (Webex)          counterparts under a local-attacker threat model. The paper
was determined that their implementations did not cross a        demonstrates the feasibility of man-in-the-middle (MITM)
security boundary, while Adobe has not provided a final          and confused deputy attacks against Chrome extensions and
response. Lacuna Software and Automation Anywhere ac-            unsandboxed macOS applications. Through an empirical
knowledged receipt without substantive responses; UiPath         study of real-world extensions, the paper shows that these
and WPS PDF did not respond. These outcomes demonstrate          attacks affect widely deployed applications across several
that disclosure can prompt meaningful improvements, but          security-sensitive domains.
also highlight the difficulty of securing native-messaging
channels at the app level. Doing so requires apps to correctly   G.2. Scientific Contributions
implement and maintain message integrity, authentication,
replay protection, and appropriate origin/browser validation       •   Identified an Impactful Vulnerability
across diverse deployment environments. We argue that              •   Provides a Valuable Step Forward in an Established
native messaging should instead provide these guarantees               Field
by design, avoiding the need for each app to independently
secure a complex browser-to-host communication channel.
     Decision to publish. We believe that the benefits of
                                                                 G.3. Reasons for Acceptance
publishing our work significantly outweigh any potential
risk. As critical workflows leveraging native messaging are       1) This paper identifies an impactful vulnerability that
emerging (including citizen-government processes in the              is exposed by the Native Messaging API ecosystem.
EU), it is imperative that vendors are aware of the risks            Through an analysis of 17 Chrome extensions and their
that they face. Moreover, we propose mitigations steps that          unsandboxed macOS native hosts, the authors find that
can assist developers and vendors in deploying appropriate           16 are vulnerable, spanning more than 500 million
mechanisms for securing their systems.                               installations, although this count includes non-macOS
                                                                     installations. The affected applications include govern-
                                                                     ment verification applications, password managers, and
                                                                     a popular AI platform.
                                                                  2) This paper provides a valuable step forward in an
                                                                     established field by examining the Native Messaging
                                                                     API, which has received comparatively little attention
                                                                     despite extensive prior research on browser extensions.
                                                                     The paper presents the first systematic evaluation of
                                                                     this mechanism and thus advances an established line
                                                                     of browser security research.

                                                                 G.4. Noteworthy Concerns

                                                                  1) The PC noted that the paper demonstrates meaningful
                                                                     privilege escalation primarily on macOS. While the
                                                                     attack was also replicated on Windows, the assumed
                                                                     local attacker already has substantial privileges there,
                                                                     limiting the additional impact demonstrated by the
                                                                     attack. Further, given the attack is feasible even without
                                                                     the browser being present, the evaluation may not
                                                                     capture the full attack surface.
 2) The reviewers also agreed that the threat model is
    restricted by requiring unsandboxed native applications.
    This may limit the applicability of the attack, since
    applications downloaded from OS vendor-monitored
    stores do not fall within this threat model.
 3) The threat model already grants the local attacker
    considerable capabilities. As such, a more systematic
    presentation of the exact additional capabilities enabled
    by this attack, compared with what an attacker with
    the assumed local access can already achieve, would
    strengthen the paper.

Appendix H.
Response to the Meta-Review
 1) Indeed, our attack is significantly more impactful in
    macOS, due to the various OS-level defenses present
    in macOS that considerably limit the capabilities of
    user-level non-privileged processes (see discussion in
    Section 7). Moreover, as our experiments demonstrate,
    attackers can exploit the NativeMessaging API against
    certain targets even if the user has not installed the
    browser extension or the native app (see Table 1).
    As such, we agree that other attack techniques may
    be possible using native messaging; nonetheless, our
    paper presents an extensive, in-depth analysis of the
    NativeMessaging API, and demonstrates a powerful
    novel attack vector.
 2) We broadly agree that the threat model is somewhat
    restricted by requiring the attacker to be unsandboxed.
    However, we contend that this has limited real world
    implications given the popularity of unofficial distri-
    bution channels in desktop environments. As we dis-
    cuss in Section 7, surveys have found that macOS
    app developers tend to avoid the app store due to
    revenue loss, review delays, and incompatibility with
    sandboxing restrictions. In fact, only 4 out of the 17
    apps in our evaluation were available via the Mac App
    Store despite their popularity, while all of them were
    available outside the app store through the vendors’
    official websites.
 3) We also agree that a local attacker possesses certain ca-
    pabilities by default. Thus for some target applications,
    the native messaging channel provides an alternative
    vector rather than the only one. However, our empirical
    testing of non-native-messaging local attacker capa-
    bilities showed that numerous attacks demonstrated
    in the paper cannot be mounted without exploiting
    the Native Messaging channel. The difference between
    local attacker capabilities and the importance of our
    native messaging attacks are significantly more pro-
    nounced in macOS, as the numerous built-in OS-level
    defenses constitute significant barriers for local attacks
    and largely constrain their capabilities.
