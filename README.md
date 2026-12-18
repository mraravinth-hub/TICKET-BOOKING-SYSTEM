# Showtime — Django Ticket Booking System

A full-stack ticket booking web app built with **Python, Django and SQL (SQLite)**.

## Features
- Browse and search events (movies, concerts, theatre, sports) by category
- Multiple scheduled shows per event, each at a venue with its own seat grid
- Interactive seat picker with live total, premium front rows, max 8 seats per booking
- Atomic booking: seats are all-or-nothing, with a database `UNIQUE(show, seat)` constraint
  preventing double-booking even under race conditions
- User sign-up, login, logout (Django auth)
- "My bookings" with ticket-style detail page and booking reference
- Cancel upcoming bookings (seats are released immediately)
- Django admin to manage venues, events, shows and bookings

## Quick start

```bash
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt

python manage.py migrate
python manage.py seed_demo        # demo data + users
python manage.py runserver
```

Open http://127.0.0.1:8000/

| Account | Username | Password    |
|---------|----------|-------------|
| Admin   | `admin`  | `admin12345` |
| Demo    | `demo`   | `demo12345`  |

Admin panel: http://127.0.0.1:8000/admin/

## Run the tests

```bash
python manage.py test
```

## Project layout

```
config/                 project settings and root URLs
booking/
  models.py             Venue, Event, Show, Booking, Seat (+ atomic booking logic)
  views.py              browsing, seat picker, bookings, cancel, signup
  urls.py
  admin.py
  tests.py
  management/commands/seed_demo.py
  templates/            booking pages + registration (login/signup)
  static/booking/       style.css
```

## Data model

```
Venue 1──* Show *──1 Event
Show  1──* Booking *──1 User
Booking 1──* Seat   (UNIQUE show+label → no double booking)
```

## Notes for production
- Set `DEBUG = False`, a real `SECRET_KEY` and `ALLOWED_HOSTS`.
- Switch `DATABASES` to PostgreSQL/MySQL for real concurrency
  (`select_for_update` then locks the show row during booking).
- Payments are not integrated; `Booking.total` is calculated and stored, so a
  gateway (Razorpay, Stripe) can be plugged in before confirming.
