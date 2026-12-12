# Ex02 Django ORM Web Application
# Date:
# AIM
To develop a Django application to store and retrieve data from a Swiggy/Zomato database using Object Relational Mapping(ORM).

# DESIGN STEPS
## STEP 1:
Clone the problem from GitHub

## STEP 2:
Create a new app in Django project

## STEP 3:
Enter the code for admin.py and models.py

## STEP 4:
Execute Django admin and create details for 10 Orders

# PROGRAM
models.py
```
from django.db import models

class CourseRegistration(models.Model):
    reg_id = models.AutoField(primary_key=True)
    student_name = models.CharField(max_length=100)
    roll_no = models.CharField(max_length=20)
    department = models.CharField(max_length=50)
    course_name = models.CharField(max_length=100)
    semester = models.IntegerField()

    def __str__(self):
        return self.student_name
```
admin.py
```
from django.contrib import admin
from .models import CourseRegistration

class CourseRegistrationAdmin(admin.ModelAdmin):
    list_display = (
        'student_name',
        'roll_no',
        'department',
        'course_name',
        'semester'
    )

admin.site.register(CourseRegistration, CourseRegistrationAdmin)
```
# OUTPUT

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/bcb690c1-ee44-4fa0-b2fb-6bfad4d4afcd" />

Include the screenshot of your admin page.

# RESULT
Thus the program for creating a database using ORM hass been executed successfully
