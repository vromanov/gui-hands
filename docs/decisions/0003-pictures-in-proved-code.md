# 3. Pictures are compared by code with promises

## Question

What says that two windows look the same?

## Decision

The library `pictures` compares them pixel by pixel and names the smallest box around what differs.

## Why

A comparison that is wrong in one direction lets every change pass.

## Rejected

A comparison by hash, which can't say where the difference is. A tolerance for close colours.
