# ArmoniK.Extensions.CSharp

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)

## Overview

This project contains the high-level C# APIs for [ArmoniK](https://github.com/aneoconsulting/ArmoniK), and the common code needed to develop your own API on top of it.

## Documentation

Full documentation (user guide, API reference, contributing guide) lives under [`.docs/`](.docs/) and is built with Sphinx. To build it locally:

```bash
python -m venv .venv-doc && source .venv-doc/bin/activate
pip install -r .docs/requirements.txt
tools/generate-csharp-doc.sh
sphinx-build -M html .docs build
```

Outputs are written to `build/html/index.html`. See [`.docs/README.md`](.docs/README.md) for details.
