# OYM Print Specification

**Status:** Draft  
**Version:** 1.0  
**Applies to:** OYM Open Standard — V1 Draft

## 1. Purpose

This specification defines the requirements for converting an already evaluated cryptographic key pair into the physical printed representation of an OYM.

The purpose of the specification is to ensure that the printed OYM information is accurate, readable, verifiable, securely handled, and suitable for subsequent physical protection and release.

The printing process shall not be responsible for establishing cryptographic validity unless expressly required by an applicable cryptographic specification.

## 2. Scope

This specification applies to the printing stage of OYM production.

It covers:

- Printed key representations.
- Public verification information.
- Verification QR codes.
- Print-data handling.
- Printer requirements.
- Print quality.
- Verification of printed information.
- Handling of failed prints.
- Security of the printing environment.

The specification does not define the cryptographic algorithm or key-generation procedure itself.

## 3. Printing Principle

The OYM printing software shall receive an already evaluated key pair from the authorized upstream process.

The printing software shall convert the supplied information into the applicable physical OYM layout without modifying the cryptographic meaning of the supplied key material.

The printing software shall not silently alter:

- Private-key data.
- Public-key data.
- Encoded representations.
- Verification identifiers.
- Required production information.

Any transformation required for visual formatting or encoding shall be deterministic and defined by the applicable OYM specification.

## 4. Printed Information

The OYM print shall contain, as applicable:

- The public-key representation.
- The private-key representation.
- An OYM Verification QR code.
- Required production information.
- Other information defined by the applicable OYM product specification.

The exact physical layout, dimensions, typography, tolerances, and graphical design may be defined separately.

## 5. Public-Key Representation

The public key shall be printed in a representation that allows the intended verifier to identify and verify the corresponding OYM.

The representation shall:

- Be generated from the evaluated public key.
- Preserve the complete information required for verification.
- Use a defined encoding.
- Be resistant to ordinary printing and handling errors.
- Be machine-readable or manually verifiable where required by the product.

The applicable cryptographic specification shall define the canonical public-key representation.

## 6. Private-Key Representation

The private key shall be printed using the canonical representation defined by the applicable cryptographic specification.

The printed representation shall:

- Correspond exactly to the intended private key.
- Be sufficiently readable for the intended recovery process.
- Not be altered by automatic formatting.
- Not be truncated.
- Not contain unintended characters.
- Not be logged unnecessarily by the printing system.

The private-key representation shall be treated as secret information throughout the production process.

## 7. Private-Key Protection

The private-key representation shall remain exposed only for the minimum period necessary to complete authorized production and verification.

After successful verification, the private-key representation shall be protected according to the applicable OYM Production Specification and product specification.

Protection may include:

- Scratch foil.
- Tamper-evident covering.
- Concealed printing.
- Folded construction.
- Security label.
- Other approved physical protection.

The printing process shall not consider an OYM complete merely because the private key has been printed.

## 8. Verification QR

The OYM Verification QR shall contain or reference public verification information.

The Verification QR may provide access to the official OYM verification service.

The QR shall not contain:

- Private keys.
- Seed phrases.
- Recovery phrases.
- Passwords.
- Authentication credentials.
- Other secret cryptographic material.

## 9. Verification QR Contents

The Verification QR shall contain or reference the applicable public information required by the OYM Standard.

Where applicable, this may include:

- Certified producer domain.
- Public key.
- OYM identifier.
- Print-series information.
- Production information.
- Public verification information.

The exact QR data structure shall be defined by the applicable subordinate specification.

## 10. Official Verification Domain

Where the Verification QR references an online service, it shall reference an official OYM verification domain or another domain explicitly authorized by OYM.

The domain shall not be controlled solely by an uncertified production organization where doing so could create ambiguity concerning certification status.

The applicable certification and governance documents shall define authorized verification infrastructure.

## 11. QR Error Correction

The QR implementation shall use an appropriate error-correction level suitable for the physical design.

The selected error-correction level shall account for:

- Printing quality.
- Expected physical wear.
- Label or foil placement.
- Scanner capabilities.
- Required information density.
- Applicable security features.

The applicable product specification may define the required QR version and error-correction level.

## 12. QR Readability

Each printed Verification QR shall be tested before release.

Testing shall establish that the QR can be reliably decoded using the intended verification process.

A QR that cannot be reliably decoded shall constitute a print non-conformity unless an alternative approved verification mechanism provides the required functionality.

## 13. Print Layout

The physical layout shall be defined by the applicable OYM product or layout specification.

The layout may define:

- Page or card dimensions.
- Margins.
- Key placement.
- QR placement.
- Text placement.
- Security-element placement.
- Cutting marks.
- Folding areas.
- Eyelet locations.
- Seal locations.
- Typography.
- Minimum font size.
- Contrast requirements.

The core OYM Open Standard should remain implementation-independent where these details are likely to evolve.

## 14. Human Readability

Printed cryptographic information intended for human use shall be sufficiently readable under normal intended conditions.

The layout should minimize:

- Character ambiguity.
- Crowding.
- Excessive line length.
- Poor contrast.
- Unnecessary decorative elements.
- Confusing character substitutions.

Where a character set contains visually similar characters, the applicable cryptographic specification should define appropriate disambiguation or encoding rules.

## 15. Machine Readability

Where machine-readable representations are provided, they shall be generated from the canonical source data.

Machine-readable information shall not be independently entered manually where doing so could introduce discrepancies.

The machine-readable representation shall be verified against the source data before release.

## 16. Canonical Data

The print system shall use a single authoritative input for the OYM key pair and associated public information.

The system shall avoid independently re-entering sensitive information into multiple unrelated systems.

Where multiple printed representations are generated from the same key pair, they shall be derived from the same authoritative source.

## 17. Data Integrity

Before printing, the production system shall establish that the supplied key pair and associated public information are internally consistent according to the applicable upstream evaluation process.

The printing software shall not modify the cryptographic data in a manner that changes its meaning.

If the supplied data fails the expected format or integrity checks, printing shall be prevented.

## 18. Printing Process

The standard printing process is:

1. Receive the already evaluated key pair.
2. Validate the input format.
3. Prepare the print representation.
4. Generate the Verification QR.
5. Generate the applicable production information.
6. Produce the physical print.
7. Inspect the printed output.
8. Verify the printed key representations.
9. Verify the Verification QR.
10. Proceed to physical protection only after successful verification.

The applicable production specification may define additional steps.

## 19. Private-Key Exposure During Printing

Private-key information may exist in system memory for the minimum period necessary to complete authorized printing and verification.

The printing system shall not intentionally persist private-key information in:

- Application logs.
- Print logs.
- Databases.
- Analytics systems.
- Crash reports.
- Debugging systems.
- Cloud services.
- Unnecessary temporary files.
- Network queues.

## 20. Print Queue Security

Print queues shall be configured to minimize retention of sensitive information.

Where possible:

- Print jobs shall be processed immediately.
- Completed jobs shall not remain recoverable.
- Print-history features shall be disabled.
- Automatic cloud printing shall be disabled.
- Remote print services shall not be used for private-key material.
- Network-connected print queues shall not receive private-key data unless specifically authorized and secured.

## 21. Printer Requirements

The production printer shall meet the applicable OYM equipment and security requirements.

Where specified by the production environment, printing shall use:

- A directly connected printer.
- Disabled network interfaces.
- Disabled wireless interfaces.
- Controlled printer configuration.
- Controlled firmware.
- Appropriate data-retention characteristics.

The printer shall not retain recoverable private-key information after the authorized printing process.

## 22. Printer Data Retention

The production organization shall understand and control the data-retention behavior of the printer.

Where required, the organization shall maintain evidence such as:

- Manufacturer documentation.
- Certificate of Volatility.
- Independent technical assessment.
- Approved equipment-security documentation.

A printer with unknown or uncontrolled retention behavior shall not be used for sensitive OYM printing.

## 23. Printer Configuration

The printer configuration shall be controlled to prevent unintended processing or transmission of sensitive information.

Where applicable, controls shall include:

- Network disabled.
- Wireless disabled.
- Cloud services disabled.
- Automatic synchronization disabled.
- Print-history retention disabled.
- Remote administration disabled or controlled.
- Unnecessary storage functions disabled.

Configuration changes shall be controlled and documented where required.

## 24. Physical Connection

Where the production environment requires a direct physical connection, the printer shall be connected directly to the authorized production system.

The connection should not expose the private key to:

- Public networks.
- Untrusted computers.
- Shared print servers.
- Unapproved storage systems.
- Third-party cloud services.

## 25. Print Quality

Printed OYM information shall meet the applicable print-quality requirements.

Quality checks should include:

- Sharpness.
- Contrast.
- Alignment.
- Completeness.
- Character integrity.
- QR readability.
- Absence of unintended marks.
- Correct dimensions.
- Correct placement.
- Correct color or monochrome rendering where applicable.

The applicable layout specification may define measurable tolerances.

## 26. Physical Dimensions

The physical dimensions of the printed OYM shall comply with the applicable product specification.

Where cutting or finishing is performed after printing, sufficient tolerance shall be provided to ensure that:

- Required information remains within the final OYM.
- QR codes remain readable.
- Security elements remain correctly positioned.
- Key representations are not cut or obscured.

## 27. Cutting and Finishing

Cutting shall be performed only after the required print verification unless the applicable production process specifies otherwise.

Cutting equipment shall be configured to preserve required printed information and physical tolerances.

Finishing processes shall not:

- Damage key representations.
- Obscure verification information.
- Destroy required security elements.
- Cause unacceptable deformation.
- Compromise private-key protection.

## 28. Printing Errors

A print shall be rejected if it contains:

- Incorrect key information.
- Missing characters.
- Altered characters.
- Unreadable key information.
- Incorrect QR data.
- Unreadable QR code.
- Incorrect production information.
- Material printing defects.
- Misalignment beyond the applicable tolerance.
- Any other material non-conformity.

Rejected prints shall not be released as compliant OYMs.

## 29. Failed Prints

Failed prints containing private-key information shall be treated as sensitive material.

They shall be:

- Identified.
- Segregated.
- Prevented from accidental release.
- Securely destroyed or otherwise controlled according to the applicable production procedure.

Failed prints shall not be placed in ordinary waste where doing so could expose private-key information.

## 30. Reprinting

If a print fails before the private key has been physically protected, reprinting shall be controlled to prevent multiple uncontrolled physical copies of the same private key.

The production process shall define whether the original print is:

- Destroyed.
- Retained under controlled conditions.
- Rejected and invalidated.
- Reprinted under a controlled recovery procedure.

Multiple uncontrolled physical copies of the same private key shall not be released.

## 31. Duplicate Prints

The production organization shall prevent accidental production of multiple valid OYMs containing the same private key unless the applicable product specification explicitly permits such duplication.

If duplicate key material is produced unintentionally, the resulting items shall be treated as a production incident or non-conformity.

## 32. Print Verification

The printed public and private key representations shall be verified against the intended source data.

Verification shall establish that:

- The public key is correct.
- The private key is correct.
- The representations are complete.
- The printed information is readable.
- The printed key pair corresponds to the intended evaluated pair.

Verification shall be completed before final sealing.

See [`verification.md`](verification.md).

## 33. QR Verification

The Verification QR shall be independently tested after printing.

Testing shall establish that:

- The QR decodes successfully.
- The decoded information corresponds to the intended OYM.
- The public key is correct where included.
- The verification reference is correct.
- No private-key information is present.

## 34. Verification Failure

If any key representation or QR verification fails, the OYM shall not proceed to final release.

The failed item shall be handled according to the non-conforming production procedure.

A failed verification shall not be overridden merely because the printed information appears visually correct.

## 35. Production Information

The print may contain production information required for traceability.

Such information may include:

- Production series.
- Production date.
- OYM identifier.
- Certification information.
- Version information.
- Other product-specific information.

Production information shall not disclose private-key material.

## 36. Certification Information

Where certification information is printed, it shall accurately represent the applicable certification status.

A producer shall not print:

- A false certification identifier.
- An expired certification.
- An unauthorized certification partner.
- A false seal status.
- A claim of Certified Production Organization status where none exists.

Certification information shall correspond to the official OYM Certification Registry where applicable.

See [`../CERTIFICATION/REGISTRY.md`](../CERTIFICATION/REGISTRY.md).

## 37. OYM Standard Seal

Where applicable, the OYM Standard Seal shall be applied according to the OYM Standard Seal Specification.

The print process shall not represent an OYM as sealed or certified where the applicable seal authorization does not exist.

See [`seal.md`](seal.md).

## 38. Security and Privacy

Printing systems shall minimize unnecessary exposure of production information.

Personal information shall not be printed unless required by the applicable product, production, certification, legal, or regulatory requirements.

Public verification information should be designed to provide useful verification without exposing unnecessary personal information.

See [`../LEGAL/PRIVACY.md`](../LEGAL/PRIVACY.md).

## 39. Auditability

The printing process shall maintain sufficient non-secret records to demonstrate that required printing and verification procedures were performed.

Records may include:

- Production identifier.
- Print date.
- Printer identification.
- Production software version.
- Specification version.
- Verification result.
- QR verification result.
- Quality-control result.
- Rejection status.

Records shall not contain private keys unless explicitly required by an applicable specification.

## 40. Software Security

Printing software shall be maintained and controlled according to the applicable security requirements.

Where appropriate, controls should include:

- Controlled software versions.
- Integrity verification.
- Restricted installation.
- Controlled updates.
- Access control.
- Dependency management.
- Removal of unnecessary logging.
- Secure error handling.

Printing software shall not transmit private-key material to unauthorized systems.

## 41. Offline Operation

Where practical, sensitive printing should be capable of operating without an internet connection.

Internet access shall not be required merely to print private-key material unless explicitly required by an approved production architecture.

If online verification or certification information is required, the architecture shall minimize exposure of sensitive production information.

## 42. Operating System Environment Reset

The operating system environment used for OYM printing shall not retain sensitive production information after completion of the authorized printing process.

The production environment shall return to a known trusted state before the next sensitive production operation.

This may be achieved through one or more controlled mechanisms, including:

- Booting the printing system from a verified non-persistent operating system image.
- Reimaging or restoring the operating system environment from a known trusted baseline.
- Secure deletion of temporary production data where technically appropriate.
- Use of dedicated production systems with controlled lifecycle management.

A bootable non-persistent USB operating system may be used as one method to provide a repeatable clean execution environment.

The selected method shall ensure that private keys and other sensitive production data are not unintentionally retained between production sessions.

The reset procedure shall not be considered complete solely because the operating system has been restarted. The production organization shall define and verify the controls required to establish a trusted production state.

## 43. Test Printing

Test printing shall not use production private keys unless specifically authorized.

Test environments should use:

- Synthetic key material.
- Test keys.
- Non-production identifiers.
- Non-sensitive data.

Test prints containing private-key material shall be securely destroyed after testing.

## 44. Separation of Test and Production

Production and test environments should be separated where practical.

Test software, printers, storage, and data shall not be allowed to unintentionally process or retain production private keys.

Production credentials and secrets shall not be used in test environments.

## 45. Implementation Independence

This specification defines the required properties of the OYM printing process without prescribing a single software implementation, printer manufacturer, operating system, or physical layout.

Equivalent technical implementations may be used where they provide the required security, integrity, readability, and verification properties.

## 46. Product-Specific Layout Specification

The exact visual design of an OYM may be defined in a subordinate product or layout specification.

Such a specification may define:

- Exact dimensions.
- Fonts.
- Font sizes.
- Colors.
- Graphic elements.
- QR dimensions.
- QR error-correction level.
- Key placement.
- Production information placement.
- Seal placement.
- Cutting tolerances.
- Folding tolerances.
- Eyelet positions.

Product-specific layout requirements shall remain consistent with this specification.

## 47. Versioning

The applicable OYM Standard and Print Specification versions shall be identifiable where necessary to reproduce or interpret a particular OYM print.

Changes to normative printing requirements shall be versioned and documented.

Where a change materially affects printed representations or verification, the applicable migration requirements shall be defined.

## 48. Related Documents

- [OYM Open Standard](../STANDARD.md)
- [OYM Production Specification](production.md)
- [OYM Verification Specification](verification.md)
- [OYM Standard Seal Specification](seal.md)
- [OYM Value & Sales Specification](value-and-sales.md)
- [OYM Certification Framework](../CERTIFICATION.md)
- [OYM Certification Registry](../CERTIFICATION/REGISTRY.md)
- [OYM Terms of Use](../LEGAL/TERMS.md)
- [OYM Privacy Policy](../LEGAL/PRIVACY.md)
- [OYM Security Policy](../SECURITY.md)
- [OYM Trademark and Standard Seal Policy](../TRADEMARKS.md)

## 49. Version History

| Version | Date | Description |
|---|---|---|
| 1.0 Draft | 2026-08-22 | Initial OYM Print Specification |
