# Contributing Guidelines

Since many of you aren't familiar with git, here are some guidelines to follow
when contributing.
These guidelines aim to keep our repository more tidy as we work together.

## Branching

When adding a new feature, you should create a new topic branch (`git branch
<yourFeature>` or `git checkout -b <yourFeature>`) to do your work in.
This prevents your code from interfering with others' and isolates your code
from other features you may be concurrently implementing.
Create a [Pull Request](#Pull-Requests) when you are finished.

## Commits

Making good commits is important so that you can easily revert back to previous
work and see what changes have been made by others.

Here are some good committing practices:

- Keep commit messages **short** and **meaningful** so that everyone can easily
  know what you've done.
- Commits should be atomic so that you can rollback to a working previous state
  if your new code breaks something.
- Committing frequently is better than not enough.
- Keep commit messages in the **present tense** (`Add featureA` instead of
  `Added featureA`).

### An Example Commit Message

```
Add a short and meaningful commit message

Below your commit message you can a lot more text explaining your changes and
decisions. This is not necessary however, so don't let it hamper productivity;
we can always ask you if we need clarification.
```

## Issues

Issues highlight problems in the code or missing features.
They also act as discussion hubs so **make sure your issue does not already
exist** by searching for it before posting.

## Pull Requests

Pull requests allow others to review your work before your code enters another
branch.
Additionally, pull requests will allow automatic tools to check the
compatibility of your code with main.

Here are the pull request guidelines for this project and some general tips:

- Write pull requests like emails; don't try to fit everything in the subject
  line
- For **small features** or **hotfixes**, use _Squash and Merge_ when merging
  to `main`.
    - This packs all the changes in your branch into one commit before
      replaying it onto `main`.
    - A single commit will keep the history of `main` clean and allow us to
      revert any bad or unnecessary features/fixes easily.
    - On the flip side, the commits of larger features are important as it
      documents many changes within `main` which we may need to revert.
    - Note: Whether a project will merge, squash, or rebase is the maintainers'
      preference.
- **Do not remove your branch after your pull request has been accepted**.
    - Whoever grades your work needs to see what you, and everyone you worked
      with, has done and this won't be visible when we squash the commits.

### Pull Request Workflow

The workflow leading up to a pull request on `main`:

1. Create a branch off of `main`
2. Implement and commit your feature
3. Pull from main and resolve any conflicts
4. Push to your remote (GitHub)
5. Create a pull request
