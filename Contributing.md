# Contributing to the CICE Consortium

First, thanks a lot for considering a contribution to CICE!

## Getting help
The central index for CICE repository information is the [Resources][resources] page, which contains links to code, extensive documentation, testing information and procedures, helpful guidelines, and more.  

A quick-start overview of how to get the code, compile the model and run a case is available in the documentation, linked from the [Resources][resources] page.  CICE and Icepack each have their own set of documentation.

If you still need help getting started using the model after reviewing the model documentation, the first point of contact with the CICE Consortium is the [Consortium Community Forum][forum]. This forum is monitored by Consortium members and is also open to the whole community for input.
**Please do not use our issue tracker for general support questions.**

[resources]: https://github.com/CICE-Consortium/About-Us/wiki/Resource-Index
[forum]: https://xenforo.cgd.ucar.edu/cesm/forums/cice-consortium.146/

## Reporting issues
We use GitHub issues mainly for confirmed bugs in the model and discussion of Consortium-led development tasks. 
If you believe you have found a bug in CICE, please open a thread on the [Forum][forum]. We will create a GitHub issue if needed.  
In your thread, be sure to:
- Document (1) the steps you took, (2) the expected behavior of the model and (3) its actual behavior.
- Identify the [supported machine](/configuration/scripts/machines) on which you are running CICE, if applicable.
- If you are running on an unsupported machine and have a porting related problem:
   - Talk with your local IT help desk.  They will likely be more help than we can be.
   - If you are still stuck, then let us know your operating system and version, and provide the `env.<machine>_<compiler>` and `Macros.<machine>_<compiler>` files you are using.

## Contributing to development
For feature/enhancement proposals, we suggest first opening a [new thread][new-thread] on the [Forum][forum] for discussion with Consortium team members.  We want the transition of your new features into our main repositories to be as smooth as possible.

[new-thread]: https://xenforo.cgd.ucar.edu/cesm/forums/cice-consortium.146/post-thread

Please review and follow our Software Development Practices when contributing code. 
To get started coding, take a look at the Developer Guide section of the model documentation and other information for developers linked from the [Resources][resources-contr] index.

[resources-contr]: https://github.com/CICE-Consortium/About-Us/wiki/Resource-Index#information-for-developers

### Version control workflow
CICE uses a forking and Pull Request (PR) workflow, so start by [forking][cice-fork] the repo to your GitHub account. We use feature branches for development, so please keep your pull requests self-contained, i.e. your pull request branch should be separate from `master` and should not contain unrelated changes.  

A detailed overview of our [Git workflow][git-workflow], including a Git primer for less experienced users, is found on the [About-Us wiki][about-us].

The column portion of the model, [Icepack][icepack], is included in CICE as a Git submodule. Submodules are a more advanced feature of Git that even experienced Git users might not have encountered, and we recommend getting comfortable with the concept.
Some reading materials, in increasing level of complexity:
- The [Submodules section][git-tower] of the Git Tower tutorial (introductory)
- The [Submodules chapter][git-book-submodule] of the [Pro Git][pro-git] book (in depth)
- The official Git documentation: [gitsubmodules][gitsubmodules], [git-submodule][git-submodule], [gitmodules][gitmodules] (reference)

We strongly recommend you review the [Git workflow][git-workflow] page, which describes how to work with the Icepack submodule.  

[cice-fork]: https://github.com/CICE-Consortium/CICE/fork
[git-workflow]: https://github.com/CICE-Consortium/About-Us/wiki/Git-Workflow-Guidance
[about-us]: https://github.com/CICE-Consortium/About-Us/wiki
[icepack]: https://github.com/CICE-Consortium/Icepack
[git-book-submodule]: https://git-scm.com/book/en/v2/Git-Tools-Submodules
[pro-git]: https://git-scm.com/book/en/v2
[git-tower]: https://www.git-tower.com/learn/git/ebook/en/command-line/advanced-topics/submodules
[gitsubmodules]: https://git-scm.com/docs/gitsubmodules
[git-submodule]: https://git-scm.com/docs/git-submodule
[gitmodules]: https://git-scm.com/docs/gitmodules

### Testing
Any contribution to CICE must be properly tested to ensure that code modifications do not unexpectedly change the model output.  This is a prerequisite for a PR to be reviewed.  The required level of testing is described briefly in our Software Development Practices, and both CICE and Icepack have thorough testing documentation linked from the [Resources][resources] index. For example, a detailed walk-through is available in the End-To-End Testing Procedure section of the User Guide in the CICE documentation.  

PRs introducing new features should have corresponding tests added to the [base_suite](configuration/scripts/tests/base_suite.ts).

### Documentation
We often hear from users that the CICE code is great but the documentation is *awesome*.  Please help us keep it that way by letting us know about weaknesses or errors (through the [Forum][forum]) and by providing complete documentation for any new code features. 

The CICE and Icepack model documentation source is in the `doc/source` folder of each repository. To make documentation updates easier, opening a pull request triggers a build of the associated documentation at

`https://external-builds.readthedocs.io/html/cice-consortium-cice/<pr-number>/index.html`, 

so we can read the new, formatted docs when reviewing the PR.  When the PR is merged, the documentation is also automatically updated. We even have documentation about the documentation:  the [About-Us wiki][wiki-doc] has information about syntax, building the documentation locally, and Frequently Asked Questions.

[wiki-doc]: https://github.com/CICE-Consortium/About-Us/wiki/Documentation-Workflow-Guidance

### Code review and merging process
Your pull request will be reviewed by members of the Consortium. You might be asked to polish your PR, add tests or modify documentation before it is merged into the `master` branch. Please respond to this feedback and feel free to ask questions. Once the reviewers are satisfied with the pull request, it will be [squashed-merged][squash] into the `master` branch. Any forward development at this point should happen in a new branch.

A helpful hint: Use [GitHub Flavored Markdown][gfm] appropriately.

[squash]: https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/about-pull-request-merges#squash-and-merge-your-pull-request-commits
[gfm]: https://help.github.com/en/github/writing-on-github

