# Changelog


## 2022-04-05
- Support passing options through the config file as well as CLI

## 2022-04-08
- Handle the duplicate key case by merging the values instead of failing

## 2022-04-08
- Remove the feature flag now that the feature is fully rolled out

## 2022-04-11
- Correct the default path used when no config file is specified

## 2022-04-17
- Bump dependency to get the security fix for the reported CVE

## 2022-04-20
- Simplify the config validation by using a declarative schema

## 2022-05-08
- Add a note in the README about the breaking change in 2.0

## 2022-05-17
- Remove the experimental feature that didn't make it into the release

## 2022-05-17
- Correct the formula used for calculating the backoff delay

## 2022-05-20
- Implement a small in-memory cache for the config to avoid re-reading

## 2022-05-26
- Refactor the parser to use a proper state machine instead of regex

## 2022-06-07
- Refactor config loading into a separate module for better testability

## 2022-06-10
- Handle connection reset by the peer without crashing the worker

## 2022-06-10
- Remove the feature flag now that the feature is fully rolled out

## 2022-06-13
- Add a smoke test that runs in CI to catch obvious regressions

## 2022-06-19
- Handle the redirect response and follow it to get the final resource

## 2022-06-19
- Implement basic rate limiting to avoid overwhelming the downstream service

## 2022-06-22
- Simplify the config merge logic so overrides are predictable

## 2022-06-22
- Fix incorrect type hint that was causing mypy to fail in CI

## 2022-06-22
- Remove hardcoded credentials and move to env-based configuration

## 2022-06-22
- Add a comment explaining why we disable the linter on this line

## 2022-06-28
- Clean up debug print statements before the release

## 2022-07-04
- Handle the redirect response and follow it to get the final resource

## 2022-07-04
- Handle the case when the external service returns an empty list

## 2022-07-07
- Correct the formula used for calculating the backoff delay

## 2022-07-13
- Update the deployment docs with the new environment variables

## 2022-07-19
- Correct the docstring to match the actual behavior of the function

## 2022-07-19
- Implement request ID propagation for better tracing across services

## 2022-07-19
- Remove redundant check that was already covered by the validator

## 2022-08-06
- Adjust the threshold so we only log when it's actually an issue

## 2022-08-09
- Implement proper cleanup of resources when the process receives SIGTERM

## 2022-08-12
- Handle the partial write case and retry the remaining bytes

## 2022-08-30
- Clean up unused imports and fix formatting to match the project style guide

## 2022-09-02
- Handle edge case when the response body is empty but status is 200

## 2022-09-02
- Fix race condition in the cache that could return stale data under load

## 2022-09-08
- Improve the error recovery when the database connection is lost

## 2022-09-08
- Update dependencies and resolve compatibility warning from pytest

## 2022-09-14
- Update README with installation steps and environment variable documentation

## 2022-09-23
- Update the API docs with the new query parameters and examples

## 2022-09-23
- Adjust buffer size for the stream reader to reduce memory usage

## 2022-10-14
- Clean up the TODO comments that were already addressed

## 2022-10-20
- Handle the partial write case and retry the remaining bytes
