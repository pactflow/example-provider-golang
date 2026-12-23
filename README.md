# Example Provider

![Build](https://github.com/pactflow/example-provider-golang/workflows/Build/badge.svg)

[![Can I deploy Status](https://testdemo.pactflow.io/pacticipants/pactflow-example-provider-golang/branches/master/latest-version/can-i-deploy/to-environment/production/badge.svg)](https://testdemo.pactflow.io/overview/provider/pactflow-example-consumer-golang/consumer/pactflow-example-consumer-golang)

This is an example of a (Gin-based) Golang provider that uses Pact, [PactFlow](https://pactflow.io) and GitHub Actions to ensure that it is compatible with the expectations its consumers have of it.

The project uses a Makefile to simulate a very simple build pipeline with two stages - test and deploy.

Want to see what this example publishes? Browse the [read-only PactFlow demo workspace](https://testdemo.pactflow.io/login?code=88f7810e-c7dc-493b-9c3d-7849952f1d9a) (no sign-up needed) and look for the `pactflow-example-provider-golang` application. Our CI publishes this example's contracts and verification results there.

Want to run it yourself? Fork this repository and create a [free PactFlow trial account](https://pactflow.io/try-for-free/). Then create a read/write API token in your workspace settings, add it to your fork as the `PACTFLOW_TOKEN_FOR_CI_CD_WORKSHOP` GitHub Actions secret, and set `PACT_BROKER_BASE_URL` in `.github/workflows/build.yml`, `.github/workflows/contract_requiring_verification_published.yml` and `.github/workflows/verify_changed_pact.yml` to your workspace URL (e.g. `https://<your-account>.pactflow.io`).

## Pre-Requisites

In order to use pact-go v2, you must install pact ffi system libraries to your machine.

```
make install
```

In order to use the pact cli tools, which interact with a pact broker, the Ruby standalone binaries must be installed, the following script will download them and add them to your system PATH

```
make install_cli
```

## Usage

See the [PactFlow CI/CD Workshop](https://github.com/pactflow/ci-cd-workshop).

```
make fake_ci
```
