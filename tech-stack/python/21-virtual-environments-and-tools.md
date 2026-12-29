<a id="readme-top"></a>

## Virtual environments and tools

A **virtual environment** gives a project its own interpreter
entry point and installed packages. Two projects can use the
same Python release and depend on different versions of a library.

### Creating an environment

Check the base interpreter with `python --version`. We want
`Python 3.15.3`. From the project directory, run the first command
once and use the new interpreter for the remaining commands.

```sh
python -m venv .venv
.venv/bin/python --version
.venv/bin/python -m pip --version
```

| Task | macOS or Linux | Windows PowerShell |
|---|---|---|
| Run directly | `.venv/bin/python example.py` | `.\.venv\Scripts\python.exe example.py` |
| Activate in this shell | `source .venv/bin/activate` in Bash or Zsh | `.\.venv\Scripts\Activate.ps1` |
| Leave the activated environment | `deactivate` | `deactivate` |

Activation puts the environment's executables earlier on the shell's
search path. We can always use the explicit path. In an editor,
choose the same interpreter for running code and discovering tests.

<details>
<summary><strong>Under the hood</strong> · How can we tell which Python started?</summary>

```python
import sys

print(sys.version_info[:3])  # => (3, 15, 3)
print(sys.prefix != sys.base_prefix)  # => True
```

Run this block **inside the virtual environment**. `sys.prefix`
points at the environment and `sys.base_prefix` at its base
installation. `sys.executable` gives the path of the interpreter.
A virtual environment normally shares the base standard library
and isolates third-party packages. It provides no isolation from
files, environment variables or other operating system resources.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Installing a dependency

The examples in this guide need only the standard library. When a
project has external dependencies, run these commands with its
environment active.

| Command | When to use it |
|---|---|
| `python -m pip list` | Inspect installed distributions. |
| `python -m pip install -r requirements.txt` | Install the requirements in a project's file. |
| `python -m pip install -e .` | Work on a local installable project with an editable installation. |
| `python -m pip check` | Check the installed dependency requirements. |

`python -m pip` uses that interpreter's installer. A distribution
name on a package index can differ from the name used in `import`.
`pyproject.toml` can describe project metadata, supported Python,
dependencies and build tools. See the [packaging guide](https://packaging.python.org/en/latest/guides/writing-pyproject-toml/).

Keep project inputs and the chosen dependency versions needed for
reproducible deployments. Recreate `.venv` after moving a project.
Installed scripts can contain absolute paths.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Checking a file

| Check | What can it tell us? |
|---|---|
| `python -m py_compile example.py` | Can Python compile it? |
| `ruff check --target-version py315 example.py` | Are there common mistakes such as an unused import? |
| `ruff format --check --line-length 79 example.py` | Would the formatter change it? |
| [Type checking](./28-type-hints.md) | Do calls agree with the declared types? |
| [Tests](./38-testing-and-debugging.md) | Do the results match the behavior we promised? |

Ruff is an optional development tool. Follow [PEP 8](https://peps.python.org/pep-0008/)
for layout and naming. Use [PEP 257](https://peps.python.org/pep-0257/)
for docstrings. A formatter can wrap a call, but only a reader
can tell us whether its name makes sense.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [20. Modules and packages](./20-modules-and-packages.md) · [Contents](./README.md#contents) · [22. Classes and instances](./22-classes-and-instances.md) →
