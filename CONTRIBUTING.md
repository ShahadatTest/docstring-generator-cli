# Contributing

[Open an issue](https://github.com/brownricee/docstring-generator-cli/issues) to
report a bug or suggest a feature. For a bug, include the command you ran, its
output, and a small Python file that triggers it.

## Set up

You need Python 3.10 or newer. Fork the repo on GitHub, then run:

```bash
git clone https://github.com/YOUR-USERNAME/docstring-generator-cli
cd docstring-generator-cli
python -m venv .venv
source .venv/bin/activate    # Windows PowerShell: .venv\Scripts\Activate.ps1
pip install -e ".[dev,fill]" --extra-index-url https://abetlen.github.io/llama-cpp-python/whl/cpu
```

## Run the tests

```bash
pytest --ignore tests/test_lora.py --ignore tests/test_model.py
```

The two ignored files need PyTorch. CI runs them on your pull request.

## Open a pull request

1. Create a branch and fix one thing.
2. For a bug fix, add a test that fails without your change.
3. Update the README if users will see a difference.
4. Open a pull request against `main`. Say why the change is needed and how you
   tested it.
