Notes on how to make a reproducible, testable, collaboration-friendly data science workflow.

Goal: To have a reproducible flow from raw data to your results and figures

## Directory Structure

Using cookiecutter-data-science until we have a reason not to.
Note: We have made changes to make it conda-friendly See `fix_conda` branch: https://github.com/hackalog/cookiecutter-data-science/tree/fix_conda

```
cookiecutter path/to/cookiecutter-data-science
```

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

## Data Pipeline
* Raw data should not be touched. Write a script to download it in its purest form to data/raw
* Write a script to extract and process it 

```
raw (or external) -> interim steps -> processed
```
Your scripts will work with the data in processed
