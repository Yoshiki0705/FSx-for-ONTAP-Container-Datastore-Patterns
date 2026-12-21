# Changelog

Notable corrections to the verification record and the use-case map. Follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/). A correction to an
earlier statement is recorded here so that a reader who acted on it can see what
changed.

## [Unreleased]

### Fixed

- **Three statements that the official AWS documentation no longer supports were updated, with the read date 2026-12-21 (Japanese and English; no heading renamed, no measured value changed).**
  1. NVMe/TCP: the verification record (section 9.1, the NVMe/TCP row) now says that NVMe/TCP is available on second-generation and third-generation file systems with six or fewer HA pairs ([Provisioning NVMe/TCP for Linux](https://docs.aws.amazon.com/fsx/latest/ONTAPGuide/provision-nvme-linux.html)). It said second generation only. The tested file system is first generation, so the row stays `[Not measured]`.
  2. The 491-volume limit with S3 Access Points: the use-case map (the new-user paragraph, checklist item 8 and the limits table) now says 491 applies to first generation and to second and third generation with one HA pair; 975 at two HA pairs and 903 at 12 pairs are unchanged ([quotas](https://docs.aws.amazon.com/fsx/latest/ONTAPGuide/limits.html)). It named second generation only.
  3. The service account token in isolated pods: the verification record (section 9.1) no longer says that the documentation states the token is not copied into the sandbox. The current pages do not contain that sentence. They say that isolated mode does not require a Cedar policy and that without one the sandbox applies a permissive built-in default ([Run a pod in confidential mode](https://docs.aws.amazon.com/eks/latest/userguide/sandboxing-confidential-setup.html), [Pod Identity and credentials](https://docs.aws.amazon.com/eks/latest/userguide/sandboxing-metadata-credentials.html)). The observation (the IRSA token was present in an isolated pod with no policy, 2026-11-12, one observation) is unchanged and still `[Tested]`; a configuration with a policy remains untested.

### Added

- **Section 9.1 of the verification record gains four documented details, read on 2026-12-21:** the AWS Containers Blog and Compute Blog posts on Nitro Sandboxes and what they say about CSI volumes and storage, the four throttle annotation names with their defaults ([Resource isolation and throttling](https://docs.aws.amazon.com/eks/latest/userguide/sandboxing-resource-isolation.html)), and the CNCF announcement and venue of KubeCon + CloudNativeCon North America 2026. They are `[Documented]`; nothing was run for them.
