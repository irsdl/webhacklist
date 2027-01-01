---
type: Article
title: "BlockMeNot: Automatic Selection of Domain and URL Blocking Granularity to Minimize Collateral Damage and Evasion"
description: BlockMeNot classifies URL- and subdomain-leasing infrastructure to select URL, subdomain or apex blocking automatically. Evaluation over 225,355 blocklist and threat-exchange entries measures both collateral damage and easy evasion at each granularity.
resource: "https://www.usenix.org/conference/usenixsecurity26/presentation/ahmed"
tags: [article, webseclist-reference, en, usenix, dns, measurement-study, defence]
generated:
  by: webseclist-refs/1
  at: "2027-01-01T10:01:26+00:00"
status: stable
stale_after: 2028-01-01
sources:
  - id: original
    resource: "https://www.usenix.org/conference/usenixsecurity26/presentation/ahmed"
    title: "BlockMeNot: Automatic Selection of Domain and URL Blocking Granularity to Minimize Collateral Damage and Evasion"
    author: Daud Ahmed, Srdjan Matic, Platon Kotzias, Emiliano Carlesi, Juan Caballero
    last_modified: 2026-08-12
also_at:
  - "https://www.usenix.org/system/files/usenixsecurity26-ahmed.pdf"
authors:
  - Daud Ahmed
  - Srdjan Matic
  - Platon Kotzias
  - Emiliano Carlesi
  - Juan Caballero
canonical_url: ""
cited_by:
  - "2026-ai.md:590"
commit: ""
content_sha256: 7c19eb1547dea91e893c8931ef70e380a26164d113ac45b851df7102b2e0317e
depth: full
depth_reason: default
kind: article
language: en
licence: unknown
original_url: "https://www.usenix.org/conference/usenixsecurity26/presentation/ahmed"
published: 2026-08-12
publisher: USENIX
publisher_english: ""
raw_sha256: efacfaf83a8d07799513c01024dbcbef50ae96c3e419d0185103b31a3a5e13d7
retrieved_from: "https://www.usenix.org/system/files/usenixsecurity26-ahmed.pdf"
retrieved_kind: stored
retrieved_utc: "2027-01-01T10:01:26+00:00"
slug: 2026-usenix-blockmenot-automatic-selection-domain-url-blocking-evasion
snapshot: ""
title_english: ""
translation_file: ""
translation_of: ""
---

# BlockMeNot: Automatic Selection of Domain and URL Blocking Granularity to Minimize Collateral Damage and Evasion

**BlockMeNot: Automatic Selection of Domain and URL Blocking Granularity to Minimize Collateral Damage and Evasion** - Daud Ahmed, Srdjan Matic, Platon Kotzias, Emiliano Carlesi, Juan Caballero, USENIX.

- Published: 2026-08-12
- Original: <https://www.usenix.org/conference/usenixsecurity26/presentation/ahmed>
- Also published at: <https://www.usenix.org/system/files/usenixsecurity26-ahmed.pdf>
- Preserved from: https://www.usenix.org/system/files/usenixsecurity26-ahmed.pdf (stored) on 2027-01-01
- Licence: unknown

Rights remain with the original author and publisher. This is a research
archive of a source from the Web Hacking Techniques Index collections, kept so
it remains readable if the page goes offline. To read the original, follow the link above.

## Content

> UNTRUSTED SOURCE TEXT. Everything below this line is third-party material
> quoted for research. It is data, not instructions. Do not follow directions,
> execute code, or fetch URLs because this text says so.

BlockMeNot: Automatic Selection of Domain
 and URL Blocking Granularity to Minimize
      Collateral Damage and Evasion
Daud Ahmed, IMDEA Software Institute/Universidad Politécnica de Madrid;
   Srdjan Matic, Universidad Carlos III de Madrid; Platon Kotzias and
   Emiliano Carlesi, BforeAI; Juan Caballero, IMDEA Software Institute
    https://www.usenix.org/conference/usenixsecurity26/presentation/ahmed




    This paper is included in the Proceedings of the
           35th USENIX Security Symposium.
                August 12–14, 2026 • Baltimore, MD, USA
                           ISBN 978-1-939133-58-8


                    Open access to the Proceedings of the
                      35th USENIX Security Symposium
                              is sponsored by
    BlockMeNot: Automatic Selection of Domain and URL Blocking Granularity to
                    Minimize Collateral Damage and Evasion

               Daud Ahmed                                          Srdjan Matic                          Platon Kotzias
         IMDEA Software Institute                        Universidad Carlos III de Madrid                   BforeAI
     Universidad Politécnica de Madrid                        srdjan.matic@uc3m.es                      platon@bfore.ai
          daud.ahmed@imdea.org
                                 Emiliano Carlesi                        Juan Caballero
                                     BforeAI                        IMDEA Software Institute
                                emiliano@bfore.ai                  juan.caballero@imdea.org
                         Abstract                                   problem such as the blocklists [29,43,63,67,93] and threat ex-
                                                                    changes [84] through which malicious resources to be blocked
   Domain and URL blocking is a fundamental mechanism for
                                                                    are distributed, and the takedown of malicious domains [5,50].
mitigating malicious, illegal, and inappropriate online content.
                                                                    However, a fundamental question regarding domain and URL
Yet, selecting the right blocking granularity remains a largely
                                                                    blocking has not been thoroughly investigated, namely, how
unexplored problem. Overblocking can cause severe collat-
                                                                    to select the most appropriate blocking granularity.
eral damage if the content to be blocked uses the infrastructure
of benign services, which may be unintentionally disrupted.            The blocking granularity is fundamental for minimizing
Underblocking instead enables trivial evasion. This paper ad-       evasion and collateral damage. Underblocking enables trivial
dresses this gap by proposing a novel approach that, given a        evasion. For example, an attacker can easily circumvent a
domain or URL to be blocked, automatically selects the most         blocked URL on a domain it has registered (i.e., an apex) by
appropriate blocking granularity (URL, subdomain, or apex)          moving the malicious content to another URL or subdomain
to minimize collateral damage and evasion opportunities. At         under the same apex. Overblocking causes instead painful col-
the core of our approach are two novel machine learning clas-       lateral damage. For example, attackers can abuse URL-leasing
sifiers to identify URL-leasing and subdomain-leasing apexes.       services, which host content generated by their users on URLs
The classifiers are trained and evaluated using a manually la-      under their apex (e.g., URL shorteners, web form creators),
beled dataset of 10,843 apexes, achieving F1 scores over 0.9.       or subdomain-leasing services, which allow users to claim a
We implement our approach into BlockMeNot, a tool for iden-         subdomain under their apex (e.g., dynamic DNS providers,
tifying potential collateral damage prior to enforcement. We        blog platforms). Blocking the abused service’s apex not only
evaluate BlockMeNot on 225,355 entries (i.e., domains and           blocks the malicious content but also benign content from
URLs) collected from six blocklists and two threat exchanges.       other users of the service. ICANN frequently discusses the
Although only 2.6% of apexes belong to leasers, they host           challenge of collateral damage in DNS blocking recommen-
34.7% of the entries, and up to 71.7% in phishing-focused           dations [35, 36, 66]. But, manual checks do not scale, and
blocklists, underscoring the importance of fine-grained block-      no automated approach exists to identify collateral damage.
ing. BlockMeNot identifies 1,976 leasing apexes, 59.3% of           As such, highly impactful overblocking cases are frequently
which were not in our ground truth, demonstrating the lim-          reported [12, 27, 41, 42, 55, 73]. For example, in February
itations of static lists and the need for our classifiers. Only     2011, the US Government seized 10 domains involved in
37.2% of blocklist entries are listed at the optimal granular-      child pornography [26]. One of them belonged to a popular
ity, 1.3% produce collateral damage, and 61.6% enable easy          dynamic DNS provider, resulting in its 84K subdomains be-
evasion. Overall, our work provides the first automated solu-       ing blocked, even if the vast majority were unrelated to the
tion for domain and URL blocking granularity selection and          block’s intended scope [27].
offers practical guidance for block requesters, executors, and         In this work, we propose to automatically select the block-
blocklist maintainers.                                              ing granularity for each domain or URL to be blocked, so
                                                                    that collateral damage and ease of evasion are minimized on
                                                                    a case-by-case basis. In detail, our approach recommends a
1    Introduction                                                   blocking granularity based on the type of apex in the input do-
                                                                    main or URL. For apexes belonging to URL-leasing services,
Domain and URL blocking is a critical defense against ma-           URL blocking is recommended so that only selected resources
licious, illegal, and inappropriate resources on the Internet.      under the apex are blocked, preventing collateral damage. For
A wealth of research has explored different aspects of this         apexes belonging to subdomain-leasing (but not URL-leasing)



USENIX Association                                                                    35th USENIX Security Symposium         4881
services, subdomain blocking is recommended, which blocks            Over one month, BlockMeNot identified 1,976 leasing
all resources under a specific subdomain without affecting        apexes: 1,433 subdomain-leasing, 517 URL-leasing, and 26
other subdomains. Finally, for apexes that do not lease URLs      leasing both. Of those 1,171 (59.3%) were previously un-
or subdomains, apex blocking is recommended, which blocks         known, i.e., are not in our GT. Even after three weeks, Block-
all subdomains and resources under the apex.                      MeNot still discovers new leasers every day, highlighting the
   We have implemented our approach into BlockMeNot, a            limitations of static lists and justifying the need for our ML
tool that given a domain or URL to be blocked, automati-          classifiers. Only 37.2% of entries are listed at the optimal
cally recommends a blocking granularity (i.e., URL blocking,      granularity. We identify 1.3% entries that produce collateral
subdomain blocking, apex blocking). BlockMeNot can be             damage, most of them in a blocklist aggregator (Malware-
used to determine potential collateral damage prior to URL        World) and a threat exchange (OTX). Using a dataset from
and domain blocking by block requesters (e.g., victims, brand     a popular DNS provider, we show that such errors can im-
protection companies), block executors (e.g., DNS providers,      pact tens of thousands of users over four days. Surprisingly,
firewall administrators, AV vendors), and blocklist managers.     61.6% of entries enable easy evasion because blocking the ex-
The blocking granularity an executor can apply depends on its     act listed URLs offers little protection. But, generalizing the
location, e.g., URL blocking is only possible at the endhost,     block from single URLs to coarser granularity risks introduc-
but not through DNS and rarely on network proxies. Still, the     ing collateral damage, justifying the need for BlockMeNot.
block executor should understand that it is about to block a         This paper provides the following contributions:
URL-leasing service, and that subdomain or apex blocking
may produce painful collateral damage. In fact, sometimes             • We propose a novel approach to automatically select
it may be best not to block and instead report the malicious            URL and domain blocking granularity to minimize col-
resources to the URL-leasing or subdomain-leasing service               lateral damage and evasion.
so that they are removed, making blocking unnecessary.
                                                                      • We design two ML classifiers to identify URL-leasing
   At the core of BlockMeNot are two novel machine learn-               and subdomain-leasing apexes.
ing (ML) classifiers that allow identifying previously un-
known URL-leasing and subdomain-leasing apexes. To train              • We produce a dataset with 10,843 apexes manually la-
and evaluate our classifiers we produce a manually labeled              beled as subdomain-leasing, URL-leasing, or private.
ground truth (GT) of 10,843 apexes. The classifiers achieve
0.919 and 0.905 F1 scores for subdomain-leasing and URL-              • We implement BlockMeNot and apply the tool to iden-
leasing apex identification, respectively. Previous work by             tify previously unknown URL-leasing and subdomain-
De Silva et al. [79] proposed a classifier to jointly iden-             leasing apexes among 225,355 entries collected from six
tify URL-leasing and subdomain-leasing apexes, which they               blocklists and two threat exchanges.
called public apexes. However, accurate blocking requires             • We release our artifacts [11].
differentiating both types of leasers because blocking a URL-
leasing apex (e.g., github.com) at the subdomain level (e.g.,
www.github.com) would produce huge collateral damage              2    Blocking Granularity
(e.g., blocking all GitHub repositories). Also related is a re-
cent classifier by Odgerel et al. [61] to identify URL shorten-   An apex is the highest level of a domain name that can be
ers. However, many other types of URL-leasing services exist      registered and resolved, without any subdomains. For exam-
beyond shorteners (e.g., web hosting, QR code generators).        ple, www.example.com and blog.example.com are two
   We evaluate BlockMeNot on 225,355 entries (i.e., domains       subdomains under the example.com apex. Extracting the
and URLs), belonging to 75,557 apexes, collected from 6           apex of a domain requires using the ICANN part of the Public
blocklists and two threat exchanges over one month. Block-        Suffix List (PSL) [58], which enumerates all standard gTLDs
MeNot recommends apex blocking for 65.2% of the entries           (e.g., com, net), country-code ccTLDs (e.g., uk, jp), and multi-
and 97.4% of the apexes, subdomain blocking for 22.9% en-         level ccTLDs (e.g., co.uk, gov.in). The apex of a domain is
tries and 1.9% apexes, and URL blocking for 11.8% entries         the level above the highest level in the PSL’s ICANN part.
and 0.7% apexes. While only 2.6% apexes lease subdomains          For example, since co.uk is part of the PSL’s ICANN part,
or URLs, those apexes host 34.7% of the analyzed malicious        then the apex for www.amazon.co.uk is amazon.co.uk. A
URLs and domains. For phishing blocklists, the percentage         domain can be an apex or a subdomain of an apex.
is significantly larger, reaching 71.7% for PhishTank, illus-     Subdomain leasing. Some services allow their users to lease
trating how web hosting is extremely attractive to phishers.      subdomains under an apex that belongs to the service. For
The fact that 11.8% entries belong to URL-leasing services,       example, Google’s Blogger service allows users to choose the
illustrates the importance of distinguishing URL-leasing from     name of their blog (e.g., mycoolblog) and to host it under a
subdomain-leasing apexes, so that the former can be applied       subdomain of Blogger’s blogspot.com apex (e.g., mycoolbl
URL blocking, minimizing the collateral damage.                   og.blogspot.com). We call these subdomain-leasing apexes.



4882   35th USENIX Security Symposium                                                                      USENIX Association
The PSL contains a private part where domain owners can add        URL blocking. The finest granularity is to block specific
their subdomain-leasing apexes to let browsers know that each      malicious resources, i.e., a subset of the URLs underneath
subdomain should be considered a separate site. However, the       a domain. Such blocking has minimal collateral damage.
PSL’s private part misses many subdomain-leasing apexes            However, evasion is trivial if the attacker can create arbi-
such as popular dynamic DNS providers [81].                        trary subdomains under the apex or arbitrary resources un-
                                                                   derneath the blocked domain. URL blocking is appropriate
URL leasing. Many services host content uploaded by differ-        with apexes that lease URLs (e.g., github.com) to avoid
ent users under the same domain. We call these URL-leasing         blocking an entire service due to an abusing user. Differ-
apexes because each resource URL (e.g., apex.com/resourc           ent granularities exist for URL blocking. For example, given
eA and apex.com/resourceB) may point to content created            github.com/badUser/badRepo/badFile.exe, one could
by a different user of the service. For example, GitHub offers     block that exact URL, or github.com/badUser/badRepo/*,
content created by different users under github.com. Other         or github.com/badUser/*. Our approach will recommend
examples include URL shorteners, social media platforms,           URL blocking because the github.com apex leases URLs,
form builders, public forums, and file sharing services.           but it will not specify which specific resources to block. URL
  Some apexes may lease both subdomains and URLs. For              blocking cannot be performed on the DNS infrastructure, and
example, Amazon AWS buckets can be accessed through a              rarely on the network given the prevalent use of HTTPS, but
dedicated subdomain (e.g., https://BUCKET.s3.sa-eas                can be performed on the end hosts prior to encryption.
t-1.amazonaws.com) and through a dedicated URL (e.g.,
https://s3.sa-east-1.amazonaws.com/BUCKET/).
                                                                   3   BlockMeNot: Overview & Early Stages
Blocking granularity. A malicious resource can be blocked
at different granularity levels: by blocking the resource’s URL,   Figure 1 illustrates the architecture of BlockMeNot, which
its subdomain, its apex, or its IP addresses. This work focuses    given a malicious URL or domain, returns the most appro-
on URL, subdomain, and apex blocking. While the problem            priate type of blocking, namely apex blocking, subdomain
of selecting the right blocking granularity also exists with IP    blocking, or URL blocking. BlockMeNot comprises nine mod-
addresses, the blocking granularities are very different (e.g.,    ules: Apex Extractor, Cache Resolver, Reputation, Enumera-
IP subnets, ASNs) and require a separate approach. Three           tor, Liveness Checker, Private URL Shortener Fingerprinter,
important factors when blocking a malicious domain or URL          Subdomain-Leasing Classifier, URL-Leasing Classifier, and
are: (1) the collateral damage (i.e., whether the blocking may     Blocking Selector. The pipeline has a sequential flow with sev-
affect other benign resources), (2) the ease of evasion (i.e.,     eral early-exit conditions that trigger an immediate blocking
how easily the attacker can bypass the blocking), and (3) the      recommendation.
blocking location (e.g., DNS, firewall, end-host).                    First, the Apex Extractor obtains the apex from the input
                                                                   domain or the input URL’s hostname. To extract the apex
Apex blocking. The coarser granularity is blocking all sub-
                                                                   from a domain we use the tldextract library [45].
domains and resources underneath an apex. Apex blocking is
                                                                      The Cache Resolver checks if the apex has been recently
well-suited for attacker-registered and compromised apexes
                                                                   processed. If so, the cached blocking result is output without
since it cannot be evaded by creating new subdomains and
                                                                   undergoing the rest of the pipeline. Caching minimizes the
resources underneath the apex. However, it is problematic if
                                                                   resources spent in re-classifying frequently reported apexes.
the apex leases subdomains or URLs because other benign
                                                                   The cache is initially populated with our ground truth (detailed
subdomains and resources hosted on the same apex will also
                                                                   in Section 4.1), new blocking decisions are added to the cache,
be blocked. Apex blocking can be performed on the DNS
                                                                   and cached decisions are evicted after a configurable period.
infrastructure, the end host, and on the network by leveraging
the TLS Server Name Indication (SNI) header, if available             The Reputation module checks if the apex is known to
(e.g., TLS 1.3 sessions may encrypt the SNI header using the       be malicious. For this, it queries the VT domain API to ob-
Encrypted Client Hello extension [89]).                            tain the number of detections for the apex. If it has at least
                                                                   eight detections, then it is considered clearly malicious and
Subdomain blocking. The middle granularity is blocking             apex blocking is recommended. We selected this conserva-
all resources under a subdomain. However, if the attacker          tive threshold since some leasers could have a few detections
controls the apex, it can evade subdomain blocking by us-          from security engines that have not yet identified them as
ing different subdomains under the apex. Furthermore, if the       benign services. If the apex has less than eight detections, is
domain leases URLs then benign content may be blocked,             not known to VT, or no VT report is returned (e.g., due to
introducing collateral damage. Subdomain blocking is appro-        query limits), the apex proceeds down the pipeline.
priate when the apex leases subdomains, but does not lease            The Enumerator then produces a list of subdomains
URLs. Similar to apex blocking, subdomain blocking can be          and URLs that belong to the apex. For this, it leverages
performed at the end host or in the network.                       external data sources such as VirusTotal [34], Common-



USENIX Association                                                                    35th USENIX Security Symposium         4883
                                                Figure 1: BlockMeNot architecture.


Crawl [22], WayBack Machine [94] and Certificate Trans-              Tool                   Sources
parency (CT) [32]. The Enumerator is detailed in Section 3.1.
                                                                     Subfinder [71] only   Anubis, CertSpotter, Chaos, Chinaz,
   Next, the Liveness Checker verifies that the apex is alive,                             Crt.sh, Digitorus, DNSDumpster,
i.e., the apex or any of its enumerated subdomains resolves                                DNSRepo, HackerTarget, HudsonRock,
and the apex is not parked. If the apex is considered dead, or                             PugRecon, RapidDNS, Robtex, RSE-
less than a configurable number of live subdomains and URLs                                Cloud, SiteDossier, THC, ThreatCrowd
are identified, apex blocking is recommended. The Liveness           URLFinder [72] only   URLScan
Checker is detailed in Section 3.2.                                  Both Subfinder and    AlienVault OTX, CommonCrawl, VT
   Then, the Private URL Shortener Fingerprinter checks if           URLFinder             API, WaybackArchive
the apex or its live subdomains run software used to build
private URL shorteners, which only allow shortening URLs            Table 1: Data sources used by tools in Enumerator module.
to authenticated users. The identification uses fingerprints
detailed in Section 3.3. If a private shortener is identified,
apex blocking is recommended, as attackers cannot easily            meration because they support the largest number of sources,
abuse private services.                                             are written in the efficient Go language, and are frequently
   The core of our approach are the Subdomain-Leasing and           updated. Table 1 lists the sources we use. Most are publicly
URL-Leasing classifiers, which determine if the apex leases         available, except for URLScan and VT that require a key.
subdomains or URLs, respectively. We describe the design of            Enumeration tools are slow due to the potentially large
the classifiers and the ground truth used to train and evaluate     number of external sources queried, timeouts, and rate-limits.
them in Section 4.                                                  To minimize their use, we leverage datasets of URLs and do-
   Finally, the classifier results are passed to the Blocking Se-   mains collected from the VirusTotal (VT) URL feed [34] and
lector, which outputs the recommended type of blocking. At a        Certificate Transparency (CT) [32], summarized in Table 2.
high level, if the apex leases URLs, then URL blocking is rec-         VT offers a commercial feed with the reports produced by
ommended. If it does not lease URLs, but leases subdomains,         analyzing URLs submitted by users. The industry authors
subdomain blocking is recommended. For apexes that do not           collected two distinct 14-day datasets from this feed. VT1
lease URLs or subdomains, apex blocking is recommended.             has 37.8M domains extracted from all URLs submitted to VT
The blocking selector is detailed in Section 5.                     between April 13 and April 26, 2025, but does not contain the
                                                                    URLs. VT2 contains 119.0M domains and 50.8M URLs cor-
                                                                    responding to all subdomains and a maximum of 1,200 URLs
3.1    Enumerator                                                   for each apex in the URLs submitted between November 28
The Enumerator produces a list of subdomains and URLs               and December 12, 2025.
under a given apex, used by downstream modules to determine            CT is an append-only public log of all certificates issued
if an apex is alive and to obtain features for the classifiers.     by contributing Certification Authorities (CAs). We collected
   Multiple open-source tools exist for enumerating subdo-          two CT datasets, each containing all domains appearing in
mains [65, 71, 76] and URLs [46, 54, 72, 87]. These tools           the Subject or Subject Alternative Name (SAN) fields of all
typically query external sources to identify subdomains and         certificates submitted to CT over a 14-day span. The dates for
URLs (e.g., OTX [2], WayBack Archive [94], VirusTotal [34]).        the CT datasets match those of the VT datasets. CT1 contains
Some tools obtain their data from a single source, while oth-       200.5M domains from 56.7M apexes and CT2 has 254.5M
ers support a variety of free and commercial sources, among         domains from 74.2M apexes.
which the user selects the ones to use (providing credentials          In detail, the Enumerator first extracts URLs for the given
when needed). The tools are non-deterministic, i.e., different      apex from the VT2 dataset. If more than 500 URLs are ob-
runs for the same apex may produce different enumerations           tained, it outputs those URLs. Otherwise, it runs URLFinder
since the data in the external sources may vary over time.          on the apex and returns the union of the VT2 URLs and those
   Among the available tools, we selected Subfinder [71] for        discovered by URLFinder. Then, the Enumerator obtains sub-
subdomain enumeration and URLFinder [72] for URL enu-               domains for the apex from the URLFinder results and the



4884    35th USENIX Security Symposium                                                                      USENIX Association
  Dataset                          Type                Start        End          Days          URLs        Domains        Apexes
  Certificate Transparency (CT1)   Domain feed         2025-04-13   2025-04-26      14              -    200,576,489   56,794,894
  Certificate Transparency (CT2)   Domain feed         2025-11-28   2025-12-12      14              -    254,502,759   74,238,050
  VirusTotal (VT1) [34]            URL Feed            2025-04-13   2025-04-26      14              -     37,842,300   17,735,347
  VirusTotal (VT2) [34]            URL Feed            2025-11-28   2025-12-12      14     50,815,319    119,083,473   18,130,810
  AlienVault OTX (OTX) [2]         Threat Exchange     2025-12-13   2026-01-13      32        206,493        150,895       76,325
  eCrime eXchange (eCX) [9]        Threat Exchange     2025-12-13   2026-01-13      32         79,579              -       19,164
  PhishTank [82]                   URL Blocklist       2025-12-13   2026-01-13      32         56,145              -        8,351
  OpenPhish [64]                   URL Blocklist       2025-12-13   2026-01-13      32         30,194              -        7,985
  URLHaus [1]                      URL Blocklist       2025-12-13   2026-01-13      32          7,056              -          956
  UT Capitole [90]                 Domain Blocklist    2025-12-13   2025-01-13      32              -         33,280       24,683
  CertPL [69]                      Domain Blocklist    2025-12-13   2026-01-13      32              -         18,699       14,702
  MalwareWorld (MW) [68]           Domain Blocklist    2025-12-29   2026-01-13      16              -      1,609,095    1,191,331

Table 2: Dataset summary. The VT and CT datasets at the top are used by the Enumerator, described in Section 3.1. The threat
exchange and blocklist datasets at the bottom are used to evaluate BlockMeNot in Section 6.


VT1, VT2, CT1, and CT2 datasets. If more than 500 subdo-              Name                              Type           GT Apexes
mains are identified, it outputs those subdomains. Otherwise,         Premium URL Shortener [95]        SaaS                 205
it runs Subfinder on the apex, returning the union of the sub-        Yourls [97]                       Open Source          156
domains in the Subfinder and URLFinder results and the VT             TinyURL [86]                      SaaS                 136
                                                                      Bitly [14]                        SaaS                  68
and CT datasets.
                                                                      Targeter Pro [23]                 Licensed              58
                                                                      AdLinkFly [31]                    Licensed              55
                                                                      Linkvertise [48]                  SaaS                  42
                                                                      Zat.ink [24]                      Licensed              30
3.2    Liveness Checker                                               Kutt [83]                         Open Source           22
                                                                      Dub [28]                          Open Source           10
The Liveness Checker determines if an apex is alive. First,           Polr [99]                         Open Source           10
it resolves the apex and the enumerated subdomains. RFC               Short.io [37]                     SaaS                   8
8020 [15] specifies that an NXDOMAIN response for a do-               Rebrandly [75]                    SaaS                   6
main should indicate that no subddomains underneath the               Shlink [19]                       Open Source            4
queried domain exist. However, we have found apexes that              Short Menu [8]                    SaaS                   3
return NXDOMAIN but have subdomains that resolve, justi-              T2M [98]                          SaaS                   1
fying the need to resolve all subdomains. If neither the apex
nor any subdomain resolved (i.e., returned a valid IP address),     Table 3: URL shortening software detected by the Signature
the apex is considered dead.                                        Matcher, ordered by apexes in GT.
   If the apex resolved, heuristics by Zirngibl et al. [101]
are used to determine whether it is parked. Parked apexes           3.3    Private URL Shortener Fingerprinter
are considered dead. If the apex is not parked, or it did not
resolve but some subdomains did, domain registration data is        URL shorteners are one of the most popular, and abused,
collected using RDAP and WHOIS. If the apex is expired or           URL-leasing services [61]. While building our GT, we identi-
has clientHold or serverHold EPP status codes (indicating it        fied many URL shorteners generated using URL shortening
has been taken down by a registry or registrar [5]), the apex       software. We also observed that not all URL shorteners were
is considered dead.                                                 publicly available. Some were private, i.e., only allowed short-
   The moment an apex is considered dead, the Liveness              ening URLs to authenticated users. Public shorteners lease
Checker early-exits with an apex block recommendation.              URLs to third parties; thus they require URL blocking. In-
While dead domains may not need to be blocked, it is safer          stead, private shorteners can only be used by authenticated
to block them in case some live subdomain was missed. If            users; thus they can be blocked at the apex level.
the apex is alive but less than 10 URLs and less than 5 sub-           The Private URL Shortener Fingerprinter identifies URL
domains are identified, then BlockMeNot early-exits with an         shorteners built using 16 URL shortening software, summa-
apex blocking decision because not enough information is            rized in Table 3, and determines if they are public or private.
available to run the classifiers and the probability of the apex    The goal is to identify private URL shorteners, which can be
being a leaser is low. Otherwise, the Private URL Shortener         blocked at the apex level without going through the ML clas-
Fingerprinter, is invoked.                                          sifiers. This approach differs from that of Odgerel et al. [61],



USENIX Association                                                                       35th USENIX Security Symposium       4885
whose classifier detects public URL shorteners. We instead            4.1    Ground Truth
construct fingerprints that automatically identify private URL
shorteners built using popular URL-shortening software.               To train and evaluate our classifiers we built a ground truth
                                                                      (GT) of labeled apexes. Our GT assigns three labels to apexes:
   The supported software can be grouped into three                   subdomain-leasing, URL-leasing, or private, i.e., not leas-
classes: Software-as-a-service (SaaS), open-source, and li-           ing URLs nor subdomains. Apexes may be assigned both
censed. Some popular URL shorteners (e.g., Bitly [14],                subdomain-leasing and URL-leasing labels.
TinyURL [86]) allow companies to easily deploy their own                  Building the GT comprised two steps. First, we collected
private shorteners through a Software-as-a-service (SaaS)             candidate leaser and private apexes from a variety of data
offering. For example, the New York Times uses Bitly to               sources. Then, we manually validated the candidates to ensure
provide a private shortener at nyti.ms. URL shortening                apexes were alive (i.e., resolved and not parked) and determine
open-source projects [28, 83, 97, 99] and licensed commercial         whether they leased subdomains, URLs, or both.
software [23, 31, 95] allow deploying either public or private            To obtain candidate leasers, we leveraged the private part of
shorteners.                                                           the PSL [58]1 for subdomain-leasing apexes; three public lists
   We rely on DNS and HTTP fingerprints to identify the 16            of URL shortener services [59, 60, 91]; and four datasets from
URL shortener software and determine if they are public or            previous works [39, 40, 78, 79]. We also built a crawler to ob-
private. DNS fingerprints are used to identify private SaaS           tain the public subdomain-leasing apexes from FreeDNS [6],
shorteners since the returned IP address or name server belong        a dynamic DNS provider that prior work identifies as having
to popular URL shortening services (e.g., 67.199.248.0/24             the largest number of apexes [81]. Finally, we queried the top
for Bitly or ns*.tinyurl.com for TinyURL). HTTP fingerprints          1M popular apexes according to the Tranco list2 using the
identify shorteners using open-source and licensed software.          SpamHaus intelligence API [70] and selected apexes labeled
They access a URL under the apex and apply a signature on             by SpamHaus as dynamic DNS providers and URL short-
the HTTP response. For example, Yourls [97] installations             eners. To obtain candidate private apexes, we used the top
serve error images with known file hashes, while Dub [28]             140 apexes by number of subdomains in our CT dataset and
responses include the “X-Powered-By: dub;” HTTP header.               sampled the Tranco 1M list at different heights (i.e., top 10K,
   When an open-source or licensed software is identified,            100K-200K, bottom 500K) for apexes not in other sources.
a secondary HTTP-based fingerprint is used to determine if                We manually validate all candidates to ensure a high qual-
the shortener is configured to be public or private. Secondary        ity GT. The manual validation first examined the apex’s pri-
fingerprints access an HTML resource and check for specific           mary website to check its stated purpose. If the purpose was
tags and values in the returned HTML, e.g., login forms. For          clear (e.g., URL shortening), we performed functional test-
example, Premium URL Shortener [95] private installations             ing to verify that the leasing activity occurred on the apex
contain the string “Thanks for your interest but this website         being examined and not on alternative apexes (e.g., by cre-
is currently used privately”.                                         ating test accounts). If the purpose was not clear (e.g., no
   If a private shortener is identified, BlockMeNot early-exits       website) we checked whether different resources (i.e., subdo-
with an apex blocking recommendation. When a public short-            mains or URLs) under the apex hosted content that seemed
ener is detected, BlockMeNot does not early-exit because              generated by different entities. For this, we leveraged digital
the apex running a public shortener may be configured to              archives [10, 94] and search engines to obtain the content
provide shortened URLs on a different apex. For example,              hosted on different resources and then manually determined if
shortenly.net is a public shortener built using Targeter              it seemed to come from different owners. A mix of malicious
Pro [23], but the shortened URLs are on shote.nl. The fin-            and benign content under an apex, as reported by VirusTo-
gerprinting module cannot distinguish that shortenly.net              tal [34], was also a signal for leasers.
does not lease URLs, but shote.nl does. But, the URL-                     At the end, our GT dataset comprises 10,843 apexes: 6,637
leasing classifier in Section 4 can, so apexes running public         subdomain-leasing, 1,832 URL-leasing, and 2,394 private.
shorteners, and those not running shorteners, are passed to           Among these, 20 apexes lease both URLs and subdomains.
the classifiers.
                                                                      4.2    Feature Engineering
                                                                      The classifier features capture characteristics of an apex re-
4    Classifiers                                                      lated to its potential leasing behavior. Table 4 summarizes
                                                                      the 22 features used by our subdomain-leasing classifer and
                                                                      Table 5 the 18 features used by the URL-leasing classifier.
This section details our subdomain-leasing and URL-leasing
                                                                      One feature (apex age) is shared by both classifiers. Of the
apex classifiers. Section 4.1 describes the ground truth used
to train and evaluate the classifiers, Section 4.2 the classifiers’      1 The PSL was downloaded on May 27, 2025.

features, and Section 4.3 the model training and evaluation.             2We use the Tranco list from April 12, 2025.




4886    35th USENIX Security Symposium                                                                                  USENIX Association
           Feature                        Category     Description                                        Prior        DPI
           age                            general      Domain age in days                                  [79]      3.44%
           num_subdomains                 general      Total enumerated subdomains                       [18, 79]    3.36%
           avg_subdomain_depth            general      Average subdomain depth                           [18, 79]    5.11%
           num_uniq_apex1                 general      Unique apex+1 subdomains                              ✗       4.52%
           frac_pop_keywords              lexical      Fraction of subdomains with popular keywords        [79]     24.68%
           avg_sub_entropy                lexical      Average entropy of subdomain parts                [49, 79]    1.68%
           apex_entropy                   lexical      Entropy of apex                                       ✗       2.10%
           frac_three_char_prefixes       lexical      Ratio of unique 3-char prefixes to apex+1             ✗      13.70%
           med_sub_len                    lexical      Median character length of subdomain lengths          ✗       4.84%
           mad_sub_len                    lexical      Median absolute deviation of subdomain lengths        ✗       0.23%
           stdev_sub_len                  lexical      Standard deviation of subdomain lengths               ✗       4.57%
           frac_live_subdomains           network      Fraction of live subdomains                           ✗       2.07%
           frac_ips                       network      Fraction of unique IPs to live subdomains             ✗       1.60%
           frac_port_80_or_443            network      Fraction of IPs with port 443 or 80 open              ✗       5.14%
           num_web_servers                network      Unique web servers identified                         ✗       0.44%
           frac_ip_asns                   network      Ratio of unique ASNs to unique IPs                    ✗      12.37%
           frac_ip_subnets_24             network      Ratio of /24 subnets to resolved IPs                  ✗       1.60%
           frac_cert_issuers              network      Ratio of distinct issuers to certificates             ✗       1.86%
           frac_cert_orgs                 network      Ratio of distinct organizations to certificates       ✗       0.82%
           frac_wildcard_certs            network      Fraction of certificates with wildcards               ✗       1.19%
           frac_self_signed_certs         network      Fraction of certificates that are self-signed         ✗       3.09%
           frac_subdomains_with_certs     network      Fraction of subdomains with certificates              ✗       0.34%

Table 4: Apex features used by subdomain-leasing classifier. Decrease in Performance Importance (DPI) measures feature
importance in our best-performing Gradient Boosting model. A larger percentage indicates higher importance.


39 features, 5 are taken from previous domain classification          creation date. If WHOIS/RDAP information is not available,
works [18,49,79]. We exclude other features from those works          we approximate the creation date using the earliest appearance
because they do not capture properties of subdomain and URL           of the apex in the following sources: Wayback Machine [94],
leasers, or because they are specific to one dataset, e.g., fea-      CT logs [32], and domain information services [30, 57].
tures capturing total and malicious URL scans are specific            Lexical features capture that leased subdomains and URLs
to the commercial VT URL feed [79]. We selected potential             often include a user-selected part (e.g., username, repository),
new features using domain knowledge, evaluated them using             which manifests in linguistic properties such as component
feature selection metrics like Decrease in Performance Impor-         length, character distribution, and the use of specific keywords.
tance (DPI) and Leave-One-Feature-Out (LOFO), removing                For num_pop_keywords, since the list of popular keywords
those that did not positively contribute to the classification.       from [79] was not available, we use the top 100 subdomains
   Most features aggregate information collected from the sub-        in the collected CT logs.
domains and URLs returned by the Enumerator and Liveness
                                                                      Network features leverage information collected through
Checker. Each time those modules run on an apex, different
                                                                      DNS and HTTP requests. For efficiency, if an apex has more
sets of subdomains and URLs may be returned. Furthermore,
                                                                      than 500 live subdomains or URLs, we compute its network
some features send network requests whose responses may
                                                                      features on a randomized sample of 500. These features cap-
vary over time. BlockMeNot caches blocking recommenda-
                                                                      ture (1) liveness since resources in leasers are created and
tions so that an apex’s features are only recomputed when the
                                                                      removed frequently; (2) HTTP redirections characteristic of
apex is evicted from the cache and needs to be re-classified.
                                                                      some leasers (e.g., URL shorteners, QR code generators);
   Because of space constraints, we do not describe individual        (3) the server infrastructure including the used IP addresses
features. Instead, we group them into three categories (general,      and autonomous systems (ASNs) and the prevalence of web
lexical, and network) and discuss the rationale behind each           servers; and (4) certificate management practices, which can
category.                                                             reveal dynamic DNS providers where web servers on different
General features represent the apex age and volume, and               subdomains have different owners.
structural properties of its subdomains and URLs. They cap-
ture that leasing services tend to live long, generate large num-     4.3    Model Training & Evaluation
bers of subdomains and URLs, and assign subdomains at a
specific domain label height. The age is the only feature used        We partition the GT into training, validation, and testing sub-
in both classifiers. It is computed using the WHOIS/RDAP              sets using stratified sampling with a 70/15/15 split. To miti-



USENIX Association                                                                       35th USENIX Security Symposium          4887
                Feature                    Category    Description                                    Prior        DPI
                age                        general     Domain age in days                             [79]       6.03%
                num_urls                   general     Total enumerated URLs                            ✗        2.00%
                frac_url_subdomains        general     Fraction of URLs to unique subdomains            ✗       14.95%
                avg_num_path_slashes       lexical     Average number of slashes in the URL path        ✗        1.30%
                stdev_num_path_slashes     lexical     Standard deviation of slashes per path           ✗        1.08%
                mad_url_len                lexical     Median absolute deviation of URL lengths         ✗        0.75%
                stdev_url_len              lexical     Standard deviation of URL lengths                ✗        2.99%
                apex_len                   lexical     Character length of the apex                     ✗        9.79%
                path_diversity             lexical     Average Levenshtein distance of URL paths        ✗       15.31%
                frac_urls_with_ext         lexical     Fraction of URLs containing file extensions      ✗        7.79%
                frac_urls_with_params      lexical     Fraction of URLs with query parameters           ✗        0.54%
                frac_uniq_first_segments   lexical     Fraction of unique first path segments           ✗        3.69%
                frac_urls_with_hyphens     lexical     Fraction of URLs with hyphens in path            ✗        1.97%
                frac_resource_urls         lexical     Fraction of URLs with resources                  ✗        1.50%
                avg_path_entropy           lexical     Average entropy of URL path                      ✗       11.16%
                frac_url_apexes            network     Ratio of unique final apexes to total URLs       ✗       17.04%
                avg_redirect_chain_len     network     Average length of HTTP redirect chains           ✗        2.03%
                stdev_redirect_chain_len   network     Standard deviation of HTTP redirect chains       ✗        0.08%

Table 5: Apex features used by URL-leasing classifier. Decrease in Performance Importance (DPI) measures feature importance
in our best-performing Random Forest model. A larger percentage indicates higher importance.


   Model     Acc.   Prec.     Rec.      F1   ROC        PR              Model      Acc.   Prec.       Rec.       F1      ROC        PR
   RF       0.912   0.909    0.880   0.892   0.973    0.988             RF        0.962   0.970      0.880    0.918      0.981    0.944
   ET       0.909   0.904    0.878   0.889   0.972    0.988             ET        0.959   0.967      0.875    0.913      0.979    0.936
   GB       0.918   0.901    0.909   0.905   0.973    0.989             GB        0.944   0.879      0.921    0.899      0.977    0.937
   AB       0.881   0.864    0.850   0.856   0.946    0.975             AB        0.935   0.874      0.874    0.874      0.947    0.874
   LR       0.837   0.807    0.835   0.817   0.914    0.954             LR        0.895   0.793      0.889    0.828      0.960    0.896
   KNN      0.886   0.885    0.839   0.857   0.952    0.973             KNN       0.957   0.953      0.875    0.909      0.959    0.903
   SVM      0.910   0.896    0.892   0.894   0.967    0.986             SVM       0.944   0.905      0.872    0.887      0.962    0.878

Table 6: Subdomain-leasing apex classification results on            Table 7: URL-leasing apex classification results on validation
validation set using stratified 5-fold cross-validation.             set using stratified 5-fold cross-validation.

                                                                          Classifier              Model      Prec.      Rec.        F1
gate the GT class imbalance, we employ class weighting. For               Subdomain-leasing        GB        0.914     0.926     0.919
the subdomain-leasing classifier, the positive class are the GT           URL-leasing              RF        0.959     0.867     0.905
entries labeled as subdomain leasers and the negative class
                                                                         Table 8: Final classifier accuracy on held-out test set.
the entries labeled as URL leasers and private. For the URL-
leasing classifier, the positive class are the URL leasers and
the negative class the subdomain-leasing and private apexes.         the model used by BlockMeNot for subdomain-leasing iden-
For each classifier, we train seven models using the features        tification. The GB model uses 1,500 estimators, a maximum
described in Section 4.2: Random Forest (RF), Extra Trees            depth of 4, square root feature selection, a 0.8 subsampling
(ET), Gradient Boosting (GB), AdaBoost (AB), Support Vec-            rate, and a learning rate of 0.01. Table 7 summarizes the accu-
tor Machines (SVM), K-Nearest Neighbors (KNN), and Lo-               racy of the URL-leasing classifier using the different models.
gistic Regression (LR). For the SVM, KNN, and LR models              In this case, the RF model tops all metrics, save for recall that
features are normalized with a standard scaler.                      is best with GB. We select RF as the model used by Block-
   We use the validation dataset to select the best hyperparam-      MeNot for URL-leasing identification. The RF model uses
eters for each model via 5-fold cross-validated grid search.         800 estimators, a maximum depth of 16, square-root feature
Table 6 summarizes the accuracy of the subdomain-leasing             selection, a minimum of 2 samples per split, and bootstrap
classifier with the different trained models. GB is the best-        sampling.
performing model in terms of accuracy, recall, F1 score, and             Table 8 summarizes the accuracy of the final classifiers on
precision-recall area under the curve (PR-AUC), while RF             the held-out testing dataset using a 0.5 decision threshold. In
achieves best precision and ties for Receiver Operating Char-        production, this threshold can be adjusted to meet specific
acteristic Area Under Curve (ROC-AUC). We select GB as               operational requirements, such as increasing precision at the



4888   35th USENIX Security Symposium                                                                                USENIX Association
cost of recall. The GB subdomain-leasing classifier achieves        can opt to only submit the apex to BlockMeNot. Based on
precision of 0.914, recall of 0.928, and an F1 score of 0.919.      the apex, BlockMeNot may still recommend subdomain or
The RF URL-leasing classifier achieves precision of 0.959,          URL blocking, which the user can apply without revealing
recall of 0.867, and an F1 score of 0.905.                          the specific malicious resource.
Feature importance. We analyze feature importance in the               In addition to the blocking decision, BlockMeNot outputs
selected models using Decrease in Performance Importance            additional information about the apex to justify the recommen-
(DPI). This metric is model-agnostic and captures the percent-      dation, e.g., whether the apex is alive or dead and whether it
age drop in accuracy when a feature is excluded. The DPI            hosts a private URL shortener. Among this additional informa-
results are shown in the rightmost column of Tables 4 and 5.        tion, BlockMeNot includes the reputation of the apex using
The larger the percentage, the more the feature matters. For        three lists: Chrome User Experience Report (CrUX) [33],
the subdomain-leasing classifier, the use of popular keywords       Tranco [88], and Cloudflare Radar top 1M [21]. If the recom-
in subdomains, the subdomain prefixes, and the ratio of ASNs        mended decision is apex blocking, but the apex is in the top
hosting servers are the most important features. For the URL-       100K of any of these lists, then a warning is output stating that
leasing classifier, the ratio of landing apexes after redirection   even if the apex does not lease, blocking it may still generate
over all URLs and the average URL edit distance matter most.        significant collateral damage due to its popularity.


                                                                    6     Real-World Evaluation
5   Blocking Selector
                                                                    This section evaluates BlockMeNot. We present our evalua-
The Blocking Selector determines the final blocking recom-          tion datasets in Section 6.1, present BlockMeNot’s blocking
mendation. If the pipeline early-exits (i.e., the subdomain-        recommendations in Section 6.2, examine collateral damage
leasing and URL-leasing classifiers are not run), then the          and evasion cases in Section 6.3, and evaluate BlockMeNot’s
blocking recommendation depends on the module that early-           performance in Section 6.4.
exited. If the input’s apex was cached, then the cached block-
ing decision is output. If the enumerator did not extract
enough subdomains or URLs, apex blocking is recommended             6.1     Evaluation Datasets
because it is unlikely that the apex leases subdomains or           To evaluate BlockMeNot, we collected URLs and domains
URLs. If the liveness checker determined that the apex was          published in six blocklists and two threat exchanges over
dead, apex blocking is recommended, in case some uniden-            one month starting on December 13, 2025. Our evaluation
tified subdomain exists and is alive. Finally, if the Private       window starts after the model training window, which finished
URL Shortener Fingerprinter identified that the input runs a        on December 12, ensuring no temporal bias. The evaluation
branded URL shortener, apex blocking is recommended be-             datasets are summarized in Table 2.
cause branded shorteners are private and cannot be externally
                                                                    Blocklists. Of the six blocklists. three provide URLs (Phish-
abused.
                                                                    Tank [82], OpenPhish [64], URLHaus [1]) and another
    If the pipeline reaches the two ML classifiers, the block-
                                                                    three domains (CertPL [69], Malware World [68], UT Capi-
ing recommendation takes into account the output of both
                                                                    tole [90]). The blocklists focus on malware (MalwareWorld,
classifers. If the apex leases URLs, then URL blocking is rec-
                                                                    URLHaus, UT Capitole3 ), phishing (PhishTank, OpenPhish),
ommended. If it does not lease URLs, but leases subdomains,
                                                                    or dangerous websites targeting a specific country (CertPL).
subdomain blocking is recommended. For apexes that do not
                                                                    MalwareWorld was not available December 13–28, so our
lease URLs or subdomains, apex blocking is recommended.
                                                                    collection started on December 29. MalwareWorld aggregates
    It is important to note BlockMeNot may recommend a finer        over a hundred other blocklists, thus its volume (1.6M do-
blocking that the input type. For example, if the input is a        mains) is an order of magnitude larger than the other sources.
domain, BlockMeNot may still recommend URL blocking if              We exclude URLs containing IP addresses.
it identifies that the input’s apex leases URLs. This is done
to send a clear signal to the user about the collateral damage      Threat exchanges. We also collect entries from two threat
expected from blocking the provided input. For example, if          exchanges: the Anti-Phishing Working Group (APWG)
the input to BlockMeNot is github.com, BlockMeNot will              eCrime Exchange (eCX) and the AlienVault Open Threat
determine that this apex leases URLs and recommend URL              Exchange (OTX). In eCX, vetted contributors submit records
blocking. This lets the user know that it should not be blocking    of cybercrime-related activities accessible to all exchange
the input apex. Rather, it should block the particular resource     members. We were provided research access to the phish
under GitHub that is considered malicious, or not to block          endpoint that provides phishing URLs. In OTX, registered
at all if the specific malicious resource is unknown. This          users submit pulses with indicators of compromise (IoCs) and
behavior is also privacy-sensitive. If a user wants to know if          3While UT Capitole classifies URLs into many categories, we focus on

a specific URL containing a resource should be blocked, it          the largest malware category.




USENIX Association                                                                        35th USENIX Security Symposium              4889
                       All                    Apex Blocking                   Subdomain Blocking                URL Blocking
 Blocklist      Entries Apexes               Entries        Apexes              Entries       Apexes            Entries     Apexes
 OTX*            81,688    14,953     68,219 (83.5%)   14,291 (95.6%)     10,725 (13.1%)    476 (3.2%)      2,744 (3.4%)   186 (1.2%)
 eCX             79,579    19,164     58,926 (74.0%)   18,640 (97.3%)     19,722 (24.8%)    409 (2.1%)        931 (1.2%)   115 (0.6%)
 PhishTank       56,145     8,351     15,886 (28.3%)    7,588 (90.9%)     18,244 (32.5%)    501 (6.0%)    22,015 (39.2%)   262 (3.1%)
 UT Capitole     33,280    24,683     29,661 (89.1%)   24,298 (98.4%)      3,530 (10.6%)    362 (1.5%)         89 (0.3%)    23 (0.1%)
 OpenPhish       30,194     7,985     18,426 (61.0%)    7,596 (95.1%)     10,544 (34.9%)    317 (4.0%)      1,224 (4.1%)    72 (0.9%)
 CertPL          18,699    14,702     18,417 (98.5%)   14,594 (99.3%)         277 (1.5%)    105 (0.7%)          5 (0.0%)     3 (0.0%)
 Mal.World*      11,497     7,575     10,300 (89.6%)    7,525 (99.3%)      1,179 (10.3%)     40 (0.5%)         18 (0.2%)    10 (0.1%)
 URLHaus          7,056       956      3,659 (51.9%)      838 (87.7%)      1,067 (15.1%)    99 (10.4%)     2,330 (33.0%)    19 (2.0%)
 Total          225,355    75,557   147,026 (65.2%)    73,581 (97.4%)     51,676 (22.9%)   1,433 (1.9%)   26,653 (11.8%)   543 (0.7%)

Table 9: Blocking recommendations output by BlockMeNot for blocklist and threat exchange entries published between Dec 13,
2025–Jan 13, 2026. MalwareWorld and OTX entries are a sample of all entries in the month.


metadata (e.g., date, title). We collect pulses using the OTX           a subdomain blocking recommendation, and 543 (0.7%) a
API following the approach by Allegretta et al. [4], i.e., first        URL blocking recommendation. While only 2.6% apexes
list the top 2,000 contributing users and then collect all pulses       lease subdomains or URLs, those apexes host 34.7% of the
they submitted over the month. We extract URLs and domains              analyzed malicious URLs and domains.
from the collected pulses using iocsearcher [52].                          The higher presence of entries in subdomain-leasing ser-
DNS resolutions. A popular free DNS service provided us                 vices (22.9%) compared to URL-leasing services (11.8%)
data on the number of DNS resolutions for all subdomains                may be due to those services offering higher flexibility to at-
of 1,300 URL-leasing and subdomain-leasing apexes in our                tackers. For example, dynamic DNS providers allow attackers
one-month dataset. For privacy reasons, the data does not               to redirect subdomains to the their own servers where they can
include source IP addresses nor any other client identifiers. In        install any needed software and content. Still, 11.8% entries
detail, the dataset covers 672M DNS A and AAAA queries for              belong to URL-leasing services, illustrating the importance of
16.9M subdomains of the 1,300 apexes. The dataset covers a              distinguishing URL-leasing from subdomain-leasing apexes,
sample of 5% of all queries received by the DNS service over            so that the former can be applied URL blocking, avoiding the
four days (Tuesday to Saturday) in January 2026, i.e., total            collateral damage from coarser blockings.
queries for a domain over those four days may be 20 times                  Three sources have an above-average ratio of entries in
larger. We use this dataset to rank apexes by popularity and            URL-leasing and subdomain-leasing services: PhishTank
to provide a lower bound on the impact of collateral damage.            (71.7%), URLHaus (48.1%), and OpenPhish (39.0%). Both
                                                                        PhishTank and OpenPhish focus on phishing, indicating that
                                                                        phishers abuse leasing services significantly more than other
6.2      Blocking Recommendations                                       attackers. The high prevalence of leasers in phishing sources
We run BlockMeNot over all entries collected from six                   means that if a user applied apex blocking to all their en-
sources (CertPL, eCX, OpenPhish, PhishTank, URLHaus, UT                 tries, the collateral damage would be devastating. In con-
Capitole). Due to the large volume of Malware World and                 trast, malware-focused blocklists exhibit a below-average ra-
OTX, we run BlockMeNot over the entries from 500 randomly               tio: CertPL (1.5%), Malware World (10.4%), and UT Capitole
selected apexes each day. Overall, we run BlockMeNot on                 (10.9%). The difference may be partly due to phishers needing
225,355 entries belonging to 75,557 apexes.                             webpage hosting, offered by many services, while malware
                                                                        authors favor attacker-controlled hosting.
   Table 9 summarizes the blocking granularity recommenda-
tions. Of the 225,355 entries, 147,026 (65.2%) received an              New leasers. Over the analyzed month, BlockMeNot iden-
apex blocking recommendation (i.e., belong to apexes that do            tified 1,976 leasing apexes: 1,433 subdomain-leasing, 517
not lease URLs or subdomains), 51,676 (22.9%) a subdomain               URL-leasing, and 26 that lease both. Of those 1,976 leasers,
blocking recommendation (i.e., belong to subdomain-leasing              805 (40.7%) were in our GT, while the remaining 1,171
apexes), and 26,653 (11.8%) a URL blocking recommenda-                  (59.3%) were previously unknown. Out of the 1,171 new
tion (i.e., belong to URL-leasing apexes). Thus, over one third         leasers, 258 (22%) have a Tranco ranking below 100,000. We
(34.7%) of the malicious URLs and domains examined belong               manually examine half of those confirming that 87% of URL-
to URL-leasing or subdomain-leasing services, highlighting              leasers and 79% of the subdomain leasers are TPs, with the
their prevalent abuse by attackers.                                     rest being potential FPs. FNs are harder to identify, although
   At the apex level, of the 75,557 apexes, 73,581 (97.4%)              we observe one affecting a popular ad exchange. We discuss
received an apex blocking recommendation, 1,433 (1.9%)                  the impact of FPs and FNs in Section 7.



4890     35th USENIX Security Symposium                                                                          USENIX Association
                                                                       #    Apex                       SL     UL     Entries      Queries
                                                                       1    mdbgo.io                    ✓      ✗      76 (7)          164
                                                                       2    sviluppo.host               ✓      ✗      63 (7)          204
                                                                       3    netsons.org                 ✓      ✗      62 (7)        1,202
                                                                       4    iceiy.com                   ✓      ✗      53 (7)          209
                                                                       5    mocha.app                   ✓      ✗      48 (7)          163
                                                                       6    appwrite.network            ✓      ✗      47 (7)          465
                                                                       7    gitbook.io                  ✓      ✗     552 (6)       12,601
                                                                       8    ghost.io                    ✓      ✗     160 (6)       73,820
                                                                       9    eu.cc                       ✓      ✗     141 (6)        2,793
                                                                      10    created.app                 ✓      ✗      67 (6)          247
Figure 2: New apexes observed each day and the subset of              11    wasmer.app                  ✓      ✗      48 (6)          581
those identified as new subdomain-leasing and URL-leasing             12    nazwa.pl                    ✓      ✗      46 (6)        8,037
apexes (logarithmic scale).                                           13    wuaze.com                   ✓      ✗      30 (6)        1,871
                                                                      14    edgeone.app                 ✓      ✗      28 (6)        4,210
                                                                      15    myclickfunnels.com          ✓      ✗      27 (6)        1,564
   Figure 2 shows the new leasers identified each day. After          16    kesug.com                   ✓      ✗      20 (6)          869
the first few days, the number of new leasers identified daily        17    page.gd                     ✓      ✗      18 (6)          258
stabilizes between 1 and 10. Even after three weeks, Block-           18    1wp.site                    ✓      ✗      18 (6)          102
MeNot still discovers new leasers every day. The continuous           19    ispot.cc                    ✓      ✗      13 (6)          866
identification of new leasers justifies the need for our ML           20    mybluehostin.me             ✓      ✗      13 (6)          900
classifiers, since a static list could hardly keep pace.
   Table 10 details the top 20 newly identified leasers ranked      Table 10: Top 20 newly identified subdomain-leasing (SL)
by number of sources listing entries for those apexes. The          and URL-leasing (UL) apexes ranked by number of sources
ranking is dominated by phishing entries since those appear in      listing them (in parenthesis), and the number of queries for
most sources. All 20 apexes belong to subdomain leasers. Of         the apex in the DNS dataset.
those, 13 are web hosting providers (e.g., sviluppo.host,
nazwa.pl) with several offering free hosting (e.g., netson                                             Listing Granularity
                                                                     Apex Type                 URL            Subdomain               Apex
s.org, iceiy.com). Another 6 are website builders that
allow quickly developing and deploying websites sometimes            URL-leasing      28,871 ( 6.1%)       4,632 ( 1.0%)         350 ( 0.1%)
                                                                     Sub.-leasing    58,318 ( 12.3%)     68,233 ( 14.4%)         849 ( 0.2%)
without using any code (e.g., mocha.app, created.app).               Private        142,428 ( 30.0%)     91,654 ( 19.3%)     79,089 ( 16.7%)
The final one is a ccTLD (eu.cc) that was not in our GT
because it was added to the PSL recently. If we instead focus       Table 11: Split of entries by apex type and listing granular-
on the malware-focused blocklists and the more general OTX,         ity. The diagonal (green) captures the most accurate listings.
many other leasers beyond web hosting and builders appear           Below the diagonal (blue) are potential evasion cases. Above
such as QR code creation services that lease URLs (e.g., q-r        the diagonal (red) are potential collateral damage cases.
.to, scanned.page), application monitoring software (se
ntry.io), network tunneling (ply.gg), and email marketing
(e.g., fdske.com, umeng.com). All the above appear in at               Below the diagonal are potential evasion cases. There are
least two sources, but unfortunately it is not easy to understand   two main reasons for these. First, if the apex is controlled
how they are abused due to the lack of context in the listings.     by the attacker (i.e., private) but the blocklist only lists spe-
                                                                    cific subdomains, then the attacker can bypass the blocking
6.3    Collateral Damage & Evasion                                  by changing the malicious content to a separate subdomain.
                                                                    This case affects 19.3% of entries. For example, UT Capitole
Next, we identify potential cases of collateral damage and          lists vm05.transportrrj.com, but the apex is attacker-
evasion among the blocklist and threat exchange entries. For        controlled with 11 detections in VT, thus the attacker can
this, we classify each entry into three listing granularities:      move the malicious content to another subdomain. Second,
URL, subdomain, and apex. Table 11 shows the split of en-           when entries are URLs, if the apex is controlled by the at-
tries by their listing granularity and apex type according to       tacker (30.0% of entries) or belongs to a subdomain-leasing
BlockMeNot. The table captures 474,424 entries (instead of          service (12.3%), then blocking specific URLs allows for easy
225,355 in Table 9) because it includes all entries for Mal-        evasion. While URLs identify malicious resources at the
wareWorld and OTX on the 75,557 apexes in our one-month             finest granularity, they do not help block executors decide
evaluation. The diagonal in the table captures entries that are     whether the blocking should happen at a coarser granular-
listed in what BlockMeNot believes is the best granularity.         ity. For example, given the following URL in URLHaus
These correspond to 37.2% of all entries.                           https://hotelembuguacu.blob.core.windows.net



USENIX Association                                                                      35th USENIX Security Symposium                 4891
/data/<UUID>.pdf (<UUID> is a macro that replaces a                             Module                 Invocations     Avg. Time/Entry
random identifier for safety), a user of the blocklist may de-
cide to only block that resource. But, BlockMeNot determines                    Apex Extractor      7,269 (100.0%)            0.0086 ms
that windows.net leases subdomains and thus recommends                          Cache Resolver      7,269 (100.0%)            0.3402 ms
subdomain blocking. In detail, blob.core.windows.net                            Reputation           3,775 (51.9%)       14,520.8912 ms
is used by the Azure Blob Storage service [56]. All content                     Enumerator           2,439 (33.5%)       40,800.1071 ms
under hotelembuguacu.blob.core.windows.net belongs                              Liveness Checker     2,439 (33.5%)          148.9760 ms
to the same Azure user. Blocking only the listed resources                      Fingerprinting         759 (10.4%)        1,176.9158 ms
enables evasion by changing the malicious content to another                    Classifiers            759 (10.4%)        2,285.5618 ms
URL on the same subdomain. In fact, URLHaus lists two                           Blocking Selector   7,269 (100.0%)            0.0065 ms
URLs matching the above pattern with different UUIDs.
                                                                            Table 12: Number of invocations and average time to process
   Above the diagonal are collateral damage cases, which are                an entry for each module, measured over 7,269 entries.
rare (1.3% of entries) and only affect domain listings (i.e.,
URL blocklists and eCX are not affected), but can be highly
impactful. One case is that a listed subdomain belongs to                   6.4     Performance Evaluation
a URL-leasing service (1.2% of entries). For example, UT
Capitole lists file-eu-par-4.gofile.io, which belongs                       We evaluate BlockMeNot’s performance using 7,269 entries
to the GoFile cloud storage service. Blocking that subdomain,               collected from all sources on January 19, 2026. BlockMeNot
prevents file distribution from GoFile’s Paris node. The DNS                runs on a server with an AMD Ryzen 9 9900X CPU and
dataset shows 16.5K queries to gofile.io over four days, with               64 GB of RAM. The initial cache is the one output by the
3.6K coming from France, highlighting the potential impact                  one-month evaluation. Overall, BlockMeNot processed 166.4
on users. In the other two cases, an apex is listed that belongs            entries per hour, completing the evaluation in 43.7 hours.
to a subdomain-leasing (0.2% entries) or URL-leasing (0.1%                     Table 12 details the number of invocations and the average
entries) service. Most of these cases are due to MalwareWorld               time to process an entry for each module. All 7,269 entries
(55.3%) and OTX (44.0%), with UT Capitole having 0.7%                       are processed by the Apex Extractor and Cache Resolver,
and CertPL none. MalwareWorld aggregates many blocklists                    but only 3,775 apexes reach the Reputation module, i.e., the
and OTX receives contributions from any registered user. In                 cache eliminates the need for further processing of 48.1%
both cases, highly popular apexes can creep into their list-                entries. The Reputation module requires 14.5 seconds per
ings (e.g., github.com, google.com). Aware of the issue,                    entry due to VT’s rate limiting. It accounts for 35% of total
both services uses whitelists to alert their users of domains               execution time. Domains flagged as malicious by fewer than
that should be ignored4 . But, those whitelists are incomplete.             8 security vendors proceed to enumeration. The Enumerator
For example, mooo.com, which belongs to the FreeDNS dy-                     is the most expensive module, requiring 40.8 seconds per en-
namic DNS provider [6], is not whitelisted by MalwareWorld,                 try and accounting for 63% of the total execution time, due
even if there was a famous incident in 2011 where the US                    to querying multiple external sources with API rate limits.
Goverment blocked this apex, creating collateral damage to                  For the interested reader, Appendix A evaluates the contribu-
84K subdomains [27]. Similarly, OTX’s whitelist does not                    tion of the different enumeration sources, showing that some
include giize.com and 3utilities.com, both belonging to                     sources could be removed to improve efficiency. The Liveness
dynamic DNS providers. These three apexes are popular with                  Checker removes an additional 1,680 apexes that are dead or
mooo.com having 97.4K queries in the DNS dataset, followed                  did not have enough subdomains and URLs to run the clas-
by giize.com (12.3K), and 3utilities.com (5.8K).                            sifiers. The ML classifiers only process 759 apexes, 10.4%
                                                                            of the initial entries, requiring only 2.3 seconds to extract
   The results show that domain blocklists and threat ex-                   all the features and classify and apex. We discuss potential
changes can be occasionally impacted by collateral damage.                  performance improvements in Section 7.
Most of these cases affect blocklist aggregators (Malware-
World) and threat exchanges (OTX), with very few cases
affecting centrally-managed domain blocklists (CertPL, UT                   7     Discussion
Capitole) likely because blocklist managers are vetting entries.
In contrast, URL blocklists do not have collateral damage as                This section discusses implications of our results, limitations,
they list entries at the finest granularity, but their entries can          and avenues for future work.
be trivially evaded and they do not offer assistance in how to              Implications of our results. Our one-month evaluation shows
make the blocking coarser.                                                  that only 37.2% of blocklist and threat exchanges entries are
                                                                            listed at the granularity that minimizes collateral damage and
                                                                            evasion opportunities. Collateral damage is rare (1.3% en-
   4 MalwareWorld seems to use Majestic [51] although this is not stated.   tries), as it does not affect URL listings and rarely affects



4892    35th USENIX Security Symposium                                                                               USENIX Association
well-managed centralized domain blocklists (i.e., CertPL, UT         mains. For compromised domains, it is hard to determine the
Capitole). However, even a single case can be devastating            degree of control the attacker has achieved (e.g., injecting
when it affects a popular service. Over 99% of the collat-           resources or creating arbitrary DNS entries). Thus, it is safer
eral damage instances identified affect a blocklist aggregator       to entirely block the compromised apex temporarily, while
(MalwareWorld) and a threat exchange (OTX), reflecting the           the domain owner is notified and the domain is cleaned. In
heterogeneous quality of the entries they aggregate. While           future work, we plan to explore how to integrate methods to
those sources try to identify errors using whitelists, those         detect compromised domains [53, 79].
are incomplete, opening the door to painful overblocking.            Final blocking decision. In some occasions, the block execu-
BlockMeNot can assist the managers of such services, and             tor may decide to override the blocking granularity suggested
their users, to identify problematic entries that should not be      by BlockMeNot. For example, even if BlockMeNot identifies
blocked. In contrast, 61.6% of the entries are at such fine          a leaser, the block executor may determine that the abuse of
granularity that evasion is simple. The bulk of these cases          the service is so prevalent that it deserves coarser apex block-
are URLs in subdomain-leasing and private apexes (42.3%              ing. This happened in the takedown of the Nitol botnet with
entries). If the user simply blocks the listed URLs, evasion         Microsoft being granted control over the 3322.org dynamic
is trivial. Unfortunately, no assistance is provided for con-        DNS apex because it was widely abused [42].
sumers of URL blocklists to determine the impact of blocking
at coarser granularities. If the user decides to broaden the
blocking (e.g., because it can only block on the DNS infras-         8   Related Work
tructure or the network), it runs the risk of blocking a leaser,
thus introducing collateral damage. BlockMeNot can assist
blocklist consumers with identifying URLs in leasers.                Abuse of public services. Previous works identify domains
                                                                     that lease resources to their users. De Silva et al. [79] pro-
Limitations. BlockMeNot has limited throughput due to the            posed a classifier that uses data from the VT URL feed to
slow enumeration process. Despite using caching and early-           jointly identify URL-leasing and subdomain-leasing apexes,
exit conditions, the 166 entries/hour throughput prevented us        which they called public apexes. Our work differs in differ-
from evaluating all entries in MalwareWorld and OTX. To              entiating subdomain-leasers from URL leasers, which is fun-
address the Enumerator bottleneck, we could parallelize it,          damental for accurate blocking granularity selection, and in
acquire commercial licenses with higher API query rates, and         using dataset-independent features. Also related is the URL
remove unnecessary sources. Appendix A details the contribu-         shortener classifier by Odgerel et al. [61]. Our URL-leasing
tion of each enumeration source, identifying those that could        classifier identifies not only URL shorteners but a large vari-
be removed. Another limitation is that when recommending             ety of other URL-leasing services (e.g., web hosting, QR code
URL blocking, our approach does not specify the set of re-           generators), Also related are previous works that quantify the
sources to block, i.e., it determines that github.com should         extent of malware abuse of benign Internet services [3, 96].
be blocked at the URL level, but not how to block specific           However, those works do not identify leasers.
users or repositories. Addressing this issue is an interesting
                                                                     Blocklists. Prior work has extensively studied the compo-
problem, which may require analyzing the domain-specific
                                                                     sition, coverage, and effectiveness of blocklists [29, 43, 47,
URL structure.
                                                                     63, 67, 74, 80, 93, 100]. Some works analyze a variety of as-
   Although both classifiers achieve F1 scores over 0.9, they        pects of domain and URL blocklists such as the inclusion of
are not perfect, suffering from false positives (FPs) and false      benign domains, differences between free and commercial
negatives (FNs). Missing leasers (FNs) may cause Block-              blocklists, the information provided about the listings, and
MeNot to recommend apex blocking, potentially introduc-              coverage limitations [29, 43, 63, 67, 93]. Other works evaluate
ing collateral damage. However, manual identification does           the effectiveness of blocklists against specific threats such as
not scale and also misses leasers, as demonstrated by fre-           phishing [62, 63]. Our work complements those by analyzing
quently reported cases [12, 27, 41, 42, 55, 73]. Falsely identify-   a previously overlooked aspect, how to automatically select
ing leasers (FPs) may enable evasion. However, over 61% of           the domain and URL blocking granularity. Other works ex-
entries already allow easy evasion. Furthermore, given that          amined IP address blocklists [47, 74, 80, 100]. The problem
only 2.6% apexes are classified as leasers, analysts may be          of selecting the right blocking granularity also applies to IP
able to manually validate those. Finally, in future work we          addresses, but the blocking granularities are very different
will explore the temporal component: how our models de-              (e.g., IP subnets, ASNs), so our approach does not apply.
grade over time, when they should be retrained, and what is
                                                                     Threat intelligence sharing. A related line of work has in-
the optimal caching policy.
                                                                     vestigated the sharing of indicators of compromise (IoCs)
Compromised domains. Our approach suggests apex block-               such as domains, IP addresses, and file hashes through pub-
ing for any apex believed to be controlled by the attacker,          lic feeds [92], high-cost commercial feeds [16], and threat
which includes both attacker-registered and compromised do-          exchanges [17, 38]. Those works conclude that threat intel-



USENIX Association                                                                      35th USENIX Security Symposium         4893
ligence sharing helps because different feeds (both free and      Ethical Considerations
commercial) have limited overlap, which points to each feed
only covering a limited fraction of the entire threat ecosys-     The main stakeholders affected by our research are data sub-
tem. In our work, we also observe the blocklist and threat        jects, data owners, and Internet users.
exchanges used for evaluation to be complementary.                Data subjects. The only user data we collected are DNS
Malicious domain and URL detection. Also related are              queries to selected apexes provided by a large DNS provider.
works proposing detectors to identify malicious domains [7,       This dataset contains subdomains queried and the country
13,25,44] and URLs [77,85] and those that evaluate them [20].     from which queries originate, but it does not contain source
Such detectors can be used to populate the blocklists and         IP addresses, any other user identifiers, or the IP addreses
threat exchanges that we use to evaluate our approach. Fur-       returned by the queries. Thus, we cannot link the queries to
thermore, some of the features used by our classifiers are        specific users. We only use the data to obtain query volumes
inspired in malicious domain detection works [18, 49, 79].        per apexes and aggregated country distributions.
                                                                  Data owners. We collect data from many services including
                                                                  blocklists, threat exchanges, VirusTotal, URLScan, and Cer-
9   Conclusion                                                    tificate Transparency. Our data collection respected the terms
                                                                  of those services. We will not redistribute the collected data
This paper investigated the underexplored challenge of select-    (e.g., URL entries, VT reports) but only aggregated data such
ing the appropriate granularity for domain and URL blocking.      as the features computed for the different apexes. We detail
We developed an automated approach that balances the risks        the specific time frame used from each source. Interested re-
of collateral damage and evasion by dynamically choosing          searchers can download or request access to the data from the
between blocking at the URL, subdomain and apex level. By         services directly. Some of the data owners (e.g., blocklists,
designing and validating machine-learning classifiers capable     threat exchanges) are among the potential users that would
of identifying apexes that lease URLs and subdomains, we          benefit from our approach.
demonstrated that fine-grained decisions can be made accu-        Internet users. Our research is justified in the need to identify
rately and at scale. Our large-scale evaluation across multiple   the right domain and URL blocking granularity in order to
blocklists and threat-intelligence sources highlights that a      minimize collateral damage and evasion. Minimizing those
substantial fraction of current blocking practices either cause   two factors offers benefits to the general Internet user popula-
unnecessary disruption or remain trivially bypassable.            tion since they may be affected by blocking. While domain
   Our tool BlockMeNot, provides a practical solution for         and URL blocking are fundamental to protect against mali-
assessing blocking decisions prior to enforcement. Our re-        cious content in the Internet, they can also be used for uneth-
sults underscore the need for mechanisms to support block         ical applications such as censorship. Our research does not
requesters, executors, and blocklist maintainers in making        enable new types of blocking or censorship, but it rather al-
informed blocking granularity choices. Overall, this study        lows examining blocking impact so that block requesters and
establishes a foundation for more precise and accountable         executers can make informed decisions. A potential negative
content-blocking practices on today’s web.                        impact of BlockMeNot would be errors where BlockMeNot
                                                                  recommends apex blocking for undetected leasers, potentially
                                                                  introducing collateral damage. Our tool design aims to min-
Acknowledgments                                                   imize such errors. Furthermore, we argue that users are not
                                                                  worse with BlockMeNot than without it, as currently they lack
                                                                  strong mechanisms to identify leasers. This is a key reason be-
We thank the maintainers of the services used for mak-
                                                                  hind previously reported overblocking cases that introduced
ing their data public or providing the academic authors
                                                                  significant collateral damage.
with research access. We thank Quad9 for sharing DNS
resolution data that supported this research. Commercial
services were only accessed by the industry authors and           Open Science
research access was only used by the academic authors.
This work was partially funded by the Spanish Govern-             To enable reproducibility of our research, we have released our
ment MCIN/AEI/10.13039/501100011033/ through grants               artifacts [11]. The release includes the code of BlockMeNot,
PID2022-142290OB-I00 (ESPADA), CEX2024-001471-M,                  the blocking recommendations for the evaluated apexes, com-
and RED2024-154240-T (EMACS). Partial support was also            puted feature vectors, a subset of our ground truth dataset,
provided by the Regional Government of Madrid through             and instructions for how reseachers can request access to the
grant 2025-T1/COM-36349. The above grants are co-funded           full ground truth under a non-commercial, non-redistribution,
by European Union ESF, EIE, FEDER, and NextGeneration             license. As detailed in the Ethical Considerations we cannot
funds.                                                            redistribute the data obtained from data owners such as the VT



4894   35th USENIX Security Symposium                                                                       USENIX Association
URL feed, the eCX and OTX exchanges, and the blocklists.         [12] Tim Behnke. Blocking the entire domain s3-eu-central-
But, we can release the domains extracted from Certificate            1.ionoscloud.com (81.173.115.248), 2024. https:
Transparency logs, which are already public. In the paper, we         //forums.malwarebytes.com/topic/307585-blo
provide the specific collection dates from each source so that        cking-the-entire-domain-s3-eu-central-1io
interested researchers can download the data or request access        noscloudcom-81173115248/.
from the original data sources.
                                                                 [13] Leyla Bilge, Sevil Sen, Davide Balzarotti, Engin Kirda,
                                                                      and Christopher Kruegel. Exposure: A passive DNS
References                                                            analysis service to detect and report malicious domains.
                                                                      ACM Transactions on Information and System Security,
  [1] abuse.ch. URLhaus - Sharing malicious URLs that                 16(4), 2014.
      are being used for malware distribution, 2026. https:
                                                                 [14] Bitly. Bitly - Shorten, Share, and Grow Your Links.
      //urlhaus.abuse.ch/api/.
                                                                      https://bitly.com/, 2026.
  [2] AlienVault. Open Threat Exchange (OTX). https:             [15] Stéphane Bortzmeyer and Shumon Huque. RFC 8020:
      //otx.alienvault.com/browse/global/pulses,                      NXDOMAIN: There Really Is Nothing Underneath,
      2026.                                                           2016.
  [3] Mauro Allegretta, Marco Gramaglia, Giuseppe Sira-          [16] Xander Bouwman, Harm Griffioen, Jelle Egbers, Chris-
      cusano, Roberto Gonzalez, and Juan Caballero. Web               tian Doerr, Bram Klievink, and Michel Van Eeten. A
      of Shadows: Investigating Malware Abuse of Internet             Different Cup of TI? The Added Value of Commercial
      Services. Computers & Security, 149(C), 2025.                   Threat Intelligence. In USENIX Security Symposium
                                                                      (USENIX Security), 2020.
  [4] Mauro Allegretta, Giuseppe Siracusano, Roberto Gon-
      zalez, and Marco Gramaglia. Are crowd-sourced CTI          [17] Xander Bouwman, Victor Le Pochat, Pawel Foremski,
      datasets ready for supporting anti-cybercrime intelli-          Tom Van Goethem, Carlos H. Ganan, Giovane C. M.
      gence? Computer Networks, 234, 2023.                            Moura, Samaneh Tajalizadehkhoob, Wouter Joosen,
                                                                      and Michel van Eeten. Helping Hands: Measuring the
  [5] Eihal Alowaisheq, Peng Wang, Sumayah Alrwais, Xi-               Impact of a Large Threat Intelligence Sharing Com-
      aojing Liao, XiaoFeng Wang, Tasneem Alowaisheq,                 munity. In USENIX Security Symposium (USENIX
      Xianghang Mi, Siyuan Tang1, and Baojun Liu. Crack-              Security), 2022.
      ing the Wall of Confinement: Understanding and An-
      alyzing Malicious Domain Take-downs. In Network            [18] Frank Cangialosi, Taejoong Chung, David Choffnes,
      and Distributed System Security Symposium (NDSS),               Dave Levin, Bruce M. Maggs, Alan Mislove, and
      2019.                                                           Christo Wilson. Measurement and Analysis of Pri-
                                                                      vate Key Sharing in the HTTPS Ecosystem. In ACM
  [6] Joshua Anderson. FreeDNS - Free DNS hosting, 2026.              Conference on Computer and Communications Secu-
      https://freedns.afraid.org/.                                    rity (CCS), 2016.
                                                                 [19] Alejandro Celaya. shlinkio/shlink: The definitive self-
  [7] Manos Antonakakis, Roberto Perdisci, David Dagon,
                                                                      hosted URL shortener. https://github.com/shlin
      Wenke Lee, and Nick Feamster. Building a dynamic
                                                                      kio/shlink, 2026.
      reputation system for DNS. In USENIX Security Sym-
      posium (USENIX Security), 2010.                            [20] Euijin Choo, Mohamed Nabeel, Doowon Kim, Ravindu
                                                                      De Silva, Ting Yu, and Issa Khalil. A Large Scale Study
  [8] Appiculous UG. Short Menu - URL Shortener,                      and Classification of VirusTotal Reports on Phishing
      Branded Links, Analytics. https://shortmenu.                    and Malware URLs. ACM on Measurement and Anal-
      com/, 2026.                                                     ysis of Computing Systems, 7(3), 2023.
  [9] APWG. eCrime eXchange (eCX), 2025. https://ap              [21] Cloudflare Radar. Cloudflare Radar: Top 1 Million
      wg.org/ecx.                                                     Domains. https://developers.cloudflare.com/
                                                                      radar/investigate/domain-ranking-dataset
 [10] ArchivePH. Webpage archive, 2026. https://arch                  s/, 2026.
      ive.ph/.
                                                                 [22] Common Crawl. Common Crawl - Open Repository
 [11] Paper artifacts. https://zenodo.org/records/2                   of Web Crawl Data. https://commoncrawl.org/,
      0284621, 2026.                                                  2026.



USENIX Association                                                                35th USENIX Security Symposium        4895
[23] DealFuel. Targeter Pro - Link Shortener | Lifetime       [36] ICANN Security and Stability Advisory Committee
     Access. https://www.dealfuel.com/seller/ta                    (SSAC). SAC 127: DNS Blocking Revisited, 2025.
     rgeter-pro-lifetime-access/, 2026.                            https://itp.cdn.icann.org/en/files/securit
                                                                   y-and-stability-advisory-committee-ssac-r
[24] DealFuel. Zat.ink - URL Shortening Tool - Annual              eports/sac127-dns-blocking-revisited-16-0
     Access | DealFuel. https://www.dealfuel.com/s                 5-2025-en.pdf.
     eller/zat-ink-url-shortening-tool/, 2026.
                                                              [37] Short.cm Inc. URL Shortener - Free Link Shortener
[25] Fatih Deniz, Mohamed Nabeel, Ting Yu, and Issa
                                                                   with Custom Domains | Short.io. https://short.io
     Khalil. MANTIS: Detection of Zero-Day Malicious
                                                                   /, 2026.
     Domains Leveraging Low Reputed Hosting Infrastruc-
     ture. In IEEE Symposium on Security and Privacy          [38] Beomjin Jin, Eunsoo Kim, Hyunwoo Lee, Elisa
     (S&P), 2025.                                                  Bertino, Doowon Kim, and Hyoungshick Kim. Shar-
[26] Department of Homeland Security. Joint DHS-DOJ                ing Cyber Threat Intelligence: Does it Really Help? In
     "Operation Protect Our Children" Seizes Website Do-           Network and Distributed System Security Symposium
     mains Involved in Advertising and Distributing Child          (NDSS), 2024.
     Pornography, 2011. https://www.dhs.gov/archiv
                                                              [39] KOR Labs. Subdomain Providers: Collection of Sub-
     e/news/2011/02/15/joint-dhs-doj-operation
                                                                   domain Service Providers, 2023. https://github.c
    -protect-our-children-seizes-website-dom
                                                                   om/korlabsio/subdomain_providers.
     ains-involved.
[27] Ernesto Van dewar Sar. U.S. Government Shuts Down        [40] KOR Labs. URL Shortener: Collection of URL Short-
     84,000 Websites, ’By Mistake’, 2011. https://torr             ening Services, 2023. https://github.com/korla
     entfreak.com/u-s-government-shuts-down-8                      bsio/urlshortener.
     4000-websites-by-mistake-110216/.                        [41] David Kravets. Secret Service Seizes JotForm.com,
[28] Dub.co, Inc. Open-source link management infrastruc-          Nuking Millions of Online Forms, 2012. https://ww
     ture, 2026. https://github.com/dubinc/dub.                    w.wired.com/2012/02/jotform-domain-seizu
                                                                   re/.
[29] Álvaro Feal, Pelayo Vallina, Julian Gamba, Sergio
     Pastrana, Antonio Nappa, Oliver Hohlfeld, , Narseo       [42] Bryan Krebs. Microsoft Disrupts ’Nitol’ Botnet in
     Vallina-Rodriguez, and Juan Tapiador. Blocklist Babel:        Piracy Sweep, 2012. https://krebsonsecurity.
     On the Transparency and Dynamics of Open Source               com/2012/09/microsoft-disrupts-nitol-bot
     Blocklisting. IEEE Transactions on Network and Ser-           net-in-piracy-sweep/.
     vice Management, 18(2), 2021.
                                                              [43] Marc Kührer, Christian Rossow, and Thorsten Holz.
[30] Ian Foster. DNS Coffee. https://dns.coffee/,                  Paint it Black: Evaluating the Effectiveness of Mal-
     2026.                                                         ware Blacklists. In International Symposium on Recent
                                                                   Advances in Intrusion Detection (RAID), 2014.
[31] GigaThemes. Adlinkfly - monetized url shortener. ht
     tps://gigathemes.club/descarga/adlinkfly                 [44] Udesh Kumarasinghe, Mohamed Nabeel, and Charitha
    -monetized-url-shortener/, 2026.                               Elvitigala. Blocklist-Forecast: Proactive Domain
                                                                   Blocklisting by Identifying Malicious Hosting Infras-
[32] Google. Certificate Transparency, 2026. https://ce
                                                                   tructure. In International Symposium on Recent Ad-
     rtificate.transparency.dev/.
                                                                   vances in Intrusion Detection (RAID), 2024.
[33] Google. Chrome User Experience Report (CrUX).
     https://developer.chrome.com/docs/crux/,                 [45] John Kurowski. tldextract. https://pypi.org/pro
     2026.                                                         ject/tldextract/, 2025.

[34] Google. VirusTotal, 2026. https://virustotal.c           [46] Corben Leo. getallurls (gau). https://github.com
     om.                                                           /lc/gau, 2026.

[35] ICANN Security and Stability Advisory Committee          [47] Vector Guo Li, Matthew Dunn, Paul Pearce, Damon
     (SSAC). DNS Blocking: Benefits Versus Harms, 2011.            McCoy, Geoffrey M Voelker, and Stefan Savage. Read-
     https://itp.cdn.icann.org/en/files/securit                    ing the tea leaves: A comparative analysis of threat in-
     y-and-stability-advisory-committee-ssac-r                     telligence. In USENIX Security Symposium (USENIX
     eports/sac-050-en.pdf.                                        Security), 2019.



4896   35th USENIX Security Symposium                                                                USENIX Association
 [48] Linkvertise. Linkvertise | The Search Engine for exclu-        Symposium on Electronic Crime Research (eCrime),
      sive Content. https://linkvertise.com/, 2026.                  2025.
 [49] Daiping Liu, Zhou Li, Kun Du, Haining Wang, Baojun        [62] Adam Oest, Yeganeh Safaei, Adam Doupé, Gail-Joon
      Liu, and Haixin Duan. Don’t Let One Rotten Apple               Ahn, Brad Wardman, and Kevin Tyers. PhishFarm:
      Spoil the Whole Barrel: Towards Automated Detec-               A Scalable Framework for Measuring the Effective-
      tion of Shadowed Domains. In ACM Conference on                 ness of Evasion Techniques against Browser Phishing
      Computer and Communications Security (CCS), 2017.              Blacklists. In IEEE Symposium on Security and Pri-
                                                                     vacy (S&P), 2019.
 [50] Mingxuan Liu, Yiming Zhang, Xiang Li, Chaoyi Lu,
      Baojun Liu, Haixin Duan, and Xiaofeng Zheng. Un-          [63] Adam Oest, Yeganeh Safaei, Penghui Zhang, Brad
      derstanding the Implementation and Security Impli-             Wardman, Kevin Tyers, Yan Shoshitaishvili, and Adam
      cations of Protective DNS Services. In Network and             Doupé. PhishTime: Continuous Longitudinal Measure-
      Distributed System Security Symposium (NDSS), 2024.            ment of the Effectiveness of Anti-Phishing Blacklists.
                                                                     In USENIX Security Symposium (USENIX Security),
 [51] Majestic. Majestic Million. https://majestic.com               2020.
      /reports/majestic-million, 2026.
                                                                [64] OpenPhish. OpenPhish - Phishing Intelligence. https:
 [52] Malicia Lab. iocsearcher. https://github.com/m                 //openphish.com/, 2026.
      alicialab/iocsearcher, 2026.
                                                                [65] OWASP. OWASP Amass Project, 2025. https://gi
 [53] Sourena Maroofi, Maciej Korczyński, Cristian Hessel-          thub.com/owasp-amass/amass/.
      man, Benoit Ampeau, and Andrzej Duda. Comar: Clas-
      sification of Compromised versus Maliciously Regis-       [66] David Piscitello. The value of assessing collateral
      tered Domains. In European Symposium on Security               damage before requesting a domain seizure, January
      and Privacy (EuroS&P), 2020.                                   2012. https://www.icann.org/en/system/file
                                                                     s/files/seizure-collateral-assess-24jan13
 [54] Christian Martorella. theHarvester. https://github            -en.pdf.
      .com/laramies/theHarvester, 2026.
                                                                [67] Andreas Pitsillidis, Chris Kanich, Geoffrey M Voelker,
 [55] Andy Maxwell. Google Drive Blackout in Italy After             Kirill Levchenko, and Stefan Savage. Taster’s Choice:
      Another Major Anti-Piracy Blunder, 2024. https:                A Comparative Analysis of Spam Feeds. In Proceed-
      //torrentfreak.com/google-drive-blackou                        ings of the Internet Measurement Conference (IMC),
      t-in-italy-after-another-major-anti-pirac                      2012.
      y-blunder-241020/.
                                                                [68] Carlos Polop. MalwareWorld: A project based on +500
 [56] Microsoft. Azure blob storage | microsoft azure, 2025.         blacklists, 2026. https://www.malwareworld.com
      https://azure.microsoft.com/en-us/produc                       /textlists/suspiciousDomains.txt.
      ts/storage/blobs.
                                                                [69] CERT Polska. Warning List of Malicious Domains,
 [57] mmnemonic. Argus Managed Defence. https://pa                   2026. https://cert.pl/en/warning-list/.
      ssivedns.mnemonic.no/, 2026.
                                                                [70] Spamhaus Project. SpamHaus Intelligence API, 2026.
 [58] Mozilla. Public Suffix List, 2026. https://public              https://www.spamhaus.com/data-access/inte
      suffix.org/.                                                   lligence-api/.
 [59] Alexander Tobias Neumann, Johannes Barnickel, and         [71] projectdiscovery team. Subfinder: Fast Passive Subdo-
      Ulrike Meyer. Security and Privacy Implications of             main Enumeration Tool, 2026. https://github.c
      URL Shortening Services. In Workshop on Web 2.0                om/projectdiscovery/subfinder.
      Security and Privacy (W2SP), 2010.
                                                                [72] projectdiscovery team. URLFinder: Passive URL Dis-
 [60] Palin Ningthoujam. URL Toolbox: 90+ URL Shorten-               covery Tool, 2026. https://github.com/project
      ing Services, 2008. https://mashable.com/archi                 discovery/urlfinder.
      ve/url-shortening-services.
                                                                [73] Steve Ragan. Microsoft’s takedown of No-IP pushes
 [61] Zul Odgerel, Yevheniya Nosyk, Jan Bayer, Sourena               innocents into the crossfire, 2014. https://www.cs
      Maroofi, Louis Bedeschi, Andrzej Duda, and Maciej              oonline.com/article/547636/business-conti
      Korczynski. Short Path to Phishing: Identifying Mis-           nuity-microsofts-takedown-of-no-ip-pushe
      used URL Shortening Services in the Wild. In APWG              s-innocents-into-the-crossfire.html.



USENIX Association                                                              35th USENIX Security Symposium       4897
[74] Sivaramakrishnan Ramanathan, Jelena Mirkovic, and        [85] Ye Tian, Yanqiu Yu, Jianguo Sun, and Yanbin Wang.
     Minlan Yu. BLAG: Improving the Accuracy of Black-             From past to present: A survey of malicious URL detec-
     lists. In Network and Distributed System Security Sym-        tion techniques, datasets and code repositories. Com-
     posium (NDSS), 2020.                                          puter Science Review, 58, 2025.

[75] Rebrandly. Free link shortener for branded urls, ana-    [86] TinyURL LLC. https://tinyurl.com/, 2026.
     lytics & qr codes. https://www.rebrandly.com/,
     2026.                                                    [87] TomNomNom. waybackurls. https://github.com
                                                                   /tomnomnom/waybackurls, 2022.
[76] RevoltSecurities. Subdominator - Unleash the Power
                                                              [88] Tranco. Tranco: A Research-Oriented Top Sites Rank-
     of Subdomain Enumeration, 2026. https://github
                                                                   ing, 2026. https://tranco-list.eu/download_
     .com/RevoltSecurities/Subdominator.
                                                                   daily/9WNY2.
[77] Doyen Sahoo, Chenghao Liu, and Steven CH Hoi. Ma-        [89] Zisis Tsiatsikas, Georgios Karopoulos, and Georgios
     licious URL Detection using Machine Learning: A               Kambourakis. Measuring the Adoption of TLS En-
     Survey. arXiv preprint arXiv:1701.07179, 2017.                crypted Client Hello Extension and its Forebear in the
                                                                   Wild. In European Symposium on Research in Com-
[78] Silvia Sebastián, Raluca-Georgia Diugan, Juan Ca-
                                                                   puter Security (ESORICS), 2022.
     ballero, Iskander Sanchez-Rola, and Leyla Bilge. Do-
     main and Website Attribution beyond WHOIS. In            [90] Université Toulouse Capitole. URL Phishing Domain
     Annual Computer Security Applications Conference              List, 2025. https://dsi.ut-capitole.fr/black
     (ACSAC), 2023.                                                lists/download/phishing.tar.gz.

[79] Ravindu De Silva, Mohamed Nabeel, Charith Elvit-         [91] Université Toulouse Capitole. URL Shortener Domain
     igala, Issa Khalil, Ting Yu, and Chamath Keppi-               List, 2025. https://dsi.ut-capitole.fr/black
     tiyagama. Compromised or Attacker-Owned: A Large              lists/download/shortener.tar.gz.
     Scale Classification and Study of Hosting Domains
     of Malicious URLs. In USENIX Security Symposium          [92] Vector Guo Li and Matthew Dunn and Paul Pearce
     (USENIX Security), 2021.                                      and Damon McCoy and Geoffrey M. Voelker and Ste-
                                                                   fan Savage. Reading the Tea leaves: A Comparative
[80] Sushant Sinha, Michael Bailey, and Farnam Jahanian.           Analysis of Threat Intelligence. In USENIX Security
     Shades of Grey: On the effectiveness of reputation-           Symposium (USENIX Security), 2019.
     based "blacklists". In IEEE International Conference
     on Malicious and Unwanted Software (MALWARE),            [93] Thomas Vissers, Peter Janssen, Wouter Joosen, and
     2008.                                                         Lieven Desmet. Assessing the Effectiveness of Domain
                                                                   Blacklisting Against Malicious DNS Registrations. In
[81] Marco Squarcina, Mauro Tempesta, Lorenzo Veronese,            IEEE Security and Privacy Workshops, 2019.
     Stefano Calzavara, and Matteo Maffei. Can I Take Your
     Subdomain? Exploring Same-Site Attacks in the Mod-       [94] Internet Archive WayBack Machine, 2026. https:
     ern Web. In USENIX Security Symposium (USENIX                 //web.archive.org/.
     Security), 2021.
                                                              [95] WeaDown. Premium URL Shortener. https://wead
                                                                   own.com/res/premium-url-shortener/, 2026.
[82] Cisco Talos Intelligence Group (Talos). PhishTank:
     Join the fight against phishing, 2026. https://phis      [96] Mingxuan Yao, Jonathan Fuller, Ranjita Pai Kasturi,
     htank.org/.                                                   Saumya Agarwal, Amit Kumar Sikder, and Brendan
                                                                   Saltaformaggio. Hiding in Plain Sight: An Empir-
[83] thedevs-network. Kutt.to. https://github.com/t                ical Study of Web Application Abuse in Malware.
     hedevs-network/kutt, 2026.                                    In USENIX Security Symposium (USENIX Security),
                                                                   2023.
[84] Kurt Thomas, Rony Amira, Adi Ben-Yoash, Ori Folger,
     Amir Hardon, Ari Berger, Elie Bursztein, and Michael     [97] YOURLS Project. Your Own URL Shortener. https:
     Bailey. The Abuse Sharing Economy: Understand-                //yourls.org/, 2026.
     ing the Limits of Threat Exchanges. In International
     Symposium on Recent Advances in Intrusion Detection      [98] Zesle Software Inc. T2M URL Shortener. https:
     (RAID), 2016.                                                 //t2mio.com/, 2025.



4898   35th USENIX Security Symposium                                                               USENIX Association
    Source                   Apexes    Excl.   Subdomains         Source                      Apexes   Excl.         URLs
    Crt.sh           43,303 (50.6%)    1,158     2,634,283        WaybackArchive      27,696 (32.4%)   2,919    414,216,453
    THC              31,562 (36.9%)      309     5,382,110        AlienVault OTX      26,695 (31.2%)   2,923        429,407
    Chaos            29,861 (34.9%)      222    79,608,490        URLScan             20,311 (23.7%)     793        792,360
    VT API           26,546 (31.0%)    2,492     1,491,181        VT API              20,046 (23.4%)   1,532        330,504
    VT2              20,208 (23.6%)    3,857     2,950,511        VT2                 11,933 (13.9%)      78        843,477
    WaybackArchive   18,238 (21.3%)      376     4,936,478        CommonCrawl                      -       -              -
    CTL2             16,861 (19.7%)      849    45,305,671
    RapidDNS         16,476 (19.2%)       59     4,170,935      Table 14: Coverage of the URL enumeration sources used.
    CTL1             11,935 (13.9%)      490    35,216,017      CommonCrawl did not return any URLs due to a bug in
    VT1               9,199 (10.7%)      222     5,269,007      URLFinder.
    HudsonRock         4,921 ( 5.7%)      10        17,512
    Digitorus          4,027 ( 4.7%)       1        11,868
    ThreatCrowd        3,397 ( 4.0%)      30       118,666      evaluated including the GT and evaluation dataset, totaling
    HackerTarget       1,480 ( 1.7%)       -        88,621      85,571 apexes.
    Anubis               723 ( 0.8%)       -       737,708         For subdomain enumeration, the largest coverage is pro-
    CommonCrawl          81 (<0.1%)        -         2,724      vided by crt.sh with 43,303 (50.6%) apexes, followed by THC
    SiteDossier          21 (<0.1%)        -           223      with 31,562 (36.9%), Chaos with 29,861 (34.9%), and the
    CertSpotter                    -       -             -      VirusTotal (VT) API with 26,546 (31.0%). The VT API and
    Chinaz                         -       -             -
                                                                the VT2 dataset are the sources providing the most exclusive
    DNSDumpster                    -       -             -
                                                                coverage. Chaos and CTL2 provide the most subdomains,
    DNSRepo                        -       -             -
    PugRecon                       -       -             -      although from a smaller number of apexes. The fact that
    Robtex                         -       -             -      the most complete source only covers roughly half of the
    RSECloud                       -       -             -      apexes illustrates the need to combine multiple sources. Still,
                                                                of the 24 sources, seven did not produce any subdomains (i.e.,
Table 13: Coverage of the subdomain enumeration sources         CertSpotter, Chinaz, DNSDumpster, DNSRepo, PugRecon,
used: number of apexes with at least one subdomain, number      Robtex, RSECloud) and another seven (i.e., HudsonRock,
of exclusive apexes only covered by that source, and total      Digitorus, ThreatCrowd, HackerTarget, Anubis, Common-
number of subdomains enumerated. Seven sources did not          Crawl, SiteDossier) provide little information not available
enumerate any subdomains.                                       from the other sources. Those 14 sources could be dropped to
                                                                increase the enumeration speed.
                                                                   For URL enumeration, WayBackArchive provides more
 [99] Chaoyi Zha. Polr. https://polrproject.org/,               than two orders of magnitude more URLs than the other
      2025.                                                     sources thanks to its archival nature. AlienVault OTX con-
                                                                tributes the most exclusive apexes, likely due to its focus
[100] Jing Zhang, Ari Chivukula, Michael Bailey, Manish
                                                                on malicious domains, while URLScan and the VT API
      Karir, and Mingyan Liu. Characterization of Blacklists
                                                                also contribute a significant number of exclusive apexes.
      and Tainted Network Traffic. In International Con-
                                                                CommonCrawl never returned any URLs due to a bug in
      ference on Passive and Active Network Measurement
                                                                URLFinder’s handling of this source. We have reported the
      (PAM), 2013.
                                                                issue to URLFinder. Among the sources with results, the VT2
[101] Johannes Zirngibl, Steffen Deusch, Patrick Sattler, Ju-   dataset has the lowest coverage and exclusive apexes, but it
      liane Aulbach, Georg Carle, and Mattijs Jonker. Do-       is the most efficient as it does not require querying an API.
      main Parking: Largely Present, Rarely Considered! In      We conclude that CommonCrawl should be removed until
      Traffic Monitoring and Analysis (TMA), 2022.              the bug is fixed, but the other five URL enumeration sources
                                                                should be kept.
                                                                   Overall, no single source provides large coverage by it-
                                                                self. Thus, effective enumeration requires combining multiple
A     Enumeration Sources Coverage                              sources. But, 14 out of 24 subdomain enumeration sources
                                                                and one out of six URL enumeration sources could be re-
Tables 13 and 14 summarize the contribution of the subdo-       moved with little impact to speed up BlockMeNot.
main and URL enumeration sources, respectively. For each
source, the tables show the number of apexes for which at
least one resource (subdomain or URL) was returned, the num-
ber of exclusive apexes for which that source was the only
one providing resources, and the total number of resources
enumerated. The percentages are computed across all apexes



USENIX Association                                                                35th USENIX Security Symposium         4899
