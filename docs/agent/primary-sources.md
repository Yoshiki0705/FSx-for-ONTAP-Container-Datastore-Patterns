# AWS primary sources to read first

Before writing a spec, limit, or performance figure for Amazon FSx for NetApp ONTAP, or before reporting a condition as "unconfirmed" or "not documented", read the two pages below in full. Do not rely on Hub notes or past records and then report something as unconfirmed without opening the primary source.

| Page | Why read it |
|---|---|
| [Quotas](https://docs.aws.amazon.com/fsx/latest/ONTAPGuide/limits.html) | Upper limits on the number of file systems, volumes, snapshots, SVMs, and S3 Access Points. The limits that change only when you use S3 Access Points are sub-items under the "Maximum number of volumes" row of the table. |
| [Performance](https://docs.aws.amazon.com/fsx/latest/ONTAPGuide/performance.html) | Baseline and burst values for network and disk per throughput capacity, and the differences by generation and Region. Use it as the reference ceiling when reading measurement results. |

## Steps

1. Read both pages in full. Do not use a search excerpt as evidence.
2. If the body of a `.html` page comes back nearly empty, fetch the same URL with `.md` at the end instead. On 2026-12-25, `performance.html` returned 108 bytes and the `.md` version about 28 KB.
3. Record the date you read the pages in the environment section or body of the document you are writing.
4. For a condition you are asked about, check the wording of the matching row on the page before answering. Table rows have sub-items in the form "When using ...", so do not stop reading partway through a row.
5. If a condition is not written on the page, write "not stated on the page" with the date you read it.
6. Check specification claims and measurement results against the AWS User Guide, API Reference, AWS Blog, and What's New.

## What was missed

On 2026-12-25, the condition under which the volume-count limit drops when S3 Access Points are used was reported as "unconfirmed", based only on a Hub constraint note. The Quotas page lists a separate value for the case where S3 Access Points are used, in the "Maximum number of volumes" row. The cause was not opening the Quotas page. This repository links to the Hub for general ONTAP knowledge (such as volume limits for block PVs), so it does not copy the numbers. Read the matching row on the Quotas page instead.
