# About Test Suites

A Test Suite aggregates Test Cases and Test Suites (recursively). It's basically a tree structure.

Test Suites are useful, both for aggregating (or grouping) sets of tests together, and also for allowing those groups to contain a common setup (initialization) and teardown (close) setup.

For example, maybe you have a set of Development tests (that you want to run all the time during development) and a set of Build tests (that you want to run before each build). You might want to share some Test Cases between these two Test Suites, but exclude certain Test Cases from Build until they are fully working.