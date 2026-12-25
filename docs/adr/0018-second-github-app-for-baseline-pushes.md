# Hermes pushes the baseline run through a second GitHub App

In the **baseline run**, Hermes pushes code and opens its pull request as a second private GitHub App, installed only on `Greg-T8/NewsAggregator` with Contents write, Pull requests write, and the mandatory Metadata read. The issues app in [ADR 0013](0013-hermes-github-app-for-issue-access.md) is unchanged. Contents write covers every branch, so rulesets limit the app to branches under `baseline/`, which only it and the repository admin, who is the human owner, can create, update, or delete. The app cannot change any other branch or any tag. [ADR 0019](0019-t3-code-vm-with-its-own-push-app.md) lists who can change which branches.

The app is suspended except while the baseline run is being worked on, because Hermes also hands off the T3 Code run and the baseline result must not change before it is scored.

## Considered Options

- **Extending the issues app to both repositories**: rejected because an installation has one set of permissions for all its repositories. Hermes would also gain write access to the approved contracts here, held back only by the token script.
- **Deploy key**: rejected because it cannot open a pull request and does not expire on its own.
- **Protecting `main` only**: rejected because Hermes could still change or delete the other run's branch.
- **Leaving push access on for the whole trial**: rejected because the baseline branch could change after its result is posted.
- **Approving each push**: rejected because every approval during the run would count as an **intervention** against the baseline.

## Consequences

- The private key is held as in ADR 0013: a separate OS user has it, and a second `sudo` rule lets Hermes's OS user run only the script that mints a 1-hour token. A wrapper passes the token to `git push` and `gh` without printing it or saving it in the remote URL or Git configuration. Hermes could still read its own token, so the wrapper is a guardrail; the app's permissions, the rulesets, and suspension are the locks.
- Without the Workflows and Administration permissions, Hermes cannot change GitHub Actions files or the rulesets.
- GitHub's documentation says the rulesets stop pushes but does not say that they stop merges. [A test with a throwaway app](https://github.com/Greg-T8/AgentOrchestrator/issues/24) showed that they stop both, and records the settings that worked. A test with Hermes's own token is still a **readiness gate** before the baseline run. Pushing to `main`, merging a pull request into `main`, pushing to a branch outside `baseline/`, and pushing a tag must all fail. Pushing under `baseline/` and opening a pull request must succeed, and both must fail once the app is suspended.
- The human owner unsuspends the app as part of starting the baseline run and suspends it once the first **worker result** is posted. It is unsuspended again only for rework, a replacement run, or the baseline path's **interruption drill**. The app and its key are deleted once both the trial and the Azure **canary task** have ended, because the specialist's isolation test needs a real key to test against ([ADR 0015](0015-separate-os-user-for-the-azure-specialist.md)).
- Commits carry the app's bot identity as author, never the human owner's.
- The rulesets do not limit a worker signed in as `Greg-T8`, who bypasses them. T3 Code therefore runs where no such login exists and pushes as its own app (ADR 0019).
- Hermes can still read the other run's public branch, so the contract rule in [ADR 0012](0012-pilot-in-the-public-news-aggregator-repository.md) stays.
