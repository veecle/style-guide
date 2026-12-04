# Veecle Style Guide

This repository contains the Veecle Style Guide, built with [mdBook](https://rust-lang.github.io/mdBook/).

## Dependencies

The only required tooling is mdBook, commonly available from package managers or see https://rust-lang.github.io/mdBook/guide/installation.html.
A Nix flake is provided.
If you use Nix, run `nix develop` to enter the development shell.

Markdown files are formatted with [`mdslw`](https://github.com/razziel89/mdslw), which is included in the development shell and checked by `nix flake check`.

## Common Commands

```bash
# Serve the book locally with live reload.
mdbook serve

# Build the book.
mdbook build

# Clean build artifacts.
mdbook clean

# Format the Markdown files.
mdslw --mode=format .

# Run all checks, including the Markdown formatting.
nix flake check
```

### Viewing the Built Book

The rendered book is also available as the `book` flake output, to check the result of local changes without mdBook installed:

```bash
# Linux, use `open` instead of `xdg-open` on macOS.
xdg-open "$(nix build .#book --no-link --print-out-paths)/index.html"
```

To read the published version without a checkout, use `github:veecle/style-guide#book` instead of `.#book`.

## Using Shared AI Agent Guidelines

This repository provides reusable AI agent guidelines that can be referenced across all Veecle projects without duplicating content in each repository.

### Setup for Developers

1. Clone this repository on your development machine (the path given is just an example, it just must be consistent between these steps):
   ```bash
   git clone https://github.com/veecle/style-guide ~/sources/veecle/style-guide
   ```

2. Reference the shared guidelines from your AI agent configuration, e.g. using the `@` syntax for Claude Code:

   ```markdown
   # Development Practices

   Read @~/sources/veecle/style-guide/.agents/rules/shared/AGENTS.md for Veecle development practices.
   ```

### Claude Review Workflow

To enable automated Claude reviews on pull requests in your repository:

1. Copy the workflow file to your repository:
   ```bash
   cp ~/sources/veecle/style-guide/.github/workflows/claude-review.yaml .github/workflows/
   ```

2. Authentication uses [Workload Identity Federation](https://platform.claude.com/docs/en/manage-claude/wif-providers/github-actions): the workflow exchanges its GitHub Actions OIDC token for a short-lived Anthropic access token, so no API key secret is needed.
   The federation rule and the `ANTHROPIC_CLAUDE_REVIEW_FEDERATION_RULE_ID`, `ANTHROPIC_ORGANIZATION_ID` and `ANTHROPIC_CLAUDE_REVIEW_SERVICE_ACCOUNT_ID` variables are configured at the organization level, so no per-repository setup is required.
   If your repository still has an `ANTHROPIC_API_KEY` secret from the previous setup, remove it.

The review workflow:

- Automatically triggers on opened and ready-for-review pull requests
- Can be requested on any pull request, by starting a comment with `/claude-review`, any additional message provided will be included in the prompt, for example:
  ```
  /claude-review with extra focus on the public API consistency
  ```
- Injects the shared guidelines from this repository into Claude via system prompts

The `claude-review.yaml` template only calls the [reusable workflow](.github/workflows/reusable-claude-review.yaml) from `main` of this repository, which contains all the logic.
The federation rule should pin the `job_workflow_ref` claim to `veecle/style-guide/.github/workflows/reusable-claude-review.yaml@refs/heads/main`, so only jobs defined in that workflow can obtain Anthropic tokens.
Updates to the reusable workflow apply to all repositories without changing their copy of the template.
