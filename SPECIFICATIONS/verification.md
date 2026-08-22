# OYM Verification Specification

**Status:** Draft  
**Version:** 1.0  
**Applies to:** OYM Open Standard — V1 Draft

## 1. Purpose

This specification defines the technical requirements for verifying an OYM independently of any particular verification-service implementation or operator.

The purpose of the specification is to allow an OYM to be verified using a common, publicly defined verification protocol.

## 2. Protocol Independence

The OYM Verification Protocol shall be implementation-independent.

The protocol shall define:

- The information required for verification.
- The structure and interpretation of verification data.
- The relationship between an OYM public key and its public identifier.
- The information that may be presented to a verifier.
- The rules for determining an OYM verification result.
- The status information associated with an OYM.
- The applicable certification information.

The protocol shall not require a particular website, server, company, database, hosting provider, or other centralized service.

## 3. Verification Implementations

Verification may be provided by:

- The official OYM verification service.
- An OYM-operated verification service.
- An authorized or certified verification implementation.
- An independent implementation.
- Offline or locally operated verification software where technically possible.

Different implementations shall produce materially equivalent verification results when provided with the same valid public OYM information and the same applicable standard and specification versions.

## 4. Verification Service

OYM, Licensed Certification Partners or Certified Production Organizations may operate a public verification service.

The official service may provide additional information such as:

- Print-series information.
- Print date.
- Production information.
- Certification information.
- OYM status.
- Intrinsic-value information.
- Blockchain explorer references.
- Support information.

The existence of a verification service does not make the service itself a mandatory component of the OYM Verification Protocol unless expressly specified by a future normative standard.

## 5. Verification QR

The Verification QR shall contain or reference information sufficient to identify the applicable OYM verification record or public verification information.

The Verification QR shall not contain:

- Private keys.
- Seed phrases.
- Recovery phrases.
- Passwords.
- Other secret cryptographic material.

Where the QR references an external resource, the reference should allow the verifier to identify the relevant OYM without requiring disclosure of secret information.

## 6. Public-Key Information

The verification protocol may use the OYM public key or a cryptographically derived identifier to identify an OYM.

Public-key information may be used for:

- OYM identification.
- Verification.
- Certification lookup.
- Print-series association.
- Public status information.

Public-key information shall not be treated as secret information.

## 7. Private-Key Exclusion

Private keys shall never be required for ordinary public OYM verification.

A public verifier shall not request a private key, seed phrase, recovery phrase, password, or other secret material from a user.

Any verification procedure requiring disclosure of private-key material shall not be considered compliant with the ordinary public OYM verification protocol.

## 8. Verification Result

A verification implementation should clearly distinguish between at least the following conditions where applicable:

- `Verified`
- `Not Verified`
- `Unknown`
- `Invalid`
- `Revoked`

An implementation shall not represent an unavailable or ambiguous result as a successful verification.

## 9. Certification Information

Where an OYM is produced within a certified scope, the verification protocol may provide information relating to:

- Certified Production Organization.
- Production facility.
- Certification Partner.
- Certification identifier.
- Certification scope.
- Applicable OYM Standard version.
- Certification status.

Certification information shall not expose confidential production information or private cryptographic material.

## 10. Status Information

An OYM may have a public status associated with its verification record.

Possible statuses may include:

- `Active`
- `Issued`
- `Revoked`
- `Invalid`

The exact status model shall be defined by the applicable version of this specification.

## 11. Independent Verification

The OYM Open Standard should allow independent parties to verify public OYM information without relying exclusively on infrastructure operated by the OYM organization.

Where technically possible, verification data should be independently reproducible from public information.

The verification protocol should minimize dependence on a single point of failure.

## 12. Blockchain Verification

Where an OYM represents or references value recorded on a blockchain, the verification implementation may provide a reference to the relevant blockchain infrastructure.

The OYM verification protocol does not itself establish ownership of an underlying blockchain asset.

Blockchain-specific verification remains subject to the rules and technical characteristics of the applicable blockchain network.

## 13. Trust Model

A verification result establishes only the properties that the applicable verification mechanism is designed to establish.

For example, successful verification may establish that:

- Public information corresponds to an issued OYM record.
- The applicable production record exists.
- A certification record is associated with the OYM.
- The OYM has a particular public status.

Successful verification does not necessarily establish:

- Physical possession.
- Legal ownership.
- Beneficial ownership.
- Absence of theft.
- Absence of physical tampering unless specifically verified.
- Economic value.
- Solvency of an issuer.
- Regulatory status.
- Validity of an underlying transaction unless specifically verified.

## 14. Privacy

Verification implementations should minimize unnecessary collection of personal information.

Public verification should not require a private key or other secret information.

Where a verification service collects technical or personal information, the operator shall be responsible for complying with its applicable privacy obligations.

The OYM organization's own processing is governed by the OYM Privacy Policy.

## 15. Availability

The protocol should support verification methods that remain useful when an individual verification service is unavailable.

Where possible, public verification data should be capable of independent inspection.

## 16. Versioning

Each verification record shall identify or be interpretable according to the applicable OYM Standard and Verification Specification version.

Changes to the verification protocol shall be versioned and documented.

A verifier should not silently interpret data according to an incompatible specification version.

## 17. Security

Verification systems shall be designed to prevent:

- Disclosure of private keys.
- Unauthorized modification of verification records.
- Misrepresentation of certification status.
- False-positive verification results.
- Unauthorized alteration of public OYM status.

Security-sensitive changes to the verification protocol should undergo appropriate review before adoption.

## 18. Future Extensions

The protocol may be extended to support additional verification mechanisms, including:

- Cryptographic proofs.
- Digitally signed records.
- Decentralized verification.
- Offline verification.
- NFC-based verification.
- Additional blockchain integrations.
- Distributed registries.

Extensions should preserve the principles of:

- Public verifiability.
- Private-key protection.
- Implementation independence.
- Clear status representation.
