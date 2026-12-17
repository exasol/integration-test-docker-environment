# 6.6.0 - 2026-12-17

## Summary

This release switches to [Trusted Publishing](https://docs.pypi.org/trusted-publishers/).

The release also adds an SSH-ready Docker-DB fixture support for GitHub Actions, secure forwarding for ConfD's RPC port, and disposable Basic-auth credentials for Docker-DB integration tests.

## Security Issues

This release fixes vulnerabilities by updating dependencies:

| Dependency | Vulnerability | Affected | Fixed in |
|------------|---------------|----------|----------|
| black | CVE-2026-114134 | 26.5.1 | 26.10.1 |
| certifi | PYSEC-2026-4320 | 2026.7.22 | 2026.10.18 |
| cryptography | PYSEC-2026-3552 | 49.0.0 | 50.0.0 |
| filelock | CVE-2026-112907 | 3.32.0 | 4.2.1 |
| filelock | CVE-2026-112908 | 3.32.0 | 4.2.1 |
| filelock | CVE-2026-112909 | 3.32.0 | 4.2.1 |
| filelock | CVE-2026-112910 | 3.32.0 | 4.2.1 |
| filelock | CVE-2026-112911 | 3.32.0 | 4.2.1 |
| filelock | CVE-2026-112913 | 3.32.0 | 4.2.1 |
| filelock | CVE-2026-112915 | 3.32.0 | 4.2.1 |
| filelock | CVE-2026-112935 | 3.32.0 | 4.2.1 |
| filelock | CVE-2026-112936 | 3.32.0 | 4.0.9 |
| filelock | CVE-2026-112938 | 3.32.0 | 4.2.1 |
| filelock | CVE-2026-112939 | 3.32.0 | 4.2.1 |
| filelock | CVE-2026-112940 | 3.32.0 | 4.2.1 |
| filelock | CVE-2026-144333 | 3.32.0 | 4.3.0 |
| filelock | CVE-2026-144334 | 3.32.0 | 4.3.0 |
| filelock | CVE-2026-144335 | 3.32.0 | 4.3.0 |
| filelock | CVE-2026-144336 | 3.32.0 | 4.3.0 |
| filelock | CVE-2026-144338 | 3.32.0 | 4.3.0 |
| filelock | CVE-2026-144339 | 3.32.0 | 4.3.0 |
| filelock | CVE-2026-144340 | 3.32.0 | 4.3.0 |
| filelock | CVE-2026-144342 | 3.32.0 | 4.3.0 |
| filelock | CVE-2026-144352 | 3.32.0 | 4.3.0 |
| filelock | CVE-2026-144353 | 3.32.0 | 4.3.0 |
| filelock | CVE-2026-144381 | 3.32.0 | 4.3.0 |
| filelock | CVE-2026-144382 | 3.32.0 | 4.3.0 |
| filelock | CVE-2026-144383 | 3.32.0 | 4.3.0 |
| filelock | CVE-2026-144384 | 3.32.0 | 4.3.0 |
| filelock | CVE-2026-144385 | 3.32.0 | 4.3.0 |
| filelock | CVE-2026-144386 | 3.32.0 | 4.3.0 |
| filelock | CVE-2026-144387 | 3.32.0 | 4.3.0 |
| filelock | CVE-2026-144388 | 3.32.0 | 4.3.0 |
| filelock | CVE-2026-144389 | 3.32.0 | 4.3.0 |
| filelock | CVE-2026-144391 | 3.32.0 | 4.3.0 |
| filelock | CVE-2026-144392 | 3.32.0 | 4.3.0 |
| filelock | CVE-2026-144393 | 3.32.0 | 4.3.0 |
| filelock | CVE-2026-144394 | 3.32.0 | 4.3.0 |
| filelock | CVE-2026-144395 | 3.32.0 | 4.3.0 |
| filelock | CVE-2026-144403 | 3.32.0 | 4.3.0 |
| filelock | CVE-2026-144404 | 3.32.0 | 4.3.0 |
| filelock | CVE-2026-144405 | 3.32.0 | 4.2.12 |
| gitpython | CVE-2026-110855 | 3.1.57 | 3.2.0 |
| gitpython | CVE-2026-110856 | 3.1.57 | 3.2.0 |
| gitpython | CVE-2026-110857 | 3.1.57 | 3.2.0 |
| gitpython | CVE-2026-110858 | 3.1.57 | 3.2.0 |
| gitpython | CVE-2026-110859 | 3.1.57 | 3.2.0 |
| gitpython | CVE-2026-114145 | 3.1.57 | 3.2.1 |
| gitpython | PYSEC-2026-3783 | 3.1.57 | 3.1.58 |
| gitpython | PYSEC-2026-3784 | 3.1.57 | 3.1.58 |
| gitpython | PYSEC-2026-3785 | 3.1.57 | 3.1.59 |
| gitpython | PYSEC-2026-3786 | 3.1.57 | 3.1.59 |
| gitpython | PYSEC-2026-3787 | 3.1.57 | 3.1.59 |
| gitpython | PYSEC-2026-3788 | 3.1.57 | 3.1.59 |
| gitpython | PYSEC-2026-3837 | 3.1.57 | 3.1.59 |
| gitpython | PYSEC-2026-3838 | 3.1.57 | 3.1.58 |
| gitpython | PYSEC-2026-3840 | 3.1.57 | 3.1.58 |
| gitpython | PYSEC-2026-3841 | 3.1.57 | 3.1.58 |
| gitpython | PYSEC-2026-3843 | 3.1.57 | 3.1.58 |
| gitpython | PYSEC-2026-3982 | 3.1.57 | 3.1.60 |
| gitpython | PYSEC-2026-3984 | 3.1.57 | 3.1.60 |
| msgpack | CVE-2026-114613 | 1.2.1 | 1.2.3 |
| pip | PYSEC-2026-3721 | 26.1.2 | 26.2 |
| pip | PYSEC-2026-3721 | 26.1.2 | 26.2.0 |
| pylint | CVE-2026-114608 | 4.0.6 | 4.0.9 |
| setuptools | GHSA-xmj3-9gf7-h52w | 83.0.0 | 84.1.0 |
| soupsieve | CVE-2026-126190 | 2.9.1 | 4.0.0 |
| soupsieve | CVE-2026-126191 | 2.9.1 | 3.0.2 |
| soupsieve | CVE-2026-126192 | 2.9.1 | 2.10.0 |
| soupsieve | CVE-2026-126193 | 2.9.1 | 3.0.2 |
| tornado | CVE-2026-115927 | 6.5.7 | 6.6 |
| tornado | CVE-2026-116577 | 6.5.7 | 6.6 |
| tornado | CVE-2026-116578 | 6.5.7 | 6.6 |
| tornado | CVE-2026-126347 | 6.5.7 | 6.6.1 |
| tornado | GHSA-3hv7-mjh2-fv65 | 6.5.7 | 6.5.9 |
| tornado | GHSA-8423-8fgw-73vq | 6.5.7 | 6.5.8 |
| tornado | GHSA-c2m8-h5v5-343r | 6.5.7 | 6.5.9 |
| tornado | GHSA-chx6-46f5-w4vp | 6.5.7 | 6.5.9 |
| tornado | GHSA-wwv5-g3v4-889x | 6.5.7 | 6.5.8 |
| tornado | PYSEC-2026-3928 | 6.5.7 | 6.5.8 |
| urllib3 | PYSEC-2026-4175 | 2.7.0 | 2.8.0 |
| urllib3 | PYSEC-2026-4176 | 2.7.0 | 2.8.0 |
| urllib3 | PYSEC-2026-4177 | 2.7.0 | 2.8.0 |
| virtualenv | CVE-2026-113714 | 21.7.0 | 21.14.9 |
| virtualenv | CVE-2026-113717 | 21.7.0 | 21.14.9 |
| virtualenv | PYSEC-2026-4011 | 21.7.0 | 21.7.12 |
| virtualenv | PYSEC-2026-4012 | 21.7.0 | 21.7.11 |
| virtualenv | PYSEC-2026-4013 | 21.7.0 | 21.7.13 |
| virtualenv | PYSEC-2026-4014 | 21.7.0 | 21.7.12 |
| virtualenv | PYSEC-2026-4372 | 21.7.0 | 21.14.10 |
| virtualenv | PYSEC-2026-4374 | 21.7.0 | 21.14.9 |
| virtualenv | PYSEC-2026-4375 | 21.7.0 | 21.14.9 |
| virtualenv | PYSEC-2026-4377 | 21.7.0 | 21.14.9 |
| virtualenv | PYSEC-2026-4378 | 21.7.0 | 21.14.9 |
| virtualenv | PYSEC-2026-4379 | 21.7.0 | 21.14.9 |
| virtualenv | PYSEC-2026-4380 | 21.7.0 | 21.14.9 |
| virtualenv | PYSEC-2026-4381 | 21.7.0 | 21.14.9 |
| virtualenv | PYSEC-2026-4382 | 21.7.0 | 21.14.9 |
| virtualenv | PYSEC-2026-4384 | 21.7.0 | 21.14.7 |
| virtualenv | PYSEC-2026-4385 | 21.7.0 | 21.14.4 |
| virtualenv | PYSEC-2026-4386 | 21.7.0 | 21.14.2 |
| virtualenv | PYSEC-2026-4387 | 21.7.0 | 21.14.2 |

## Features

* #673: Added SSH-ready Docker-DB fixture support for GitHub Actions
* #676: Added secure ConfD RPC port exposure for Docker-DB integration tests
* #678: Provided documented ConfD credentials for disposable ITDE environments
* #682: Hardened SSH Docker-DB readiness retries and acceptance coverage

## Refactorings

* #685: Refactored Docker-DB SSH and ConfD Endpoint Handling
* #687: Added json-rpc basic confd integration tests
* #689: Refactored Docker-DB SSH and ConfD Endpoint Handling Part 2
* #695: Removed support for Python 3.10 and updated to exasol-toolbox version 12.0.0
* #700: Switched to Trusted Publishing

## Bugfixes

* #557: Fixed handling of unexpected messages returned by Docker `pull`

## Dependency Updates

### `main`

* Updated dependency `click:8.4.2` to `8.5.1`
* Updated dependency `gitpython:3.1.57` to `3.2.1`
* Updated dependency `humanfriendly:10.0` to `10.1`
* Updated dependency `jsonpickle:4.1.2` to `4.1.4`
* Updated dependency `simplejson:4.1.1` to `4.3.0`

### `dev`

* Updated dependency `exasol-bucketfs:2.2.0` to `2.4.1`
* Updated dependency `exasol-toolbox:10.4.0` to `14.0.1`
* Updated dependency `pyexasol:2.3.0` to `2.4.1`
* Updated dependency `pyinstaller:6.21.0` to `6.22.3`
* Updated dependency `pytest:9.1.1` to `9.2.0`
* Updated dependency `types-pyinstaller:6.21.0.20260616` to `6.22.1.20261122`
