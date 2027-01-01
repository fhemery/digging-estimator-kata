# Starter seed : Python - Pytest - Pytest-coverage

Uses :
* __Pip__ as build system
* __Pytest__ as unit testing engine
* __Python unittest__ as mocking framework
* __Pytest-coverage__ as coverage engine

## Installation

Once you have created your virtual environment :

> pip install -r requirements.txt

## Running the test

> pytest

At first launch, one test should pass, the other should fail

## Getting coverage

> pytest --cov=src

## Launch mutation testing

> cosmic-ray init cosmic-ray.toml mutation.sqlite
>
> cosmic-ray exec cosmic-ray.toml mutation.sqlite
>
> cr-report mutation.sqlite

You need green tests to perform the mutation testing. Delete `mutation.sqlite` before starting a new session.