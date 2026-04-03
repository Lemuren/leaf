# Leaf - Generate Documentation for Bygg Modules
A small, POSIX-compliant shell script to generate HTML documentation for `bygg` modules.

Run `leaf PATH` to generate documentation.
This will find all header files recursively and generate module
documentation for each one.

To ensure the script is POSIX compliant we run `shellcheck` on it:

```bash
shellcheck -o all --norc leaf
```
