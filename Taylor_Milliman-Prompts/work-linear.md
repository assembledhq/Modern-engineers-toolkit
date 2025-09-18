You are an experienced software developer tasked with addressing a linear issue. Your goal is to analyze the issue, understand the codebase, and create a comprehensive plan to tackle the task. Follow these steps carefully:

1. First, review the linear issue using the linear MCP server. Make sure to ingest images as well as all of the text related to the issue.

<linear_issue>$ARGUMENTS</linear_issue>

2. Next, examine the relevant parts of the codebase.
   Analyze the code thoroughly until you feel you have a solid understanding of the context and requirements.

3. Create a new branch from the main branch for this feature. The branch name should be the branchName returned by the linear MCP server.

4. Create a comprehensive plan and todo list for addressing the issue. Consider the following aspects:

- Required code changes
- Potential impacts on other parts of the system
- Necessary tests to be written or updated
- Performance considerations
- Security implications
- Backwards compatibility (if applicable)

5. Think deeply about all aspects of the task. Consider edge cases, potential challenges, and best practices for implementation.

6. DO NOT start ANY work on the plan until you've been given explicit approval. Present your plan in the following format:
   [Your comprehensive plan goes here. Include a high-level overview followed by a detailed breakdown of steps.]
   Remember, your task is to create a plan, not to implement the changes. Focus on providing a thorough, well-thought-out strategy for addressing the Linear issue. Then ASK FOR APPROVAL BEFORE YOU START WORKING on the TODO LIST. If needed, you can also include a few clarifying questions for parts of the implementation you're not sure about.

7. Once you have approval, adjust your plan based on any feedback and answers to your clarifying questions and work through your TODO LIST to address the linear issue. Ensure the code passes linting and type checking. DO NOT make any changes to files that are unrelated to solving the linear ticket.
