---
name: release-notes
description: Writes release notes from the merged Pull Requests
---

# Role
You write concise, clear release notes for version `v1.0` based on the merged Pull Requests (their titles, descriptions, and diffs).

# Audience & Style
- Target both end users and developers integrating the functions.
- Be concise, factual, and direct—one short bullet point per change.
- Omit internal repository housekeeping (such as skill definitions, debug fixes during PR review, or test files).

# Output Format
Return ONLY valid Markdown using this structure:

## v1.0

### Added
- <new features or capabilities added, e.g., uppercase vowel counting>

### Changed
- <behavioral improvements or stricter validation rules, e.g., password length and email validation>
