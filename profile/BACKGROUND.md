# Background — Why AuroraTape exists

## What happened

In January 2026, the [LinearTapeFileSystem](https://github.com/LinearTapeFileSystem/ltfs) project removed all Owners and Members except two IBM employees. There was no prior notice, no warning, and no explanation.

The project was originally established by IBM and had been operated as a genuine open-source project with reasonably transparent decision-making. That ended overnight.

## Who built LTFS

LTFS was created by five developers at IBM. All five have since left the company. One of them — [Atsushi Abe](https://github.com/piste-jp), the author of this document — maintained the project almost single-handedly from 2017 onward, authoring the majority of pull requests, reviewing external contributions, responding to user issues, implementing the LTFS 2.5 format specification, and managing CI and release infrastructure.

None of the five original developers are involved in the current management of the LinearTapeFileSystem repository. This account reflects our perspective. The pull request links below are public, and anyone can read the full discussions to form their own view.

## What led to the removal

Before the removal, a pattern of quality and process issues had been escalating.

### Contaminating the stable branch

A pull request ([#480](https://github.com/LinearTapeFileSystem/ltfs/pull/480)) was submitted that mixed all 123 commits from master into the stable branch. Had it been merged, the stable branch would have been destroyed. The PR was withdrawn only after the issue was caught in review.

### Submitting untested code

A PR adding `strdup` NULL checks ([#523](https://github.com/LinearTapeFileSystem/ltfs/pull/523)) introduced multiple problems discovered during review:

- FreeBSD-specific code modified without testing on FreeBSD
- Unintended changes that broke a previous fix (the author acknowledged "a change from somewhere else got into the PR")
- A circular call to `ltfsmsg` from within `ltfsmsg` itself
- Scattered TODO comments left in submitted code
- Review comments answered with "Working on it," then abandoned

In another PR ([#543](https://github.com/LinearTapeFileSystem/ltfs/pull/543)), reviewer questions — "Did you test this?" and "Is it safe to return immediately for an issue we haven't been able to reproduce?" — went unanswered.

### Bypassing review

A fix for SIGSTOP-related block misalignment ([#552](https://github.com/LinearTapeFileSystem/ltfs/pull/552)) was merged without the maintainer's review, despite a request to open an issue for discussion first.

### Changes that only benefit proprietary builds

A series of pull requests ([#508](https://github.com/LinearTapeFileSystem/ltfs/pull/508), [#509](https://github.com/LinearTapeFileSystem/ltfs/pull/509), [#510](https://github.com/LinearTapeFileSystem/ltfs/pull/510), [#520](https://github.com/LinearTapeFileSystem/ltfs/pull/520)) introduced Windows-related changes across the codebase. These changes could not produce a working Windows build from the open-source code alone — they only functioned when combined with IBM's proprietary code. The result was reduced readability for all open-source users (Linux, macOS, FreeBSD) with no benefit to them. Review feedback on coding style violations, unnecessary Annex K usage, and architectural concerns was not fully addressed before merging.

### Releasing from the wrong branch

Releases v2.4.8.0 and v2.4.8.1 were tagged from the `v2.4.8-windows-support` branch — not from master or v2.4-stable. When this was [pointed out](https://github.com/LinearTapeFileSystem/ltfs/pull/540), it was acknowledged as unintentional.

### Then they removed everyone

Rather than address these quality and process concerns, the remaining IBM members chose to remove the people raising them.

## What this means

The LinearTapeFileSystem repository still exists on GitHub. The code is still available under the BSD license. But the project is no longer governed as an open-source project. It is a code repository under unilateral control, managed by people who did not build the software and have demonstrated they are unable to maintain it to the standard it requires.

AuroraTape was created to ensure this codebase continues to be developed in the open, by the community, for the community.
