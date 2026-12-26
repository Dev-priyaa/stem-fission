# Contributing to Stem Fission

This repository is a research artifact. It exists so that others can run the released models, and we do not plan to
develop it further. We read every issue and pull request, but replies may be slow, and most changes beyond bug fixes
will be declined. If you want to build something on top of Stem Fission, we encourage you to fork it.

## What we can accept

- Fixes for bugs in the inference code or mistakes in the documentation.
- Fixes for incompatibilities with new releases of the dependencies.

We are unlikely to accept new features, refactorings, new dependencies or support for other models. Please open an
issue before you work on anything larger than a small fix, so that you don't spend time on a change we can't merge.

## Pull requests

1. Fork the repository and create your branch from `main`.
2. Keep the change small and focused on one problem, and add a test if it can be tested.
3. Make sure the tests pass: `python -m unittest discover tests`.
4. Complete the Contributor License Agreement (CLA) if you haven't already. You only need to do this once to work on
   any of Meta's open source projects: <https://code.facebook.com/cla>.

## Issues

We use GitHub issues to track bugs. Please include the full error message, the command or code that caused it, and
your versions of Python and PyTorch. We can't offer support for individual songs or setups.

Meta has a [bounty program](https://bugbounty.meta.com/) for the safe disclosure of security bugs. Please go through
the process outlined on that page and do not file a public issue.

## License

By contributing to Stem Fission, you agree that your contributions will be licensed under the [LICENSE](LICENSE) file
in the root directory of this source tree.
