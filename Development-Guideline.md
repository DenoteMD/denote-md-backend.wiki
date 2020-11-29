# Tool and Rules for Developers

## Contribution Guide

1. Each feature is one pull request
2. Pull request need contain/link issue number buy using [this](https://docs.github.com/en/free-pro-team@latest/github/managing-your-work-on-github/linking-a-pull-request-to-an-issue#linking-a-pull-request-to-an-issue-using-a-keyword)
3. All code which do not obey code style, code lint and format will be rejected.
4. Branch naming: Branch name should follow this format
   - `feature/feature_name_or_issue_name_here`
   - `bug/bug_name_or_issue_name`
   - `document/update_of_document_here`
   - `devops/issue_name_or_summary_of_your_work`
5. Please fork this repo and add our GitHub as your `upstream`, don't push direct your code to our repo.

## IDE and extensions

Please install following tools and extensions to make sure we have the same configuration

- *Editor:* I prefer [Visual Code](https://code.visualstudio.com/)
- *Code Formatter*: We're only use [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode#review-details)
- *Code Lint*: We're only use [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)
- *MongoDB*: To help you explore MongoDB [MongoDB](https://marketplace.visualstudio.com/items?itemName=mongodb.mongodb-vscode)
- *Spell check*: To make sure there are no typo [Code Spell Check](https://marketplace.visualstudio.com/items?itemName=streetsidesoftware.code-spell-checker)