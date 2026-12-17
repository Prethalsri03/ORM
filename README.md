# Ex02 Django ORM Web Application
## Date: 10-12-2026

## AIM
To develop a Django application to manage an online food delivery platform like Zomato/Swiggy using Object Relational Mapping (ORM).



## ENTITY RELATIONSHIP DIAGRAM



## DESIGN STEPS

### STEP 1:
Clone the problem from GitHub

### STEP 2:
Create a new app in Django project

### STEP 3:
Enter the code for admin.py and models.py

### STEP 4:
Execute Django admin and create details for 10 books

## PROGRAM
```
models.py
from django.db import models
from django.contrib import admin
class vehicle_DB(models.Model):
    VehicleNo=models.IntegerField(primary_key=True)
    Nameofvehicleowner=models.CharField(max_length=10)
    dateofregistration=models.DateField()
    InsuranceNo=models.IntegerField()
    Addressofvehicleowner=models.TextField()
    Mobilenumberofowner=models.IntegerField()
    damagepercentage=models.FloatField()
class vehicle_DBAdmin(admin.ModelAdmin):
    list_display=["VehicleNo","Nameofvehicleowner","dateofregistration","InsuranceNo","Addressofvehicleowner","Mobilenumberofowner","damagepercentage"]
admin.py
from django.contrib import admin
from .models import vehicle_DB,vehicle_DBAdmin
admin.site.register(vehicle_DB,vehicle_DBAdmin)
```


## OUTPUT
<img width="1007" height="498" alt="image" src="https://github.com/user-attachments/assets/a375cac2-6885-4c4d-ac87-cad8c8861599" />



## RESULT
Thus the program for creating E-commerce website database using ORM hass been executed successfully
