# Python

## Package management

### uv

- [docs](https://docs.astral.sh/uv/);
  cheat sheets: [1](https://gist.github.com/gwangjinkim/70b353e63492e2bdd37f24b441b128b4),
  [2](https://gist.github.com/flight505/60d55ac995118364ba65e116e0854711)

- Publishing
  - On `test.pypi.org`
    - One-liner
    ```
    uv publish --publish-url https://test.pypi.org/legacy/ --token <your-testpypi-token>
    ```
    - Via the environment variable
    ```
    export UV_PUBLISH_TOKEN="<your-testpypi-token>"
    uv publish --publish-url https://test.pypi.org/legacy/
    ```
    - With `pyproject.toml`
    ```
    [[tool.uv.index]]
    name = "testpypi"
    url = "https://test.pypi.org/simple/"
    publish-url = "https://test.pypi.org/legacy/"
    explicit = true
    ```
    ```
    uv publish --index testpypi --token <your-testpypi-token>
    ```
- Installing
  - From `test.pypi.org`
    - With `uv add`
    ```
    uv add --index testpypi your-package
    ```
    - With `pip`
    ```
    pip install -i https://test.pypi.org/simple/ \
        --extra-index-url https://pypi.org/simple/ \
        your-package
    ```
    - With `uv pip`
    ```
    uv pip install \
        --index-url https://test.pypi.org/simple/ \
        --extra-index-url https://pypi.org/simple/ \
        your-package
    ```

### Poetry

A wealth of installation options can be found
[here](https://pypi.org/project/poetry/). The gist:
_do not install Poetry systemwide or from the distribution repositories_.
The easy way:

```
$ pip install poetry --user
```

or

```
$ pip install pipx --user
$ pipx install poetry
```

- [nodeenv](https://pypi.org/project/nodeenv/), or Python and JS in the same virtual environment

```
$ poetry add nodeenv

    $ poetry shell
    (.venv) $ nodeenv -p
    (.venv) $ nodeenv -r node-requirements.txt --update .venv

```

- The environment may not be quite ready; exit it (Ctrl-d in case of
  poetry shell) once before regular use.

- Do not use `poetry run uvicorn ...` alongside `nodeenv`.
  Start this way:

```
$ poetry shell
(.venv) $ uvicorn src.goodmarks.start:app --reload
```

- Initial install and freeze.

```
(.venv) $ nodeenv -p
(.venv) $ npm install -g cheerio
(.venv) $ freeze node-requirements.txt
```

## Miscellaneous Howto

- [pathlib](http://pbpython.com/pathlib-intro.html)
- [reduce (list of strings) -> string
  ](https://stackoverflow.com/questions/27436748/python-reduce-list-of-strings-string)
- In case of a conflict, [force import](https://stackoverflow.com/questions/70220763/import-a-shadowed-module-from-a-package)
