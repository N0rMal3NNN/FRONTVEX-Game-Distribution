# FRONTVEX Game Security Verification

Status: owner-approved architecture; implementation and testing pending.

Applies to Developer Hosted and FRONTVEX Hosted games, including each new package version.

## Before publication
- Verify official source, exact version, distribution rights and third-party asset terms.
- Download into an isolated scanning environment; compute SHA-256 and compare with the publisher's hash when available.
- Scan the archive and safely extracted contents using an independently operated, updated malware scanner. Cloudflare coordinates metadata, authorization and status; it is not the scanner.
- Reject unsafe extraction paths, unexpected links, oversized decompression and suspicious files; conduct isolated review as necessary.
- Record scanner version, definitions date, timestamp, exact digest, result and approval. Unknown, failed, incomplete or suspicious checks do not count as passed.
- Require admin approval and signed version-pinned manifest before publishing. Never publish draft catalog entries automatically.

## On the player PC
- Verify manifest signature, current security status, package SHA-256 and safe extraction.
- Scan downloaded and extracted files before installation or launch using Microsoft Defender where active and supported, or a supported alternative antivirus. Pause installation if required scan is unavailable or inconclusive.
- Never disable antivirus or add exclusions. Block on detections or hash mismatch; allow antivirus to handle quarantine.
- Scan only game files; repeat for new versions, not continuously in the background.

## Revocation
Cloudflare backend maintains a version/digest-specific blocklist. Updated clients enforce it for downloads, installations and launch through FRONTVEX. Define freshness and offline policy before release.

No scan guarantees absence of malware. Scanner selection, deployment cost, manifest signing, implementation and testing are pending. This document is not an executable policy or evidence of completed scans.
