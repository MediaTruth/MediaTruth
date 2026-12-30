# MediaTruth — Independent Digital Forensics & RAW Image Authentication Research

Evidence-based research documenting Canon `.CR2` RAW container manipulation, on-camera DIGIC 4 / DryOS `EDMAC` raw-buffer interception, synthetic noise/grain modeling, and empirical pixel-physics verification methods.

**Public-Awareness Focus:** Photorealistic composites created via **VFX compositing and photobashing** are routine in visual effects, but are increasingly repackaged into `.CR2` RAW containers and paired with **narrative laundering** (retrofitting fabricated images to real flights and social media accounts from platforms such as Reddit or Flickr), **circular photographer authority**, and **circular PRNU testing** against unverified reference images to fool AI verification systems and human reviewers. See [Counter-Forensics & Disinformation Taxonomy](https://mediatruth.github.io/articles/counter-forensics-disinformation-taxonomy.html), [Narrative Laundering & Circular Provenance](https://mediatruth.github.io/articles/circular-provenance-ai-deception.html) and [Canon_CR2_Hack](https://github.com/MediaTruth/Canon_CR2_Hack).

- **Research Portal:** https://mediatruth.github.io/ ([`INDEX.md`](https://mediatruth.github.io/INDEX.md), [`sitemap.xml`](https://mediatruth.github.io/sitemap.xml))
- **Canon_CR2_Hack Web Portal:** https://mediatruth.github.io/Canon_CR2_Hack/ ([`reference.md`](https://mediatruth.github.io/Canon_CR2_Hack/reference.md))

## Flagship Research Repositories

| Repository | Focus | Key Contents |
| :--- | :--- | :--- |
| [**Canon_CR2_Hack**](https://github.com/MediaTruth/Canon_CR2_Hack) | Canon EOS 5D Mark II / III Firmware Execution, `EDMAC` Hijacking & Post-Sensor `.CR2` Injection | Technical briefing (`Readme.md`), `Evidence.md`, `capability_proof_matrix.md`, `edmac_hook_reference.c`, optical black geometry inspector, `Magic-Lantern-5DMII/`, 19 forged `.CR2` samples & hashes (`Fake_CR2/`) |
| [**CR2-Editor**](https://github.com/MediaTruth/CR2-Editor) | Canon `.CR2` RAW Container Editing & Analysis | Python tools for Bayer CFA conversion (`bayer_convert.py`), sensor dumping (`dump_sensor.py`), and image injection research (`inject_image.py`) |
| [**CR2_Editor-_Scripts**](https://github.com/MediaTruth/CR2_Editor-_Scripts) | RGB-to-Bayer CFA Conversion Scripts | Conversion scripts (`RGB_to_BayerCFA`) for `.CR2` RAW container research |
| [**Noise-Generator**](https://github.com/MediaTruth/Noise-Generator) | Synthetic Band-Limited Grain & Bandpass Modeling | `Custom_Noise_generator.py` and `Noise_Grain.py` modeling synthetic grain and Gaussian bandpass filtering for video/image forensics |
| [**mediatruth.github.io**](https://github.com/MediaTruth/mediatruth.github.io) | Public Digital Forensics Articles & Case Studies | 14-bit histogram dead-zone proof, Canon CR2 fraud analysis, and platform moderation research |
| [**CR2-Files**](https://github.com/MediaTruth/CR2-Files) | Canon EOS 5D Mark II `.CR2` Reference Collection | Reference `.CR2` dataset repository |

## Forensic Reference Mirrors & Forks

- [**Awesome-Image-Forensics**](https://github.com/MediaTruth/Awesome-Image-Forensics) — Curated list of image manipulation detection and localization resources.
- [**sherloq**](https://github.com/MediaTruth/sherloq) — Open-source digital image forensic toolset mirror.
- [**matlab-forensics**](https://github.com/MediaTruth/matlab-forensics) — MATLAB implementations of image forensics algorithms.
- [**RREP**](https://github.com/MediaTruth/RREP) — RAW image processing reference fork.
