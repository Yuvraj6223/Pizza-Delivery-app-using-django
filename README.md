# 🍕 Pizza Delivery App using Django

![Django](https://img.shields.io/badge/Django-4.0+-green.svg)
![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-yellow.svg)
![License](https://img.shields.io/badge/License-MIT-red.svg)

A full-stack web application built with Django for managing pizza orders online. This app allows users to browse the menu, customize pizzas, place orders, and track deliveries. Restaurant staff can manage orders, update statuses, and view customer details through an admin dashboard.

## ✨ Features

### Customer Features
- 🍕 Browse pizza menu with prices and descriptions
- 🛍️ Add items to cart with customization options
- 📦 Place orders with delivery details
- 📍 Track order status in real-time
- 👤 User authentication and profile management

### Admin Features
- 📈 Dashboard with order statistics
- 📦 Manage orders (pending, preparing, delivered)
- 👥 View customer details
- 🍕 Manage menu items and pricing
- 📊 Generate sales reports

## 🛠️ Tech Stack

- **Backend**: Django 4.0+, Python 3.8+
- **Frontend**: HTML5, CSS3, JavaScript (ES6)
- **Database**: SQLite (development) / PostgreSQL (production)
- **Authentication**: Django built-in auth system

## 📋 Prerequisites

- Python 3.8 or higher
- pip package manager
- Virtual environment (recommended)

## 🚀 Installation

1. **Clone the repository**
```bash
git clone https://github.com/Yuvraj6223/Pizza-Delivery-app-using-django.git
cd Pizza-Delivery-app-using-django
```

2. **Create a virtual environment**
```bash
python -m venv venv

# On Windows
venv\Scripts\activate

# On macOS/Linux
source venv/bin/activate
```

3. **Install dependencies**
```bash
pip install -r requirements.txt
```

4. **Run migrations**
```bash
python manage.py makemigrations
python manage.py migrate
```

5. **Create a superuser** (for admin access)
```bash
python manage.py createsuperuser
```

6. **Run the development server**
```bash
python manage.py runserver
```

7. **Open your browser** to `http://localhost:8000`

## 💻 Usage

### For Customers:
1. Register/Login to your account
2. Browse the pizza menu
3. Add pizzas to your cart with customizations
4. Proceed to checkout and enter delivery details
5. Place your order
6. Track your order status

### For Admin:
1. Access admin panel at `http://localhost:8000/admin`
2. Login with superuser credentials
3. Manage orders, update statuses
4. View customer information
5. Manage menu items

## 📁 Project Structure

```
Pizza-Delivery-app-using-django/
│
├── product/              # Main app for pizza products
│   ├── models.py        # Database models
│   ├── views.py         # View logic
│   ├── urls.py          # URL routing
│   └── templates/       # HTML templates
│
├── project/             # Project configuration
│   ├── settings.py      # Django settings
│   ├── urls.py          # Main URL config
│   └── wsgi.py          # WSGI config
│
├── manage.py            # Django management script
├── requirements.txt     # Python dependencies
├── .gitignore           # Git ignore rules
├── LICENSE              # MIT License
└── README.md            # This file
```

## 🔧 Configuration

### Database Setup (Production):

Edit `project/settings.py`:

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'pizza_db',
        'USER': 'your_username',
        'PASSWORD': 'your_password',
        'HOST': 'localhost',
        'PORT': '5432',
    }
}
```

### Environment Variables:

Create a `.env` file:

```env
SECRET_KEY=your_django_secret_key
DEBUG=False
ALLOWED_HOSTS=yourdomain.com
```

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [Django](https://www.djangoproject.com/) for the web framework
- Bootstrap for responsive design
- Font Awesome for icons

## 📧 Contact

**Yuvraj V A** - [yuvrajva09@gmail.com](mailto:yuvrajva09@gmail.com)

Project Link: [https://github.com/Yuvraj6223/Pizza-Delivery-app-using-django](https://github.com/Yuvraj6223/Pizza-Delivery-app-using-django)

---

⭐ If you find this project helpful, please consider giving it a star!