# PR Comments Slash Command

## Command

`/pr-comments <pr-link>`

## Description

Addresses comments on a GitHub PR by fetching all comments, analyzing them, and generating appropriate responses.

## Usage

```
/pr-comments https://github.com/owner/repo/pull/123
```

## What it does

1. **Parses the PR link** to extract owner, repository, and PR number
2. **Fetches all comments** from the GitHub PR (both review comments and general comments)
3. **Analyzes each comment** to determine if it needs a response:
   - Skips simple approvals (LGTM, looks good, 👍, etc.)
   - Identifies questions, suggestions, and issues
4. **Generates appropriate responses** for each comment type:
   - **Questions**: Acknowledges and commits to providing more details
   - **Suggestions**: Thanks reviewer and commits to considering the approach
   - **Issues**: Acknowledges the problem and commits to investigating/fixing
5. **Posts responses** back to the PR as new comments
6. **Provides a summary** of actions taken

## Implementation Steps

### 1. Parse PR Link

- Extract owner, repo, and PR number from GitHub URLs
- Support both full URLs (`https://github.com/owner/repo/pull/123`) and shortened formats
- Validate the URL format

### 2. GitHub API Integration

- Use GitHub CLI tool to fetch PR comments:
  - Review comments (inline code comments): `/repos/{owner}/{repo}/pulls/{pr_number}/comments`
  - Issue comments (general PR comments): `/repos/{owner}/{repo}/issues/{pr_number}/comments`
- Authenticate using GitHub token from environment or configuration
- Handle API rate limits and errors gracefully

### 3. Comment Analysis

Categorize comments using pattern matching:

**Simple Approvals (skip these):**

- "lgtm", "looks good", "approved", "👍", "+1", "ship it"
- Keep responses under ~50 characters

**Questions/Requests:**

- Contains "?"
- Contains "can you", "could you", "please"

**Suggestions:**

- Contains "suggest", "consider", "maybe", "perhaps", "should", "could", "would be better"

**Issues:**

- Contains "bug", "issue", "problem", "error", "fails", "broken", "doesn't work", "incorrect"

