Welcome to the Snakes-and-Ladders-with-NodeJS wiki!

Submitting a pull request
## Before submitting a pull request
1.  I have merged target branch into my branch just before raising PR
1.  There are no merge conflicts
1.  I have written unit tests for any new components or utils
1.  I have written code that follows the naming conventions outlined in Web Standards and Technical style guide
1.  I have no linter errors or warnings when I run npm start
1.  I have used the content store/Contentful/Config to get all content for my component
1.  My branch is named appropriately
1.  I have met all ACs in ticket
1. If I have not met the project targets (see Web Standards and Java Coding Standards) I have outlined the reasons.

## When submitting a pull request
a) Please use the following boilerplate
```
### What does this PR do?
### What are the relevant tickets?
### Where should the reviewer start?
### How should this be manually tested?
### Any background context you want to provide?
### Screenshots
#### Before:
#### After:
————————————————————
### Notes:
* If you need to clear something up, write it here.
* Attach a screenshot of the Sonar report/front-end test coverage.
```
b) Name your pull request the right way
* Features: feature/US-0000 Good short title
* Defect fixes: defect/US-0000 Good short title
* Hot fixes: hotfix/US-0000 Good short title
* Refactor: refactor/US-0000 Good short title (story number here is optional)


c) Add many reviewers
* Add all front-end developers as reviewers. You'll get better comments, and everybody will be in the loop about your changes.
* Remember your branch needs at least two(recommended) approvals to be merged!

Descriptive example


##Markdown example
#### What does this PR do?
A short description of PR goes here. Relate back to ticket ACs or defect solved.
#### What are the relevant tickets?
* FN-0000: main ticket (see description above)
* FN-0001: small fix on **example.js**, lines `4` and `8`.
* FN-0002: added `.example-class` on **example.scss**
#### Where should the reviewer start?
1. ExampleUtil.js
2. Example.js
3. Example.scss
4. Root.js, index.js, and index.scss
#### How should this be manually tested?
1. Log in and navigate to **/example**
2. Click on **X** and see if you get the **Y** message
3. Make sure **Z** looks like on the design
#### Any background context you want to provide?
I did the same thing here that Matt did on his current open PR. Also, this now adheres to the atomic style guide.
#### Screenshots (if appropriate)
————————————————————
#### Notes:
* Added a small test for the fix in utils.
* No test needed for visual defect solved.

This is a very useful guide on using markdown on Bitbucket
https://confluence.atlassian.com/bitbucketserver/markdown-syntax-guide-776639995.html

Further Reading as to why we do this?
http://radify.io/blog/perfect-pull-requests/






Reviewing a pull request
#### When looking at a pull request the following steps should be followed. In no particular order, ensure the following:
* The pull request template has clear instructions about what has changed
* The pull request has a ticket number
* The destination branch is correct
* The branch builds and passes linter rules by running npm start
* The feature has been implemented according to the acceptance criteria on the ticket
* There are no console warnings or errors
* Tests have been written where necessary (optional)
* Code is written to best practices, follows DRY and SOLID principles
* Once merged or declined, update MiCo by commenting on the ticket, assign to a BA or back to the developer, and update the status of the ticket (Ready for test or ready for dev)
#### Even the smallest pull request should be checked thoroughly. This is not an exhaustive list and it may be worth adding to it.