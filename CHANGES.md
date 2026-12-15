# Changelog

## 1.1.0 (unreleased)

- Support Python 3.11 to 3.15. The package declares
  `Requires-Python: >=3.11,<3.16`, so pip can now install it on Python 3.13,
  3.14 and 3.15.
- Require `misp-libtaxii` 1.3.0 or later, the libtaxii release for the same
  Pythons.
- Raise each dependency's minimum to its latest release: `colorlog>=6.12.0`,
  `furl>=2.1.4`, `lxml>=6.2.1`, `python-dateutil>=4.0.0` and
  `requests>=2.34.2`. On PyPy the lxml minimum is 6.1.3, because lxml 6.2.1
  can abort there in the TAXII 1 XML tests.
- Move all package metadata to `pyproject.toml`. The commands (`taxii-21` and
  the TAXII 1.x commands) and `cabby.__version__` are unchanged.
- Remove the `docs` extra: the documentation tools are no longer part of the
  published package.
- For contributors: `uv sync` sets up a development environment from the
  committed `uv.lock`, and tox 4.22 or newer runs the tests, flake8 and the
  packaging check. `setup.cfg` and the requirements files are removed, and
  flake8 reads its settings from `.flake8`.

## 1.0.0 (2026-11-23)

- Use the MISP-maintained `misp-libtaxii` distribution for TAXII 1.0 and 1.1.
- Use `misp-cabby` as the PyPI distribution name. Python imports and CLI names stay the same.
- Add TAXII 2.1 Core and Collections support through `cabby.Client` and
  the `taxii-21` command. The existing factory keeps its TAXII 1.1 default.
- Allow HTTPS authentication with certificates for taxii-proxy
- Support Python 3.12 and fix TLS connections that use encrypted client keys.
- Drop support for end-of-life Python releases. Supported versions are 3.11 and 3.12.

## 0.1.23 (2020-11-18)

- Only transparently refresh JWT token when using JWT auth
  ([pr#78](https://github.com/eclecticiq/cabby/pull/78))

## 0.1.22 (2020-11-09)

- Fix bug where JWT would not be used if client.jwt_token is set directly
  ([pr#76](https://github.com/eclecticiq/cabby/pull/76),
  [pr#77](https://github.com/eclecticiq/cabby/pull/77))

## 0.1.21 (2020-11-09)

- Refresh JWT and retry request once on UNAUTHORIZED status message
- Add discovery_url argument to create_client function

## 0.1.20 (2018-03-29)

- Only include relevant files in release packages.

## 0.1.19 (2018-03-29)

- Enable client key passphrase for JWT token authentication request
  ([pr#50](https://github.com/EclecticIQ/cabby/pull/50))

## 0.1.18 (2017-06-19)

- Dependencies upgraded ([changes](https://github.com/EclecticIQ/cabby/commit/be491ccf457b8b989982a8d49634e905d04bf31b)).
- `timeout` property that sets HTTP timeout added to the client class and CLI tools (thanks [@joarleymoraes](https://github.com/joarleymoraes)).

## 0.1.17 (2017-04-03)

- Support for XML "huge trees" added. It can be disabled with environment variable. See [Configuration via environment variables](https://misp.github.io/cabby/user.html#configuration-via-environment-variables).

## 0.1.16 (2016-10-31)

- Support for gzipped responses added.

## 0.1.15 (2016-10-19)

- Issue with unrecognized TLS key password is fixed.

## 0.1.14 (2016-10-19)

- Issue when Cabby was assuming port 80 for HTTPS URLs is fixed.

## 0.1.13 (2016-10-18)

- Cabby will always return content block body as bytes.
- JWT token caching added.
- Added support for local TLS CA files.
- `--port` option in CLI commands gets a higher priority than port extracted from provided `--path`.

## 0.1.12 (2016-06-13)

- fix for incorrect connection error handling issue, that was affecting invalid connections with tls and key password.

## 0.1.11 (2016-04-27)

- Documentation fixes.

## 0.1.10 (2015-12-29)

- Removing incorrect assumption that auth details are always present.

## 0.1.9 (2015-12-04)

- Own implementation of TAXII transport logic added, using [Requests](http://python-requests.org/) library for most of the requests.
- Added `taxii-proxy` CLI command to allow funneling of data from one taxii server to another.
- Various bug fixes.

## 0.1.7 (2015-09-18)

- Fix for XML stream parser issue related to a race condition in libxml.

## 0.1.6 (2015-08-11)

- Missing dependencies added to setup.py.

## 0.1.5 (2015-08-10)

- Added Python 3 compatibility.
- XML stream parsing for Poll Response messages.
- Bugfixes.

## 0.1.4 (2015-07-24)

- `--bindings` option added for `taxii-poll` CLI command.
- Pagination issue, triggered during processing of paged Poll response, was fixed.
- CLI datetime parameters have UTC timezone by default.
- JWT based authentication method added.
- Multiple naming, style and bug fixes.

## 0.1.3 (2015-04-08)

- Workaround for libtaxii issue \#186 (wrapping incorrect response in Status Message) has been added.
- Tests improved.

## 0.1.2 (2015-03-31)

- Issue with proxy arguments being ignored is fixed.
- Issue with poll results print in CLI referencing wrong entity is fixed.
- Wording and style fixes.

## 0.1.1 (2015-03-26)

- Tidying up packaging and distribution related configuration.

## 0.1.0 (2015-03-26)

- Initial release.
