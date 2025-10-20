**Author: Umme Jahara Simki (SM)**

# JS Documentation

<img width="200" height="200" alt="1" src="https://github.com/user-attachments/assets/8490bbb1-c209-45ec-a324-5a37eeeb5316" />



## Introduction

JSDoc is a powerful, open-source documentation generation tool specifically designed for 
JavaScript code. It enables developers to embed structured comments directly in their source 
files using a markup syntax similar to JavaDoc or Doxygen. These comments are then parsed to 
automatically generate API documentation in formats like HTML, making it easier for teams to 
understand code structure, functions, parameters, return values, and more. JSDoc is particularly 
useful for projects involving HTML, CSS, and JavaScript frontends, such as our multi-tenant 
movie ticket booking system, where it can document client-side logic for features like user 
authentication, movie listings, seat selection, and real-time updates via WebSockets. It's widely 
adopted because it integrates seamlessly with IDEs like Visual Studio Code for autocompletion 
and type hints, and it serves as a lightweight alternative to TypeScript for adding type safety 
without a build step.

## Basic Syntax

JSDoc comments begin with /** and finish with */ and they go just before the code part they 
describe. We use @tags to give more details. Here a simple example from our project like a 
function to get movie listings:

<img width="754" height="248" alt="Screenshot 2025-10-20 at 2 16 52 PM" src="https://github.com/user-attachments/assets/a0e8a089-2584-4122-ba67-5499cf2ada28" />


## Tags and Types

JSDoc have many tags to document different parts of the code. Some common one include:

- @param: Describe a function parameter with its type and maybe a note (e.g. @param {number} id - The unique identifier for the movie).
- @returns: Tell what the function return and its type (e.g. @returns {boolean} True if booking was successful).
- @type: Set the type for a variable (e.g. /** @type {string} */ const theaterName;).

- @description: Give a full explanation of the code.
- @example: Show code snippets on how to use it.
- @see: Point to other related docs or resources.
- @async: Mark if the function is async useful for promises in things like payment.
- @throws: Describe errors that might happen (e.g. @throws {Error} If API request fails).

In our project we can use @param for inputs in seat selection or @returns for booking confirm. 
JSDoc also let you use types like TypeScript such as unions ({string|number}) or make custom 
types with @typedef.

## Installation

How to install JSDoc? You can install it global for easy use in command line across projects:

<img width="754" height="46" alt="Screenshot 2025-10-20 at 2 18 09 PM" src="https://github.com/user-attachments/assets/9a5313a1-975e-4ffb-b57a-cce81e3d0c20" />


Or install as dev dependency for one project which is better for version control:

<img width="754" height="46" alt="Screenshot 2025-10-20 at 2 18 18 PM" src="https://github.com/user-attachments/assets/30fa60b4-080b-4b7c-8a74-d021deeec6dc" />


This setup fit well with our HTML/CSS/JS front end and don't conflict with the Python FastAPI 
back end

## Usage

To start add JSDoc comments to your JavaScript files like in the basic example. For a video 
guide check this crash course: Documenting Your JavaScript | JSDoc Crash Course.

## Document

Start by putting a /** comment block above each module class function or variable you want 
document. Keep it simple with just description or add tags for better output. For example in our 
projects seat selection:

<img width="754" height="263" alt="Screenshot 2025-10-20 at 2 20 23 PM" src="https://github.com/user-attachments/assets/df7dd3a0-1f08-460a-a1b1-166018735391" />


The more tags you add like @param or @example the better the API docs get. But balance it to 
not make maintenance too hard focus on main features like user profile edit or promo codes.

## Export

To make the documentation site run:

<img width="754" height="47" alt="Screenshot 2025-10-20 at 2 21 06 PM" src="https://github.com/user-attachments/assets/b2d6cef6-ea6d-45e1-bafd-844a76d265f3" />


For a folder of JS files like frontend scripts

<img width="754" height="47" alt="Screenshot 2025-10-20 at 2 21 12 PM" src="https://github.com/user-attachments/assets/171b64e1-2ead-4728-9571-c9a7a36dd197" />


This make a HTML site with navigation indexes and search. You can customize with a config file 
(jsdoc.json) for themes or plugins and use Markdown in descriptions for better format.

## Source Code

Here some example codes from our project: A simple user auth function and a movie filter tool.

<img width="754" height="505" alt="Screenshot 2025-10-20 at 2 22 20 PM" src="https://github.com/user-attachments/assets/cb0c3dcd-72be-4e22-9ce8-35a3e56c552d" />


## Produced Documentation

The HTML docs generated would have sections for each item with descriptions params returns 
and examples nice and neat. For example the authenticateUser function might look like:

- authenticateUser(credential, role)

  - Description: Authenticates a user via email/phone OTP.
  - Parameters:

    - credential (string): Email or phone number.
    - role (string): User role: "user" or "theater".
  - Returns: Promise<Object> - Authentication token and user data.
  - Async: Yes

Similar for filterMovies with links to other parts.

## Documentation for Test Files

For testing JS code like unit tests for booking history or reviews use a structure format:

Add a class level description attributes and test cases list:

<img width="754" height="276" alt="Screenshot 2025-10-20 at 2 23 19 PM" src="https://github.com/user-attachments/assets/011a34fd-5417-48ff-93cf-0f312d920475" />


## Pros and Cons of JSDoc

### Why JSDoc?

- Markup language support: Integrates Markdown for lists, code blocks, and links in comments.
- Automatic document generation: Parses comments to create HTML docs with indexes and cross-references.
- Extensibility: Plugins for themes, Markdown, and integration with tools like ESLint.
- Cross-referencing and indexing: Easy @see links to other functions or external docs.
- Multiple output formats: HTML by default, but extendable to PDF or other via plugins.
- Integration with version control systems: Docs can be generated in CI/CD pipelines.
- IDE support: Provides IntelliSense, type checking, and tooltips in VS Code without transpilation.
- Self-documenting code: Keeps docs in sync with code, ideal for collaborative projects like your multi-tenant system.

### Why not JSDoc?

- Learning curve: Syntax and tags can be overwhelming for beginners, though less so than TypeScript.
- Potential overhead: Maintaining detailed comments adds time, especially in large frontends with many interactive features.
- Less powerful types: While it offers type hints, it's not as robust as TypeScript for complex type systems.
- Outdated docs risk: If comments aren't updated with code changes, docs can mislead.
- Weird syntax for some: The @tag format feels verbose compared to modern annotations.
- Integration with non-JS parts: Works best for pure JS; coordinating with your Python FastAPI docs (e.g., via Swagger) requires separate tools.

In summary, JSDoc is a robust choice for documenting JS frontend in this project, promoting 
better maintainability and team collaboration without adding build complexity. It aligns well with 
code documentation generators, API docs, and standards for readability.