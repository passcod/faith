# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.1.2](https://github.com/passcod/faith/compare/web-faith-v1.1.1...web-faith-v1.1.2) - 2026-12-09

### Other

- updated the following local packages: web-faith-conn-tracker

## [1.1.1](https://github.com/passcod/faith/compare/web-faith-v1.1.0...web-faith-v1.1.1) - 2026-11-18

### Fixed

- *(pool)* Y3: replay a request whose reused connection was reset before any response
- *(lint)* Y3: clear the workspace's clippy warnings and run clippy in CI
- *(ci)* refuse extra roots on Android, and tamper with a cache copy in the revocation test
- *(revocation)* end paths at self-issued certs, time out the poller, tag sessions by verified epoch

### Other

- update revocation spec, update 32 files
- check revocation on every agent's connections
- hand the resolver Faith's rustls config for encrypted DNS
- build reqwest's rustls config in Faith
- *(web-faith)* release v1.1.0

## [1.1.0](https://github.com/passcod/faith/compare/web-faith-v1.0.1...web-faith-v1.1.0) - 2026-09-25

### Other

- update 13 files
- update 2 specs, update 10 files
- update 15 files
