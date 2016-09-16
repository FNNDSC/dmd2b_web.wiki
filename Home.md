Welcome to the dmd2b_web wiki!

#How to add new data to DB
Edit the following lines in "services.py" to point to "dicom" and "output" directories:
```
os.chdir(/the/path/to/dicom/)

outputDir = (/the/path/to/output")
```

And then do : ```python3 services.py```

#How to search the data
In the views you can change the filter command directly in the program:
```
class PatientList(generic.ListView):
    #model = PatientDetails
    template_name = 'polls/patient.html'
    context_object_name = 'object_list'

    def get_queryset(self):
  #The following command uses an 'AND' logic search and an 'OR' logic search which is represented by '|'
        return PatientDetails.objects.order_by('-PatientBirthDate').filter(Q(PatientName__startswith='P')|Q(PatientName__startswith='R'))
