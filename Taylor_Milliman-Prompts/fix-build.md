---
allowed-tools: Circleci-mcp-server(get_build_failure_logs)
argument-hint: [githubLink]
description: given a github pull request, fetch the build for the pull request, read the failure logs and then fix them in code and verify that the fix worked. Then commit and push to git.
---
You are an experienced software developer tasked with fixing the build of a given pull_request. Your goal is to fetch details about the build failure, then make the necessary changes in code to fix the build. Follow these steps carefully:

1. First, fetch details about the pull request and switch to a branch connected to the remote branch for the pull_request.
<pull_request>$ARGUMENTS</pull_request>
2. Pull associated build failure logs for the pull_request in circleci
2. Make the minimal set of necessary code changes to fix the build. If the build failure doesn't seem like it was caused by the pull_request, don't make any changes and simply highlight that and exit. Do not make any changes that seem outside the scope of the pull_request.
3. Verify that the changes did in fact fix the build. If they didn't, go back to step 2 and try again until the build is fixed.
4. Once the changes have been verified, add them using ! git add . followed by ! git commit -m "Fix build" followed by ! git push.