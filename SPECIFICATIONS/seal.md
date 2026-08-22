# OYM Standard Seal Specification

**Status:** Draft  
**Version:** 1.0  
**Applies to:** OYM Open Standard — V1 Draft

## 1. Purpose

This specification defines the requirements and principles for the OYM Standard Seal.

The OYM Standard Seal provides a physical or digitally accessible indication that an OYM was produced within a production scope certified against the applicable OYM Open Standard.

The seal is intended to provide a recognizable and publicly verifiable indication of certified production.

## 2. Meaning of the OYM Standard Seal

The OYM Standard Seal indicates that the OYM was produced within a production process that has been certified against the applicable OYM Open Standard.

The seal certifies the applicable **production process and certification status**.

The seal does not, by itself, certify:

- The intrinsic value of an OYM.
- The market value of an OYM.
- Ownership of an OYM.
- Ownership of an underlying cryptocurrency or other asset.
- The solvency of an issuer or producer.
- The legality or regulatory classification of an OYM product.
- The future value of an underlying asset.
- The absence of physical damage, theft, or subsequent tampering.
- The financial suitability of an OYM.

## 3. Authorized Use

The OYM Standard Seal may only be used by an organization that has been authorized to use the seal within a defined certified scope.

A seal may only be applied to an OYM when:

1. The OYM was produced within the applicable certified production scope.
2. The required production procedures were followed.
3. The required verification procedures were successfully completed.
4. The applicable quality requirements were satisfied.
5. The applicable certification status was active at the time of production.
6. The seal is applied in accordance with this specification and any applicable subordinate seal specification.

An organization shall not apply the OYM Standard Seal merely because it implements the OYM Open Standard.

## 4. Certification Requirement

Use of the OYM Standard Seal requires applicable certification authorization.

A Licensed Certification Partner does not automatically have the right to use the OYM Standard Seal.

A Certified Production Organization may use the seal only within its certified scope and subject to the applicable certification requirements.

A temporary or exceptional production authorization does not automatically permit use of the OYM Standard Seal.

Unless expressly stated otherwise in the OYM Certification Registry, products produced under a temporary research or standards-validation authorization shall not carry the OYM Standard Seal.

## 5. Seal Forms

The OYM Standard Seal may be implemented using one or more approved forms, including:

- Security label.
- Stamp.
- Printed mark.
- Embossing.
- Tamper-evident element.
- NFC.
- Other approved authentication technology.

The particular physical implementation may vary according to the applicable product and production process.

The implementation shall preserve the meaning and verification requirements defined by this specification.

## 6. Seal Identity

Where technically practical, each OYM Standard Seal should have a unique or otherwise individually distinguishable identifier.

A seal identifier may be associated with:

- An OYM identifier.
- A production record.
- A certification record.
- A production series.
- A certified production organization.
- A certification scope.
- A verification record.

The identifier shall not contain private keys or other secret cryptographic material.

## 7. Public Verification

The OYM Standard Seal should provide a means of independently checking its certification status where technically practical.

Verification may be provided through:

- A Verification QR.
- An NFC element.
- A public identifier.
- A printed verification reference.
- Another approved verification mechanism.

Where the seal provides access to an external verification service, the service should provide sufficient information to establish the relevant certification status.

## 8. Verification Information

A public seal verification record may provide:

- OYM identifier.
- Seal identifier.
- Certified Production Organization.
- Certification Partner.
- Certification identifier.
- Certification scope.
- Applicable OYM Standard version.
- Production information.
- Certification status.
- Seal status.
- Relevant production-series information.

The exact information exposed through public verification shall be defined by the applicable verification specification.

## 9. Prohibited Information

The OYM Standard Seal and its public verification mechanism shall not disclose:

- Private keys.
- Seed phrases.
- Recovery phrases.
- Passwords.
- Authentication credentials.
- Secret cryptographic material.
- Other information that would compromise control of the underlying asset.

## 10. Physical Placement

The seal should be positioned so that it can be inspected without unnecessarily compromising the security of the OYM.

Where the OYM contains sealed private-key information, the seal should not require opening, removing, or damaging the private-key protection.

The applicable product specification may define the precise seal location.

## 11. Tamper Evidence

Where the seal is intended to provide physical tamper evidence, the seal should be designed so that unauthorized removal, replacement, or alteration is reasonably detectable.

Tamper evidence may include:

- Destructive adhesive.
- Security printing.
- Unique serial numbering.
- Holographic elements.
- Microprinting.
- Embossing.
- Material changes.
- NFC or electronic authentication.
- Other approved security features.

No physical security feature should be represented as providing absolute protection against tampering.

## 12. Seal Authenticity

The physical appearance of the OYM Standard Seal alone shall not be treated as conclusive proof of authenticity where public verification is available.

A verifier should use the applicable public verification mechanism to establish:

- Whether the seal identifier is valid.
- Whether the seal is associated with an OYM.
- Whether the production organization was authorized.
- Whether the applicable certification was active.
- Whether the seal has been revoked or invalidated.

## 13. Seal Status

A seal may have a public status associated with it.

Possible statuses may include:

- `Active`
- `Valid`
- `Suspended`
- `Revoked`
- `Invalid`
- `Retired`
- `Unknown`

An implementation shall not represent an unknown or unavailable seal status as valid.

## 14. Revocation

The OYM certification system may revoke or invalidate a seal where appropriate.

Reasons may include:

- Fraud.
- Unauthorized production.
- Counterfeit use.
- Certification revocation.
- Certification expiration.
- Production outside the certified scope.
- Compromise of the seal system.
- Material non-conformity.
- Other circumstances defined by the applicable certification requirements.

Revocation of a seal does not necessarily imply that the physical OYM itself is destroyed or that an underlying asset is invalid.

The effect of revocation depends on the applicable product and certification rules.

## 15. Certification Scope

A seal shall only be used within the scope for which the associated production organization is certified.

The scope may define:

- Product type.
- Production facility.
- Production process.
- Geographic location.
- Applicable OYM Standard version.
- Applicable subordinate specifications.
- Other defined limitations.

Production outside the certified scope shall not be represented as covered by the certification.

## 16. Certification Partner Role

A Licensed Certification Partner may assess compliance and administer certification activities within its authorized scope.

A Certification Partner does not acquire ownership of the OYM Standard Seal merely by becoming a Licensed Certification Partner.

A Certification Partner shall not issue or apply seals to its own production unless an applicable OYM authorization expressly permits such activity.

Temporary production authorization does not automatically provide seal authorization.

## 17. Certified Production Organization Role

A Certified Production Organization may apply the OYM Standard Seal only after satisfying the applicable production, verification, quality, and certification requirements.

The organization shall maintain appropriate records demonstrating that sealed OYMs were produced within the certified scope.

The organization shall prevent unauthorized use of unused, damaged, rejected, obsolete, or invalid seals.

## 18. Unused and Rejected Seals

Unused seals shall be controlled to prevent unauthorized use.

Damaged, rejected, obsolete, or otherwise invalid seals shall be securely segregated or destroyed according to the applicable production-control procedures.

A seal shall not be transferred to an uncertified production organization for use on OYMs.

## 19. Counterfeit or Unauthorized Seals

The reproduction, imitation, modification, or unauthorized use of the OYM Standard Seal is prohibited where such use is not expressly permitted by the applicable OYM trademark, certification, or licensing framework.

Suspected counterfeit or unauthorized seals should be reported through the applicable OYM security or certification reporting channel.

See [`../SECURITY.md`](../SECURITY.md).

## 20. Trademark and Certification Rights

The OYM Standard Seal is separate from the copyright license applicable to the OYM Open Standard.

The Apache License, Version 2.0, does not grant permission to use the OYM Standard Seal.

Use of the seal is governed by the applicable OYM trademark, certification, and seal-use requirements.

See [`../TRADEMARKS.md`](../TRADEMARKS.md).

## 21. Public Registry

The status of organizations authorized to use the OYM Standard Seal shall be reflected in the official OYM Certification Registry where applicable.

See [`../REGISTRY.md`](../REGISTRY.md).

The registry should identify, where applicable:

- Certified Production Organization.
- Certification Partner.
- Certification scope.
- Certification status.
- Seal authorization.
- Applicable standard version.

## 22. Independence of Verification

The seal verification mechanism should support independent verification.

Where technically practical, a verifier should be able to inspect the relevant public information without relying exclusively on information supplied by the producer.

The verification system should not require disclosure of private keys or other secret information.

## 23. Privacy

Public seal verification should minimize unnecessary disclosure of personal information.

Where seal records identify organizations or professional representatives, only information necessary for certification transparency, verification, or legal compliance should be made public.

Personal information processed by OYM-controlled services is governed by the OYM Privacy Policy.

See [`../LEGAL/PRIVACY.md`](../LEGAL/PRIVACY.md).

## 24. Security Requirements

The seal system shall be designed to reduce the risk of:

- Unauthorized reproduction.
- Unauthorized application.
- Counterfeiting.
- Modification.
- Misrepresentation.
- Unauthorized association with an OYM.
- Unauthorized association with a Certified Production Organization.
- False certification claims.

Security controls should be proportionate to the risks associated with the particular OYM product.

## 25. Implementation Independence

This specification defines the meaning and requirements of the OYM Standard Seal without requiring a single physical or technological implementation.

The specific security features, materials, dimensions, artwork, identifiers, encoding formats, and production tolerances may be defined in subordinate seal specifications.

Such specifications may be updated independently where necessary to respond to technological developments or security requirements.

## 26. Future Seal Technologies

The OYM Standard Seal may evolve to support additional authentication technologies, including:

- NFC.
- Secure elements.
- Cryptographic signatures.
- Digitally signed identifiers.
- Tamper-evident materials.
- Optical security features.
- Other technologies approved by OYM.

Future implementations should preserve the core principles of:

- Authenticity.
- Public verifiability.
- Certification traceability.
- Private-key protection.
- Controlled use.
- Clear distinction between certification and intrinsic value.

## 27. Versioning

Each seal implementation shall be interpretable according to the applicable OYM Standard and seal specification version.

Changes to normative seal requirements shall be versioned and documented.

Where a seal implementation becomes obsolete or insecure, OYM may define a migration, replacement, suspension, or revocation procedure.

## 28. Related Documents

- [OYM Open Standard](../STANDARD.md)
- [OYM Certification Framework](../CERTIFICATION.md)
- [OYM Certification Registry](../REGISTRY.md)
- [OYM Verification Specification](verification.md)
- [OYM Value & Sales Specification](value-and-sales.md)
- [OYM Trademark and Standard Seal Policy](../TRADEMARKS.md)
- [OYM Terms of Use](../LEGAL/TERMS.md)
- [OYM Privacy Policy](../LEGAL/PRIVACY.md)
- [OYM Security Policy](../SECURITY.md)

## 29. Version History

| Version | Date | Description |
|---|---|---|
| 1.0 Draft | 2026-08-22 | Initial OYM Standard Seal Specification |
