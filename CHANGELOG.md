# Changelog

All notable changes to this guidebook will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---



## [0.1.3] - 2026-07-13

### Added
- On Section 16 - Security in Cryptography:
    - Lunchtime attack with suitable reference.
    - INT security goal with INT-CTXT and INT-PTXT.
    
### Fixed
- No fixes

### Changed
- Moved modes of operations from Section 1 to the dedicated newly created Appendix C.
- Refined description of OAEP maximum message length in Section 7.
- Refined description of attestation feature of TEEs in Section 12.

### Removed
- No removals



## [0.1.2] - 2026-03-25

### Added
- On Section 2 - Mathematical Underpinnings:
    - added a suggested reading in Section 2.5.
- On Section 5 - Hash Functions:
    - Warning block for collisions via ambiguous concatenation.
- On Section 6 - Symmetric Cryptography:
    - added a footnote on associated data.
- On Section 19 - Secure Design of Protocols:
    - Type flaw attacks.
    - Masquerading attacks.
    - Set of security properties for symbolic model analysis.

### Fixed
- On Section 1 - Basics of Cryptography:
    - The description of the relationship between semantic security and perfect secrecy was mistaken (their definitions were swapped).
- On Section 2 - Mathematical Underpinnings:
    - Curve25519/Ed25519 modulus fixed from `2^256 - 19` to `2^255 - 19`.
    - corrected mistaken statement that 2 and 4 are not generators of Z_5.
- On Section 6 - Symmetric Cryptography:
    - updated that FF3-1 was removed from NIST SP 800-38Gr1 2pd (now only FF1 remains).
- On Section 16 - Security in Cryptography:
    - updated the citation for white-box cryptography

### Changed
- Refined the definition of ephemeral keys in Section 1.
- Refined some security properties on Section 4.
- Refined the introduction of Section 19.
- Refined the definition of elliptic curves on Section 2.
- Refined warning 15.2 in Section 15.
- Various minor refinements (see the related commit).

### Removed
- No removals



## [0.1.1] - 2026-03-13

### Added
- On Section 4 - Security Properties:
    - Remark block for availability.
    - CIA Triad and integrity property relationships images.
    - Unlinkability.
    - Accountability.
- On Appendix B - Further Resources:
    - added The Joy of Cryptography.

### Fixed
- No fixes

### Changed
- Refined the documentation in the repository and the scope.
- Various minor refinements (see the related commit).

### Removed
- Removed broken Crefs.
- Files cleanup.



## [0.1.0] - 2026-01-13

### Added
- First release of the guidebook (version 0.1.0).
- Initial collection of self-contained notes on applied cryptography.
- Appendix with further resources and glossary.
- Contribution guidelines and citation metadata.

### Fixed
- No fixes

### Changed
- No changes

### Removed
- No removals

### Notes
- This is a living guidebook; updates, corrections, and new notes will be tracked in future versions.
