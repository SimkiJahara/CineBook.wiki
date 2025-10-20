
**Author: Nafisa Mehzabin (NF)**

# Python Documentation Tool: Sphinx

## Introduction

Sphinx is an open-source documentation generator for Python projects. It reads specially 
formatted text files (written in reStructuredText, or .rst) and produces professional API 
documentation in formats like HTML, PDF, or ePub. For our movie ticket booking system, 
Sphinx will generate documentation for the backend Python modules that handle user 
registration, movie scheduling, and ticket booking.

## Basic Syntax (reStructuredText)

reStructuredText (reST) is the markup language Sphinx uses. It’s easy to format text, lists, and 
code examples.

<img width="466" height="100" alt="Screenshot 2025-10-20 at 10 29 50 PM" src="https://github.com/user-attachments/assets/e722cd01-4e60-4421-91c5-e2bce98bab55" />


This is *italic text* and this is **bold text**.

Here's a list:
- Book tickets
- View showtimes
- Check booking history

You can include Python code snippets using the directive:

<img width="466" height="91" alt="Screenshot 2025-10-20 at 10 37 15 PM" src="https://github.com/user-attachments/assets/552a8414-46bd-4578-acab-f13b1cf2f975" />

![Code Block Directive Example]()

## Installation

The installation is very easy. To install Sphinx in your Python environment:

Step 1: Open your terminal and type this:

<img width="466" height="26" alt="Screenshot 2025-10-20 at 10 40 12 PM" src="https://github.com/user-attachments/assets/feda177f-2639-4f1a-b65a-92814f8b78e6" />


![Pip Install Sphinx Command]()

Initialize it inside your project folder:

<img width="466" height="26" alt="Screenshot 2025-10-20 at 10 41 27 PM" src="https://github.com/user-attachments/assets/ac20f509-f088-47be-9c1e-17ed4624fbcb" />


![Sphinx Quickstart Command]()

This will create a docs/ directory with:

- conf.py — your configuration file
- index.rst — the main page of your documentation
- Makefile — used for building the docs

To build the HTML documentation later, just run:

<img width="466" height="26" alt="Screenshot 2025-10-20 at 10 42 22 PM" src="https://github.com/user-attachments/assets/581f60ae-f47a-4847-a55f-c8ee2b69fb6b" />


![Make HTML Command]()

The output HTML files appear in docs/_build/html/.

## Documenting Code with Docstrings

Sphinx can automatically extract documentation from your Python docstrings using extensions 
such as autodoc.

<img width="466" height="113" alt="Screenshot 2025-10-20 at 10 42 50 PM" src="https://github.com/user-attachments/assets/5387c61b-8985-4afb-aa65-280579cd6a5e" />


![Get Available Movies Function Example]()

You’ll reference this function in your .rst file like so:

<img width="466" height="25" alt="Screenshot 2025-10-20 at 10 43 28 PM" src="https://github.com/user-attachments/assets/3f5004f7-0b85-4efa-9f18-d9dc930f7cd2" />


![Autofunction Directive Example]()

During the build, Sphinx will pull the docstring and format it in HTML automatically.

## Including API and Module Docs

Once your conf.py includes the line:

<img width="466" height="25" alt="Screenshot 2025-10-20 at 10 44 21 PM" src="https://github.com/user-attachments/assets/5ba0199d-3720-4e95-8fff-159e769a2296" />


![Extensions Autodoc Line]()

You can add a file called api_reference.rst:

<img width="466" height="112" alt="Screenshot 2025-10-20 at 10 44 50 PM" src="https://github.com/user-attachments/assets/3302a9f4-60b7-45c1-9208-e8d3daf6a369" />


![API Reference RST Example]()

This will generate API documentation for your Python module.

Here is a short video that will explain how to install Sphinx if all these texts became too 
overwhelming for you: https://www.youtube.com/watch?v=VcPVfmmsfa4 (watching the 
first 5 minutes would suffice)

## Why are we going to use Sphinx?

### Advantages of Sphinx

- Compatible with ReadTheDocs for free online hosting.
- Generates multiple formats (HTML, PDF).
- Supports rich text, math, and code formatting.
- Keeps documentation synchronized with actual Python code.
- Extensible with plugins and custom themes.

### Limitations

- Requires learning reStructuredText syntax, which can feel verbose.
- Must maintain docstrings diligently to prevent outdated documentation.
- Doesn’t directly handle frontend JS/CSS unless integrated separately.

