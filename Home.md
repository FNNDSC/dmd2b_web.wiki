Welcome to the dmd2b_web wiki!

#How to add new data to DB
Edit the following lines in "services.py" to point to "dicom" and "output" directories:
```
os.chdir(/the/path/to/dicom/)

outputDir = (/the/path/to/output")
```

And then do : ```python3 services.py```

#How to search the data
In the views you can change the filter command directly in the program.
Unfortunately, there is not yet a search button.
