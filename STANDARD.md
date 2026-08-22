# OYM Open Standard — V1 Draft

**Status:** Draft  
**Version:** 1.0  
**Organization:** OYM Open Standard  
**Purpose:** Open, independently certifiable standard for the production, verification, and issuance of OYM physical wallets.

---

# 1. OYM Production Standard

## Purpose

The OYM Production Standard defines the minimum physical and procedural requirements for producing an OYM.

## Required Materials

Production shall use approved materials appropriate to the OYM design, including:

- Security paper.
- Scratch foil.
- Card sleeve.
- Replacement eyelets.
- Approved printing and finishing consumables.

Materials shall be controlled for quality and traceability.

## Production Sequence

The standard production sequence is:

1. Prepare and inspect materials.
2. Print the evaluated OYM key pair and verification information.
3. Verify the printed key pair.
4. Secure the designated printed key information with scratch foil.
5. Apply the required stamp or seal.
6. Cut the OYM to specification.
7. Insert the OYM into its sleeve.
8. Validate and charge the OYM.
9. Install the replacement eyelets.
10. Perform final quality control and release.

## Key Security

Private keys shall not be persistently stored by the production system.

Private keys shall exist only for the time required for authorized production and verification and shall be sealed immediately after successful verification.

Public keys may be retained as required for OYM identification, print-series records, and public verification.

A private key shall never be included in public verification systems, production logs, or ordinary production records.

## Quality

Each OYM shall pass the defined production and quality checks before release.

Non-conforming OYMs shall be identified, segregated, and prevented from being released as compliant OYMs.

---

# 2. OYM Print Software & Print Standard

## Purpose

The OYM Print Standard defines the requirements for converting an already evaluated key pair into the physical OYM print.

The printing software shall not be responsible for establishing cryptographic validity; it shall receive an already evaluated key pair from the authorized upstream process.

## Printed Information

The OYM print shall contain:

- The public-key representation.
- The private-key representation.
- An OYM Verification QR code.
- Required production information defined by the applicable OYM layout.

The exact layout and tolerances shall be defined separately so that this standard remains implementation-independent.

## Verification QR

The Verification QR shall contain or reference an identifier derived from the public key.

It shall provide access to a verification service.

The verification service may provide:

- Print-series information.
- Print date.
- Production and certification information.
- OYM status.
- Intrinsic-value information.
- Blockchain explorer reference where applicable.
- Support and other public services.

The Verification QR shall contain:

- Certified producers domain.
- Public key.
- Print-series information.

**no private key or other secret material**.

## Data Handling

The private key shall remain in memory only and shall not be persisted by the printing software.

The public key may be stored with the applicable print-series information.

The print software shall minimize the retention of sensitive production data and shall not create unnecessary copies.

## Printer Requirements

The production printer shall meet the applicable OYM equipment and security requirements, including approved data-retention characteristics and a Certificate of Volatility eg.: HP LaserJet Pro 4201, 4202, 4203, 4301, 4302, 4303.

Where specified by the production environment, printing shall use a direct physical connection and disabled network/wireless interfaces.

---

# 3. OYM Verification & Charging Standard

## Purpose

This standard defines the verification and activation of an OYM after physical production.

## Verification

The verification service shall establish that the public and private key representations printed on the OYM form the intended evaluated pair.

Verification shall occur before final physical sealing of the relevant key material.

A failed or ambiguous verification shall prevent further production.

## Private-Key Protection

After successful verification, the private key shall be sealed immediately according to the Production Standard.

The production system shall not retain a persistent digital copy.

## Charging

Only an OYM that has successfully passed verification and all required physical checks may be charged or activated.

Charging shall establish the OYM's applicable intrinsic value or entitlement.

The resulting status shall be recorded by the authorized system.

## Public Verification

The OYM Verification QR shall provide a public means of checking the OYM's status and associated information.

Where intrinsic value is represented on a blockchain, the verification service shall provide a reference allowing independent inspection through the relevant blockchain infrastructure.

---

# 4. OYM Value & Sales Standard

## Purpose

The OYM pricing model shall distinguish the **cost of producing the physical OYM** from the **intrinsic value represented by the OYM**.

## Production Cost

Production cost may include:

- Materials.
- Labor.
- Equipment.
- Infrastructure.
- Certification.
- Quality control.
- Expected production losses.
- Other directly attributable production costs.

## Intrinsic Value

Intrinsic value is the economic value, entitlement, or other defined value carried or represented by the OYM.

It shall be recorded independently from production cost.

Conceptually:

    OYM Price =
        Production Cost
      + Intrinsic Value
      + Applicable Fees
      + Applicable Taxes

The exact commercial pricing model may vary by OYM product.

## Transparency

Where practical, production cost, intrinsic value, and additional fees shall remain separately identifiable.

## Transaction

Depending the local regulations, the following information shall be recorded:

- Location.
- Date.
- Per transaction: Volume, intrinsic value, exchanged value

---

# 5. OYM Legal and Regulatory Scope

## Purpose

The OYM Open Standard defines a physical wallet and certification standard.

OYM is a physical wallet and certification standard. The legal and regulatory characterization of any particular OYM product depends on its design, issuer, underlying asset, transaction structure, and applicable jurisdiction.

Conformity with the OYM Open Standard does not by itself establish the legal or regulatory status of a particular OYM product.

OYM certification does not constitute regulatory authorization, financial approval, or a determination that a particular OYM product is exempt from applicable laws or regulations.

# 6. OYM Certification Standard

## Purpose

The OYM Certification Standard defines how compliance with the OYM Open Standard is independently assessed.

The certification system consists of:

    OYM Open Standard
            ↓
    Licensed Certification Partner
            ↓
    Certified Production Organization
            ↓
    Compliant OYM

## Certification Partners

The OYM Open Standard organization may license independent organizations as **OYM Certification Partners**.

Certified partners shall be competent and sufficiently independent to perform:

- Documentation review.
- Facility and equipment inspection.
- Process audits.
- Security checks.
- Product sampling.
- Quality-control verification.
- Corrective-action assessment.

Only active partners listed in the official OYM registry may issue OYM certifications.

## Certification Partner Independence

The OYM certification model separates certification activities from certified production activities.

A Licensed Certification Partner is not automatically a Certified Production Organization and shall not certify its own production.

This separation is intended to preserve the independence and credibility of conformity assessment.

## Temporary Certification Partner Production Authorization

During the initial development, testing, and validation of the OYM certification system, a Licensed Certification Partner may exceptionally be granted a temporary authorization to perform limited production activities.

Such authorization exists solely to allow the OYM Open Standard, production procedures, verification procedures, security controls, quality controls, and certification model to be tested and strengthened before an independent Certified Production Organization is available.

A temporary production authorization:

- Does not constitute Certified Production Organization status.
- Does not permit self-certification.
- Does not permit certification of another producer unless separately authorized.
- Does not permit use of the OYM Standard Seal unless expressly authorized.
- Shall be limited in purpose and duration.
- Shall be publicly recorded in the OYM Certification Registry.

Production performed under a temporary authorization shall not be represented as certified production.

The current status and scope of any temporary authorization shall be maintained in the official OYM Certification Registry.

See [`REGISTRY.md`](REGISTRY.md).

## Certification

Certification shall apply to a defined organization, facility, process, and scope.

The certification partner shall verify conformity with the applicable OYM Standard and issue a unique certification identifier.

Certification shall be periodically reviewed and may be suspended or revoked in case of significant non-conformity.

## Quality Assurance

Certification shall be based on objective evidence and classical quality-control principles.

Certified organizations shall maintain procedures for:

- Inspection.
- Traceability.
- Non-conformity management.
- Corrective action.
- Production records.
- Periodic quality control.

---

# 6A. OYM Legal and Custody Principles

## Purpose

This section defines principles concerning the legal and operational role of an OYM and the OYM certification system.

## Non-Custodial Production

Production, certification, and physical issuance of an OYM shall not, by themselves, constitute custody of the underlying cryptographic assets.

A producer shall not require possession of a customer's private key for ordinary production, certification, or issuance.

The OYM production process shall be designed so that private-key material is not retained by the producer after the authorized production process.

## Certification Meaning

OYM certification certifies conformity with the applicable OYM production and process requirements.

Certification does not by itself certify:

- the economic value of an OYM;
- the solvency of a producer;
- the ownership of an OYM;
- the ownership of underlying cryptographic assets;
- the legality of a particular transaction;
- the future value of any represented asset;
- the financial suitability of an OYM for a particular person.

## Independent Organizations

OYM Certification Partners and Certified Production Organizations are independent organizations unless expressly stated otherwise.

Certification does not create an agency, employment, partnership, fiduciary, or custodial relationship with the OYM Open Standard organization.

## Applicable Law

OYM implementations and commercial activities remain subject to the laws and regulations applicable to the relevant organization, product, transaction, customer, and jurisdiction.

Conformity with the OYM Open Standard does not constitute regulatory authorization.

# 7. OYM Standard Seal

## Purpose

The OYM Standard Seal provides a physical indication that an OYM was produced under a certified OYM process.

The seal may be implemented as:

- Security label.
- Stamp.
- Printed mark.
- Embossing.
- NFC.
- Other approved authentication technology.

The final seal specification shall be defined separately.

## Use

The seal may only be applied to OYMs produced within the certified scope and which have passed the required quality and validation procedures.

Each seal should be uniquely identifiable where technically practical.

The seal may provide access to certification information through the OYM verification service.

## Meaning

The OYM Standard Seal certifies the **production process**, not the intrinsic value of the OYM.

It indicates that the OYM was produced under a process certified against the OYM Open Standard.

---

# 8. OYM Open Standard Governance

The OYM Open Standard organization shall maintain:

- The current OYM standards.
- Technical specifications.
- Certification requirements.
- Certified Certification Partners.
- Certified Production Organizations.
- Seal specifications.
- Version history.

The standards shall be publicly available and version controlled.

Certification shall always reference the applicable standard version.

Changes shall follow a documented revision process.

The OYM Open Standard shall favor **clear, testable requirements while remaining implementation-independent wherever possible**. Technical details that are likely to evolve shall be maintained in subordinate specifications rather than unnecessarily fixed in the core standard.

## Core Principle

> **OYM defines an open production standard; independent licensed partners verify conformity; certified producers manufacture compliant OYMs; and the OYM Standard Seal provides a publicly verifiable indication of certified production.**