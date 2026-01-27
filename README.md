# Supermarket Automation System

A comprehensive Django-based inventory and order management system designed for supermarket operations. This application streamlines product management, order tracking, staff management, and provides advanced features like barcode generation and AI-powered query analytics.

## 🎯 Features

### Core Features
- **Product Management**: Add, update, and delete products with categories, pricing, and descriptions
- **Order Management**: Track orders with status updates (In Progress, Waiting, Accepted, Completed)
- **Staff Management**: Register, approve, and manage staff members
- **User Authentication**: Secure login/registration with Google OAuth support
- **Barcode Generation**: Automatic barcode generation for products (Code128 format)
- **Email Notifications**: Automated email alerts for important events
- **Profile Management**: User profiles with address, phone, and profile images

### Advanced Features
- **Sales Statistics**: Real-time dashboard with revenue and profit analytics
- **Inventory Tracking**: Monitor product quantities and stock levels
- **Order Tracking**: View order history and status updates
- **Database Query Interface**: SQL-powered query system for data analysis
- **Responsive UI**: Bootstrap-based responsive design for all devices

## 🛠️ Tech Stack

### Backend
- **Framework**: Django 5.0.3
- **Database**: SQLite
- **Language**: Python 3.12

### Frontend
- **Template Engine**: Django Templates
- **CSS Framework**: Bootstrap 4
- **Crispy Forms**: For enhanced form rendering

### Additional Libraries
- **Barcode Generation**: python-barcode
- **Image Processing**: Pillow
- **Authentication**: social-auth-app-django (Google OAuth)
- **Form Enhancement**: django-crispy-forms
- **Text Matching**: fuzzywuzzy
- **AI Integration**: LangChain, Google Generative AI
- **Email**: Django SMTP (Gmail)

## 📋 Requirements

```
Django==5.0.3
Pillow==12.1.0
python-decouple==3.8
django-crispy-forms==2.5
crispy-bootstrap4==2025.6
social-auth-app-django==5.7.0
langchain==1.2.0
langchain-google-genai==4.2.0
google-genai==1.60.0
langchain-community==0.4.1
langchain-text-splitters==1.1.0
fuzzywuzzy==0.18.0
python-Levenshtein==0.27.3
```

## 🚀 Installation & Setup

### 1. Clone the Repository
```bash
git clone https://github.com/sandipan03ghosh/supermarket-automation.git
cd automation
```

### 2. Create Virtual Environment
```bash
python -m venv .venv
.venv\Scripts\Activate.ps1  # Windows PowerShell
# or
source .venv/bin/activate   # Linux/Mac
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables
Create a `.env` file in the project root:
```dotenv
DJANGO_SECRET_KEY=your-secret-key-here
DEBUG=True
ALLOWED_HOSTS=127.0.0.1,localhost
EMAIL_HOST_USER=your-email@gmail.com
EMAIL_HOST_PASSWORD=your-app-password
SOCIAL_AUTH_GOOGLE_OAUTH2_KEY=your-google-client-id
SOCIAL_AUTH_GOOGLE_OAUTH2_SECRET=your-google-client-secret
```

### 5. Run Migrations
```bash
python manage.py migrate
```

### 6. Create Superuser (Admin Account)
```bash
python manage.py createsuperuser
```

### 7. Run Development Server
```bash
python manage.py runserver
```

Access the application:
- **Main App**: http://127.0.0.1:8000/
- **Admin Panel**: http://127.0.0.1:8000/admin/

## 📁 Project Structure

```
automation/
├── dashboard/              # Main application (products, orders)
│   ├── models.py          # Product, Order, Information models
│   ├── views.py           # Views for dashboard operations
│   ├── forms.py           # Form definitions
│   └── migrations/        # Database migrations
├── staff/                 # Staff management app
│   ├── models.py
│   ├── views.py
│   └── forms.py
├── user/                  # User authentication app
│   ├── models.py          # User profile model
│   ├── views.py
│   ├── forms.py
│   └── signals.py         # Signal handlers
├── templates/             # HTML templates
│   ├── dashboard/
│   ├── staff/
│   ├── user/
│   ├── customer/
│   ├── manager/
│   └── partials/          # Reusable template components
├── static/                # Static files (CSS, JS)
├── media/                 # Uploaded files (images, barcodes)
├── inventory/             # Project settings
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── manage.py
├── db.sqlite3             # SQLite database
└── .env                   # Environment variables
```

## 👥 User Roles

### Admin (Superuser)
- Full system access
- Manage all products and orders
- Manage staff and users
- View analytics and reports

### Staff
- Add/edit products
- Manage orders
- View inventory
- Update order status

### Customer
- View products
- Place orders
- Track order status
- View order history

## 🔐 Security Features

- **CSRF Protection**: Django built-in CSRF middleware
- **SQL Injection Prevention**: Django ORM parameterized queries
- **Password Hashing**: Django's secure password hashing
- **Google OAuth**: Secure third-party authentication
- **Environment Variables**: Sensitive data in `.env` file
- **Email Security**: App-specific passwords for Gmail

## 📊 Database Models

### Product
- Name, Description, Category
- Quantity, Ordered Quantity
- Buying Price, Selling Price, Profit
- Barcode (auto-generated)
- Product Image, Weight

### Order
- Product (FK)
- Staff (FK to User)
- Order Quantity
- Order Date
- Status (In Progress, Waiting, Accepted, Completed)

### User Profile
- Address, Phone
- Profile Image
- Staff Reference

## 🧪 Testing

Run tests with:
```bash
python manage.py test
```

Test files are located in:
- `dashboard/test/`
- `staff/tests/`
- `user/test/`

## 📝 Usage Examples

### Adding a Product
1. Login to admin or staff dashboard
2. Navigate to "Products"
3. Click "Add Product"
4. Fill in details (name, category, prices, etc.)
5. Barcode is auto-generated on save

### Creating an Order
1. Go to "Orders" section
2. Click "Add Order"
3. Select product and quantity
4. Submit (status defaults to "In Progress")

### Tracking Orders
1. Dashboard shows all active orders
2. Filter by status
3. Update status as order progresses
4. Complete order when finished

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/NFeature`)
3. Commit changes (`git commit -m 'Add NFeature'`)
4. Push to branch (`git push origin feature/NFeature`)
5. Open a Pull Request

---
