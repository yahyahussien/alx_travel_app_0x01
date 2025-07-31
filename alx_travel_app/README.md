# alx_travel_app_0x01

This Django project provides a REST API for managing travel listings and bookings.

## Features

- CRUD API for Listings and Bookings
- RESTful endpoints with Django REST Framework

## Endpoints

| Method | Endpoint            | Description              |
|--------|---------------------|--------------------------|
| GET    | /api/listings/      | List all listings        |
| POST   | /api/listings/      | Create new listing       |
| GET    | /api/bookings/      | List all bookings        |
| POST   | /api/bookings/      | Create new booking       |

## Setup

```bash
python manage.py runserver
