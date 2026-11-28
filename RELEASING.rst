Publishing to PyPI
==================

The `httpnet project on PyPI <https://pypi.org/project/httpnet/>`__ uses
Trusted Publishing. Its publisher settings are GitHub owner ``eseifert``,
repository ``httpnet``, workflow filename ``publish.yml``, and environment
``pypi``.

Set the release version with ``uv version`` and commit the resulting changes
to ``pyproject.toml`` and ``uv.lock``. Push a tag in the form
``vMAJOR.MINOR.PATCH`` on that commit. The tag must match the package version.
For example, after committing version ``0.9.1``:

.. code-block:: console

    git tag -a v0.9.1 -m "Release 0.9.1"
    git push origin v0.9.1

GitHub Actions runs the tests, builds the source distribution and wheel, and
uploads both to PyPI using Trusted Publishing.
