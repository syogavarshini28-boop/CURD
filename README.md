# EX.No: 03 DEVELOP A DJANGO-BASED CRUD APPLICATION
## Date: 23-10-2026
## AIM

To develop a Django-based web application that performs CRUD (Create, Read, Update, and Delete) operations on student records.

## ALGORITHM

1. Create a Django project and an application.
2. Define the `Student` model with the required fields (Name and Email).
3. Run migrations to create the database table.
4. Configure URL routing for Home, Add, Update, and Delete operations.
5. Create the `home()` view to retrieve and display all student records.
6. Create the `add()` view to insert a new student record into the database.
7. Create the `update()` view to modify an existing student record using its ID.
8. Create the `delete()` view to remove a student record using its ID.
9. Design the HTML page with separate forms/buttons for Add, View, Update, and Delete operations.
10. Run the Django development server and perform all CRUD operations through the web browser.

## PROGRAM
```
from django.shortcuts import render

def surfacearea(request):
    context = {
        'area': '0',
        'r': '0',
        'h': '0'
    }

    if request.method == 'POST':
        r = request.POST.get('radius', '0')
        h = request.POST.get('height', '0')

        area = 2 * 3.14 * int(r) * (int(r) + int(h))

        context['area'] = round(area, 2)
        context['r'] = r
        context['h'] = h

    return render(request, 'mathapp/math.html', context)

from django.contrib import admin
from django.urls import path
from mathapp import views

urlpatterns = [
    path('admin/', admin.site.urls),
    path('cylinder/', views.surfacearea, name="surfacearea"),
    path('', views.surfacearea, name="home"),
]

<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8">
    <title>Cylinder Surface Area</title>
    <meta name="viewport" content="width=device-width, initial-scale=1">

    <style>
        body {
            background-color: #f5d6e6;
            font-family: Arial, sans-serif;
        }

        .edge {
            width: 100%;
            padding-top: 100px;
            text-align: center;
        }

        .box {
            display: inline-block;
            border: 3px solid #ffffff;
            border-radius: 15px;
            width: 500px;
            min-height: 300px;
            font-size: 20px;
            background-color: #654ea3;
        }

        .formelt {
            color: white;
            text-align: center;
            margin-top: 12px;
            margin-bottom: 10px;
        }

        h1 {
            color: #ffdf6c;
            padding-top: 20px;
        }

        input {
            padding: 5px;
            border-radius: 5px;
            border: none;
        }

        input[type="submit"] {
            background-color: #ffdf6c;
            padding: 8px 20px;
            cursor: pointer;
        }
    </style>
</head>

<body>

<div class="edge">
    <div class="box">

        <h1>Surface Area of Cylinder</h1>

        <form method="POST">
            {% csrf_token %}

            <div class="formelt">
                Radius:
                <input type="text" name="radius" value="{{r}}"> m
            </div>

            <div class="formelt">
                Height:
                <input type="text" name="height" value="{{h}}"> m
            </div>

            <div class="formelt">
                <input type="submit" value="Calculate Area">
            </div>

            <div class="formelt">
                Surface Area:
                <input type="text" value="{{area}}" readonly> m<sup>2</sup>
            </div>

        </form>

    </div>
</div>

</body>
</html>
from django.shortcuts import render

def surfacearea(request):
    context = {
        'area': '0',
        'r': '0',
        'h': '0'
    }

    if request.method == 'POST':
        r = request.POST.get('radius', '0')
        h = request.POST.get('height', '0')

        area = 2 * 3.14 * int(r) * (int(r) + int(h))

        context['area'] = round(area, 2)
        context['r'] = r
        context['h'] = h

    return render(request, 'mathapp/math.html', context)

from django.contrib import admin
from django.urls import path
from mathapp import views

urlpatterns = [
    path('admin/', admin.site.urls),
    path('cylinder/', views.surfacearea, name="surfacearea"),
    path('', views.surfacearea, name="home"),
]

<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8">
    <title>Cylinder Surface Area</title>
    <meta name="viewport" content="width=device-width, initial-scale=1">

    <style>
        body {
            background-color: #f5d6e6;
            font-family: Arial, sans-serif;
        }

        .edge {
            width: 100%;
            padding-top: 100px;
            text-align: center;
        }

        .box {
            display: inline-block;
            border: 3px solid #ffffff;
            border-radius: 15px;
            width: 500px;
            min-height: 300px;
            font-size: 20px;
            background-color: #654ea3;
        }

        .formelt {
            color: white;
            text-align: center;
            margin-top: 12px;
            margin-bottom: 10px;
        }

        h1 {
            color: #ffdf6c;
            padding-top: 20px;
        }

        input {
            padding: 5px;
            border-radius: 5px;
            border: none;
        }

        input[type="submit"] {
            background-color: #ffdf6c;
            padding: 8px 20px;
            cursor: pointer;
        }
    </style>
</head>

<body>

<div class="edge">
    <div class="box">

        <h1>Surface Area of Cylinder</h1>

        <form method="POST">
            {% csrf_token %}

            <div class="formelt">
                Radius:
                <input type="text" name="radius" value="{{r}}"> m
            </div>

            <div class="formelt">
                Height:
                <input type="text" name="height" value="{{h}}"> m
            </div>

            <div class="formelt">
                <input type="submit" value="Calculate Area">
            </div>

            <div class="formelt">
                Surface Area:
                <input type="text" value="{{area}}" readonly> m<sup>2</sup>
            </div>

        </form>

    </div>
</div>

</body>
</html>
```



## OUTPUT

<img width="1187" height="778" alt="Screenshot 2026-12-18 185604" src="https://github.com/user-attachments/assets/0c003036-d346-44ba-a518-c228e62159af" />


## RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.


