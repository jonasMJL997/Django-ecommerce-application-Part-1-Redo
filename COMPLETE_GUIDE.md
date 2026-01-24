# Complete Guide to Your eCommerce Django Application

## Table of Contents
1. [Application Overview](#application-overview)
2. [Architecture & Structure](#architecture--structure)
3. [Database Models Explained](#database-models-explained)
4. [User Roles & Permissions](#user-roles--permissions)
5. [Features & Functionality](#features--functionality)
6. [URL Routing](#url-routing)
7. [How to Use the Application](#how-to-use-the-application)
8. [Important Files Explained](#important-files-explained)
9. [Security Features](#security-features)
10. [How Data Flows](#how-data-flows)
11. [Common Tasks & Examples](#common-tasks--examples)

---

## Application Overview

This is a **dual-role eCommerce platform** built with Django that allows:
- **Vendors** to create stores and sell products
- **Buyers** to browse, purchase, and review products

### Key Technologies
- **Django 5.0+**: Web framework
- **SQLite** (default) or **MySQL/MariaDB**: Database
- **Bootstrap 5**: Frontend styling
- **Django Forms**: Form handling and validation
- **Session-based Cart**: Shopping cart stored in user sessions

---

## Architecture & Structure

### Project Structure
```
Ecommerce_django/
├── ecommerce/                 # Main application
│   ├── models.py             # Database models (User, Store, Product, etc.)
│   ├── views.py              # View functions (handles requests)
│   ├── forms.py              # Form definitions
│   ├── urls.py               # URL routing for this app
│   ├── admin.py              # Django admin configuration
│   ├── context_processors.py # Template context (cart count)
│   └── migrations/           # Database migrations
│
├── ecommerce_project/        # Django project settings
│   ├── settings.py           # Main configuration
│   ├── urls.py               # Root URL configuration
│   └── wsgi.py               # WSGI configuration
│
├── templates/                # HTML templates
│   ├── base.html             # Base template
│   └── ecommerce/            # App-specific templates
│
├── manage.py                 # Django management script
├── requirements.txt          # Python dependencies
└── db.sqlite3                # SQLite database (created after migrations)
```

### How Django Works

1. **URL Routing** (`urls.py`): Maps URLs to view functions
2. **Views** (`views.py`): Handle requests, process data, return responses
3. **Models** (`models.py`): Define database structure
4. **Templates**: HTML files that render the UI
5. **Forms** (`forms.py`): Handle form input and validation

**Request Flow:**
```
User clicks link → URL matches pattern → View function executes → 
Processes data → Renders template → HTML sent to browser
```

---

## Database Models Explained

### 1. User Model (Custom User)
**Location:** `ecommerce/models.py` (lines 7-26)

**Purpose:** Extends Django's AbstractUser to add role-based system

**Fields:**
- `username`: User's unique username
- `email`: Unique email address
- `role`: Either 'vendor' or 'buyer' (default: 'buyer')
- `password`: Hashed password (handled by Django)
- Standard Django user fields (first_name, last_name, etc.)

**Key Methods:**
- `is_vendor()`: Returns True if user is a vendor
- `is_buyer()`: Returns True if user is a buyer

**Example:**
```python
# In views.py
if request.user.is_vendor():
    # Show vendor features
elif request.user.is_buyer():
    # Show buyer features
```

---

### 2. Store Model
**Location:** `ecommerce/models.py` (lines 29-41)

**Purpose:** Represents a vendor's store

**Fields:**
- `name`: Store name
- `description`: Store description (optional)
- `vendor`: ForeignKey to User (one vendor can have many stores)
- `created_at`: Timestamp when store was created
- `updated_at`: Timestamp when store was last updated

**Relationships:**
- One User (vendor) → Many Stores
- One Store → Many Products

---

### 3. Product Model
**Location:** `ecommerce/models.py` (lines 44-68)

**Purpose:** Represents products sold by vendors

**Fields:**
- `name`: Product name
- `description`: Product description
- `price`: Decimal field for price (max 10 digits, 2 decimal places)
- `stock_quantity`: Number of items in stock
- `image`: Image file (uploaded to 'products/' directory)
- `store`: ForeignKey to Store (one store has many products)
- `created_at`, `updated_at`: Timestamps

**Key Methods:**
- `is_in_stock()`: Returns True if stock_quantity > 0
- `get_image_url()`: Returns image URL or placeholder

**Important:** Products belong to a Store, which belongs to a Vendor

---

### 4. Order Model
**Location:** `ecommerce/models.py` (lines 71-82)

**Purpose:** Represents a buyer's purchase order

**Fields:**
- `buyer`: ForeignKey to User (one buyer can have many orders)
- `total_amount`: Total price of the order
- `created_at`: When order was placed
- `invoice_sent`: Boolean indicating if invoice email was sent

**Relationships:**
- One User (buyer) → Many Orders
- One Order → Many OrderItems

---

### 5. OrderItem Model
**Location:** `ecommerce/models.py` (lines 85-97)

**Purpose:** Individual items within an order

**Fields:**
- `order`: ForeignKey to Order
- `product`: ForeignKey to Product
- `quantity`: Number of items purchased
- `price`: Price at time of purchase (snapshot, so price changes don't affect past orders)

**Why save price?** If a product's price changes, past orders still show the original price.

---

### 6. Review Model
**Location:** `ecommerce/models.py` (lines 100-115)

**Purpose:** Product reviews by buyers

**Fields:**
- `product`: ForeignKey to Product
- `user`: ForeignKey to User
- `rating`: Integer from 1-5
- `comment`: Review text
- `is_verified`: True if user purchased the product, False otherwise
- `created_at`: When review was created

**Unique Constraint:** One user can only review each product once (enforced by `unique_together`)

---

### 7. PasswordResetToken Model
**Location:** `ecommerce/models.py` (lines 118-148)

**Purpose:** Secure password reset tokens

**Fields:**
- `user`: ForeignKey to User
- `token`: Unique token string (64 characters)
- `created_at`: When token was created
- `expires_at`: When token expires (24 hours)
- `used`: Boolean indicating if token was used

**Security:** Tokens expire after 24 hours and can only be used once

---

## User Roles & Permissions

### Vendor Role
**What vendors can do:**
- Create and manage stores
- Add, edit, and delete products
- Manage inventory (stock quantities)
- View their vendor dashboard

**What vendors CANNOT do:**
- Access buyer features (cart, checkout)
- Edit other vendors' stores/products
- Leave reviews

**Access Control:**
```python
# Example from views.py
@login_required
def store_create(request):
    if not request.user.is_vendor():
        messages.error(request, 'Access denied.')
        return redirect('home')
    # Only vendors can reach here
```

### Buyer Role
**What buyers can do:**
- Browse all products
- Add products to cart
- Checkout and place orders
- View order history
- Leave reviews (verified if purchased, unverified if not)

**What buyers CANNOT do:**
- Access vendor features (stores, products management)
- Access vendor dashboard

**Access Control:**
```python
# Example from views.py
@login_required
def add_to_cart(request, product_id):
    if not request.user.is_buyer():
        messages.error(request, 'Only buyers can add items to cart.')
        return redirect('home')
    # Only buyers can reach here
```

---

## Features & Functionality

### Vendor Features

#### 1. Vendor Dashboard
**URL:** `/vendor/dashboard/`
**View:** `vendor_dashboard()` in `views.py` (lines 100-113)

**What it shows:**
- List of vendor's stores
- Total number of products

**Access:** Only authenticated vendors

---

#### 2. Store Management
**URLs:**
- List: `/vendor/stores/`
- Create: `/vendor/stores/create/`
- Edit: `/vendor/stores/<id>/edit/`
- Delete: `/vendor/stores/<id>/delete/`

**Views:** `store_list()`, `store_create()`, `store_edit()`, `store_delete()`

**Features:**
- Create unlimited stores
- Edit store name and description
- Delete stores (also deletes all products in the store due to CASCADE)

**Security:** Vendors can only manage their own stores

---

#### 3. Product Management
**URLs:**
- List: `/vendor/products/`
- Create: `/vendor/products/create/`
- Edit: `/vendor/products/<id>/edit/`
- Delete: `/vendor/products/<id>/delete/`

**Views:** `product_list()`, `product_create()`, `product_edit()`, `product_delete()`

**Features:**
- Add products with name, description, price, stock, image
- Edit product details
- Delete products
- Upload product images (max 5MB)

**Important:** Vendors must create a store before adding products

**Security:** Vendors can only manage products in their own stores

---

### Buyer Features

#### 1. Home Page / Product Browsing
**URL:** `/` (home page)
**View:** `home()` in `views.py` (lines 16-32)

**What it shows:**
- All available products (only in-stock items)
- Products from all stores
- Product cards with image, name, price, stock

**Access:** Public (anyone can view)

---

#### 2. Product Detail Page
**URL:** `/product/<id>/`
**View:** `product_detail()` in `views.py` (lines 262-289)

**What it shows:**
- Full product details
- All reviews for the product
- "Add to Cart" button (for buyers)
- "Leave Review" link (for buyers)
- Verified/unverified review badges

**Access:** Public

---

#### 3. Shopping Cart
**URL:** `/cart/`
**View:** `cart()` in `views.py` (lines 323-358)

**How it works:**
- Cart is stored in **Django sessions** (not database)
- Session key: `'cart'` (dictionary: `{product_id: quantity}`)
- Automatically removes out-of-stock items
- Shows cart total

**Cart Operations:**
- **Add:** `/cart/add/<product_id>/`
- **Update quantity:** `/cart/update/<product_id>/` (POST)
- **Remove:** `/cart/remove/<product_id>/`

**Example session data:**
```python
request.session['cart'] = {
    '1': 2,  # Product ID 1, quantity 2
    '5': 1,  # Product ID 5, quantity 1
}
```

**Access:** Only authenticated buyers

---

#### 4. Checkout
**URL:** `/checkout/`
**View:** `checkout()` in `views.py` (lines 410-487)

**Process:**
1. Validates cart and stock availability
2. Creates Order record
3. Creates OrderItem records for each product
4. **Reduces stock quantity** for each product
5. Clears cart
6. Sends invoice email to buyer
7. Redirects to order detail page

**Important:**
- Stock is automatically updated
- Order is created even if email fails
- Price is saved at time of purchase

---

#### 5. Order History
**URL:** `/order/<order_id>/`
**View:** `order_detail()` in `views.py` (lines 519-522)

**What it shows:**
- Order number
- Order date
- List of items purchased
- Total amount

**Access:** Only the buyer who placed the order

---

#### 6. Reviews
**URL:** `/product/<product_id>/review/`
**View:** `add_review()` in `views.py` (lines 526-560)

**Features:**
- Leave rating (1-5 stars)
- Write comment
- Review is **verified** if user purchased the product
- Review is **unverified** if user didn't purchase
- Users can edit their existing review
- One review per user per product

---

### Authentication Features

#### 1. Registration
**URLs:**
- Vendor: `/register/vendor/`
- Buyer: `/register/buyer/`

**Forms:** `VendorRegistrationForm`, `BuyerRegistrationForm`

**Fields:**
- Username (unique)
- Email (unique, required)
- Password (with confirmation)
- First name, Last name (optional)

**Process:**
1. User fills form
2. Email uniqueness is validated
3. Password is hashed
4. User is created with appropriate role
5. Redirects to login page

---

#### 2. Login
**URL:** `/login/`
**View:** `login_view()` in `views.py` (lines 67-89)

**Process:**
1. User enters username and password
2. System checks if user exists and password is correct
3. User is logged in
4. Redirects based on role:
   - Vendors → Vendor Dashboard
   - Buyers → Home page

---

#### 3. Logout
**URL:** `/logout/`
**View:** `logout_view()` in `views.py` (lines 92-96)

**Process:**
- Logs user out
- Clears session
- Redirects to home

---

#### 4. Password Reset
**URLs:**
- Request: `/password-reset/`
- Confirm: `/password-reset-confirm/<token>/`

**Views:** `password_reset_request()`, `password_reset_confirm()`

**Process:**
1. User enters email
2. System generates secure token (valid for 24 hours)
3. Email sent with reset link
4. User clicks link
5. User enters new password
6. Token is marked as used
7. Password is updated

**Security:**
- Tokens expire after 24 hours
- Tokens can only be used once
- Secure token generation

---

## URL Routing

### Main URL Configuration
**File:** `ecommerce_project/urls.py`

```python
urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('ecommerce.urls')),  # All app URLs
]
```

### App URL Configuration
**File:** `ecommerce/urls.py`

**Public URLs:**
- `/` → Home page
- `/login/` → Login
- `/logout/` → Logout
- `/register/vendor/` → Vendor registration
- `/register/buyer/` → Buyer registration
- `/product/<id>/` → Product detail

**Vendor URLs:**
- `/vendor/dashboard/` → Vendor dashboard
- `/vendor/stores/` → List stores
- `/vendor/stores/create/` → Create store
- `/vendor/stores/<id>/edit/` → Edit store
- `/vendor/stores/<id>/delete/` → Delete store
- `/vendor/products/` → List products
- `/vendor/products/create/` → Create product
- `/vendor/products/<id>/edit/` → Edit product
- `/vendor/products/<id>/delete/` → Delete product

**Buyer URLs:**
- `/cart/` → View cart
- `/cart/add/<id>/` → Add to cart
- `/cart/update/<id>/` → Update cart item
- `/cart/remove/<id>/` → Remove from cart
- `/checkout/` → Checkout
- `/order/<id>/` → Order detail
- `/product/<id>/review/` → Add/edit review

**Password Reset URLs:**
- `/password-reset/` → Request reset
- `/password-reset-confirm/<token>/` → Confirm reset

---

## How to Use the Application

### As a Vendor

#### Step 1: Register
1. Go to home page
2. Click "Register" → "As Vendor"
3. Fill in form (username, email, password)
4. Submit

#### Step 2: Login
1. Go to Login page
2. Enter username and password
3. You'll be redirected to Vendor Dashboard

#### Step 3: Create a Store
1. In Vendor Dashboard, click "Create Store" or go to Stores → Create
2. Enter store name and description
3. Save

#### Step 4: Add Products
1. Go to Products → Create
2. Select your store from dropdown
3. Fill in product details:
   - Name
   - Description
   - Price
   - Stock quantity
   - Image (optional)
4. Save

#### Step 5: Manage Inventory
- View all products: Products → List
- Edit product: Click "Edit" on any product
- Update stock: Edit product, change stock quantity
- Delete product: Click "Delete" (confirmation required)

---

### As a Buyer

#### Step 1: Register
1. Go to home page
2. Click "Register" → "As Buyer"
3. Fill in form
4. Submit

#### Step 2: Login
1. Go to Login page
2. Enter credentials
3. You'll be redirected to Home page

#### Step 3: Browse Products
1. View products on home page
2. Click "View Detail" to see full product info
3. View reviews from other buyers

#### Step 4: Add to Cart
1. On product detail page, click "Add to Cart"
2. Product is added to cart (quantity = 1)
3. Cart count appears in navigation (badge)

#### Step 5: Manage Cart
1. Go to Cart page
2. View all items
3. Update quantity: Change number, click "Update"
4. Remove item: Click "Remove"
5. View total price

#### Step 6: Checkout
1. Go to Cart page
2. Click "Checkout" button
3. Order is created
4. Stock is automatically reduced
5. Invoice email is sent (check console in development)
6. Redirected to order detail page

#### Step 7: Leave Reviews
1. Go to any product detail page
2. Click "Leave Review" or "Edit Review"
3. Select rating (1-5)
4. Write comment
5. Submit
6. Review appears on product page (verified badge if you purchased)

---

## Important Files Explained

### 1. `ecommerce/models.py`
**Purpose:** Defines all database models

**What to know:**
- Models define database structure
- ForeignKey relationships create connections between models
- Methods like `is_in_stock()` add functionality to models
- `__str__()` method defines how objects are displayed

**Example:**
```python
class Product(models.Model):
    name = models.CharField(max_length=200)
    store = models.ForeignKey(Store, on_delete=models.CASCADE)
    
    def is_in_stock(self):
        return self.stock_quantity > 0
```

---

### 2. `ecommerce/views.py`
**Purpose:** Handles all request logic

**Key Concepts:**
- Each view function handles a specific URL
- `@login_required` decorator requires authentication
- Views use forms for input
- Views render templates to return HTML
- Views use `messages` to show user feedback

**View Structure:**
```python
def my_view(request):
    if request.method == 'POST':
        # Handle form submission
        form = MyForm(request.POST)
        if form.is_valid():
            # Process data
            return redirect('success_page')
    else:
        # Show form
        form = MyForm()
    return render(request, 'template.html', {'form': form})
```

**Important Views:**
- `home()`: Public, shows all products
- `vendor_dashboard()`: Vendor only, shows stores
- `checkout()`: Buyer only, creates order
- `add_to_cart()`: Buyer only, updates session

---

### 3. `ecommerce/forms.py`
**Purpose:** Defines forms for user input

**What forms do:**
- Define fields and validation rules
- Handle user input
- Validate data before saving
- Provide widgets (HTML elements)

**Example:**
```python
class ProductForm(forms.ModelForm):
    class Meta:
        model = Product
        fields = ['name', 'price', 'stock_quantity']
    
    def clean_price(self):
        price = self.cleaned_data.get('price')
        if price < 0:
            raise forms.ValidationError('Price cannot be negative.')
        return price
```

**Custom Validation:**
- `clean_<field>()` methods validate individual fields
- `clean()` method validates multiple fields together

---

### 4. `ecommerce/urls.py`
**Purpose:** Maps URLs to view functions

**Pattern:**
```python
path('url-pattern/', views.view_function, name='url_name')
```

**Named URLs:**
- Use `name` parameter to reference URLs in templates
- Example: `{% url 'home' %}` in template
- Example: `redirect('home')` in views

**URL Parameters:**
- `<int:product_id>` captures integer from URL
- Passed as parameter to view function

---

### 5. `ecommerce_project/settings.py`
**Purpose:** Main configuration file

**Important Settings:**
- `DEBUG = True`: Shows error details (set False in production)
- `DATABASES`: Database configuration
- `INSTALLED_APPS`: List of installed apps
- `MIDDLEWARE`: Request/response processing
- `TEMPLATES`: Template configuration
- `STATIC_URL`, `MEDIA_URL`: File serving
- `AUTH_USER_MODEL`: Custom user model
- `EMAIL_BACKEND`: Email configuration

---

### 6. Templates (`templates/ecommerce/`)
**Purpose:** HTML files that render the UI

**Base Template:**
- `base.html`: Contains common structure (navigation, footer)
- Other templates extend base: `{% extends 'base.html' %}`

**Template Syntax:**
```django
{% extends 'base.html' %}
{% block content %}
    <h1>{{ title }}</h1>
    {% for product in products %}
        <p>{{ product.name }}</p>
    {% endfor %}
{% endblock %}
```

**Template Tags:**
- `{% if %}`: Conditional rendering
- `{% for %}`: Loops
- `{% url %}`: Generate URLs
- `{% csrf_token %}`: CSRF protection for forms

**Template Variables:**
- `{{ variable }}`: Display variable
- Variables come from view context

---

### 7. `ecommerce/context_processors.py`
**Purpose:** Adds variables to all templates

**What it does:**
- `cart_count()` function adds `cart_count` to every template
- No need to pass it manually in each view

**Usage:**
- Available in all templates: `{{ cart_count }}`
- Shows cart item count in navigation badge

---

### 8. `ecommerce/admin.py`
**Purpose:** Django admin interface configuration

**What it does:**
- Registers models for admin interface
- Allows superusers to manage data via `/admin/`

**Access:**
- Create superuser: `python manage.py createsuperuser`
- Access: `http://127.0.0.1:8000/admin/`

---

## Security Features

### 1. Authentication
- User must be logged in for protected pages
- `@login_required` decorator enforces this

### 2. Role-Based Access Control
- Vendors can't access buyer features
- Buyers can't access vendor features
- Checked in views: `if not request.user.is_vendor():`

### 3. Data Ownership
- Vendors can only edit/delete their own stores/products
- Query filtering: `Store.objects.filter(vendor=request.user)`
- `get_object_or_404()` with filter ensures ownership

### 4. CSRF Protection
- All forms include `{% csrf_token %}`
- Django middleware validates CSRF tokens
- Prevents cross-site request forgery

### 5. Password Security
- Passwords are hashed (never stored in plain text)
- Django's password hashing: `user.set_password(password)`
- Password validation rules enforced

### 6. Secure Password Reset
- Tokens expire after 24 hours
- Tokens can only be used once
- Secure random token generation

### 7. Input Validation
- Forms validate all input
- Prevents negative prices, invalid data
- SQL injection prevented by Django ORM (not raw SQL)

### 8. Session Security
- Cart stored in server-side sessions
- Session data not exposed to client
- Session cookies are secure

---

## How Data Flows

### Example: Adding Product to Cart

1. **User Action:** Buyer clicks "Add to Cart" on product page
2. **URL Request:** Browser requests `/cart/add/5/` (product ID 5)
3. **URL Routing:** `urls.py` matches pattern, calls `add_to_cart(request, product_id=5)`
4. **View Execution:**
   ```python
   def add_to_cart(request, product_id):
       # Check if user is buyer
       if not request.user.is_buyer():
           return redirect('home')
       
       # Get product from database
       product = Product.objects.get(id=product_id)
       
       # Get cart from session
       cart = request.session.get('cart', {})
       
       # Update cart
       cart[str(product_id)] = cart.get(str(product_id), 0) + 1
       
       # Save cart to session
       request.session['cart'] = cart
       
       # Redirect to cart page
       return redirect('cart')
   ```
5. **Session Updated:** Cart data saved in Django session
6. **Response:** Browser redirected to `/cart/`
7. **Cart Page:** `cart()` view reads session, displays items

---

### Example: Checkout Process

1. **User Action:** Buyer clicks "Checkout" button
2. **URL Request:** Browser requests `/checkout/`
3. **View Execution:**
   ```python
   def checkout(request):
       # Get cart from session
       cart = request.session.get('cart', {})
       
       # Create Order
       order = Order.objects.create(
           buyer=request.user,
           total_amount=total
       )
       
       # Create OrderItems and update stock
       for item in cart_items:
           OrderItem.objects.create(...)
           product.stock_quantity -= quantity
           product.save()
       
       # Clear cart
       request.session['cart'] = {}
       
       # Send email
       send_invoice_email(...)
       
       # Redirect
       return redirect('order_detail', order_id=order.id)
   ```
4. **Database Changes:**
   - Order created
   - OrderItems created
   - Product stock reduced
5. **Email Sent:** Invoice email sent to buyer
6. **Response:** Browser redirected to order detail page

---

## Common Tasks & Examples

### How to Add a New View

1. **Create view function in `views.py`:**
   ```python
   from django.shortcuts import render
   from django.contrib.auth.decorators import login_required
   
   @login_required
   def my_new_view(request):
       context = {'data': 'value'}
       return render(request, 'ecommerce/my_template.html', context)
   ```

2. **Add URL pattern in `urls.py`:**
   ```python
   path('my-url/', views.my_new_view, name='my_view'),
   ```

3. **Create template:**
   ```html
   {% extends 'base.html' %}
   {% block content %}
       <h1>My New View</h1>
       <p>{{ data }}</p>
   {% endblock %}
   ```

---

### How to Add a New Model Field

1. **Edit model in `models.py`:**
   ```python
   class Product(models.Model):
       name = models.CharField(max_length=200)
       # Add new field
       sku = models.CharField(max_length=50, unique=True)
   ```

2. **Create migration:**
   ```bash
   python manage.py makemigrations
   ```

3. **Apply migration:**
   ```bash
   python manage.py migrate
   ```

4. **Update forms if needed:**
   - Add field to `ProductForm` in `forms.py`

5. **Update templates if needed:**
   - Add field display in templates

---

### How to Query the Database

**In views.py:**
```python
# Get all products
products = Product.objects.all()

# Get products for a specific store
products = Product.objects.filter(store=my_store)

# Get products in stock
products = Product.objects.filter(stock_quantity__gt=0)

# Get a single product
product = Product.objects.get(id=1)

# Get product or return 404
product = get_object_or_404(Product, id=1)

# Get vendor's stores
stores = Store.objects.filter(vendor=request.user)

# Get products from vendor's stores
products = Product.objects.filter(store__vendor=request.user)
```

---

### How to Work with Sessions

```python
# Set session value
request.session['key'] = 'value'

# Get session value
value = request.session.get('key', 'default_value')

# Update session
cart = request.session.get('cart', {})
cart['product_id'] = 2
request.session['cart'] = cart
request.session.modified = True  # Ensure saved

# Delete session value
del request.session['key']

# Clear entire session
request.session.flush()
```

---

### How to Send Email

**Current implementation (in views.py):**
```python
from django.core.mail import send_mail
from django.conf import settings

send_mail(
    subject='Subject',
    message='Message body',
    from_email=settings.DEFAULT_FROM_EMAIL,
    recipient_list=['user@example.com'],
    fail_silently=False,
)
```

**Development:** Emails print to console (see settings.py)

**Production:** Configure SMTP in settings.py

---

### How to Add Validation

**In forms.py:**
```python
class MyForm(forms.ModelForm):
    def clean_field_name(self):
        field_value = self.cleaned_data.get('field_name')
        if field_value < 0:
            raise forms.ValidationError('Value must be positive.')
        return field_value
```

**In models.py:**
```python
def save(self, *args, **kwargs):
    # Custom validation before saving
    if self.price < 0:
        raise ValueError('Price cannot be negative')
    super().save(*args, **kwargs)
```

---

## Quick Reference

### Common Django Commands

```bash
# Run server
python manage.py runserver

# Create migrations
python manage.py makemigrations

# Apply migrations
python manage.py migrate

# Create superuser
python manage.py createsuperuser

# Django shell (interactive Python)
python manage.py shell

# Collect static files
python manage.py collectstatic
```

### Common Template Tags

```django
{% extends 'base.html' %}          # Extend template
{% block content %}...{% endblock %}  # Define block
{% if condition %}...{% endif %}      # Conditional
{% for item in items %}...{% endfor %} # Loop
{% url 'view_name' %}                 # Generate URL
{% csrf_token %}                      # CSRF token
{{ variable }}                        # Display variable
```

### Common View Patterns

```python
# Login required
@login_required
def my_view(request):
    pass

# Role check
if not request.user.is_vendor():
    return redirect('home')

# Get object or 404
obj = get_object_or_404(Model, id=id, owner=request.user)

# Messages
messages.success(request, 'Success!')
messages.error(request, 'Error!')

# Redirect
return redirect('view_name')
return redirect('view_name', id=5)
```

---

## Summary

This eCommerce application is a complete Django project with:

✅ **Dual user roles** (Vendors & Buyers)
✅ **Complete CRUD operations** for stores and products
✅ **Shopping cart system** using sessions
✅ **Order management** with stock updates
✅ **Review system** with verification
✅ **Authentication & authorization**
✅ **Password reset** functionality
✅ **Email notifications**
✅ **Security features** (CSRF, access control, validation)

**Key Learning Points:**
- Django models define database structure
- Views handle request logic
- Templates render HTML
- Forms handle user input
- URLs route requests to views
- Sessions store temporary data
- Security is built into Django

You now understand how every part of the application works! 🎉
