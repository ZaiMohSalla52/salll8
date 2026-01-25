# Dataset Philosophy

This repository treats datasets as structured research artifacts. Each record should carry provenance, verification context, and enough metadata to audit or reproduce the collection.

## Normalization
- Normalize company names and locations to avoid duplicates.
- Use consistent enums for employment types and verification status.
- Store timestamps in ISO 8601 format with timezone.

## Source attribution
- Each record should include a source URL and source type.
- Capture the publication date separately from the capture date.
- Maintain notes for any interpretation or transformation applied.

## Deduplication
- Use stable identifiers (source URL + title + date) for de-dup checks.
- Keep a record of duplicate merges and the chosen canonical entry.

## Verification flags
- Track verification status (unverified, source-verified, cross-verified).
- Record what evidence supports each status.

## Ethics and privacy
- Do not collect sensitive personal data.
- Avoid storing personal contact details unless publicly published and necessary for validation.
- Follow applicable data protection guidance and respect platform terms.

