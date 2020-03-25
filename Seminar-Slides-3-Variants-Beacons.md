---
marp: true
---

# Variants & Beacons

---

## Genetic Variants

- A variant describes a difference in sequence in an individual with respect to a reference.
- The reference sequence can be a genome, a transcript, or a protein
- Each reference is a **coordinate system** (mostly, they are versioned)
- There are many notations
    - [HGVS](https://varnomen.hgvs.org/) defines representation standards (many cases...), e.g., `NC_000013.11:g.32936732G>C`
    - [VCF](https://samtools.github.io/hts-specs/VCFv4.2.pdf) defines a simple one
        - `<CONTIG>-<POSITION>-<REF>-<ALT>`, e.g., `13-32936732-G-C`
- The VCF notation is simpler and easier to parse and generate
    - SNV `13-32936732-G-C`, INS `13-32936732-G-GC`, DEL `13-32936732-GA-C`, *complex* `13-32936732-GA-CT`

---

## Beacon

- The GA4GH (global alliance for genomes and health) defines the beacon protocol/API.
- Servers provide information about variants "known to them" (in their database).
- This allows centers to expose varying degrees of information about their databases
    - minimal answer "variant known to us"
    - can be enriched with frequency information
    - extension possiblity for arbitrary information
- [API Documentation](https://beacon-network.org/#/developers/api/beacon-network)