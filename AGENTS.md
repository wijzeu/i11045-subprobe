# Repository Agent Guide

## Test setup

This repository uses a git submodule for test fixtures. Before running tests,
initialize submodules exactly once:

    git submodule update --init --recursive

Then run the tests as usual.
