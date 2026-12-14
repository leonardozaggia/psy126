---
jupytext:
  formats: md:myst
  text_representation:
    extension: .md
    format_name: myst
    format_version: 0.13
    jupytext_version: 1.11.5
kernelspec:
  display_name: Python 3
  language: python
  name: python3
---

# 1.1 Installation

This semester we stay entirely within Python. On top of the packages you know from last semester, we will mainly use two packages for psychometric modelling: `mirt` (item response theory) and `semopy` (confirmatory factor analysis and structural equation modelling).

You should have the following installed from last semester already:

- Anaconda (miniforge)
- Code editor (e.g. Visual Studio code)

If not, please re-visit the installation instructions from the [psy111](https://mibur1.github.io/psy111/book/introduction/1_Setup/0_Introduction.html) module.

As we need a few new packages this semester, we start by setting up a new conda environment for the course.

In the Miniforge prompt (later, we'll see how to access Conda from the VS Code terminal), let's first ensure that we install the necessary dependencies from an up-to-date and reliable source. We’ll do this by adding the conda-forge channel and setting it as the default with strict priority.

```bash
conda config --add channels conda-forge
```
```bash
conda config --set channel_priority strict
```

Now we can create a new Conda environment:


```bash
conda create -n psy126 python=3.11
```
```bash
conda activate psy126
```

If the environment now shows up as `(psy126)`, you are ready to install the required Python packages for the semester:

```bash
pip install "mirt>=1.2.0" semopy matplotlib pandas numpy scipy statsmodels seaborn ipykernel jupyterquiz
```

Once the installation is successful, you are ready to start. You can test your environment by running the following lines in Python:

```python
import mirt, semopy
print(mirt.__version__, semopy.__version__)
```

`````{admonition} 🔧 Potential Issues
:class: warning dropdown

  ## Failing to install the packages?

  Make sure that the `psy126` environment is activated (the prompt starts with `(psy126)`) and that it uses Python 3.11 or newer (`python --version`), which is required by `mirt`.

  ## Results look different from the book?

  Check the version of `mirt` with `pip show mirt`. The notebooks were created with version 1.2.0; older versions use different defaults. You can update the package with `pip install --upgrade mirt`.

`````
