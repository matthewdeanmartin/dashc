# User guide

## Package one file

Create `hello.py`:

```python
print("Hello from dashc")
```

Generate a script and run it in Bash:

```shell
dashc file hello.py --out run_hello.sh
bash run_hello.sh
```

The output script contains the source as a compressed payload by default and
runs it through `python -c`. Use `--plain-text` for readable embedded source,
or `--one-line` to print a single shell command instead of a script with a
shebang. If `--out` is omitted, `dashc` prints the generated output.

## Package a module

For a package directory with `__main__.py`:

```shell
dashc module ./my_package --out run_package.sh
```

You can specify an entrypoint with `--entrypoint package.module:main`. Module
mode bundles the selected source directory as an in-memory ZIP. The generated
script runs the package or calls the entrypoint when executed.

## Preview and requirements

Use `--dry-run` after `file` or `module` to avoid writing an output file.
The generated script requires Bash and a Python interpreter on the target
machine. It does not bundle third-party dependencies used by your code.
Review source before generating or running a script, especially when it came
from an untrusted source.
