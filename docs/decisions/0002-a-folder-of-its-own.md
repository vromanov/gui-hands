# 2. A program under test gets its own LOCALAPPDATA

## Question

A program keeps settings and data of the person. What does a test see and change?

## Decision

Each run gets an empty folder as `LOCALAPPDATA`, deleted after it. `driver` starts no program without one.

## Why

A test must not read or overwrite what the person kept, and no run may depend on an earlier one.

## Rejected

Backing up the real folder and putting it back.
