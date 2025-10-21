## Linux (Ubuntu/Debian) — Python 3.11 VS Code + venv + pip + pytest + Jupyter checklist

This checklist assumes you're using zsh and want a per-project virtual environment inside the project folder (`week1_proj/.venv`). Adjust paths if you prefer a global/shared environment.

1) Confirm system Python or install Python 3.11

 - Check whether Python 3.11 is available:
	 ```zsh
	 python3.11 --version || python3 --version
	 ```
 - If not installed, on Debian/Ubuntu:
	 ```zsh
	 sudo apt update
	 sudo apt install -y software-properties-common
	 sudo add-apt-repository -y ppa:deadsnakes/ppa
	 sudo apt update
	 sudo apt install -y python3.11 python3.11-venv python3.11-dev python3.11-distutils
	 ```

2) Create a project-local virtual environment (recommended)

 - From the repository root or inside `week1_proj`:
	 ```zsh
	 cd /home/athena/Marcy-Lab-CLA/week1_proj
	 python3.11 -m venv .venv
	 source .venv/bin/activate
	 python -m pip install --upgrade pip
	 ```

3) Install development tools (pytest, Jupyter)

 - With the venv activated:
	 ```zsh
	 python -m pip install pytest jupyter
	 python -m pip freeze > requirements.txt
	 ```

4) Configure VS Code

 - Install the Python extension (ms-python.python) and the Jupyter extension in VS Code.
 - Open the project in VS Code and set the interpreter to the project venv:
	 - Command Palette -> Python: Select Interpreter -> choose `/home/athena/Marcy-Lab-CLA/week1_proj/.venv/bin/python`.
 - Optional workspace settings (create `.vscode/settings.json`):
	 ```json
	 {
		 "python.pythonPath": "./.venv/bin/python",
		 "python.defaultInterpreterPath": "./.venv/bin/python"
	 }
	 ```

5) Running tests with pytest

 - From the project root with the venv active:
	 ```zsh
	 python -m pytest
	 # or more verbosely
	 python -m pytest -q
	 ```
 - In VS Code, use the Test Explorer (Python extension) after setting the interpreter.

6) Using Jupyter notebooks

 - Start a notebook server with the venv active:
	 ```zsh
	 jupyter notebook
	 # or
	 jupyter lab
	 ```
 - To make your venv available as a kernel in Jupyter:
	 ```zsh
	 python -m ipykernel install --user --name=week1_proj --display-name "Python (week1_proj)"
	 ```

7) Timing and benchmarking

 - In notebooks use `%%timeit` at the top of a cell. Example:
	 ```python
	 %%timeit
	 sum([i*i for i in range(1000)])
	 ```
 - In scripts use the standard `timeit` module or `python -m timeit`:
	 ```zsh
	 python -m timeit -s "from math import sqrt" "sqrt(144)"
	 ```

8) Useful git ignores (project-level `.gitignore`)

 - Ensure the project `.gitignore` contains:
	 ```text
	 .venv/
	 testenv/
	 __pycache__/
	 .ipynb_checkpoints/
	 .pytest_cache/
	 .vscode/
	 ```

9) Troubleshooting

 - If `python3.11` is not found, ensure the installation completed and your PATH includes `/usr/bin` or the distribution-provided binary.
 - If extensions don't detect the venv, set the interpreter path explicitly in VS Code workspace settings.
 - If tests fail with import errors, ensure the venv is activated or the VS Code interpreter is set correctly.

10) Quick commands summary

 ```zsh
 cd /home/athena/Marcy-Lab-CLA/week1_proj
 python3.11 -m venv .venv
 source .venv/bin/activate
 python -m pip install --upgrade pip
 python -m pip install pytest jupyter
 python -m pip freeze > requirements.txt
 python -m pytest
 jupyter lab
 ```

---

This document covers a minimal Linux-centered setup for Python 3.11, VS Code integration, virtual environments, pip usage, pytest for testing, and Jupyter for interactive work.
