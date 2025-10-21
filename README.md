# week1_proj — Quickstart for beginners

This quickstart assumes you're on Linux (zsh) and working in this repo at `/home/athena/Marcy-Lab-CLA/week1_proj`.

1) Create and activate a project virtual environment

```zsh
# create venv (use python3.11 if available)
python3.11 -m venv .venv || python3 -m venv .venv
source .venv/bin/activate

# upgrade pip
python -m pip install --upgrade pip
```

2) Install development tools

```zsh
python -m pip install pytest jupyter
python -m pip freeze > requirements.txt
```

3) Run the smoke test

```zsh
# run pytest from project root
python -m pytest
```

4) Start Jupyter

```zsh
jupyter lab  # or jupyter notebook
```

5) Timing code in notebooks

- In a notebook cell use `%%timeit`:

```python
%%timeit
sum([i*i for i in range(1000)])
```

6) Helpful tips

- Keep `.venv` in your project and ensure `.gitignore` contains `.venv/` so it won't be committed.
- If VS Code doesn't pick your venv, open Command Palette -> "Python: Select Interpreter" and pick `./.venv/bin/python`.
- If you want me to walk through these commands in your terminal, tell me and I'll run them for you.