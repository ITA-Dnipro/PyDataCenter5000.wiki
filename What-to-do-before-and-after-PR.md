# Basic Rules

* **Never push to** `develop`/`main` **!** Always create pull requests.
* Don't ask for review if unit tests are failing. If they are failing because of bugs in tests themselves - fix tests and comment on that in your commit message.
* If Codecov is failing, do you understand why? Is there a good reason you're adding something that is not covered with tests? **Don't merge unless your answer to both questions is *YES*.**
* **Don't merge your branch unless checks succeed** (see above for clarification).
* Add three reviewers to your pull request: two interns and one mentor.

## Every day, before starting work
We open our IDLE, in terminal go to PyDataCenter5000 directory, and run this commands
* `git checkout develop` 
* `git fetch`
* `git pull`
* `git checkout YOUR_BRANCH_NAME`
* `git merge develop`

Fix merge conflicts in your IDLE, if they appeared.
These steps pulls all current updates from develop branch and merge them into your branch.
It helps you to be on the same wavelength with other developers, and help you to prevent huge merge conflicts.

## Before PR
Repeat all the steps from above.
And ONLY AFTER RESOLVING MERGE CONFLICTS - create a PR.

## When PR is ready
Make sure, that your PR pass all tests. You should see GREEN CHECK MARK at the bottom of the page with your PR
Like this:

<img src="https://github.com/user-attachments/assets/780e5418-7ed2-4c50-b342-78fb722520b9" width="400" />

### What to do if tests fails?
Find a red cross. Like this:

<img src="https://github.com/user-attachments/assets/b826e907-fe2a-4d56-a142-49b911042e63" width="600" />

Click on it. You should see a new page with test report. Find a red cross here, and read message about mistake

<img src="https://github.com/user-attachments/assets/d853ac63-0838-4a92-9580-c6cc1d3a475e" width="600" />

Fix the mistake locally, than push new commits.
After you see that all tests have passed (green check mark) - write about your PR to discord.
