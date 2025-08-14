# ALX Travel App 0x00

A Django REST API for managing **travel listings, bookings, and reviews**, complete with serializers for data representation and a database seeding command.

This project is part of the **ALX Backend Specialization** and is a duplicate of `alx_travel_app`, extended to include database models, serializers, and data seeding.

---

## 📌 Features

- **Listings**: Manage travel destinations with pricing, location, and details.
- **Bookings**: Store and track customer bookings for specific listings.
- **Reviews**: Capture user feedback for listings.
- **Serializers**: Convert Django models to JSON for API consumption.
- **Database Seeder**: Quickly populate the database with sample listings for testing.

---

## 🛠️ Technologies Used

- **Python** (Django, Django REST Framework)
- **MySQL** (Database)
- **drf-yasg** (Swagger API Documentation)
- **django-environ** (Environment variables management)
- **django-cors-headers** (CORS handling)

---

## 📂 Project Structure

alx_travel_app_0x00/
│
├── alx_travel_app/ # Main Django project directory
│ ├── settings.py
│ ├── urls.py
│ └── ...
│
├── listings/ # Main app
│ ├── models.py # Listing, Booking, Review models
│ ├── serializers.py # Serializers for Listing & Booking
│ ├── management/
│ │ └── commands/
│ │ └── seed.py # Seeder command
│ └── ...
│
├── requirements.txt
└── README.md

Example Models
Listing

title: CharField (max_length=200)

description: TextField

price_per_night: DecimalField

location: CharField

created_at: DateTimeField

Booking

listing: ForeignKey to Listing

customer_name: CharField

check_in: DateField

check_out: DateField

guests: IntegerField

Review

listing: ForeignKey to Listing

reviewer_name: CharField

rating: IntegerField (1-5)

comment: TextField