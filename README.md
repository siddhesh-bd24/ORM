# Ex02 Django ORM Web Application
## Date: 03.12.26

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
```python
import sqlite3


cars = [
    ("Toyota", "Camry", 2022, 24500.00, "White"),
    ("Honda", "Civic", 2023, 22800.00, "Blue"),
    ("Ford", "Mustang", 2021, 35900.00, "Red"),
    ("Tesla", "Model 3", 2024, 38990.00, "Black"),
    ("BMW", "3 Series", 2022, 42000.00, "Gray"),
    ("Audi", "A4", 2023, 41500.00, "Silver"),
    ("Hyundai", "Elantra", 2021, 19500.00, "Green"),
    ("Kia", "Sportage", 2024, 28900.00, "White"),
    ("Nissan", "Altima", 2022, 23700.00, "Blue"),
    ("Chevrolet", "Malibu", 2023, 26100.00, "Black"),
]

with sqlite3.connect(":memory:") as connection:
    cursor = connection.cursor()
    cursor.execute(
        """
        CREATE TABLE vehicles (
            id INTEGER PRIMARY KEY,
            name TEXT NOT NULL,
            model TEXT NOT NULL,
            year INTEGER NOT NULL,
            price REAL NOT NULL,
            color TEXT NOT NULL
        )
        """
    )
    cursor.executemany(
        "INSERT INTO vehicles (name, model, year, price, color) "
        "VALUES (?, ?, ?, ?, ?)",
        cars,
    )

    cursor.execute(
        "SELECT id, name, model, year, price, color FROM vehicles ORDER BY id"
    )
    headers = ("ID", "Name", "Model", "Year", "Price", "Color")
    widths = (2, 10, 10, 4, 10, 6)
    border = "+" + "+".join("=" * (width + 2) for width in widths) + "+"
    print(border)
    print("| " + " | ".join(
        f"{header:<{width}}" for header, width in zip(headers, widths)
    ) + " |")
    print(border)

    for car_id, name, model, year, price, color in cursor.fetchall():
        values = (car_id, name, model, year, f"${price:,.2f}", color)
        cells = (
            f"{value:>{width}}" if index in (0, 3, 4) else f"{value:<{width}}"
            for index, (value, width) in enumerate(zip(values, widths))
        )
        print("| " + " | ".join(cells) + " |")

    print(border)
```

## OUTPUT

<img width="693" height="682" alt="Screenshot 2026-12-03 132000" src="https://github.com/user-attachments/assets/3462f6a1-a407-4f54-9975-f270154ca128" />

<img width="781" height="441" alt="Screenshot 2026-12-03 132334" src="https://github.com/user-attachments/assets/387f58c2-40c8-46b5-b8c2-a4cbb7bce1ad" />

<img width="917" height="477" alt="Screenshot 2026-12-03 131759" src="https://github.com/user-attachments/assets/03c8d464-4fec-4a62-8075-a0428a4b1961" />



## RESULT
Thus the program for creating vehicle service Database using ORM hss been executed successfully.
