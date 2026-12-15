# Klyro mobile: context for agents and reviewers

The Flutter app for iOS and Android that does everything the Klyro portal does, remotely over Tailscale. The work runs as Klyro's track klyro-sh/klyro-mobile#1. Each ticket is one PR.

This file grows as the app is built. klyro-sh/klyro-mobile#2 adds the spec, the build and test commands, the repo layout and the editing rules.

## Pull requests

- One change per PR. The PR body says what changed and why, what was reviewed, the findings declined or deferred with their reason, and what was not verified on a real device.
- Every push to a PR starts an AI review that approves the PR or requests changes, so batch the fixes for a review's findings into one push. **Never comment `@klyro-worker-bee review` in a round where you push a commit**, before or after the push. The push already starts the review, and the comment would run it a second time: it cancels the review already running and pays for another.
- When you answer a review's open findings without pushing a commit (replying in a finding's thread, contesting it, or resolving its thread) while the PR still has "changes requested" or open findings, comment `@klyro-worker-bee review` on the PR as your last step. Do the same when the review failed to run. A reply or a resolved thread starts no review, so without that comment the PR keeps "changes requested" and waits with nobody acting. Any other comment, such as a status note or a reply on an approved PR, needs no review, so do not ask for one.
- Until CI runs the AI review in this repo (it comes with the build and CI ticket, klyro-sh/klyro-mobile#3), the two rules above apply as soon as it does.
