# OYM Production Specification

**Status:** Draft  
**Version:** 1.0  
**Applies to:** OYM Open Standard — V1 Draft

## 1. Purpose

This specification defines the technical and procedural requirements for producing an OYM.

The purpose of the specification is to establish a controlled, repeatable, auditable, and secure production process while allowing implementation flexibility where the applicable OYM Standard does not require a particular technology, manufacturer, or equipment configuration.

## 2. Scope

This specification applies to organizations producing OYMs within an authorized production scope.

Production may only be represented as OYM-compliant where the applicable organization and production process satisfy the requirements of the OYM Open Standard and the applicable certification requirements.

A Certified Production Organization may only produce OYMs within its certified scope.

A Licensed Certification Partner may not ordinarily perform certified production.

A temporary or exceptional production authorization may permit limited production for research, testing, standards validation, or other expressly defined purposes.

Production performed under such an authorization shall not automatically constitute certified production.

## 3. Production Principles

OYM production shall be based on the following principles:

- Controlled materials.
- Controlled production procedures.
- Private-key protection.
- Verification before final sealing.
- Traceability.
- Quality control.
- Segregation of non-conforming products.
- Controlled certification status.
- Minimization of sensitive data retention.
- Protection against unauthorized production.
- Reproducible and auditable processes.

## 4. Required Materials

Production shall use approved materials appropriate to the applicable OYM design.

Depending on the product, materials may include:

- Security paper.
- Scratch foil.
- Card sleeve.
- Replacement eyelets.
- Approved printing consumables.
- Approved finishing materials.
- Security labels or seals.
- Other materials defined by the applicable product specification.

Materials shall be controlled for quality and traceability.

The production organization shall maintain sufficient information to identify the applicable material batches or suppliers where required by the production and quality-control process.

## 5. Material Control

Materials used for OYM production shall be inspected as appropriate before use.

Material controls should address:

- Identity.
- Quantity.
- Condition.
- Specification.
- Supplier.
- Batch or lot information where applicable.
- Storage conditions.
- Security characteristics where applicable.

Non-conforming or suspect materials shall be segregated and prevented from unintended use.

## 6. Production Environment

The production environment shall be appropriate to the security and quality requirements of the OYM.

Depending on the applicable production scope, controls may include:

- Controlled physical access.
- Restricted production areas.
- Authorized personnel.
- Secure storage.
- Controlled equipment.
- Production logging.
- Separation of sensitive operations.
- Environmental controls.
- Secure disposal procedures.

The required controls shall be proportionate to the risks associated with the particular OYM product.

## 7. Personnel

Production activities involving sensitive OYM information shall only be performed by authorized personnel.

Personnel shall receive appropriate instructions concerning:

- Production procedures.
- Private-key handling.
- Verification.
- Data retention.
- Physical security.
- Information security.
- Quality control.
- Incident reporting.
- Non-conformity handling.

Access to sensitive production information shall be limited to personnel who require such access for their assigned function.

## 8. Production Sequence

The standard production sequence is:

1. Prepare and inspect materials.
2. Prepare the evaluated key pair.
3. Print the evaluated key pair and required verification information.
4. Verify the printed key pair.
5. Secure the designated printed key information with scratch foil or the applicable approved protection.
6. Apply the required stamp, seal, or other approved authentication element.
7. Cut the OYM to specification.
8. Insert the OYM into its sleeve or applicable physical enclosure.
9. Validate and charge the OYM.
10. Install the replacement eyelets or other applicable physical components.
11. Perform final quality control.
12. Release the OYM within the applicable production scope.

The applicable product specification may define a different sequence where technically necessary.

Any deviation from the defined production sequence shall be controlled and documented where required.

## 9. Cryptographic Key Generation and Evaluation

The production process shall receive or generate cryptographic key material according to the applicable OYM cryptographic specification.

Where an upstream process generates and evaluates the key pair, the printing process shall not independently assume cryptographic validity.

The OYM Print Standard defines requirements for converting an already evaluated key pair into the physical OYM print.

The process responsible for establishing cryptographic validity shall be separately controlled.

## 10. Private-Key Protection

Private keys shall be treated as highly sensitive information.

Private keys shall not be persistently stored by the production system unless a specific OYM specification expressly requires such storage and defines appropriate security controls.

Private keys shall exist only for the time required for authorized production and verification.

A private key shall not be included in:

- Public verification systems.
- Production logs.
- Ordinary production records.
- Certification registries.
- Public documentation.
- Analytics systems.
- Support systems.
- Unnecessary temporary files.

## 11. Private-Key Lifecycle

The production process shall control the private-key lifecycle from creation or receipt through final physical protection.

The process shall minimize:

- Copies.
- Exposure time.
- Memory persistence.
- File-system persistence.
- Network transmission.
- Human access.
- Logging.
- Temporary storage.

After successful verification and physical sealing, the production system shall not retain a persistent digital copy of the private key unless explicitly permitted by an applicable specification.

## 12. Public-Key Information

Public keys may be retained where required for:

- OYM identification.
- Verification.
- Print-series records.
- Certification records.
- Public status information.
- Production traceability.

Public-key information shall be handled separately from private-key information.

Public-key information shall not be used as a substitute for secure private-key handling.

## 13. Printing

The printing software shall receive an already evaluated key pair from the authorized upstream process.

The printing software shall not be responsible for establishing cryptographic validity unless expressly defined by the applicable cryptographic specification.

The print process shall produce the information defined by the applicable OYM Print Standard and product specification.

The printed information may include:

- Public-key representation.
- Private-key representation.
- OYM Verification QR code.
- Production information.
- Other required product information.

## 14. Verification QR

The Verification QR shall not contain private keys or other secret cryptographic material.

The QR may contain or reference:

- Certified producer information.
- Public key.
- Public OYM identifier.
- Print-series information.
- Verification information.
- Certification information.
- Other public information defined by the applicable specification.

The Verification QR should provide access to the official OYM verification service where such a service exists.

## 15. Printer Requirements

The production printer shall meet the applicable OYM equipment and security requirements.

Depending on the production environment, requirements may include:

- Approved printer model with a CoV.
- Controlled firmware.
- Controlled configuration.
- Appropriate data-retention characteristics.
- Secure memory behavior.
- Disabled network interfaces.
- Disabled wireless interfaces.
- Direct physical connection.
- Controlled print queues.
- Secure handling of temporary print data.

Where specified by the production environment, printing shall use a direct physical connection and disabled network or wireless interfaces.

A printer shall not be used for sensitive OYM production where its data-retention characteristics cannot be sufficiently controlled or evaluated.

## 16. Certificate of Volatility

Where required by the applicable production environment, the printer shall have documented evidence of appropriate volatile or non-persistent handling of sensitive print data.

An approved printer may be documented through a Certificate of Volatility or equivalent technical evidence.

Examples of acceptable evidence may include manufacturer documentation, independent technical assessment, or another formally approved method.

The applicable equipment specification may define approved printer models.

## 17. Production Data

Production systems shall minimize the retention of sensitive production information.

The production process shall not create unnecessary copies of:

- Private keys.
- Seed material.
- Recovery information.
- Secret authentication information.
- Other sensitive cryptographic data.

Where production records are required, they should preferentially contain non-secret information such as:

- Public key.
- OYM identifier.
- Production date.
- Production series.
- Certification information.
- Production status.
- Quality-control status.

## 18. Production Records

Production organizations shall maintain records necessary to demonstrate conformity with the applicable production and certification requirements.

Records may include:

- Production identifier.
- Public-key information.
- Production date.
- Production series.
- Material batch information.
- Equipment identification.
- Operator or process identification where required.
- Verification result.
- Quality-control result.
- Charging status.
- Certification status.
- Non-conformity records.
- Release status.

Production records shall not contain private keys unless explicitly required by an applicable specification.

## 19. Traceability

Each OYM should be traceable to the production information necessary to establish its production history.

Traceability may associate an OYM with:

- Production series.
- Production date.
- Production facility.
- Certified Production Organization.
- Certification identifier.
- Applicable OYM Standard version.
- Applicable production specification version.
- Verification record.
- Seal identifier where applicable.

Traceability information shall be designed to minimize unnecessary disclosure of confidential or personal information.

## 20. Verification Before Sealing

The printed public and private key representations shall be verified before the relevant private-key information is permanently sealed.

Verification shall establish that the printed representations correspond to the intended evaluated key pair.

A failed, ambiguous, incomplete, or otherwise uncertain verification shall prevent the OYM from proceeding to final release.

The verification procedure shall comply with the applicable OYM Verification Specification.

See [`verification.md`](verification.md).

## 21. Physical Protection

After successful verification, the designated private-key information shall be physically protected according to the applicable OYM product specification.

Protection may include:

- Scratch foil.
- Tamper-evident material.
- Security label.
- Folded or concealed construction.
- Other approved physical protection.

The protection mechanism shall be applied without compromising the printed key material or required verification information.

## 22. Charging

Only an OYM that has successfully passed:

- Production verification.
- Physical quality control.
- Applicable certification checks.
- Other required validation procedures.

may be charged or activated.

Charging shall establish the applicable intrinsic value or entitlement according to the OYM Value & Sales Specification and applicable product specification.

See [`value-and-sales.md`](value-and-sales.md).

## 23. Charging Records

The charging process shall record the applicable public information necessary to establish the OYM's resulting status.

Where appropriate, records may include:

- OYM identifier.
- Public key.
- Charging date.
- Charging status.
- Intrinsic-value information.
- Blockchain transaction reference.
- Production record.
- Certification information.

Private keys shall not be included in charging records.

## 24. Physical Assembly

After the required verification and protection procedures have been completed, the OYM shall be physically assembled according to the applicable product specification.

Assembly may include:

- Cutting.
- Folding.
- Sleeving.
- Eyelet installation.
- Seal application.
- Other required finishing processes.

Physical assembly shall not expose protected private-key information unnecessarily.

## 25. OYM Standard Seal

Where the OYM Standard Seal is applicable, it may only be applied within the authorized certified production scope.

The seal shall be applied according to the OYM Standard Seal Specification.

See [`seal.md`](seal.md).

Production under a temporary research or standards-validation authorization shall not carry the OYM Standard Seal unless expressly authorized.

## 26. Quality Control

Each OYM shall pass the defined production and quality checks before release.

Quality control should verify, as applicable:

- Physical dimensions.
- Print quality.
- Key readability.
- QR readability.
- Verification result.
- Private-key protection.
- Seal or authentication element.
- Material integrity.
- Assembly.
- Charging status.
- Production records.
- Certification status.

The applicable product specification may define additional quality-control requirements.

## 27. Non-Conforming OYMs

Non-conforming OYMs shall be identified, segregated, and prevented from being released as compliant OYMs.

Non-conformities may include:

- Incorrect printing.
- Failed key verification.
- Damaged physical components.
- Incorrect assembly.
- Invalid QR information.
- Failed charging.
- Incorrect certification information.
- Unauthorized seal application.
- Missing production records.
- Other deviations from the applicable requirements.

Non-conforming OYMs shall be handled according to documented corrective-action procedures.

## 28. Failed or Rejected Production

Failed production shall be controlled so that rejected or incomplete OYMs cannot accidentally enter compliant production.

Where an OYM contains sensitive or secret information, rejected production shall be handled in a manner that prevents unauthorized recovery of that information.

Depending on the production stage, rejected material may require:

- Secure destruction.
- Physical segregation.
- Controlled rework.
- Cryptographic invalidation where applicable.
- Record correction.
- Additional verification.

## 29. Rework

Rework shall not be permitted. The OYM must be destroyed, where it does not pass the requirements.

## 30. Equipment Security

Production equipment shall be controlled according to its ability to process or retain sensitive OYM information.

Equipment controls may include:

- Access restrictions.
- Configuration control.
- Firmware control.
- Network isolation.
- Wireless-interface disablement.
- Secure disposal.
- Periodic inspection.
- Maintenance records.

Equipment suspected of retaining sensitive information shall be removed from sensitive production until its condition has been assessed.

## 31. Network and Wireless Controls

Where practical, systems handling private-key material during production should be isolated from unnecessary networks.

Where the production environment requires direct physical printing, network and wireless interfaces shall be disabled.

Production systems shall not transmit private keys over public networks.

Any network communication involving sensitive production systems shall be limited to what is necessary and protected by appropriate security controls.

## 32. Physical Security

Production areas shall be protected against unauthorized access.

Controls may include:

- Restricted access.
- Visitor controls.
- Secure storage.
- Production-area separation.
- Surveillance where appropriate.
- Access logs.
- Controlled disposal.
- Inventory controls.

The exact controls shall be proportionate to the threat model and production scale.

## 33. Material and Seal Inventory

Security-sensitive materials and seals shall be controlled.

Where applicable, the production organization shall maintain records of:

- Materials received.
- Materials issued.
- Materials used.
- Materials rejected.
- Materials destroyed.
- Seals received.
- Seals applied.
- Seals rejected.
- Seals destroyed.
- Remaining inventory.

Inventory discrepancies shall be investigated according to the applicable incident and quality procedures.

## 34. Production Capacity and Limits

A certification scope may define limitations concerning:

- Production volume.
- Production facility.
- Equipment.
- Product type.
- Personnel.
- Geographic location.
- Production period.
- Applicable specifications.

Production beyond an authorized scope shall not be represented as certified production.

## 35. Certification Status

Production organizations shall verify that their certification status is active before producing OYMs represented as certified.

If certification is:

- Suspended.
- Revoked.
- Expired.
- Restricted.
- Outside the applicable scope.

the organization shall not represent new production as certified unless expressly permitted by the applicable certification decision.

## 36. Temporary Production Authorization

A Licensed Certification Partner may receive a temporary production authorization for research, testing, standards validation, or other explicitly defined purposes.

Such production shall:

- Be limited to the authorized purpose.
- Be limited to the authorized period.
- Be recorded in the OYM Certification Registry where applicable.
- Not be represented as Certified Production Organization output.
- Not carry the OYM Standard Seal unless expressly authorized.
- Not create a right to self-certification.
- Not create a right to certify another producer.

The current temporary authorization for iris swiss gmbh is defined in the OYM Certification Registry.

See [`../REGISTRY.md`](../REGISTRY.md).

## 37. Incident Reporting

Production organizations shall maintain procedures for reporting significant production or security incidents.

Incidents may include:

- Private-key exposure.
- Unauthorized production.
- Lost or stolen production materials.
- Seal compromise.
- Equipment compromise.
- Production-record alteration.
- Certification-status misuse.
- Counterfeit production.
- Unauthorized access.
- Material inventory discrepancies.

Security incidents affecting OYM-controlled infrastructure should be reported according to the OYM Security Policy.

See [`../SECURITY.md`](../SECURITY.md).

## 38. Security Incident Response

Where a production organization suspects that private-key material has been exposed, the affected production process shall be immediately contained.

Affected OYMs shall be identified where possible.

The production organization shall determine whether affected OYMs must be:

- Destroyed.
- Reproduced.
- Re-verified.
- Invalidated.
- Withheld from release.
- Subject to additional investigation.

The applicable certification requirements may require notification of the relevant Certification Partner and OYM.

## 39. Personnel Access to Private Keys

Human access to private keys should be minimized.

Where human interaction with private-key material is technically unavoidable, the production process shall include appropriate controls to reduce:

- Unauthorized disclosure.
- Copying.
- Photography.
- Recording.
- Memorization or transcription.
- Unauthorized observation.

Production personnel shall not retain private-key information after the authorized production process.

## 40. Photography and Recording

Production environments handling private-key information should restrict unauthorized:

- Photography.
- Video recording.
- Screen capture.
- Audio recording.
- Mobile-device use.
- External storage.

The applicable production security policy may define specific controls.

## 41. Secure Disposal

Sensitive production waste shall be securely disposed of.

This may include:

- Printed private-key material.
- Failed OYM components.
- Temporary documents.
- Test prints.
- Scratch materials.
- Production labels.
- Storage media.
- Other materials containing sensitive information.

The disposal method shall be appropriate to the sensitivity of the information.

## 42. Auditability

Production processes shall be sufficiently documented to permit conformity assessment.

Documentation should allow an authorized assessor to determine:

- What was produced.
- When it was produced.
- Under which production scope.
- Using which applicable specification.
- Which verification procedures were performed.
- Which quality controls were performed.
- Whether the OYM was released.
- Whether non-conformities were identified.
- Whether applicable certification was active.

Audit records shall not require disclosure of private keys.

## 43. Implementation Independence

This specification defines production requirements without prescribing a single manufacturer, printer, software implementation, facility layout, or production technology unless specifically required by the applicable OYM Standard or subordinate specification.

Producers may implement equivalent controls using different technologies where the resulting controls satisfy the applicable requirements.

## 44. Product-Specific Requirements

Individual OYM products may define additional production requirements concerning:

- Physical dimensions.
- Materials.
- Printing.
- Cryptographic formats.
- Key generation.
- Verification.
- Charging.
- Sealing.
- Packaging.
- Serialization.
- Blockchain integration.
- Value representation.
- Quality tolerances.

Product-specific requirements shall not weaken mandatory security or certification requirements unless an applicable OYM Standard revision expressly permits such variation.

## 45. Versioning

Production implementations shall identify the applicable OYM Standard and production specification versions where necessary.

Changes to normative production requirements shall be versioned and documented.

A production organization shall maintain evidence that its production process corresponds to the applicable certified scope and standard version.

## 46. Related Documents

- [OYM Open Standard](../STANDARD.md)
- [OYM Verification Specification](verification.md)
- [OYM Value & Sales Specification](value-and-sales.md)
- [OYM Standard Seal Specification](seal.md)
- [OYM Certification Framework](../CERTIFICATION.md)
- [OYM Certification Registry](../REGISTRY.md)
- [OYM Terms of Use](../LEGAL/TERMS.md)
- [OYM Privacy Policy](../LEGAL/PRIVACY.md)
- [OYM Security Policy](../SECURITY.md)
- [OYM Trademark and Standard Seal Policy](../TRADEMARKS.md)

## 47. Version History

| Version | Date | Description |
|---|---|---|
| 1.0 Draft | 2026-08-22 | Initial OYM Production Specification |
