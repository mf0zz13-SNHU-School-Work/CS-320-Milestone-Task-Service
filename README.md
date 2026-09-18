# Task Service — CS-320 Milestone

**Status:** Historical milestone. This repository contains the task portion of the later [integrated CS-320 testing project](https://github.com/mf0zz13/CS-320-Reflection), which is the canonical portfolio entry for the course.

The Java project models tasks, enforces field constraints, stores records in an in-memory HashMap, and includes JUnit 5 tests for the model and service operations.

## Implemented requirements

| Field | Validation in the source |
| --- | --- |
| Task ID | Non-null and no more than 10 characters; generated sequentially by the service |
| Task name | Non-null and no more than 20 characters |
| Description | Non-null and no more than 50 characters |

The service can add and delete a task and update its name or description. Records exist only for the lifetime of the service instance.

## Tests included

- [TaskTest.java](./src/Test/TaskTest.java) checks a valid task, over-length values, and null inputs.
- [TaskServiceTest.java](./src/Test/TaskServiceTest.java) exercises adding, deleting, and updating tasks.

JUnit 5 library metadata is committed for IntelliJ IDEA, but the repository has no Maven or Gradle build descriptor. The tests were inspected but not independently executed for this README update, so their presence is not presented as a new passing test result.

## Project files

- [Task.java](./src/TaskService/Task.java) — task model and validation
- [TaskService.java](./src/TaskService/TaskService.java) — generated IDs and in-memory service operations
- [TaskTest.java](./src/Test/TaskTest.java) — model tests
- [TaskServiceTest.java](./src/Test/TaskServiceTest.java) — service tests

The repository also contains a generated **out/production** copy of project files. That generated tree is not the source of record and was not modified during the README update.

## Current limitations

- Service methods catch broad exceptions and print an error instead of returning a result or propagating a typed failure.
- IDs restart at zero for every service instance.
- The backing map is public, and there is no persistence, HTTP API, authentication, or concurrency handling.
- There is no portable command-line test configuration.
- The tests cover the main success paths and constructor bounds but do not cover every invalid service operation.

## Academic context

This repository was completed as an SNHU CS-320 milestone focused on translating explicit requirements into validation code and unit tests. The later [integrated repository](https://github.com/mf0zz13/CS-320-Reflection) adds contact and appointment services and the course reflection.
