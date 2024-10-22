# GitHub Actions CI Setup for JavaScript Project

## What is GitHub Actions?
GitHub Actions is an automation tool integrated with GitHub that allows you to build, test, and deploy code automatically based on events like pushes or pull requests. It is perfect for setting up Continuous Integration (CI) and Continuous Deployment (CD) pipelines.

## What is Continuous Integration (CI)?
Continuous Integration (CI) is a software development practice where code changes are automatically tested and integrated into the shared codebase frequently. This ensures that errors or conflicts are caught early.

# Installation

## Prerequisites

- **Node.js:** Ensure you have Node.js installed. You can download it from [here](https://nodejs.org/).

## Navigate to your project directory using the terminal.

<p align="center">
  <a>
    <img src=" Images/navigateToProjectDirectory.PNG" alt="Navigate to Project Directory" width="300"/>
  </a>
</p>

## Install npm dependencies (specified in your package.json file):

<p align="center">
  <a>
    <img src=" Images/npmInstall.PNG" alt="npm install" width="300"/>
  </a>
</p>

## Install jest for testing

<p align="center">
  <a>
    <img src=" Images/jestInstall.PNG" alt="Install jest" width="300"/>
  </a>
</p>


## Project Structure
Your project should have the following structure:

<p align="center">
  <a>
    <img src=" Images/projectStructure.PNG" alt="Project Structure" width="300"/>
  </a>
</p>


- `module1.js`, `module2.js`, and `module3.js`: JavaScript files representing your modules.
- `tests/`: Contains Jest test files for each module.
- `package.json`: Project's package configuration file.
- `.github/workflows/ci.yml`: The GitHub Actions CI configuration file.

---

## 2. Create Module Files

You need to create three JavaScript module files: `module1.js`, `module2.js`, and `module3.js`.

### module1.js

<p align="center">
  <a>
    <img src=" Images/projectStructure.PNG" alt="module1.js" width="300"/>
  </a>
</p>

### module2.js

<p align="center">
  <a>
    <img src=" Images/projectStructure.PNG" alt="module2.js" width="300"/>
  </a>
</p>

### module3.js

<p align="center">
  <a>
    <img src=" Images/projectStructure.PNG" alt="module3.js" width="300"/>
  </a>
</p>

## 3. Set up tests for each module

Next, create the test files in the tests/ directory to ensure each module works correctly using Jest.

### tests/module1.test.js

<p align="center">
  <a>
    <img src=" Images/projectStructure.PNG" alt="tests/module1.test.js" width="300"/>
  </a>
</p>

### tests/module2.test.js

<p align="center">
  <a>
    <img src=" Images/projectStructure.PNG" alt="tests/module2.test.js" width="300"/>
  </a>
</p>

### tests/module3.test.js

<p align="center">
  <a>
    <img src=" Images/projectStructure.PNG" alt="tests/module3.test.js" width="300"/>
  </a>
</p>

## 4. Configure package.json file

Make sure your package.json contains the necessary scripts to run each module's tests individually as well as collectively.

<p align="center">
  <a>
    <img src=" Images/projectStructure.PNG" alt="package.json" width="300"/>
  </a>
</p>

## 5. Set Up GitHub Actions for CI

Create the GitHub Actions configuration file to set up continuous integration. The file is located at .github/workflows/ci.yml.

<p align="center">
  <a>
    <img src=" Images/projectStructure.PNG" alt="ci.yml " width="300"/>
  </a>
</p>