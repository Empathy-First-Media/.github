# Contributing

Open an issue or pull request with enough context to reproduce a problem, evaluate
a proposal, or review a change. Report incomplete information honestly; a bug
report does not require a successful reproduction, a completed test run, or access
to internal systems.

## Establish scope

Use the repository's own contribution guidance and agent instructions when they
exist. Before changing a system, verify the actual repository, account/workspace,
revision, environment, and authorization relevant to the task.

Identify the accountable business or project separately from the client or tenant
served. Use the existing authoritative source record and identifiers. A GitHub
organization name or repository name does not establish client ownership or
authorize access to that client's resources.

Include only information approved for the issue or PR's visibility. Keep
credentials, personal data, confidential client details, and private infrastructure
references out of public records. If evidence must remain private, state
"private scope - maintainer verification needed" and arrange verification through
the repository's approved private channel. If no suitable channel is documented,
ask a maintainer how to provide it without posting the details.

Use "unknown - admission needed" when scope or ownership is unresolved.
Maintainers can accept and triage the report while resolving those details; agents
must resolve them before making a scoped external mutation.

## Reuse existing work

Search relevant open and closed issues and pull requests before creating duplicate
work. Link the existing record when appropriate and describe the search result.
If access or context prevented a search, say so.

For automation proposals, identify the existing owning service, integration, and
schedule before adding another. Reuse maintained vendor mechanisms and the
repository's supported SDKs, CLIs, task runners, and templates. Do not create a
parallel registry or replace existing entity identifiers as part of intake.

## Make reviewable changes

Read current repository instructions, inspect uncommitted work, and isolate your
change on a branch. Preserve work owned by other contributors. Keep the change
bounded and open a pull request with the problem, behavior change, affected
environment, and material limitations.

Use the repository's project-scoped toolchain and meaningful checks. Record the
tested revision, command or workflow, result, and relevant evidence. Clearly
separate checks that passed from checks that were skipped, blocked, or only
proposed. A submitted request, configuration file, or health probe alone does not
establish that an end-to-end operation succeeded.

## Design repeatable automation

For external mutations, establish the authoritative target identity and reuse the
existing business-operation identity. Keep transport delivery IDs separate:
different deliveries can refer to the same business operation. Define what happens
on duplicate delivery, concurrent execution, partial failure, and response loss.

A timeout does not prove an upstream action stopped. Reconcile the destination
before retrying an uncertain mutation. Expiring a worker lease must not discard
the identity of an unresolved operation. Use the existing workflow and persistence
owner for these guarantees.

State acceptance criteria, stop conditions, required permissions, and rollback
or compensation where applicable. Some effects cannot be reversed; identify
recovery prerequisites before execution. After a write, read back the intended
state or verify an appropriate provider receipt. These details can be "not
applicable" for changes without external effects.

## What these defaults provide

GitHub displays supported default community health files from this public
`.github` repository when a repository has no corresponding local file. Existing
repository-specific templates and guidance take precedence. If a repository has
valid issue templates or a template configuration in its own
`.github/ISSUE_TEMPLATE` folder, GitHub does not use this default issue-template
folder.

These are intake and review aids. Issue forms become editable Markdown issue
bodies; required fields are web-form validation, not API authorization or workflow
enforcement. The issue API accepts a title and an optional body, so automation
must validate its own inputs and policy. PR templates do not enforce merge rules.

Defaults are not copied into repository clones. This mechanism does not propagate
`AGENTS.md`, `CODEOWNERS`, or workflow execution into other repositories. Configure
those features through their own supported mechanisms and review processes.

See GitHub's [default community health files](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file),
[issue form syntax](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/syntax-for-issue-forms),
[form validation](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/syntax-for-githubs-form-schema),
and [issue API](https://docs.github.com/en/rest/issues/issues#create-an-issue)
documentation for the platform behavior.
