Description
===========

|pypi-version| |python-versions| |ci-status| |license|

.. |pypi-version| image:: https://img.shields.io/pypi/v/httpnet
   :alt: Latest PyPI release
   :target: https://pypi.org/project/httpnet/

.. |python-versions| image:: https://img.shields.io/pypi/pyversions/httpnet
   :alt: Supported Python versions
   :target: https://pypi.org/project/httpnet/

.. |ci-status| image:: https://github.com/eseifert/httpnet/actions/workflows/ci.yml/badge.svg?branch=master
   :alt: CI status on master
   :target: https://github.com/eseifert/httpnet/actions/workflows/ci.yml

.. |license| image:: https://img.shields.io/github/license/eseifert/httpnet
   :alt: MIT license
   :target: https://github.com/eseifert/httpnet/blob/master/LICENSE.txt

This package provides an unofficial Python client for the
`Partner API <https://www.http.net/docs/api/>`__ of http.net Internet GmbH.
So far, ``v1`` of the API (the only existing version) is supported. The same
API is also used by `hosting.de <https://www.hosting.de/api/>`__.

The full documentation, consisting of tutorials, how-to guides, a reference and
background explanations, is built from the ``docs`` directory and can be
published on Read the Docs.


Disclaimer
==========

This package is not related to http.net Internet GmbH.

The reading part of the API has been exercised against a live account: every
listing, every ``get`` and the availability check answer and convert correctly.
The writing part is covered by unit tests only and has not been tried against a
real account. Where the live API turned out to differ from its documentation,
the deviations are collected under `Where the API differs from its
documentation
<https://httpnet.readthedocs.io/en/latest/explanation/differences-to-the-documentation.html>`__.


Installation
============

``httpnet`` requires Python 3.11 or newer. Install it from
`PyPI <https://pypi.org/project/httpnet/>`__ with pip:

.. code::

    pip install httpnet

or add it to a project managed by `uv <https://docs.astral.sh/uv/>`__:

.. code::

    uv add httpnet


Usage
=====

First, we need a client instance:

.. code::

    >>> from httpnet.client import HttpNetClient
    >>> AUTH_TOKEN = '<your auth token>'
    >>> api = HttpNetClient(auth_token=AUTH_TOKEN)

http.net Internet GmbH operates the same API for
`hosting.de <https://www.hosting.de/api/>`__. To use it, pass the respective
platform:

.. code::

    >>> from httpnet.client import HttpNetClient, Platform
    >>> api = HttpNetClient(auth_token=AUTH_TOKEN, base_url=Platform.HOSTING_DE)

The client provides access to all service categories in the API. They can be
counted and are iterable:

.. code::

    >>> len(api.domains)
    123
    >>> for domain in api.dns_zones:
    ...     print(domain.zone_config.name)

Almost all services provide a common query interface. ``find`` returns an
iterator, ``count`` returns the number of matches without retrieving them:

.. code::

    >>> from httpnet.domain import ContactType
    >>> persons = api.domain_contacts.find(ContactType=str(ContactType.PERSON))
    >>> next(persons).handle
    'JS15'
    >>> api.domain_contacts.count(ContactType=str(ContactType.PERSON))
    42


Contributing
============

Pull requests are always welcome. For major changes, please open an issue first
to discuss what you would like to change.

Please make sure to update tests as appropriate.

The project is developed with `uv <https://docs.astral.sh/uv/>`__. The development
and documentation dependencies require Python 3.11.5 or newer. To set up a
development environment and run the checks:

.. code::

    uv sync             # create the virtual environment
    uv run pytest       # run the test suite
    uv run ruff check   # lint
    uv run ruff format  # format
    uv run ty check     # type check

If you use pre-commit, run ``pre-commit install`` to enable Ruff linting, ty
type checking, and zizmor audits for changed GitHub Actions workflows. The
Ruff and ty hooks use the versions in ``uv.lock``. CI also runs the zizmor
audit.

To build the documentation:

.. code::

    uv run sphinx-build --builder html --fail-on-warning docs docs/_build/html


See the `release guide <https://github.com/eseifert/httpnet/blob/master/RELEASING.rst>`__
for PyPI publishing instructions.


License
=======

`MIT <https://choosealicense.com/licenses/mit/>`__

By submitting a pull request for this project, you agree to license your
contribution under the MIT license to this project.
