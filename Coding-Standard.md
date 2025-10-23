# SPHINX Documentation Setup

## Overview

We are using **SPHINX** for generating documentation in our Python projects. SPHINX helps automatically generate documentation from docstrings in the code.

## SPHINX Documentation Tool

### 1. Install the AutoDocstring Extension

First, install the **autoDocstring** extension in the **Visual Studio Code** editor. This extension automatically generates Python docstrings for your code.

### 2. Configure `settings.json`

Once installed, a `settings.json` file will be created. This file contains properties for customizing the docstring format. You can edit it according to your project requirements.

Here’s the configuration for `settings.json`:

```json
{
    "autoDocstring.docstringFormat": "numpy",
    "autoDocstring.includeExtendedSummary": true,
    "autoDocstring.includeName": true,
    "autoDocstring.logLevel": "Debug",
    "autoDocstring.startOnNewLine": true,
    "workbench.colorTheme": "GitHub Dark Default"
}


###3.Documentation Format

def add(number1, number2):
    """
    add adds 2 numbers.

    extended_summary

    Parameters
    ----------
    number1 : int
        First Number
    number2 : int
        Second Number

    Returns
    -------
    int
        Sum
    """
    return number1 + number2


###4.PEP 257 - Docstring Conventions

This documentation follows PEP 257, the Python standard for docstring conventions. It ensures consistency and readability in the documentation.