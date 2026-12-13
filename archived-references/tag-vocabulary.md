# Tag vocabulary
The controlled vocabulary for `digest.tags` in `archived-references/manifest.json`.

**The record is [tag-vocabulary.json](tag-vocabulary.json); this file is a reading
of it.** Both are generated — edit the JSON, never this. Counts are recomputed from
the manifest on every rebuild; `aliases` and the OWASP mapping are stated by hand in
the JSON and survive untouched.

## How to use it
- Up to 10 tags per document. There is no minimum: a document honestly served by
  one tag keeps one.
- **Use a tag from the list before inventing one.** That is the whole point of a
  vocabulary — a reader searching `prototype-pollution` should find every document
  about it, not the two-thirds that happened to pick that spelling.
- A tag the list does not have is still allowed. Write it, and it is adopted and
  reported. Refusing it threw away the one moment someone had actually read the
  document. A `?` prefix still marks it as a proposal you want looked at, and it is
  kept rather than stripped.
- Tags must name the **techniques the research actually uses**. That is what a
  reader searches for, and no count can check it.
- A tag is a retrieval key, not a summary. If it would apply to almost every
  document in the archive, it is not earning its place.

## How drift is prevented
Not by refusal — by folding, before anything is written:

- **Case and punctuation never make a second tag.** `XSS`, `xss` and `  XSS ` are
  one tag. The archive did carry both spellings; the capitalised one had a single
  document.
- **A synonym is folded by an alias.** Add it to `aliases` in the JSON and the old
  spelling can never be published again — `wasm` publishes as `webassembly`.
- `sop-bypass` and `same-origin-policy` deliberately coexist, for the attack and the
  mechanism. Do not add a third spelling of either.
- **Two names for one thing are kept when a reader might arrive by either.** Tags
  are a way IN — for people and for models searching the archive — so `passkeys`
  and `webauthn` both stay, on all ten documents, even though they co-occur
  perfectly. An alias is for a spelling nobody should land on (`wasm`), not for a
  word somebody would reasonably search.

A tag that has fallen to zero documents is **kept**, at `documents: 0`. It was
agreed once, and deleting it would let the same word be re-argued later and would
throw away its OWASP mapping.

**An alias to the empty string retires a word for good.** It resolves to nothing
and is dropped before publication, so a tag that was decided against cannot come
back by being typed again. Three are retired:

| Retired | Why |
|---|---|
| `novel-technique` | was on 743 documents, 45% of the archive. This is a list OF novel techniques, so the tag restated the premise and narrowed no search |
| `server` | three unrelated documents — a botnet scan, a Rails YAML bug, an XML retrieval talk — left over from folding the capitalised `Server` |
| `malicious-server` | one document, and "the attacker controls a server" describes a large share of the archive |

`smuggling` is deliberately NOT folded into `request-smuggling`: it carries cookie,
header and data smuggling, and merging it would mislabel most of its documents.

## OWASP Top 10
Categories are **derived, never typed**. A reviewer tags the techniques; the mapping
in the JSON turns those into categories, which reach the published file as
`owasp-a03-2021` and so on. Nobody tags a document twice, and nobody has to remember
which category a technique belongs to. The mapping is a judgement — edit it in the
JSON.

## The vocabulary

381 tags, across 2570 documents that carry a digest.

| Tag | Documents | OWASP |
|---|---|---|
| `abuse-of-functionality` | 85 | A04:2021 |
| `access-control` | 25 | — |
| `account-takeover` | 14 | — |
| `active-directory` | 1 | — |
| `activex` | 13 | — |
| `adversarial-image` | 1 | — |
| `ai` | 14 | — |
| `ai-agent` | 147 | — |
| `ai-agents` | 0 | — |
| `ai-assisted-research` | 3 | — |
| `algorithmic-complexity` | 39 | A04:2021 |
| `ambient-light-sensor` | 1 | — |
| `android` | 37 | — |
| `angular` | 3 | — |
| `apache` | 6 | — |
| `api-key` | 2 | — |
| `arbitrary-file-read` | 0 | — |
| `argument-injection` | 7 | A03:2021 |
| `aslr` | 1 | — |
| `aspnet` | 60 | — |
| `attack-chain` | 328 | — |
| `auth-bypass` | 450 | A01:2021 |
| `authentication` | 6 | — |
| `authorization-bypass` | 2 | — |
| `autofill` | 5 | — |
| `aws` | 53 | — |
| `azure` | 21 | — |
| `backup` | 1 | — |
| `bash` | 2 | — |
| `benchmark` | 8 | — |
| `binary-planting` | 3 | — |
| `blind-xss` | 1 | A03:2021 |
| `blockchain` | 8 | — |
| `browser` | 55 | — |
| `browser-api` | 2 | — |
| `browser-automation` | 13 | — |
| `browser-exploitation` | 1 | — |
| `browser-extension` | 104 | — |
| `browser-fingerprinting` | 41 | — |
| `browser-history` | 3 | — |
| `bug-bounty` | 170 | — |
| `build-system` | 1 | — |
| `c` | 1 | — |
| `cache` | 84 | — |
| `cache-deception` | 12 | — |
| `cache-poisoning` | 119 | — |
| `callback-injection` | 1 | — |
| `captcha-bypass` | 5 | A04:2021 |
| `case-study` | 354 | — |
| `cdn` | 64 | — |
| `certificate-transparency` | 2 | — |
| `certificate-validation` | 2 | — |
| `charset` | 41 | A02:2021 |
| `ci-cd` | 49 | A08:2021 |
| `cicd` | 2 | — |
| `class-pollution` | 5 | A08:2021 |
| `clickjacking` | 60 | A04:2021 |
| `clipboard` | 4 | — |
| `cloud` | 17 | — |
| `cloud-security` | 0 | — |
| `cloud-storage` | 1 | — |
| `cloudflare` | 18 | — |
| `code-audit` | 3 | — |
| `code-coverage` | 1 | — |
| `code-injection` | 16 | — |
| `code-review` | 3 | — |
| `coercion` | 1 | — |
| `command-and-control` | 5 | — |
| `command-injection` | 97 | A03:2021 |
| `compression` | 4 | — |
| `configuration` | 11 | — |
| `content-type` | 46 | A05:2021 |
| `cookie` | 161 | A07:2021 |
| `corb` | 1 | — |
| `cors` | 34 | A01:2021 |
| `credential-exposure` | 6 | — |
| `credential-theft` | 25 | — |
| `cross-tenant` | 7 | — |
| `crypto` | 33 | A02:2021 |
| `csp` | 91 | A05:2021 |
| `csp-bypass` | 2 | — |
| `csrf` | 177 | A01:2021 |
| `css` | 80 | — |
| `css-injection` | 43 | A03:2021 |
| `csti` | 6 | A03:2021 |
| `cve` | 283 | — |
| `data-breach` | 5 | — |
| `data-exfiltration` | 24 | — |
| `database` | 80 | — |
| `deanonymization` | 29 | — |
| `deception` | 1 | — |
| `deep-link` | 2 | — |
| `default-credentials` | 3 | — |
| `defence` | 67 | — |
| `deobfuscation` | 1 | — |
| `dependency-confusion` | 3 | A06:2021 |
| `deserialization` | 119 | A08:2021 |
| `desktop-app` | 14 | — |
| `desync` | 44 | — |
| `detection` | 153 | A09:2021 |
| `differential-fuzzing` | 1 | — |
| `django` | 11 | — |
| `dns` | 101 | — |
| `dns-rebinding` | 39 | A10:2021 |
| `docker` | 10 | A05:2021 |
| `dom` | 153 | — |
| `dom-clobbering` | 18 | A08:2021 |
| `domain-takeover` | 6 | — |
| `dompurify` | 3 | — |
| `dos` | 143 | — |
| `dotnet` | 83 | — |
| `drupal` | 15 | — |
| `dynamic-analysis` | 102 | — |
| `e2ee` | 1 | — |
| `egress` | 2 | — |
| `elasticsearch` | 3 | — |
| `electron` | 20 | — |
| `email` | 68 | — |
| `embedded-device` | 12 | — |
| `encoding` | 95 | — |
| `entra` | 4 | — |
| `environment-variables` | 4 | — |
| `evaluation` | 5 | — |
| `evasion` | 6 | — |
| `exploit-development` | 3 | — |
| `exploit-validation` | 1 | — |
| `express` | 9 | — |
| `file-read` | 23 | — |
| `file-upload` | 112 | — |
| `file-write` | 41 | — |
| `filesystem` | 1 | — |
| `filter-bypass` | 331 | A05:2021 |
| `firefox` | 5 | — |
| `flash` | 61 | — |
| `flask` | 7 | — |
| `forensics` | 1 | — |
| `formal-analysis` | 36 | — |
| `format-string` | 2 | — |
| `ftp` | 11 | — |
| `fullscreen` | 1 | — |
| `fuzzing` | 74 | — |
| `gadget-chain` | 121 | A08:2021 |
| `gadget-discovery` | 1 | — |
| `gcp` | 14 | — |
| `ghostscript` | 2 | — |
| `git` | 1 | — |
| `github` | 31 | — |
| `github-actions` | 26 | A08:2021 |
| `gitlab` | 10 | — |
| `go` | 18 | — |
| `graph` | 3 | — |
| `graphql` | 17 | — |
| `grpc` | 2 | — |
| `hash-collision` | 7 | A02:2021 |
| `header-injection` | 82 | A03:2021 |
| `heap-overflow` | 2 | — |
| `homograph` | 5 | — |
| `htaccess` | 1 | — |
| `html-injection` | 8 | — |
| `html5` | 2 | — |
| `http` | 266 | — |
| `http2` | 39 | — |
| `http3` | 15 | — |
| `https` | 109 | A02:2021 |
| `iam` | 8 | — |
| `identity` | 41 | A07:2021 |
| `idor` | 30 | A01:2021 |
| `iframe` | 145 | — |
| `image-processing` | 1 | — |
| `imagemagick` | 4 | — |
| `incident-response` | 1 | — |
| `info-leak` | 713 | — |
| `information-flow` | 1 | — |
| `injection` | 147 | A03:2021 |
| `input-validation` | 3 | — |
| `insecure-default` | 2 | — |
| `insecure-defaults` | 1 | — |
| `integer-overflow` | 2 | — |
| `integer-underflow` | 3 | — |
| `ios` | 19 | — |
| `ipc` | 1 | — |
| `jailbreak` | 4 | — |
| `java` | 139 | — |
| `javascript` | 438 | — |
| `javascript-bridge` | 3 | — |
| `javascript-runtime` | 24 | — |
| `jenkins` | 3 | — |
| `jit` | 2 | — |
| `joomla` | 6 | — |
| `jwt` | 27 | A07:2021 |
| `key-management` | 1 | — |
| `key-recovery` | 4 | — |
| `key-reuse` | 1 | — |
| `keyboard-lock` | 1 | — |
| `kubernetes` | 8 | A05:2021 |
| `laravel` | 2 | — |
| `large-scale-scan` | 140 | — |
| `lfi` | 39 | A01:2021, A03:2021 |
| `libfuzzer` | 2 | — |
| `linux` | 2 | — |
| `llm` | 84 | — |
| `llvm` | 2 | — |
| `load-balancer` | 19 | — |
| `localhost` | 15 | — |
| `logic-bug` | 1 | — |
| `magento` | 1 | — |
| `malware` | 6 | — |
| `malware-analysis` | 1 | — |
| `mass-assignment` | 12 | A01:2021 |
| `mcp` | 17 | — |
| `measurement-study` | 270 | — |
| `memory-corruption` | 51 | — |
| `memory-poisoning` | 2 | — |
| `mercurial` | 1 | — |
| `message-protocol` | 3 | — |
| `methodology` | 22 | — |
| `mime` | 44 | A05:2021 |
| `mitigation` | 197 | — |
| `mobile-web` | 2 | — |
| `mongodb` | 6 | — |
| `mssql` | 14 | — |
| `mutation-xss` | 12 | A03:2021 |
| `mysql` | 24 | — |
| `native-addon` | 2 | — |
| `native-messaging` | 1 | — |
| `nextjs` | 15 | — |
| `nginx` | 6 | — |
| `nodejs` | 94 | — |
| `nosqli` | 10 | A03:2021 |
| `npm` | 1 | — |
| `ntlm` | 5 | — |
| `null-byte` | 1 | — |
| `oauth` | 105 | A07:2021 |
| `obfuscation` | 1 | — |
| `object-injection` | 4 | — |
| `oidc` | 1 | — |
| `open-redirect` | 72 | A04:2021 |
| `openid` | 35 | A07:2021 |
| `origin-validation` | 15 | — |
| `padding-oracle` | 1 | — |
| `parser-differential` | 267 | — |
| `passkeys` | 13 | A07:2021 |
| `password-manager` | 5 | — |
| `patch-bypass` | 6 | — |
| `patch-diffing` | 6 | — |
| `path-traversal` | 110 | A01:2021 |
| `pdf` | 36 | — |
| `perl` | 4 | — |
| `persistence` | 6 | — |
| `phishing` | 60 | A04:2021 |
| `php` | 168 | — |
| `pki` | 2 | — |
| `policy-bypass` | 6 | — |
| `post-exploitation` | 1 | — |
| `postgres` | 11 | — |
| `postgresql` | 3 | — |
| `postmessage` | 47 | — |
| `postscript` | 1 | — |
| `powershell` | 1 | — |
| `predictable-token` | 10 | A02:2021 |
| `prior-art-extension` | 62 | — |
| `privacy` | 28 | — |
| `privilege-escalation` | 153 | A01:2021 |
| `prng` | 3 | — |
| `prompt-injection` | 100 | A03:2021 |
| `prototype-pollution` | 36 | A08:2021 |
| `provenance` | 1 | — |
| `proxy` | 104 | — |
| `python` | 51 | — |
| `race-condition` | 49 | A04:2021 |
| `rag` | 5 | — |
| `rails` | 19 | — |
| `rate-limiting` | 1 | — |
| `rbac` | 1 | — |
| `rce` | 481 | — |
| `react` | 9 | — |
| `redirect` | 6 | — |
| `redis` | 6 | — |
| `redos` | 5 | — |
| `regex` | 4 | — |
| `relay-attack` | 3 | — |
| `reproduction` | 1 | — |
| `request-smuggling` | 66 | — |
| `response-splitting` | 20 | A03:2021 |
| `rest-api` | 60 | — |
| `reverse-engineering` | 4 | — |
| `reverse-proxy` | 69 | — |
| `ruby` | 43 | — |
| `rust` | 4 | — |
| `same-origin-policy` | 202 | A01:2021 |
| `saml` | 26 | A07:2021 |
| `sandbox` | 2 | — |
| `sandbox-escape` | 116 | — |
| `sanitizer-bypass` | 101 | A05:2021 |
| `scanner` | 7 | — |
| `scanner-bypass` | 2 | — |
| `secret-scanning` | 1 | — |
| `security-misconfiguration` | 2 | — |
| `security-testing` | 3 | — |
| `service-worker` | 18 | — |
| `session` | 3 | — |
| `session-cookie` | 8 | — |
| `session-fixation` | 44 | A07:2021 |
| `session-forgery` | 1 | — |
| `session-hijacking` | 1 | — |
| `sharepoint` | 1 | — |
| `side-channel` | 238 | — |
| `signature-replay` | 2 | — |
| `signature-verification` | 6 | — |
| `skills` | 2 | — |
| `smb` | 2 | — |
| `smtp` | 20 | — |
| `smtp-smuggling` | 1 | — |
| `smuggling` | 15 | — |
| `snmp` | 2 | — |
| `soap` | 14 | — |
| `sop-bypass` | 208 | A01:2021 |
| `spring` | 18 | — |
| `sqli` | 80 | A03:2021 |
| `sso` | 78 | A07:2021 |
| `ssrf` | 129 | A10:2021 |
| `ssti` | 35 | A03:2021 |
| `state-machine` | 1 | — |
| `static-analysis` | 95 | — |
| `steganography` | 2 | — |
| `struts` | 4 | — |
| `subdomain-takeover` | 3 | — |
| `subresource-integrity` | 1 | — |
| `supabase` | 2 | — |
| `supply-chain` | 106 | A06:2021 |
| `survey` | 20 | — |
| `svg` | 3 | — |
| `symfony` | 3 | — |
| `symlink` | 2 | — |
| `test-runner` | 1 | — |
| `timing-attack` | 104 | — |
| `tls` | 130 | A02:2021 |
| `toctou` | 19 | A04:2021 |
| `token-theft` | 5 | — |
| `tool-use` | 3 | — |
| `tooling` | 417 | — |
| `trust-boundary` | 15 | — |
| `twig` | 1 | — |
| `type-confusion` | 10 | — |
| `typosquatting` | 13 | A06:2021 |
| `ui-redress` | 80 | A04:2021 |
| `ui-redressing` | 2 | — |
| `unicode` | 51 | — |
| `uninitialized-memory` | 1 | — |
| `uri-scheme` | 14 | — |
| `url-parsing` | 141 | — |
| `url-spoofing` | 12 | — |
| `use-after-free` | 9 | — |
| `user-enumeration` | 10 | A04:2021 |
| `v8` | 2 | — |
| `vendor-advisory` | 66 | — |
| `viewstate` | 2 | — |
| `visual-grounding` | 1 | — |
| `vue` | 2 | — |
| `vulnerability-research` | 5 | — |
| `vulnerability-scanning` | 2 | — |
| `waf` | 17 | A05:2021 |
| `waf-bypass` | 82 | A05:2021 |
| `web-cache` | 1 | — |
| `web-skimming` | 1 | — |
| `webassembly` | 7 | — |
| `webauthn` | 14 | A07:2021 |
| `webdav` | 2 | — |
| `webgl` | 2 | — |
| `webrtc` | 13 | — |
| `websocket` | 22 | — |
| `webview` | 5 | — |
| `wordpress` | 37 | — |
| `workflow-abuse` | 0 | — |
| `xml` | 12 | — |
| `xsleak` | 81 | — |
| `xslt` | 1 | — |
| `xss` | 471 | A03:2021 |
| `xssi` | 1 | — |
| `xxe` | 49 | A03:2021 |
| `yaml` | 3 | — |

### Never published

These spellings fold into another tag before anything is written:

| Written | Published as |
|---|---|
| `arbitrary-file-write` | `file-write` |
| `authentication-bypass` | `auth-bypass` |
| `authorization` | `access-control` |
| `code-execution` | `rce` |
| `cryptography` | `crypto` |
| `denial-of-service` | `dos` |
| `exfiltration` | `data-exfiltration` |
| `fingerprinting` | `browser-fingerprinting` |
| `information-disclosure` | `info-leak` |
| `malicious-server` | `` |
| `novel-technique` | `` |
| `patch-analysis` | `patch-diffing` |
| `protocol-handler` | `uri-scheme` |
| `security-tooling` | `tooling` |
| `server` | `` |
| `software-supply-chain` | `supply-chain` |
| `sql-injection` | `sqli` |
| `wasm` | `webassembly` |
| `xs-leak` | `xsleak` |

### OWASP Top 10:2021

A document earns these from the techniques it is already tagged with; nobody tags them by hand.

| Category | Tags |
|---|---|
| `A01:2021` Broken Access Control | `auth-bypass`, `cors`, `csrf`, `directory-listing`, `idor`, `lfi`, `mass-assignment`, `path-traversal`, `privilege-escalation`, `same-origin-policy`, `sop-bypass` |
| `A02:2021` Cryptographic Failures | `charset`, `crypto`, `hash-collision`, `https`, `predictable-token`, `tls` |
| `A03:2021` Injection | `argument-injection`, `blind-xss`, `command-injection`, `css-injection`, `csti`, `header-injection`, `injection`, `lfi`, `mutation-xss`, `nosqli`, `prompt-injection`, `response-splitting`, `sqli`, `ssti`, `xss`, `xxe` |
| `A04:2021` Insecure Design | `abuse-of-functionality`, `algorithmic-complexity`, `captcha-bypass`, `clickjacking`, `open-redirect`, `phishing`, `race-condition`, `toctou`, `ui-redress`, `user-enumeration` |
| `A05:2021` Security Misconfiguration | `content-type`, `csp`, `docker`, `filter-bypass`, `kubernetes`, `mime`, `sanitizer-bypass`, `waf`, `waf-bypass` |
| `A06:2021` Vulnerable and Outdated Components | `dependency-confusion`, `supply-chain`, `typosquatting` |
| `A07:2021` Identification and Authentication Failures | `cookie`, `identity`, `jwt`, `oauth`, `openid`, `passkeys`, `saml`, `session-fixation`, `sso`, `webauthn` |
| `A08:2021` Software and Data Integrity Failures | `ci-cd`, `class-pollution`, `deserialization`, `dom-clobbering`, `gadget-chain`, `github-actions`, `prototype-pollution` |
| `A09:2021` Security Logging and Monitoring Failures | `detection` |
| `A10:2021` Server-Side Request Forgery | `dns-rebinding`, `ssrf` |

### Used exactly once

Review these before reusing them: `active-directory`, `adversarial-image`, `ambient-light-sensor`, `aslr`, `backup`, `blind-xss`, `browser-exploitation`, `build-system`, `c`, `callback-injection`, `cloud-storage`, `code-coverage`, `coercion`, `corb`, `deception`, `deobfuscation`, `differential-fuzzing`, `e2ee`, `exploit-validation`, `filesystem`, `forensics`, `fullscreen`, `gadget-discovery`, `git`, `htaccess`, `image-processing`, `incident-response`, `information-flow`, `insecure-defaults`, `ipc`, `key-management`, `key-reuse`, `keyboard-lock`, `logic-bug`, `magento`, `malware-analysis`, `mercurial`, `native-messaging`, `npm`, `null-byte`, `obfuscation`, `oidc`, `padding-oracle`, `post-exploitation`, `postscript`, `powershell`, `provenance`, `rate-limiting`, `rbac`, `reproduction`, `secret-scanning`, `session-forgery`, `session-hijacking`, `sharepoint`, `smtp-smuggling`, `state-machine`, `subresource-integrity`, `test-runner`, `twig`, `uninitialized-memory`, `visual-grounding`, `web-cache`, `web-skimming`, `xslt`, `xssi`

### Carried, but on no document

Agreed once and kept so the same word is not re-argued: `ai-agents`, `arbitrary-file-read`, `cloud-security`, `workflow-abuse`
