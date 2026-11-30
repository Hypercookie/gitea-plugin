<!-- Keep a Changelog guide -> https://keepachangelog.com -->

# Gitea Changelog

## [Unreleased]

## [1.2.5-252] - 2026-11-30

- Changelog update - `v1.2.1` by @github-actions[bot] in https://github.com/Hypercookie/gitea-plugin/pull/77
- Changelog update - `v1.2.2` by @github-actions[bot] in https://github.com/Hypercookie/gitea-plugin/pull/81
- Changelog update - `v1.2.3` by @github-actions[bot] in https://github.com/Hypercookie/gitea-plugin/pull/86
- Changelog update - `v1.2.4` by @github-actions[bot] in https://github.com/Hypercookie/gitea-plugin/pull/98
- Add a CI gate check and start builds for changelog PRs by @Hypercookie in https://github.com/Hypercookie/gitea-plugin/pull/101
- Publish from the protected marketplace environment by @Hypercookie in https://github.com/Hypercookie/gitea-plugin/pull/102
- Release 1.2.5 by @Hypercookie in https://github.com/Hypercookie/gitea-plugin/pull/103

## [1.2.4-252] - 2026-11-25

- Support new IntelliJ Platform and Gitea versions by @github-actions[bot] in https://github.com/Hypercookie/gitea-plugin/pull/78
- Release automatically when the version is raised by @Hypercookie in https://github.com/Hypercookie/gitea-plugin/pull/95
- Mark pull request files as viewed by @Hypercookie in https://github.com/Hypercookie/gitea-plugin/pull/96
- Bump ossf/scorecard-action from 2.4.1 to 2.5.0 by @dependabot[bot] in https://github.com/Hypercookie/gitea-plugin/pull/92
- Bump actions/upload-artifact from 4.6.1 to 7.0.2 by @dependabot[bot] in https://github.com/Hypercookie/gitea-plugin/pull/89
- Bump org.jetbrains.intellij.platform.settings from 2.19.0 to 2.20.1 by @dependabot[bot] in https://github.com/Hypercookie/gitea-plugin/pull/94
- Bump actions/checkout from 4.2.2 to 7.0.1 by @dependabot[bot] in https://github.com/Hypercookie/gitea-plugin/pull/91
- Bump github/codeql-action from 3 to 4 by @dependabot[bot] in https://github.com/Hypercookie/gitea-plugin/pull/90
- Bump gradle-wrapper from 9.8.1 to 9.9.1 by @dependabot[bot] in https://github.com/Hypercookie/gitea-plugin/pull/93
- Release 1.2.4 by @Hypercookie in https://github.com/Hypercookie/gitea-plugin/pull/97

## [1.2.3-252] - 2026-11-10

- Add in-IDE error reporting by @Hypercookie in https://github.com/Hypercookie/gitea-plugin/pull/80
- Prepare release 1.2.3: highlight multi-line comments, suggestions and MCP by @Hypercookie in https://github.com/Hypercookie/gitea-plugin/pull/83
- Name the plugin "Gitea pull requests & MCP" by @Hypercookie in https://github.com/Hypercookie/gitea-plugin/pull/84
- Use the new plugin name in the README by @Hypercookie in https://github.com/Hypercookie/gitea-plugin/pull/85

## [1.2.0-252] - 2026-11-05

- Changelog update - 1.1.1 by @Hypercookie in https://github.com/Hypercookie/gitea-plugin/pull/68
- Add review mode to the Gitea MCP tools by @Hypercookie in https://github.com/Hypercookie/gitea-plugin/pull/70
- Hide Gitea MCP tools when the MCP setting is off by @Hypercookie in https://github.com/Hypercookie/gitea-plugin/pull/69
- Add file filters to the pull request overview by @Hypercookie in https://github.com/Hypercookie/gitea-plugin/pull/71
- Update README to the latest state by @Hypercookie in https://github.com/Hypercookie/gitea-plugin/pull/72
- Release 1.2.0 by @Hypercookie in https://github.com/Hypercookie/gitea-plugin/pull/74
- Don't fail the release when the changelog PR can't be created by @Hypercookie in https://github.com/Hypercookie/gitea-plugin/pull/73

### Added

- File filters in the pull request overview: changed locally, unresolved/pending/my comments, change type and file type
- Review mode for the MCP tools: `gitea_add_pending_review_comment`, `gitea_get_pending_review`, `gitea_discard_pending_review` and `gitea_submit_pending_review` queue inline comments (shared with the IDE's own pending review) and submit them as one review with Approve, Comment or Request changes.

### Changed

- The Gitea MCP tools are now off by default, including the read tools: turn on "Offer Gitea tools to the IDE's MCP server (read-only)" under Settings | Version Control | Gitea | Features. Turning it off removes the tools from Exposed Tools and from MCP clients without a restart. "Also allow changing pull requests" (comments, replies, resolving, reactions, reviews, review mode) is a second switch under it, also off by default.

## [1.2.0] - 2026-11-05

### Added

- File filters in the pull request overview: changed locally, unresolved/pending/my comments, change type and file type
- Review mode for the MCP tools: `gitea_add_pending_review_comment`, `gitea_get_pending_review`, `gitea_discard_pending_review` and `gitea_submit_pending_review` queue inline comments (shared with the IDE's own pending review) and submit them as one review with Approve, Comment or Request changes.

### Changed

- The Gitea MCP tools are now off by default, including the read tools: turn on "Offer Gitea tools to the IDE's MCP server (read-only)" under Settings | Version Control | Gitea | Features. Turning it off removes the tools from Exposed Tools and from MCP clients without a restart. "Also allow changing pull requests" (comments, replies, resolving, reactions, reviews, review mode) is a second switch under it, also off by default.

## [1.1.1-252] - 2026-11-05

- Publish to Marketplace only when a token is configured by @Hypercookie in https://github.com/Hypercookie/gitea-plugin/pull/66
- Expose Gitea pull request tools through the IDE's MCP server by @Hypercookie in https://github.com/Hypercookie/gitea-plugin/pull/67
- Make suggestions easier to apply and limit them to one per comment by @Hypercookie in https://github.com/Hypercookie/gitea-plugin/pull/64

### Added

- Gitea tools for the IDE's MCP server (Settings | Tools | MCP Server), so AI assistants can work with pull requests: list and search them, read details, files, commits, timeline, checks, review threads, comments and reactions, and comment, reply, resolve threads, react and submit reviews. The plugin still works without the MCP Server plugin. Changing pull requests is off by default; turn it on under Settings | Version Control | Gitea | Features.

## [1.1.1] - 2026-11-04

### Added

- Gitea tools for the IDE's MCP server (Settings | Tools | MCP Server), so AI assistants can work with pull requests: list and search them, read details, files, commits, timeline, checks, review threads, comments and reactions, and comment, reply, resolve threads, react and submit reviews. The plugin still works without the MCP Server plugin. Changing pull requests is off by default; turn it on under Settings | Version Control | Gitea | Features.

## [1.1.0] - 2026-11-03

### Added

- Support for IntelliJ 2026.3 (build 263), as a separate plugin archive: 2026.3 moved the version control modules the plugin depends on.
- Experimental, off by default (Settings | Version Control | Gitea | Experimental): multi-line review comments. Select lines and use Add Comment on Selected Lines; the range is stored as a hidden marker in the comment, which Gitea hides, and shown as a highlighted range in the editor and diffs. Others' ranges are always shown as a "Lines 3-5" label.
- Experimental, off by default: code suggestions. A Suggest Change button starts a comment with a suggestion block; other plugin users get an Apply button under it that replaces the lines in the local file (one undo step, refused if the original code has changed). Plain suggestion blocks typed in the Gitea web UI get an Apply button too, and a comment can hold one suggestion.
- Delete your own comments, in the editor and the timeline, with a confirmation.
- Select in Changes Tree action in the pull request diff, to find the diffed file in the changes tree.

### Changed

- The pull request diff tab is named after the current file instead of the pull request, and follows you when you step to another file.
- Editing your own comment hides the plugin's hidden markers and keeps them on save.
- Resolve and Reply on review comments are hidden on Gitea servers that lack them (resolving needs Gitea 1.26, replying 1.27) instead of failing.
- Tested with Gitea 1.24 to 1.27 and 28.1.

### Fixed

- Review comments no longer show on the wrong line, or without an "outdated" marker, when lines were added or moved after the commit that last changed the commented line.

## [1.0.0] - 2026-10-16

### Added

- Settings to turn off the commit checks column, review comments in the editor, reactions, the pull request suggestion after a push and reloading on window focus; turning a feature off also stops its requests.
- An opt-in debug widget in the status bar that counts the Gitea API requests sent since the IDE started.
- Code blocks in review comments in the editor: Apply and Copy icon buttons on hover; Apply replaces the commented line with the block (greyed out, with the reason, where the file can't be edited).
- Shift+Cmd+Enter (Shift+Ctrl+Enter on Windows and Linux) posts a new review comment as a single comment; Cmd+Enter still starts or adds to the review.

### Changed

- Supports IDE builds 252 to 262 (2025.2 to 2026.2); 2026.3 support follows in a later version.
- Review comments in the editor widen to fit their longest code line, up to the editor's width; wider code scrolls sideways instead of being cut off.
- Code blocks in the pull request timeline scroll sideways and have a Copy button on hover, and timeline comments always fit the view's width instead of being cut off on the right.
- Code blocks typed in a comment field keep completion and highlighting for their language but no longer show errors for code that isn't a complete file (such as a Java statement outside a class).
- Comment inputs no longer show the "Enter to add a new line" hint.
- Far fewer Gitea API requests: coming back to the IDE reloads pull request data at most every two minutes and keeps reaction lists fetched in the last five; the background comment check only fetches the comments of reviews that changed; commits, changed files and reviews are fetched once and shared by the views that show them; git events at an unchanged HEAD no longer fetch the pull request each time; paged lists no longer ask for an empty page after the last one.
- The Gitea Commit Checks column in the Git log is off by default, since it sends one request per commit shown; turn it on under Settings | Version Control | Gitea.
- The debug request counter's tooltip lists the most requested endpoints.

### Fixed

- Start Review, Add Single Comment, Reply and Comment stay disabled, and their shortcuts do nothing, until the comment has text other than whitespace.

## [0.1.0-beta] - 2026-10-15

### Added

- Gitea accounts with token login, stored in the IDE password safe.
- Pull Requests tool window with search, quick filters, filters and paging.
- Pull request tab with commits, changed files, status checks, reviewers and diffs.
- Pull request timeline in an editor tab, with new top-level comments.
- Review threads in the editor and the diff viewer: reply, resolve, add comments.
- Reactions on the description, comments and review comments: see who reacted, add and remove your own.
- Pending reviews, submitted as approval, comment or change request.
- Branch checkout from the pull request list.
- A notification after pushing a branch with no open pull request, opening Gitea's page to create one.
- Commit status checks in a "Gitea Commit Checks" column of the Git log.
- Editable pull request diffs and Jump to Source while the pull request branch is checked out.

[Unreleased]: https://github.com/Hypercookie/gitea-plugin/compare/v1.2.5-252...HEAD
[1.2.5-252]: https://github.com/Hypercookie/gitea-plugin/compare/v1.2.4-252...v1.2.5-252
[1.2.4-252]: https://github.com/Hypercookie/gitea-plugin/compare/v1.2.3-252...v1.2.4-252
[1.2.3-252]: https://github.com/Hypercookie/gitea-plugin/compare/v1.2.0-252...v1.2.3-252
[1.2.0]: https://github.com/Hypercookie/gitea-plugin/compare/v1.1.1-252...v1.2.0
[1.2.0-252]: https://github.com/Hypercookie/gitea-plugin/compare/v1.2.0...v1.2.0-252
[1.1.1]: https://github.com/Hypercookie/gitea-plugin/compare/v1.1.0...v1.1.1
[1.1.1-252]: https://github.com/Hypercookie/gitea-plugin/compare/v1.1.1...v1.1.1-252
[1.1.0]: https://github.com/Hypercookie/gitea-plugin/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/Hypercookie/gitea-plugin/compare/v0.1.0-beta...v1.0.0
[0.1.0-beta]: https://github.com/Hypercookie/gitea-plugin/commits/v0.1.0-beta
