The following are GitHub best practices utilized when developing Theologos. Please utilize this guide while making contributions yourself.

# Issues

## Title

An issue title should be a specific change to the codebase. Some examples are:

- “**Implement** the form for **reporting users**”
- “**Fix** the bug where reporting a user **does not generate an update** in the reports collection within the database”
- “**Change** the reportUser() function **to not cause the UI to freeze**”

Notice the pattern: <action verb> <specific change>

## Description

An issue description should include:

1. Description. What is the current state? What is the bug? Why is this an issue?
2. Linked dependent issues. The examples above could be dependent issues.
3. Acceptance criteria. This is how you will confirm the issue is solved.
   * Written tests, interacting with the UI for an obvious UI change, etc. are valid acceptance criteria
4. Estimated time needed to solve the issue. Remember, overestimating is better than underestimating.

# Commits
You should make **small and frequent** commits rather than large and infrequent commits. Your commit message should be of the form:

A good commit log would like this:
* [1hr ago] Created a ReportForm interface.
* [50m ago] Started implementing a reportUser() function – not yet complete.
* [20m ago] Finished reportUser() function, but it doesn’t update the database.
* [5m ago] Fixed bug where database isn’t updated after calling reportUser().
* [Just now] Added tests for reportUser().

Notice the pattern: <action verb> <small change> <relevant part of codebase>

# Pull Requests (PR)

## Title

A PR’s title should briefly describe the high-level change to the codebase. Some examples are:

* Added a report button next to all user comments, which displays a report form when pressed
* Implemented the reportUser functionality
* Connected the report form to the reportUser functionality

Notice the pattern: <action verb> <high level change>

## Description

A PR description should include:
1. Links to the issue(s) the PR resolves
2. A brief description on what specifically was changed within the codebase
3. If there were UI changes, a demo picture or video

Here is an example of a good PR: [#58](https://github.com/HSamiul/theologos/pull/58)

# Style Guide
Here is the official [Django Coding Style Guide](https://docs.djangoproject.com/en/dev/internals/contributing/writing-code/coding-style/).