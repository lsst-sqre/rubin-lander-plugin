###################
rubin-lander-plugin
###################

.. image:: https://github.com/lsst-sqre/rubin-lander-plugin/workflows/CI/badge.svg
   :target: https://github.com/lsst-sqre/rubin-lander-plugin/actions
   :alt: GitHub Actions build status

**Rubin Observatory extensions for the Lander PDF landing page tool.**

This package provides the following plugins:

- ``lsstdoc`` parsing plugin to obtain metadata from documents using the lsstdoc LaTeX class.
  For more information about lsstdoc, see https://lsst-texmf.lsst.io.

For more information about Lander, see https://github.com/lsst-sqre/lander.

Development
===========

To set up a development environment, run this command in a Python virtual environment::

    make init

It installs the package in editable mode, installs tox and prek, and installs the hooks in ``.pre-commit-config.yaml`` as Git hooks.

Lint hooks
----------

prek runs the hooks in ``.pre-commit-config.yaml``.
prek is a replacement for pre-commit that reads the same configuration file.
After ``make init``, prek runs the hooks on each commit.
To run every hook on all files, run the ``lint`` tox environment, or prek itself::

    tox run -e lint
    prek run --all-files

Each hook repository is pinned to a commit, with the tag of that commit in a comment (``rev: <commit SHA>  # frozen: <tag>``), because a tag can be moved.
The pin covers the hook repository only.
A pinned hook still installs its tool from PyPI.

To update the hooks by hand, run::

    prek autoupdate --freeze --cooldown-days 7 \
      --exclude-tag '*-{alpha,beta,rc}*' \
      --exclude-tag '*[0-9]{a,b,rc}[0-9]*' \
      --exclude-tag '*.dev[0-9]*'

This command moves each hook to its newest tag that is at least seven days old and is not a pre-release, and it updates the commit and the comment together.
Don't run ``prek autoupdate`` without these options.
Without ``--freeze`` it replaces the commits with tags, and without the ``--exclude-tag`` patterns it takes a pre-release when that is the newest tag.

The hooks are at their versions from 2020, and the ``lint`` environment doesn't pass on a current Python version.
The flake8 hook names a repository on GitLab that no longer exists, so prek stops before it runs any hook.
For the same reason a commit made after ``make init`` is rejected, until that hook is pointed at a repository that exists; ``git commit --no-verify`` skips the hooks.
The black, blacken-docs, isort and flake8 hooks at these versions also fail to install or to run on Python 3.14.

Dependency updates
------------------

Dependabot opens one pull request each month for the hooks in ``.pre-commit-config.yaml`` (the ``pre-commit`` updates), in which it changes the commit and the comment of each pin together.
``.github/dependabot.yml`` also has weekly ``github-actions``, ``pip`` and ``npm`` entries.
Only the ``pip`` entry has files to update at present, because the repository has no workflows and no ``package.json``.
Each of these version updates waits seven days after a release.
Dependabot security updates don't wait.
