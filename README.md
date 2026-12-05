# Post-Quantum Cryptography (PQC, pqcrypto)

Selected links and resources relevant to post-quantum cryptography adoption.

* For a more research-oriented overview see e.g., [pqcrypto.org](https://pqcrypto.org) or
* [pqc-forum](https://groups.google.com/a/list.nist.gov/g/pqc-forum) mailing list

# Standardization

* [NIST Selects HQC as Fifth Algorithm for Post-Quantum Encryption](https://www.nist.gov/news-events/news/2025/03/nist-selects-hqc-fifth-algorithm-post-quantum-encryption) (March 2025)
* [NIST Releases First 3 Finalized Post-Quantum Encryption Standards](https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards) (August 2024)
* [Call for Additional Digital Signature Schemes](https://csrc.nist.gov/projects/pqc-dig-sig/standardization) (July 2023)
* [NIST PQC Competition](https://csrc.nist.gov/Projects/post-quantum-cryptography/post-quantum-cryptography-standardization) (2017-2024)

* Standards:
    * [FIPS 203: ML-KEM](https://nvlpubs.nist.gov/nistpubs/fips/nist.fips.203.pdf) (CRYSTALS-Kyber)
    * [FIPS 204: ML-DSA](https://nvlpubs.nist.gov/nistpubs/fips/nist.fips.204.pdf) (CRYSTALS-Dilithium)
    * [FIPS 205: SLH-DSA](https://nvlpubs.nist.gov/nistpubs/fips/nist.fips.205.pdf) (SPHINCS+)
    * FALCON: FIPS TBD
    * HQC: FIPS TBD

* [IETF TLS Working Group](https://datatracker.ietf.org/wg/tls/about/)
* [IETF PLANTS](https://datatracker.ietf.org/wg/plants/about/): PKI, Logs, And Tree Signatures (plants)
* [IETF PQC Working Group](https://wiki.ietf.org/group/sec/PQCAgility)

* [ISO/IEC 18033-2](https://www.iso.org/obp/ui/en/#iso:std:iso-iec:18033:-2:ed-1:v1:amd:2:v1:en) - full access requires payment
    * Classic McEliece ISO parameters: https://classic.mceliece.org/iso.html
    * FrodoKEM: https://frodokem.org/


# Industry

## PQC at Google 

[Post-Quantum Cryptography Hub](https://cloud.google.com/security/resources/post-quantum-cryptography): 
Provides content for all levels of technical expertise, including CISOs, security engineers, crypto-savvy folks, and anyone interested in learning more about post-quantum security.

PQC for policy makers and novices: https://publicpolicy.google/security/pqc/

### Blogs
* [Moving to post-quantum cryptography: How enterprises can prepare now](https://cloud.google.com/blog/products/identity-security/moving-to-post-quantum-cryptography-how-enterprises-can-prepare-now)
December 2026
* [Supporting the U.S. government's guidance on post-quantum cryptography](https://blog.google/innovation-and-ai/technology/safety-security/post-quantum-cryptography-statement/)
December 2026
* [Keeping HTTPS Connections Safe in Chrome](https://blog.google/security/keeping-https-connections-safe-in-chrome/)
December 2026
* [Announcing quantum-safe key import in Cloud KMS](https://cloud.google.com/blog/products/identity-security/announcing-quantum-safe-key-import-in-cloud-kms?e=48754805)
August 2026
* [Google Cloud’s post-quantum cryptography roadmap](https://cloud.google.com/blog/products/identity-security/pqc-in-plaintext-google-clouds-post-quantum-cryptography-roadmap)
August 2026
* [More Cryptanalysis Makes Us All Safer](https://bughunters.google.com/blog/more-cryptanalysis-makes-us-all-safer)
August 2026
* [Future-proofing data integrity: Quantum-safe digital signatures in Cloud KMS](https://cloud.google.com/blog/products/identity-security/future-proofing-data-integrity-quantum-safe-digital-signatures-in-cloud-kms?e=48754805)
July 2026
* [Announcing quantum-safe key exchange for Application & Network Proxy Load Balancers](https://discuss.google.dev/t/announcing-quantum-safe-key-exchange-for-application-network-proxy-load-balancers/368669/1) June 2026
* [Where to Go Next with Quantum-Safe Certificates](https://bughunters.google.com/blog/next-with-quantum-safe-certificates)
June 2026
* [Quantum frontiers may be closer than they appear](https://blog.google/innovation-and-ai/technology/safety-security/cryptography-migration-timeline/)
March 2026
* [Security for the Quantum Era: Implementing Post-Quantum Cryptography in Android](https://security.googleblog.com/2026/03/post-quantum-cryptography-in-android.html)
March 2026
* [The quantum era is coming. Are we ready to secure it?](https://blog.google/innovation-and-ai/technology/safety-security/the-quantum-era-is-coming-are-we-ready-to-secure-it/)
February 2026
* [Cultivating a robust and efficient quantum-safe HTTPS](https://security.googleblog.com/2026/02/cultivating-robust-and-efficient.html)
February 2026
* [Google's Commitment to a Quantum-Safe Future: Why PQC is Google's Path forward and not QKD](https://bughunters.google.com/blog/4625466008862720/google-s-commitment-to-a-quantum-safe-future-why-pqc-is-google-s-path-forward-and-not-qkd)
December 2025
* [How CISOs Can Navigate the Quantum Shift | Community](https://security.googlecloudcommunity.com/ciso-blog-77/how-cisos-can-navigate-the-quantum-shift-6133)
November 2025
* [PQC in plaintext: How we're helping customers prepare for a quantum-safe future](https://cloud.google.com/blog/products/identity-security/how-were-helping-customers-prepare-for-a-quantum-safe-future?e=0)
October 2025
* [Announcing quantum-safe Key Encapsulation Mechanisms in Cloud KMS](https://cloud.google.com/blog/products/identity-security/announcing-quantum-safe-key-encapsulation-mechanisms-in-cloud-kms)
October 2025
* [Google Online Security Blog: Tracking the Cost of Quantum Factoring](https://security.googleblog.com/2025/05/tracking-cost-of-quantum-factori.html)
May 2025
* [From Inventory to Agility: A CISO's Guide to Robust Key Management](https://www.googlecloudcommunity.com/gc/Community-Blog/From-Inventory-to-Agility-A-CISO-s-Guide-to-Robust-Key/ba-p/895332)
April 2025
* [Cloud CISO Perspectives - Getting ready for Quantum](https://cloud.google.com/blog/products/identity-security/cloud-ciso-perspectives-prepare-early-for-PQC-resilient-cryptographic-threats/?e=48754805)
March 2025
* [Announcing quantum-safe digital signatures in Cloud KMS](https://cloud.google.com/blog/products/identity-security/announcing-quantum-safe-digital-signatures-in-cloud-kms)
February 2025
* [Google Online Security Blog: A new path for Kyber on the web](https://security.googleblog.com/2024/09/a-new-path-for-kyber-on-web.html)
September 2024
* [Post-Quantum Cryptography: Standards and Progress](https://security.googleblog.com/2024/08/post-quantum-cryptography-standards.html)
August 2024
* [Perspectives on Security for the Board: Navigating the Quantum Leap](https://services.google.com/fh/files/misc/perspectives_on_security_for_the_board_ed5.pdf)
August 2024
* [Cloud CISO Perspectives: Why we need to get ready for PQC](https://cloud.google.com/blog/products/identity-security/cloud-ciso-perspectives-why-we-need-to-get-ready-for-pqc)
August 2024
* [Formally Verified Post-Quantum Algorithms](https://bughunters.google.com/blog/6038863069184000/formally-verified-post-quantum-algorithms)
August 2024
* [Cryptographic Agility and Key Rotation](https://bughunters.google.com/blog/6182336647790592/cryptographic-agility-and-key-rotation)
June 2024
* [Why Hybrid Deployments Are Key to Secure PQC Migration](https://bughunters.google.com/blog/5266882047639552/why-hybrid-deployments-are-key-to-secure-pqc-migration)
May 2024
* [Advancing Our Amazing Bet on Asymmetric Cryptography](https://blog.chromium.org/2024/05/advancing-our-amazing-bet-on-asymmetric.html)
May 2024
* [Podcast: EP164 Quantum Computing: Understanding the (very serious) Threat and Post-Quantum Cryptography](https://cloud.withgoogle.com/cloudsecurity/podcast/ep164-quantum-computing-understanding-the-very-serious-threat-and-post-quantum-cryptography/)
March 2024
* [Google's Threat model for Post-Quantum Cryptography](https://bughunters.google.com/blog/5108747984306176/google-s-threat-model-for-post-quantum-cryptography)
March 2024
* [Toward Quantum Resilient Security Keys](https://security.googleblog.com/2023/08/toward-quantum-resilient-security-keys.html)
August 2023
* [Chromium Blog: Protecting Chrome Traffic with Hybrid Kyber KEM](https://blog.chromium.org/2023/08/protecting-chrome-traffic-with-hybrid.html)
August 2023
* [Why Google now uses post-quantum cryptography for internal comms](https://cloud.google.com/blog/products/identity-security/why-google-now-uses-post-quantum-cryptography-for-internal-comms)
November 2022
* [How Google is preparing for a post-quantum world](https://cloud.google.com/blog/products/identity-security/how-google-is-preparing-for-a-post-quantum-world)
July 2022
* [Transitioning organizations to post-quantum cryptography | Nature](https://www.nature.com/articles/s41586-022-04623-2)
May 2022
* [Google Online Security Blog: Experimenting with Post-Quantum Cryptography](https://security.googleblog.com/2016/07/experimenting-with-post-quantum.html)
July 2016


### Google Libraries
* Low-level: **BoringSSL** : https://boringssl.googlesource.com/boringssl/
   * BoringSSL is a fork of OpenSSL maintained by Google: https://en.wikipedia.org/wiki/OpenSSL#BoringSSL
   * BoringSSL includes NIST PQC standards implementation, eg. https://boringssl.googlesource.com/boringssl/+/refs/heads/master/include/openssl/mlkem.h
   
* Developer-friendly library: **Tink** https://developers.google.com/tink/getting-started
   * [Tink Intro / Design Rationale](https://opensource.googleblog.com/2018/08/introducing-tink-cryptographic-library.html)
   * [Usability Considerations](https://chromium.googlesource.com/external/github.com/google/tink/+/refs/tags/upstream/v1.2.1/docs/SECURITY-USABILITY.md) - particularly abstracting away from algorithms to primitives
   * [PQC Experimental in Tink](https://github.com/tink-crypto/tink-cc/tree/main/tink/experimental/pqcrypto)
   * [Tink Roadmap](https://developers.google.com/tink/roadmap)


### Chrome: from early experiments to E2E Roadmap

* [Post-Quantum HTTPS Authentication Roadmap](https://www.chromium.org/Home/chromium-security/post-quantum-auth-roadmap/)
* For Chrome PQC blog announcements (Hybrid Kyber KEM, Merkle Tree Certificates, and HTTPS updates), see the chronological [Blogs](#blogs) list above.
* 2019 CECPQ2 Experiment:
   * https://www.imperialviolet.org/2019/10/30/pqsivssl.html
   * https://en.wikipedia.org/wiki/CECPQ2
   * https://blog.cloudflare.com/the-tls-post-quantum-experiment/
* 2016 CECPQ1 Experiment:
   * https://www.imperialviolet.org/2016/11/28/cecpq1.html
   * https://en.wikipedia.org/wiki/CECPQ1

### Google Trust Services (Public CA)

* [Post-Quantum ML-DSA ACME Account Keys](https://developers.google.com/public-key-infrastructure/updates/december2026-mldsa-account-keys) (December 2026; `ML-DSA-44`, `ML-DSA-65`, and `ML-DSA-87` per FIPS 204 / RFC 9964 in staging now and launching in production the week of Dec 7, 2026)
* [Issuing CA Defaults and Cryptographic Updates](https://developers.google.com/public-key-infrastructure/updates/december2026-issuing-ca-defaults) (December 2026; accelerating Merkle Tree Certificates with a test endpoint planned for Jan 2027, and pausing ECDSA P-256 issuance pending P-384+ intermediates)
* Documentation & FAQs:
   * [What are Merkle Tree Certificates (MTCs)?](https://developers.google.com/public-key-infrastructure/faq/what-are-mtcs)
   * [How should I protect my ACME account keys?](https://developers.google.com/public-key-infrastructure/faq/acme-account-security)
   * [Google Trust Services Updates](https://developers.google.com/public-key-infrastructure/updates/)
 
  
### Google Cloud PQC Releases & Documentation

I will try to maintain this, but I highly recommend monitoring [Google Cloud release notes](https://docs.cloud.google.com/release-notes) for the latest updates.

| Product & CLI | Release Notes | Documentation | Short Description (incl. links to my own demos) |
| :--- | :--- | :--- | :--- |
| Cloud API Frontends & ALTS | | [Encryption in transit](https://docs.cloud.google.com/docs/security/encryption-in-transit#application-layer) | Default hybrid `ML-KEM` TLS 1.3 key exchange on Google Front Ends (`*.googleapis.com`, see also [googleapis.md](googleapis.md)) and hybrid `ML-KEM` in ALTS. |
| Google Cloud CLI & Client Libraries | SDK [v590.0.1](https://docs.cloud.google.com/sdk/docs/release-notes#59001_2026-10-22), [v589.0.0](https://docs.cloud.google.com/sdk/docs/release-notes#58900_2026-10-13), [v584.0.0](https://docs.cloud.google.com/sdk/docs/release-notes#58400_2026-09-09), Ruby [v1.6.0](https://docs.cloud.google.com/ruby/docs/reference/gapic-common/latest/CHANGELOG#160-2026-10-22), [v1.4.0](https://docs.cloud.google.com/ruby/docs/reference/gapic-common/latest/CHANGELOG#140-2026-09-23), Java HTTP Client [v2.2.0](https://docs.cloud.google.com/java/docs/reference/google-http-client/latest/history) | [C++](https://docs.cloud.google.com/cpp/docs/reference/help/post-quantum-cryptography), [Rust](https://docs.cloud.google.com/rust/docs/post-quantum-cryptography), [PHP](https://docs.cloud.google.com/php/docs/reference/help/getting-started#post-quantum-cryptography-pqc-support), [Ruby](https://docs.cloud.google.com/ruby/docs/reference/gapic-common/latest#post-quantum-key-exchange), [Java PQC guide](https://github.com/googleapis/google-cloud-java/blob/main/docs/post_quantum_cryptography_guide.md), [Java HTTP Client](https://docs.cloud.google.com/java/docs/reference/google-http-client/latest/com.google.api.client.http.javanet), [Swift](https://docs.cloud.google.com/swift/post-quantum-cryptography) | Bundled Python TLS runtime upgraded to gRPC 1.84.1 and OpenSSL 3.5.8 / 3.5.9, plus hybrid post-quantum TLS 1.3 (`X25519MLKEM768`) transport guides and changelogs across client libraries (see also [gcp-client-libraries.md](gcp-client-libraries.md)). |
| Cloud Load Balancing (+ `gcloud compute`) | [Nov 16, 2026](https://docs.cloud.google.com/load-balancing/docs/release-notes#November_16_2026), SDK [v570.0.0](https://docs.cloud.google.com/sdk/docs/release-notes#57000_2026-05-27) | [Post-quantum TLS](https://docs.cloud.google.com/load-balancing/docs/post-quantum-tls), [Use SSL policies](https://docs.cloud.google.com/load-balancing/docs/use-ssl-policies) | TLS 1.3 `X25519MLKEM768` key exchange for Application and external proxy Network Load Balancers (default-on from Oct 2026 to Oct 2027 with SSL policy opt-out; always enabled without opt-out after Oct 2027). |
| Cloud Service Mesh (in-cluster) | [Dec 2, 2026](https://docs.cloud.google.com/service-mesh/docs/release-notes#December_02_2026) (1.32.0-asm.20) | [Post-quantum key exchange](https://docs.cloud.google.com/service-mesh/docs/security/security-overview#post-quantum-key-exchange), [Opt-out configuration](https://docs.cloud.google.com/service-mesh/docs/enable-optional-features-in-cluster#post-quantum-key-exchange), [Troubleshooting](https://docs.cloud.google.com/service-mesh/docs/troubleshooting/troubleshoot-traffic#troubleshoot-pqc-tls) | Default hybrid post-quantum TLS 1.3 key exchange (`X25519MLKEM768`) starting in version 1.32 (`1.32.0-asm.20`), with automatic fallback to classical key exchange or TLS 1.2 and mesh-wide or per-pod opt-out. |
| Compute Engine SSH | | [Post-quantum SSH](https://docs.cloud.google.com/compute/docs/connect/ssh-best-practices/post-quantum-ssh) | Post-quantum SSH key exchange on Compute Engine. |
| Cloud KMS: Digital signatures (+ `gcloud kms`) | [Jul 16, 2026](https://docs.cloud.google.com/kms/docs/release-notes#July_16_2026), SDK [v561.0.0](https://docs.cloud.google.com/sdk/docs/release-notes#56100_2026-03-17), [v526.0.0](https://docs.cloud.google.com/sdk/docs/release-notes#52600_2025-06-10), [v512.0.0](https://docs.cloud.google.com/sdk/docs/release-notes#51200_2025-02-25) | [PQC signing algorithms](https://docs.cloud.google.com/kms/docs/algorithms#pqc_signing_algorithms), [Digital signatures](https://docs.cloud.google.com/kms/docs/digital-signatures#pqc) | Post-quantum digital signatures (`ML-DSA-44`, `65`, `87`, external-mu variants, and `SLH-DSA-SHA2-128s`, including pre-hash SHA-256; see also [cloud-kms-pqc.md](cloud-kms-pqc.md)). |
| Cloud KMS: Key encapsulation (+ `gcloud kms`) | [Sep 23, 2025](https://docs.cloud.google.com/kms/docs/release-notes#September_23_2025), SDK [v539.0.0](https://docs.cloud.google.com/sdk/docs/release-notes#53900_2025-09-16) | [Key encapsulation mechanisms](https://docs.cloud.google.com/kms/docs/key-encapsulation-mechanisms) | Post-quantum key encapsulation (`ML-KEM-768`, `ML-KEM-1024`, and hybrid `X-Wing`). |
| Cloud KMS: Key import | [Aug 6, 2026](https://docs.cloud.google.com/kms/docs/release-notes#August_06_2026) | [Quantum-safe key import](https://docs.cloud.google.com/kms/docs/quantum-safe-key-import) | Quantum-safe key import over HPKE (`X-Wing`, `ML-KEM-768`, `ML-KEM-1024`). |
| Cloud KMS: Tink integration libraries | | [C++](https://github.com/tink-crypto/tink-cc-gcpkms), [Java](https://github.com/tink-crypto/tink-java-gcpkms), [Go](https://github.com/tink-crypto/tink-go-gcpkms), [Python](https://github.com/tink-crypto/tink-py/tree/main/tink/integration/gcpkms), [Python signature sample](https://github.com/tink-crypto/tink-py/tree/main/examples/signature_kms) | Open-source Tink-KMS integration libraries (C++, Java, Go, Python) supporting Cloud KMS asymmetric signing and verification with `ML-DSA-44`, `ML-DSA-65`, `ML-DSA-87`, `ML-DSA` external-mu, `SLH-DSA-128S`, and pre-hash `SLH-DSA` signing. |
| Cloud KMS: PQC insights dashboard | [Jul 7, 2026](https://docs.cloud.google.com/kms/docs/release-notes#July_07_2026) | [Asymmetric PQC insights](https://docs.cloud.google.com/kms/docs/view-pqc-insights) | Asymmetric PQC insights dashboard. |
| Binary Authorization | [Jul 21, 2026](https://docs.cloud.google.com/binary-authorization/docs/release-notes#July_21_2026) | [Create PQC attestor keys](https://docs.cloud.google.com/binary-authorization/docs/creating-attestors-cli#pqc-keys) | Post-quantum attestor signing keys (`ML-DSA-65`). |
| BigQuery JDBC Driver (`google-cloud-bigquery-jdbc`) | [v1.7.0](https://github.com/googleapis/google-cloud-java/blob/main/java-bigquery-jdbc/RELEASE_NOTES.md#170) | | Default TLS 1.3 post-quantum key exchange (`X25519MLKEM768` and `MLKEM1024`) across direct and proxied connections. |


### Android

* Android and Google Play: [Android 17 is Here](https://developer.android.com/blog/posts/android-17-is-here#post-quantum-cryptography-pqc) (Android 17 PQC section covering ML-DSA in Android Keystore).
* Android and Google Play: [The Fourth Beta of Android 17](https://developer.android.com/blog/posts/the-fourth-beta-of-android-17/) (April 2026; hardware-backed ML-DSA-65 and ML-DSA-87 in Android Keystore).
* Android and Google Play: [The Third Beta of Android 17](https://developer.android.com/blog/posts/the-third-beta-of-android-17/) (March 2026; v3.2 hybrid APK Signature Scheme with ML-DSA).
* Android: [Security for the Quantum Era: Implementing Post-Quantum Cryptography in Android](https://blog.google/security/security-for-the-quantum-era-implementing-post-quantum-cryptography-in-android/) (March 2026)


### Other products using PQC
* FIDO keys https://security.googleblog.com/2023/08/toward-quantum-resilient-security-keys.html
* Open Titan (hardware): https://opensource.googleblog.com/2025/02/fabrication-begins-for-production-opentitan-silicon.html



## PQC elsewhere

* Cloudflare: https://www.cloudflare.com/pqc/
* AWS: https://aws.amazon.com/security/post-quantum-cryptography/
* Microsoft: https://quantum.microsoft.com/en-us/our-story/quantum-cryptography-overview
* IBM: https://www.ibm.com/quantum/quantum-safe


## Quantum Computing Research & Progress

* [Global Risk Institute: 2025 Quantum Threat Timeline Report](https://globalriskinstitute.org/publication/quantum-threat-timeline-report-2025b/)
* [Google Quantum AI](https://quantumai.google/quantumcomputer)
   * [Building superconducting and neutral atom quantum computers](https://blog.google/innovation-and-ai/technology/research/neutral-atom-quantum-computers/)
   * [Google Willow](https://blog.google/technology/research/google-willow-quantum-chip/)
   * [Google Quantum Echoes](https://blog.google/innovation-and-ai/technology/research/quantum-echoes-willow-verifiable-quantum-advantage/)
* [IBM Quantum Computing](https://www.ibm.com/quantum)
* [Azure Majorana](https://azure.microsoft.com/en-us/blog/quantum/2025/02/19/microsoft-unveils-majorana-1-the-worlds-first-quantum-processor-powered-by-topological-qubits/)
* [Amazon Ocelot](https://www.aboutamazon.com/news/aws/quantum-computing-aws-ocelot-chip)
* [China Quantum Computing Overview 2025](https://bsiegelwax.substack.com/p/chinas-mightiest-quantum-computers)
* [China Quantum Computing Overview 2026](https://bsiegelwax.substack.com/p/chinas-quantum-computers-2026)


