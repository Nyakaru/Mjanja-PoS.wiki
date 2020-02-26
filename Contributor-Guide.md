Mjanja-PoS is a private project, which is a central component for business; it’s the hub where everything—like sales, inventory and customer management—merges.

Mjanja-PoS developers use tools like GraphQL to create industry-standard and enterprise-grade API.

Here are some ways to contribute to the project, from easiest to the most difficult:

1. [Reporting Bugs](#reporting-bugs)
2. [Improving the documentation](#improving-the-documentation)
3. [Responding to issues](#responding-to-issues)
4. [Small bug fixes](#small-bug-fixes)
5. [Suggesting features](#suggesting-features)
6. [Big pull requests](#big-pull-requests)

## Reporting Bugs

If you encounter a bug, please file an issue on GitHub. If an issue you have is already reported, please add additional information or add a +1 reaction to indicate your agreement.

While the team try to be as helpful as we can on any issue reported, please include the following to maximize the chances of a quick fix:

1. **Intended outcome**: What you were trying to accomplish when the bug occurred, and as much code as possible related to the source of the problem or a link to the source code if possible.
2. **Actual outcome**: A description of what actually happened, including a screenshot or copy-paste of any related error messages, logs, or other output that might be related. Places to look for information include your browser console, server console, and network logs. Please avoid non-specific phrases like “didn’t work” or “broke”.
3. **How to reproduce the issue**: Instructions for how the issue can be reproduced by a team member. Be as specific as possible, and only mention what is necessary to reproduce the bug. If possible, try to isolate the exact circumstances in which the bug occurs and avoid speculation over what the cause might be.

Creating a good reproduction really helps team members investigate and resolve issues quickly. In many cases, the act of creating a minimal reproduction illuminates that the source of the bug was somewhere outside this project, saving time and effort for everyone.

## Improving the documentation

Improving the documentation, in the README.md or creating wikis can be the easiest way to contribute to this project. If you see any piece of content that can be better, open a PR with an improvement, no matter how small. If you would like to suggest a big change or major rewrite, we'd love to hear your ideas but please open an issue for discussion before writing the PR.

## Responding to issues

In addition to reporting issues, a great way to contribute to this project is to respond to team members' issues and try to identify the problem or help them work around it

## Small bug fixes

For a small bug fix change (less than 30 lines of code changed), feel free to open a pull request. The only requirement is, make sure you also add a test that verifies the bug you are trying to fix.

## Suggesting features

Most of the features in Mjanja-PoS came and come from team members daily discussions.

## Big pull requests

This includes:

- Big bug fixes,
- New features,
- Chores

For significant changes to a repository, it’s important to settle on a design before starting on the implementation. This way, we can make sure that major improvements get the care and attention they deserve. Since big changes can be risky and might not always get merged, it’s good to reduce the amount of possible wasted effort by agreeing on an implementation design/plan first.

    1. Open an issue,
    2. Reach consensus,
    3. Agree on intended behaviour,
    4. Agree on the implementation plan,
    5. Submit PR,
    6. Review,
    7. Merge.

## Code review guidelines

It’s important that every piece of code in Mjanja-PoS and it's packages is reviewed by at least one team member familiar with that codebase. Here are some things we look for:

1. **Required CI checks pass**. This is a prerequisite for the review, and it is the PR author's responsibility. As long as the tests don’t pass, the PR won't get reviewed.
2. **Simplicity**. Is this the simplest way to achieve the intended goal? If there are too many files, redundant functions, or complex lines of code, suggest a simpler way to do the same thing. In particular, avoid implementing an overly general solution when a simple, small, and pragmatic fix will do.
3. **Testing**. Do the tests ensure this code won’t break when other stuff changes around it? When it does break, will the tests added help us identify which part of the library has the problem? Did we cover an appropriate set of edge cases? Look at the test coverage report if there is one. Are all significant code paths in the new code exercised at least once?
4. **No unnecessary or unrelated changes**. PRs shouldn’t come with random formatting changes, especially in unrelated parts of the code. If there is some refactoring that needs to be done, it should be in a separate PR from a bug fix or feature, if possible.
5. **Code has appropriate comments**. Code should be commented, or written in a clear “self-documenting” way.
6. **Idiomatic use of the language**. If using TypeScript, ensure corresponding typings are correct, if using plain JavaScript, ensure all functions have corresponding JSDoc comments (self-commenting functions). This improves editors' leverage on IntelliSense and type suggestion.