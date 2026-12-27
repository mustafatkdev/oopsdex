---
title: pip can't build this package on your computer
match: 'Failed building wheel for |failed-wheel-build-for-install|Getting requirements to build wheel did not run successfully'
example:
  - 'ERROR: Failed building wheel for psycopg2'
  - 'error: failed-wheel-build-for-install'
  - '× Getting requirements to build wheel did not run successfully.'
links:
  - https://packaging.python.org/en/latest/tutorials/installing-packages/#source-distributions-vs-wheels
  - https://www.psycopg.org/docs/install.html
---

## Cause
For many packages, pip gets a ready file, a "wheel". Here, there is none for your system
or your Python version, so pip tries to build it. For this, a compiler or a library is
missing. The real reason is further up in the output.

## Fix
1. Update pip, and try again. An old pip doesn't know the newer ready files:
   `python -m pip install --upgrade pip`
2. Look if there is a ready file at all: `pip install --only-binary :all: <package>`
   If it finds none, your Python may be too new for this version of the package. Try a
   newer version of the package, or a Python that is one version older.
3. For `psycopg2`, use the ready one: `pip install psycopg2-binary`
   The code stays the same: `import psycopg2`
4. If you must build it, look for the first "error" further up:
   - "gcc" or "Microsoft Visual C++" is missing: install a compiler. On Ubuntu and Debian:
     `sudo apt install build-essential python3-dev`. On Windows: "Build Tools for Visual
     Studio".
   - "pg_config" is missing: `sudo apt install libpq-dev`
   - A file that ends with `.h` is missing: search for its name. The package often ends
     with `-dev`.
5. In Docker, an `alpine` image often has no ready files. `python:3.13-slim` has more.
