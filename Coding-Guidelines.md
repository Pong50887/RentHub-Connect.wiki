# RentHub Connect Coding Guidelines

### 1. PEP8 Compliance
Follow PEP8 for basic formatting, including:
* 4 spaces for indentation.
* Max line length of 79 characters.
* Use of meaningful variable and function names.

Example:
```py
def get_room_price(room_type):
    return Room.objects.get(type=room_type).price
```


### 2. Descriptive Naming
Names should be clear and descriptive. Avoid single-letter variables except in loop counters.

Example:
```py
# Good
def calculate_rent(total_days, daily_rate):
    return total_days * daily_rate
```
```py
# Bad
def calc_rent(t, d):
    return t * d
```

### 3. DRY Principle
Don't repeat yourself. Refactor common code into functions or utilities.

Example:
```py
def calculate_total_rent(base_rent, utility_cost):
    return base_rent + utility_cost
```

### 4. Use Django’s Built-in Features
Use Django’s built-in tools for validation, authentication, and ORM features.

Example:
```py
from django.contrib.auth.decorators import login_required

@login_required
def dashboard(request):
    return render(request, 'dashboard.html')
```

### 5. Query Optimization
Use select_related and prefetch_related to avoid N+1 query issues.

Example:
```py
rooms = Room.objects.select_related('owner').all()
```

### 6. Error Handling
Use try/except blocks for predictable errors, especially for database queries.

Example:
```py
try:
    room = Room.objects.get(id=room_id)
except Room.DoesNotExist:
    raise Http404("Room not found")
```

### 7. Settings Management
Store all sensitive data like API keys in settings.py and use environment variables.

Example:
```py
from django.conf import settings

api_key = settings.MY_API_KEY
```

### 8. Testing
Write unit tests using Django’s TestCase and ensure adequate test coverage.

Example:
```py
from django.test import TestCase
from .models import Room

class RoomTest(TestCase):
    def test_room_creation(self):
        room = Room.objects.create(name="Deluxe", price=10000)
        self.assertEqual(room.name, "Deluxe")
```

### 9. Consistent Code Review
Ensure code is reviewed via GitHub Pull Requests before merging to the main branch. Use meaningful commit messages.

Example:
```
git commit -m "Added payment processing to booking system"
```


These guidelines help ensure clean, efficient, and maintainable code for the project.
