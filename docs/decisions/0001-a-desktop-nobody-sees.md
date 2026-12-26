# 1. Windows are tested on a desktop that nobody sees

## Question

A test of a window needs a mouse and a keyboard. Whose?

## Decision

The tool makes a hidden desktop and posts messages to the window. The person's mouse and keyboard are not used.

## Why

Tests run while the person works, and a test can't type into the wrong window.

## Rejected

Moving the real mouse and sending real key presses.
