---
featureFlagName: Git.UX.ReviewPullRequest
area: Git tooling
description: Get better GitHub Copilot-powered suggestions for your code changes to help you catch potential issues early and improve your code quality.
tags: top-story
title: Better code reviews AI
featureId: ailocalcodereview
devComUrl: https://developercommunity.visualstudio.com/t/Use-Copilot-to-review-commit/10575248?q=code+review
restartRequired: true
surveyUrl: https://aka.ms/LocalCodeReview
thumbnailImage: ../media/17.14_local_code_review_icon.png
specUrl: https://microsoft.sharepoint.com/:w:/t/VisualStudioProductTeam/Ea7U9fRt8q9PoYTvD9fnNR0BL3LxtcpFqgzNCdE7gcqN1A?e=LkkS6l

---


Now, with the latest model updates, you can get even better code review comments on your local changes before you even commit! 

### Same UX with key improvements
1. **Enhanced Comment Quality** - newer reasoning models mean more insightful and precise code reviews, catching subtle bugs and performance issues that might be overlooked by traditional methods.
2.	**Optimized Comment Generation** - by generating comments for the entire change set at once, rather than file-by-file, you get improved performance and a more comprehensive review.

3.	**Updated Prompting Techniques** - clearer and more direct prompt ensures more accurate and relevant feedback.


### Get started
With your Copilot subscription enabled in Visual Studio and the following feature flags enabled, you can see the new sparkle comment button in the Git Changes window. When clicked, Copilot will examine your sets of changes and propose some suggestions inline in your editor.

![17.14 Local Code Review Button](../media/17.14_local_code_review_icon.png)

Ensure you have both of the following feature flags turned on:

- **Tools** > **Options** > **Preview Features** > **Pull Request Comments**.
- **Tools** > **Options** > **GitHub** > **Copilot** > **Source Control Integration** > **Enable Git preview features**.

### Want to try this out?
Activate GitHub Copilot Free and unlock this AI feature, plus many more.
No trial. No credit card. Just your GitHub account. [Get Copilot Free](https://github.com/settings/copilot).
