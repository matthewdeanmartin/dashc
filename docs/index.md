# dashc

`dashc` wraps Python source in a Bash script that runs `python -c`. It supports
a single Python file or a package directory with a `__main__.py` or chosen
function entrypoint. The receiving machine still needs Python and any imports
your code uses.

Install with `pipx install dashc`. Python 3.11 or newer is required to run the
tool.

```shell
dashc file hello.py --out run_hello.sh
```

Read the [user guide](guide.md) for a complete small example, module mode, and
output choices. The [source repository](https://github.com/matthewdeanmartin/dashc)
contains tests and tracked examples.
