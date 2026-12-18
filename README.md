# EX02 - TIME TABLE

## Date:

## AIM

To write an HTML webpage to display the slot timetable using Django.

## ALGORITHM

### STEP 1

Create a Django project and configure the Django admin interface.

### STEP 2

Create an application inside the Django project.

### STEP 3

Create a static folder under the created application and insert the HTML code.

### STEP 4

Create a table using the `<table>` tag in HTML with the relevant attributes.

### STEP 5

Add rows using the `<tr>` tag and headings using the `<th>` tag.

### STEP 6

Add the course schedule using the `<td>` tag.

### STEP 7

Use `rowspan` and `colspan` attributes to merge the required cells and apply CSS for styling.

### STEP 8

Configure URL routing to display the static HTML webpage.

### STEP 9

Execute the program using the Django runserver command.

## PROGRAM

### settings.py

```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'timetable',
]
```

### urls.py

```python
from django.contrib import admin
from django.urls import path
from django.views.generic import RedirectView

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', RedirectView.as_view(
        url='/static/index.html',
        permanent=False
    )),
]
```

### HTML Program

The slot timetable is designed using HTML table elements and CSS styling. The timetable displays the weekly course schedule from Monday to Saturday, including course timings, lunch break, subject abbreviations and course details.

[View Complete HTML Program](timetable/static/index.html)

### Execution Command

```bash
python manage.py runserver
```

## OUTPUT

<img width="1920" height="970" alt="output (2)" src="https://github.com/user-attachments/assets/dbeca45d-46fb-40ac-886c-5497ac1fa272" />


## RESULT

The program for creating a slot timetable using basic HTML tags and CSS was executed successfully using the Django development server.
