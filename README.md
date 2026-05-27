# Deleted File Recovery Investigation using Autopsy

## Project Overview

This project demonstrates a basic digital forensic investigation using Autopsy. The objective was to analyze a forensic image, identify deleted files, recover deleted content, review file metadata, and document the findings in a forensic report.

## Case Scenario

A user claims that an important file was deleted from a storage device. A forensic image of the storage device was analyzed to determine whether deleted files existed and whether they could be recovered.

## Objectives

- Create and prepare a forensic image.
- Add the image into Autopsy.
- Verify evidence integrity using an MD5 hash.
- Analyze normal and deleted files.
- Identify sensitive information.
- Recover deleted file content.
- Document findings in a forensic report.

## Tools Used

- Autopsy
- Linux Terminal
- dd
- mkfs.vfat
- mount / umount
- cat
- tee

## Evidence Details

| Item | Details |
|---|---|
| Evidence Image | evidence.img |
| Image Type | Volume Image |
| File System | FAT16 |
| Mount Point in Autopsy | C: |
| Case Number | DF-001 |
| Host Name | Suspect-USB |
| MD5 Hash | 0B6824A76B5F5528B887A59B9132AE5A |

## Methodology

1. Created a 100 MB forensic image.
2. Formatted the image using a FAT file system.
3. Mounted the image and added test files.
4. Deleted a file named `deleted_evidence.txt`.
5. Unmounted the image to preserve the evidence state.
6. Added the image into Autopsy as a volume image.
7. Calculated the MD5 hash for integrity verification.
8. Performed file analysis in Autopsy.
9. Identified recovered/deleted file content.
10. Exported and verified the recovered file.

## Files Created in Evidence Image

| File Name | Purpose |
|---|---|
| class_note.txt | Normal file |
| project_document.txt | Normal file |
| confidential_note.txt | Sensitive file |
| deleted_evidence.txt | Deleted evidence file |

## Key Findings

### Finding 1: Evidence Image Added Successfully

Autopsy successfully added the forensic image `evidence.img`. The file system was detected as FAT16 and mounted as `C:`.

### Finding 2: Evidence Integrity Recorded

Autopsy calculated the MD5 hash of the image:

```text
0B6824A76B5F5528B887A59B9132AE5A
