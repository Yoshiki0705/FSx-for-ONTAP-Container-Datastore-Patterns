# AGENTS.md

Patterns for using Amazon FSx for NetApp ONTAP as the data store for
containerized workloads on Amazon ECS and Amazon EKS (EC2 and Fargate),
including workloads replatformed with AWS Transform containerization.

This file is read on every turn and cannot be made conditional, so it is an
index. The material lives in `docs/agent/`, tracked in git; `.kiro/` is
gitignored.

[docs/agent/README.md](docs/agent/README.md) indexes the project conventions,
the output standards (naming, vendor neutrality, public-output safety, JA/EN
parity), the quality gates, and the decision-log / auditor / variance discipline
for multi-step tasks.

## Hub

This repository is a spoke of the Amazon FSx for NetApp ONTAP knowledge hub,
[FSx-for-ONTAP-Adoption-Playbook](https://github.com/Yoshiki0705/FSx-for-ONTAP-Adoption-Playbook).
General ONTAP knowledge (block PV volume limits, multipath, Trident driver
choice) lives there and is cross-linked, not duplicated here. The writing-quality
criteria the `ai-style` gate checks against live on the Hub:
[docs/agent/writing-quality.md](https://github.com/Yoshiki0705/FSx-for-ONTAP-Adoption-Playbook/blob/main/docs/agent/writing-quality.md).

## Primary sources

Before writing a spec, limit or performance figure for FSx for ONTAP, or reporting a condition as
unconfirmed or undocumented, read the AWS
[Quotas](https://docs.aws.amazon.com/fsx/latest/ONTAPGuide/limits.html) and
[Performance](https://docs.aws.amazon.com/fsx/latest/ONTAPGuide/performance.html) pages in full.
Hub notes and past records do not replace them. Procedure:
[docs/agent/primary-sources.md](docs/agent/primary-sources.md).

## Run the gates

```bash
make install   # .venv を固定版で用意
make ci        # cfn-lint + headings + role-labels + ai-style (report-only) + test
```

Never commit VMware or ONTAP credentials, personal names, AWS account IDs, or
support case numbers. Details in
[docs/agent/output-standards.md](docs/agent/output-standards.md).

## Immutability (WORM) features: never enable one on your own judgement

On 2026-08-06 a verification of a documented claim created an FSx for ONTAP SnapLock audit log volume of 128 MiB. The volume, its SVM and the whole file system could not be deleted for a minimum of six months. Privileged delete had already been set to `PERMANENTLY_DISABLED`, and the run produced no usable finding. The rule and the full gate are in the Hub: [Immutability (WORM) features](https://github.com/Yoshiki0705/FSx-for-ONTAP-Adoption-Playbook/blob/6c05716b5ee0e8dae786abdd5889c4e370b66dce/AGENTS.md#immutability-worm-features-never-enable-one-on-your-own-judgement).

- **Do not enable** SnapLock (`SnaplockConfiguration`, `AuditLogVolume`, `PrivilegedDelete`, ONTAP `snaplock` commands), snapshot locking, S3 Object Lock, Glacier Vault Lock, AWS Backup Vault Lock or EBS snapshot lock without an instruction that names the retention value and the widest scope (volume, SVM, file system, account). Verification is not an exemption: the incident was verification work.
- **A missing verification record for these features is a decision, not a gap.** They are kept at the documented tier and are not verified on live resources ([why](https://github.com/Yoshiki0705/FSx-for-ONTAP-Adoption-Playbook/blob/6c05716b5ee0e8dae786abdd5889c4e370b66dce/docs/agent/irreversible-features-not-verified.md)). Do not list them as a backlog item, and do not propose running them when a request says not to.
- **Through an FSx for ONTAP S3 access point**, `PutObjectRetention`, `PutObjectLegalHold`, Object Lock and Object Versioning are listed as not supported ([AWS, read 2027-01-01](https://docs.aws.amazon.com/fsx/latest/ONTAPGuide/access-points-for-fsxn-object-api-support.html)). Immutability is set on the ONTAP side.
- **Before writing "no record" about any of them**, search beyond this repository: the Hub section above, the sibling repositories and the private notes.
