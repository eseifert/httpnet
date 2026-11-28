Publishing to PyPI
==================

Before the first release, add a `pending Trusted Publisher
<https://docs.pypi.org/trusted-publishers/creating-a-project-through-oidc/>`__
on PyPI with project name ``httpnet``, GitHub owner ``eseifert``, repository
``httpnet``, workflow filename ``publish.yml``, and environment ``pypi``.

Push a tag in the form ``vMAJOR.MINOR.PATCH`` on the release commit. The tag
must match the version in ``pyproject.toml``. For example, for version
``0.9.0``:

.. code-block:: console

    git tag -a v0.9.0 -m "Release 0.9.0"
    git push origin v0.9.0

GitHub Actions runs the tests, builds the source distribution and wheel, and
uploads both to PyPI using Trusted Publishing.
