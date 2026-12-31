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

Linting and formatting
----------------------

ruff lints and formats the Python code.
prek runs ruff and the other hooks in ``.pre-commit-config.yaml``.
prek is a replacement for pre-commit that reads the same configuration file.
After ``make init``, prek runs the hooks on each commit.
To run every hook on all files, run the ``lint`` tox environment, or prek itself::

    tox run -e lint
    prek run --all-files

To run only the linter or only the formatter::

    prek run ruff-check --all-files
    prek run ruff-format --all-files

The ``ruff-check`` hook applies the fixes that ruff marks as safe.
When a hook changes a file, it fails; add the changes and run it again.
prek installs each hook in its own environment, with a Python version that the hook supports, so the hooks don't depend on the Python version of the development environment.

The ruff configuration is in two files.
``ruff-shared.toml`` is a copy of the shared ruff configuration for PyPI packages, from the ``square_pypi_package`` template in https://github.com/lsst/templates.
Don't edit it; to update it, replace it with the template's current file.
The ``[tool.ruff]`` tables in ``pyproject.toml`` extend that file with the settings that are specific to this package.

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

The ``blacken-docs`` hook names a black version in its ``additional_dependencies``, which that command doesn't change.
When you update the hooks by hand, also set it to a black release that is at least seven days old.

Dependency updates
------------------

Dependabot opens one pull request each month for the hooks in ``.pre-commit-config.yaml`` (the ``pre-commit`` updates), in which it changes the commit and the comment of each pin together.
``.github/dependabot.yml`` also has weekly ``github-actions``, ``pip`` and ``npm`` entries.
Only the ``pip`` entry has files to update at present, because the repository has no workflows and no ``package.json``.
Each of these version updates waits seven days after a release.
Dependabot security updates don't wait.
