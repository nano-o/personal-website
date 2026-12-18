+++
title = "Quantum-Resistant Consensus Without Post-Quantum Signatures"
date = 2026-12-17
description = "Why post-quantum signatures make BFT consensus slow, and how signature-free protocols like Simple-IT achieve quantum resistance without sacrificing performance."
path = "blog/quantum-resistant-consensus-without-post-quantum-signatures"
authors = ["Giuliano Losa", "Zhuolun Xiang", "Qianyu Yu"]

[extra]
affiliations = ["Stellar Development Foundation", "Aptos Labs", "HKUST (Guangzhou)"]
author_urls = ["", "https://sites.google.com/site/danielxiangzl", "https://qyu100.github.io/"]
katex = true
hide_toc = true
categories = ["bft", "consensus", "signature-free agreement", "post-quantum"]
+++

After the NSA's recent call to immediately transition to post-quantum cryptography[^1] ([National Security Agency 2026](#ref-nsaImmediatePQTransition)), blockchains are rushing to upgrade.
This means moving to post-quantum cryptographic primitives at every layer: the signatures on user transactions, the zero-knowledge proofs used in privacy protocols, the certificates that authenticate RPC endpoints, etc.
It also means replacing signatures on consensus messages that validators exchange to reach agreement on the next block.
We started working on quantum-resistant consensus back in 2024 ([Yu et al. 2024](#ref-yuTetraBFTReducingLatency2024b)), well before the NSA's call.
In this post, we will explain why it is hard and present some of our latest results.

The problem is that post-quantum primitives are more expensive than their classical counterparts.
For example, the ML-DSA-65 signatures standardized by NIST are 3.3 KB versus only 64 bytes for the Ed25519 signatures used in the Stellar network or 96 bytes for the BLS12-381 signatures used by Aptos.
Worse, standardized post-quantum signatures cannot be efficiently aggregated, whereas BLS can combine the signatures of large sets of parties into a single signature.
With 100 blockchain validators, a quorum certificate (a proof that two thirds voted for some outcome) using ML-DSA-65 is 222 KB versus only 109 bytes with BLS12-381, a 2,000x blowup!
In one of our benchmarks, switching from BLS12-381 to ML-DSA-65 in our prototype implementation of DispersedSimplex ([Shoup 2024](#ref-shoupSingSongSimplex2024)), a state-of-the-art signature-based consensus protocol, roughly doubled commit latency even in ideal conditions (see [the figure below](#fig-latency)).

Given the cost of post-quantum signatures, it would be great if we could just get rid of signatures on consensus messages altogether.
This is exactly what signature-free BFT[^2] consensus protocols do.
In those protocols, validators forgo signatures and instead rely on authenticated channels between each other.
For example, two validators, Alice and Bob, can use ML-KEM key exchange to agree on a 256-bit shared secret key; then, Bob can send an authenticated message to Alice (and vice versa) by attaching a 32-byte HMAC-SHA256 tag obtained by hashing a combination of the message and the shared key.
While the initial key exchange may rely on post-quantum signatures, each validator only does it once per channel.
After this setup, broadcasting a message only requires computing a couple of SHA-256 hashes per recipient and attaching a 32-byte tag to each message.
Moreover, after key agreement, the security of HMAC-SHA256 depends solely on SHA-256, which is widely believed to be quantum-resistant.

There is, however, no free lunch.
While HMAC-SHA256 is efficient and quantum-resistant, an HMAC tag only works between two validators: if only Alice and Bob know the shared key, Alice can be sure that Bob created any tag that she did not create herself.
But Alice cannot convince a third party, Carol, that Bob created the tag: without the shared key, Carol cannot check the tag, and even with it, Carol cannot know whether Alice or Bob created the tag.
In other words, HMAC tags are not transferable.
That's unlike signatures, which only the holder of the secret key can create and everyone can verify.

Non-transferability of HMAC tags makes designing efficient BFT consensus protocols harder.
With signed messages, validators can forward to each other the messages they received and converge on the same view of which statements about the system are true; since HMAC tags prove nothing to third parties, different mechanisms are needed to ensure convergence.
For example, without signatures, a validator witnessing that a quorum voted for a block cannot directly prove this statement to other validators.
However, there are ways to do so indirectly.
Suppose that at most $f$ validators are dishonest, but we do not know which ones.
If $f+1$ validators confirm a statement, then the statement must be true because, by our assumption, at least one of the $f+1$ validators must be honest, and honest validators only confirm true statements.
Now suppose that a validator receives confirmation of the same statement from $2f+1$ validators.
Then everyone will learn the statement is true as surely as if the validator could forward signed messages: at least $f+1$ of the $2f+1$ are honest and can be counted on to confirm it to everyone else, and $f+1$ confirmations are enough to convince anyone.
Used in place of quorum certificates, this scheme results in additional rounds of messaging to reach $2f+1$ confirmations.
For instance, Shoup's signature-free variant of DispersedSimplex needs 6 message delays to commit a block in the best case, versus only 3 for its signature-based version ([Shoup 2023](#ref-shoupSingSongSimplexEprint)).

Recent advances like the Forget-IT protocol ([Abraham et al. 2026](#ref-abrahamForgetITOptimalGoodCase2026)) show that, at least in theory, signature-free protocols can be as fast as signature-based protocols.
But what about in practice?
To find out, we designed, implemented, and evaluated Simple-IT, a new BFT consensus protocol of the kind that secures networks like Stellar and Aptos.
This work will appear at IEEE S&P 2027 ([Yu et al. 2027](#ref-yuSimpleIT2026)).
Simple-IT is a protocol in the Simplex family that tolerates any number of dishonest validators below one third, which is the highest possible.
Where other protocols in this family forward quorum certificates, Simple-IT uses variants of the confirmation scheme above to ensure that validators converge on which blockchain heights are safe to extend and which are safe to skip.
It also uses a recent technique, presented in our CCS 2025 paper ([Shrestha et al. 2025](#ref-shresthaOptimisticSignatureFreeReliable2025a)),[^3] to commit honest block proposals in just 3 message delays when at least five sixths of the validators are honest and timely.
Additionally, we strived to keep the design of the protocol as simple as possible (hence the name), and this allowed us to easily integrate erasure-coded block dissemination, which spreads out the load on all validators, and speculative pipelining, which allows Simple-IT to commit a block every single message delay on average.

In our benchmarks, we pitted Dispersed-Simple-IT, the version of Simple-IT using erasure-coded block dissemination, against our implementation of DispersedSimplex.
With 50 validators across 3 continents, Dispersed-Simple-IT reaches a throughput of roughly 61 MB/s of transaction data and commits in less than 600 ms, a latency at most 10% higher than DispersedSimplex with BLS signatures.[^4]
In contrast, DispersedSimplex with ML-DSA-65 signatures sits at roughly one second latency across the throughput range, as the figure below shows.
Moreover, all three configurations reach about the same throughput.
Our results show that consensus can be made quantum-resistant today, without post-quantum signatures and without compromising on performance.

<figure class="post-figure" id="fig-latency">
<img src="/images/quantum-resistant-consensus/simple-it-latency-throughput.svg" alt="Line chart of latency in seconds against throughput in MB/s for three protocols. Dispersed-Simple-IT, with no signatures, and DispersedSimplex with BLS12-381 signatures both stay between about 0.35 and 0.6 seconds up to about 60 MB/s, with Dispersed-Simple-IT slightly higher. DispersedSimplex with ML-DSA-65 signatures stays around 1 second at all throughputs.">
<figcaption>Latency vs. throughput with 50 validators on 3 continents. Data from the Simple-IT paper.</figcaption>
</figure>

Note that our results come with some caveats:

- Our implementation of Simple-IT is a research prototype, not production-ready software.
- Performance numbers come from failure-free runs.
- In practice, post-quantum validator signatures would still be needed to prove blockchain state to the outside world (light clients, bridges, validators joining, etc.).
- Simple-IT commits in 3 message delays only if at least five sixths of the validators are honest and timely, and otherwise committing takes 5 message delays at best (but it remains safe and live if fewer than a third are dishonest).
- The paper reports throughput in transactions per second, assuming 512 bytes per transaction, as is usual in blockchain-consensus papers. With post-quantum signatures on user transactions, this no longer makes sense (an ML-DSA-65 signature alone is 3.3 KB). So the numbers are better multiplied by 512 and read as bytes per second of transaction data, including signatures on transactions. For example, 120,000 tx/s in the paper means about 61 MB/s.

More details are in the paper ([Yu et al. 2027](#ref-yuSimpleIT2026)), including a comparison with the Autobahn protocol ([Giridharan et al. 2024](#ref-giridharanAutobahnSeamlessHigh2024)).
Finally, in a new preprint ([Losa et al. 2026](#ref-losaSimpleFastSignatureFree2026)), we present a signature-free protocol that is as simple as Simple-IT and that commits honest block proposals in 3 message delays when more than two thirds of the validators are honest and timely (which is optimal).
We are continuing this work at Stellar, Aptos, and HKUST; stay tuned for an implementation and evaluation.

# References

<div id="refs" class="references csl-bib-body hanging-indent">

<div id="ref-abrahamForgetITOptimalGoodCase2026" class="csl-entry">

Abraham, Ittai, Sourav Das, Yuval Efron, and Jovan Komatovic. 2026. "Forget-IT: Optimal Good-Case Latency For Information-Theoretic BFT." *Proceedings of the ACM Symposium on Principles of Distributed Computing*, PODC '26, July. <https://doi.org/10.1145/3796701.3815965>.

</div>

<div id="ref-giridharanAutobahnSeamlessHigh2024" class="csl-entry">

Giridharan, Neil, Florian Suri-Payer, Ittai Abraham, Lorenzo Alvisi, and Natacha Crooks. 2024. "Autobahn: Seamless High Speed BFT." *Proceedings of the ACM SIGOPS 30th Symposium on Operating Systems Principles*, SOSP '24, November. <https://doi.org/10.1145/3694715.3695942>.

</div>

<div id="ref-losaSimpleFastSignatureFree2026" class="csl-entry">

Losa, Giuliano, Xuechao Wang, Zhuolun Xiang, and Qianyu Yu. 2026. *Simple and Fast Signature-Free Blockchain Consensus*. arXiv:2609.32985. <https://arxiv.org/abs/2609.32985>.

</div>

<div id="ref-nsaImmediatePQTransition" class="csl-entry">

National Security Agency. 2026. *NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security Systems*. Press release. <https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/>.

</div>

<div id="ref-shoupSingSongSimplexEprint" class="csl-entry">

Shoup, Victor. 2023. *Sing a Song of Simplex*. Cryptology ePrint Archive, Paper 2023/1916. <https://eprint.iacr.org/2023/1916>.

</div>

<div id="ref-shoupSingSongSimplex2024" class="csl-entry">

Shoup, Victor. 2024. "Sing a Song of Simplex." In *38th International Symposium on Distributed Computing (DISC 2024)*, edited by Dan Alistarh, vol. 319. Leibniz International Proceedings in Informatics (LIPIcs). Schloss Dagstuhl -- Leibniz-Zentrum für Informatik. <https://doi.org/10.4230/LIPIcs.DISC.2024.37>.

</div>

<div id="ref-shresthaOptimisticSignatureFreeReliable2025a" class="csl-entry">

Shrestha, Nibesh, Qianyu Yu, Aniket Kate, Giuliano Losa, Kartik Nayak, and Xuechao Wang. 2025. "Optimistic, Signature-Free Reliable Broadcast and Its Applications." *Proceedings of the 2025 ACM SIGSAC Conference on Computer and Communications Security*, CCS '25, November. <https://doi.org/10.1145/3719027.3765220>.

</div>

<div id="ref-shresthaOptimisticSignatureFreeReliableArxivV5" class="csl-entry">

Shrestha, Nibesh, Qianyu Yu, Aniket Kate, Giuliano Losa, Kartik Nayak, and Xuechao Wang. 2026. *Optimistic, Signature-Free Reliable Broadcast and Its Applications*. arXiv:2505.02761v5. <https://arxiv.org/abs/2505.02761v5>.

</div>

<div id="ref-yuTetraBFTReducingLatency2024b" class="csl-entry">

Yu, Qianyu, Giuliano Losa, and Xuechao Wang. 2024. "TetraBFT: Reducing Latency of Unauthenticated, Responsive BFT Consensus." *Proceedings of the 43rd ACM Symposium on Principles of Distributed Computing*, PODC '24, June. <https://doi.org/10.1145/3662158.3662783>.

</div>

<div id="ref-yuSimpleIT2026" class="csl-entry">

Yu, Qianyu, Juan Villacis, Giuliano Losa, Zhuolun Xiang, and Xuechao Wang. 2027. "Simple-IT: Practical Low-Latency Signature-Free BFT Consensus." *IEEE Symposium on Security and Privacy (S&P)*, Forthcoming. <https://arxiv.org/abs/2606.14404>.

</div>

</div>

[^1]: Post-quantum cryptography, also called quantum-resistant cryptography, runs on today's computers but is designed to withstand attacks by quantum computers.

[^2]: To be precise, in this post we consider partially synchronous, Byzantine Fault-Tolerant (BFT) consensus protocols. Those are the types of protocols used in Aptos and the Stellar network.

[^3]: The latest arXiv version ([Shrestha et al. 2026](#ref-shresthaOptimisticSignatureFreeReliableArxivV5)) corrects some issues in the CCS version.

[^4]: Our benchmarks measure transaction ordering only. No transactions are executed.
