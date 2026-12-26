## Check Yourself Questions

### 1. Why is it better to make two small commits instead of one commit with both files?

Small commits make it easier to understand, track, 
review, and undo certain changes.

### 2. After step 3 of Part 3, what would happen to main if you deleted the branch without merging it?

The main branch would remain the same because 
the new feature was never merged into it.

### 3. Why do Jupyter notebooks cause merge conflicts more often than .py files?

Jupyter notebooks are able to store code, outputs, execution 
counts, and metadata in a JSON format so even small 
changes can affect multiple lines which increases 
the chance of merge conflicts.

## Lab Session 2 - Check Yourself Questions

### 1. What would go wrong if you ran `pip freeze` without activating the environment first?
It would save the packages installed in your system's Python environment instead of just the ones for your project. This could add extra packages you don't need and might save the wrong versions.

### 2. Which file records a version range, and which record exact versions? Why does the range stop before the next major version?
`pyproject.toml` saves the version range, while `poetry.lock` and `requirements.txt` save the exact versions. The range stops before the next major version because big updates can change how things work and break your code.

### 3. You fix a small bug in `greet`. What should the new version number be, and why?
The new version should be **0.1.1**. In version numbering, small bug fixes only increase the last number (the patch number).