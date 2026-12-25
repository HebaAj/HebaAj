# Heba Ajjour

Cybersecurity engineer focused on applied cryptography, security protocol analysis, and post-quantum TLS. B.Sc. in Cybersecurity Engineering, University College of Applied Sciences (UCAS), Gaza.

Open to remote roles in applied cryptography and protocol verification, and to master's or PhD positions.

## Security research

### Verifpal: protocol analysis tool

As a research intern at Symbolic Software (Sep–Oct 2026), I worked on [Verifpal](https://github.com/symbolicsoft/verifpal), the security protocol verifier maintained by Dr. Nadim Kobeissi. Through source review and testing, I identified five missed attacks in its analysis engine, each fixed with credit to my findings in the repository:

- [Missed unlinkability attack on values assembled from transmitted parts](https://github.com/symbolicsoft/verifpal/commit/d9d5d7542b54fed86e4ee4772a7768f4a95de0e3)
- [Missed confidentiality attack from incorrect disclosure tracking](https://github.com/symbolicsoft/verifpal/commit/b2b4ef2f88481cf3e29b4c1ea490e6ffb89077c4)
- [Missed attack from incorrect peer-corruption classification](https://github.com/symbolicsoft/verifpal/commit/5962ede0d8df686223c461725119cfcf7f6d0227)
- [Missed authentication attack (duplicate acceptance) in guarded message forwarding](https://github.com/symbolicsoft/verifpal/commit/d0969fd3a79f8c7967f79084ef73842020511acb)
- [Missed unlinkability attack depending on disclosure order](https://github.com/symbolicsoft/verifpal/commit/c626f1bfc171f5a39a88ee366da66a5272b71aec)

### AdaptiveQKE: graduation project

I initiated and led the research and implementation of [AdaptiveQKE](https://github.com/HebaAj/AdaptiveQKE), a client-side policy that chooses the hybrid ML-KEM/ECDH key-exchange group for each TLS 1.3 connection, based on measured RTT and device resource limits. The choice is made before the handshake, and the TLS 1.3 handshake itself is not modified.

We evaluated it over **1,800 controlled handshakes** across 3 device × 3 network profiles. It uses the strongest group when conditions allow and a lighter one when the network or device is limited, trading security level for a lower handshake cost. Full results and limitations are in the repository.

[Thesis](https://github.com/HebaAj/AdaptiveQKE/blob/main/docs/AdaptiveQKE-thesis.pdf) · [Code and dataset](https://github.com/HebaAj/AdaptiveQKE) · [DOI](https://doi.org/10.5281/zenodo.23244638)

## Learning notes

- [Smart Contract Security](https://github.com/HebaAj/Smart-Contract-Security): Solidity vulnerability patterns, built through Ethernaut.

## Tools and languages

Python · Java · Solidity · Bash · Linux · Git · OpenSSL · liboqs · Verifpal · Wireshark · LaTeX

## Other open-source work

[bajjour/stripe](https://packagist.org/packages/bajjour/stripe): a Laravel package for Stripe API integration.

**Contact:** [hajjour27@gmail.com](mailto:hajjour27@gmail.com)
