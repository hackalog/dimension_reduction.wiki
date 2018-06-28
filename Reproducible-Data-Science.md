Notes on how to make a reproducible, testable, collaboration-friendly data science workflow.

## Directory Structure

Using cookiecutter-data-science until we have a reason not to.
Note: We have made changes to make it conda-friendly See `fix_conda` branch: https://github.com/hackalog/cookiecutter-data-science/tree/fix_conda

## Collaboration

Diffing notebooks: Use nbdime

`pip install nbdime`

`nbdiff`

## Testing

Use `nbval`

```
py.test --nbval notebook.ipynb
```
## Open Datasets
Publish your datasets in an open way. Get a DOI so they are citable. Use Zenodo or Figshare

##

