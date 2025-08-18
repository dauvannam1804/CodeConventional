# CodeConventional

This project demonstrates a Python setup with pre-commit hooks and conventional commits using Commitizen.

## Setup Environment

Create a Python 3.11 environment using Conda:

```bash
conda create -n convention python=3.11 -y
conda activate convention
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Setup Pre-commit

Generate a sample pre-commit config:

```bash
pre-commit sample-config > .pre-commit-config.yaml
```

Edit `.pre-commit-config.yaml` to add the hooks you want.

Install pre-commit hooks:

```bash
pre-commit install
```

## Git Workflow with Commitizen

Stage changes:

```bash
git add <file>
```

Commit using Commitizen:

```bash
cz commit
```

Push changes:

```bash
git push
```

## References

* [Pre-commit official site](https://pre-commit.com/)
* [Automate Python formatting with Ruff and Pre-commit](https://medium.com/@kutayeroglu/automate-python-formatting-with-ruff-and-pre-commit-b6cd904b727e)
* [Pre-commit new hooks](https://pre-commit.com/#new-hooks)
* 
