**_"You are the first line of defense"_ for pull requests**

What is expected of pull requests coming in:
* Code is thoroughly thought out and checked before the reviewers are assigned in order to reduce technical debt
* Code being submitted is testable
* The title of the pull request gives a quick glance on the change
* The branch title is relevant to the story and not a generic branch name
* Pull request has a short description of what task is accomplished
* A link to the relevant Jira issue is in the description
* The pull request is being merged into the correct project branch and NOT master
     * The code must be contained in a folder for that section of the application to have an ease of finding where code is. For example, code for the decision engine is in the folder named decisionengine.
* If someone else is needed to be notified of the pull request and not review the code, add them as an assignee

What is expected of pull reviewers:
* All python code follows [PEP8](https://www.python.org/dev/peps/pep-0008/) standards, unless there are valid reasons not to
* All Javascript code must follow [Google's](https://google.github.io/styleguide/jsguide.html) standards for this project, unless there are valid reasons not to
* All code must be easily refactorable, reusable & readable
* Provide valid sources and links for the requested changes when possible
* 2 reviewers must accept the merge before the merge can be completed
* Last person to review squash merges, and rebase can only be used upon another reviewer's approval

Notify the code reviewers in the discord channel pull-request-made and they will add themselves to the pull request when they see it. 
Current pull reviewers: Matthew Schubring (mattshoobs), Steven Kitscha (skitscha), Tim Kaufenberg (coughenberg), Leon Harmon (mr529)
The reviewers will get a notification when a pull request is opened. If no one has touched your pull request in 3 days, please send a message to the pull reviewers.
