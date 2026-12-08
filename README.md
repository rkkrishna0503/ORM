# Ex02 Django ORM Web Application
## Date:08/12/2026

## AIM
To develop a Django Application to store and retrieve data from a Vehicle Service Database platform using Object Relational Mapping(ORM).

## DESIGN STEPS

### STEP 1:
Clone the problem from GitHub

### STEP 2:
Create a new app in Django project

### STEP 3:
Enter the code for admin.py and models.py

### STEP 4:
Detect changes and create migration files that describe how to modify the database schema

### STEP 5:
Execute the migration files and update the database schema to match your Django models

### STEP 6:
Create a superuser with full access rights to all models and data through the admin interface.

### STEP 7:
Apply the migration files of the created app to the database

### STEP 8:
Execute Django admin using localhost and create details for 10 entries

## PROGRAM
django-admin startproject VehicleProject
cd VehicleProject
python manage.py startapp service
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'service',
]
from django.db import models

class VehicleService(models.Model):
    vehicle_number = models.CharField(max_length=20)
    owner_name = models.CharField(max_length=100)
    vehicle_model = models.CharField(max_length=100)
    service_date = models.DateField()
    service_type = models.CharField(max_length=100)
    service_cost = models.DecimalField(
        max_digits=10, decimal_places=2
    )

    def __str__(self):
        return self.vehicle_number
        from django.contrib import admin
from .models import VehicleService

@admin.register(VehicleService)
class VehicleServiceAdmin(admin.ModelAdmin):

    list_display = (
        'vehicle_number',
        'owner_name',
        'vehicle_model',
        'service_date',
        'service_type',
        'service_cost'
    )

    search_fields = (
        'vehicle_number',
        'owner_name'
    )
    python manage.py makemigrations
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
http://127.0.0.1:8000/admin/



## OUTPUT
<img width="1489" height="544" alt="Django Administration — Vehicle Services (10 records)" src="https://github.com/user-attachments/assets/11d6534d-4474-4b61-b0b4-102b442ec883" />




## RESULT
Thus the program for creating vehicle service Database using ORM hss been executed successfully.
