# Style guide

In general, you should use [`uncrustify`](https://github.com/uncrustify/uncrustify) with the `uncrustify.ini` file from the repo. There are also automatic checks for your PR.

## Names

Class, method and variable names are all in `snake_case`. Class names should end in `_t`.

File names are all lowercase, with `-` as word separator. Headers end in `.hpp`. So, a header could be called `this-is-example-header.hpp`.

## Headers

1. Use #pragma once instead of `#ifdef`.