# Raamer Foods E-Commerce Platform

## Project Overview
Complete e-commerce website for Raamer Foods, a Chennai-based food products business specializing in vermicelli (samiya), noodles, flour, and instant food products.

## Recent Changes (October 24, 2025)
- Created full-stack Flask e-commerce application
- Implemented product catalog with 5 categories
- Added shopping cart and checkout system
- Integrated multiple payment methods (UPI + Razorpay)
- Built admin panel for product and order management
- Pre-loaded 10 sample products with pricing

## User Preferences
- **Business Name**: Raamer Foods
- **Contact**: Phone: 6369672003, Email: rlsujithr@gmail.com
- **Location**: Chennai, Tamil Nadu
- **UPI ID**: raamerfood@paytm
- **Payment Methods**: UPI (GPay, PhonePe), Razorpay (Cards, Net Banking)
- **Reference Website**: https://www.sowmiyafoods.com

## Project Architecture

### Backend (Python Flask)
- **Framework**: Flask 3.1.2
- **Database**: SQLite with SQLAlchemy ORM
- **Authentication**: Flask-Login for admin sessions
- **Payment**: Razorpay SDK + QR code generation

### Database Models
1. **User**: Admin accounts
2. **Category**: Product categories (Vermicelli, Noodles, Flour, Instant Products, Rava)
3. **Product**: Product catalog with pricing, stock, images
4. **Order**: Customer orders with status tracking
5. **OrderItem**: Individual items in orders
6. **CartItem**: Shopping cart (session-based)

### Frontend
- **Templates**: Jinja2 (13 HTML templates)
- **Styling**: Bootstrap 5 + Custom CSS
- **JavaScript**: Payment integration, cart management
- **Design**: Responsive, mobile-friendly

### Key Features Implemented
1. **Customer Portal**:
   - Product browsing with category filters
   - Shopping cart with quantity management
   - Multi-payment checkout (UPI QR + Razorpay)
   - Order tracking by email/phone
   - About and Contact pages

2. **Admin Panel** (/admin):
   - Dashboard with statistics
   - Product CRUD operations
   - Order management and status updates
   - Inventory control

3. **Payment Integration**:
   - UPI payments with auto-generated QR codes
   - Razorpay for cards, net banking, UPI
   - Clear receiver information display

### Configuration
- **Server**: Flask development server on port 5000
- **Database**: SQLite (auto-initialized with sample data)
- **Admin Credentials**: Username: admin, Password: admin123
- **Session Secret**: Configured via environment variable

### File Structure
```
├── app.py                    # Main Flask application
├── models.py                 # SQLAlchemy database models
├── templates/                # HTML templates
│   ├── base.html            # Base template with navigation
│   ├── index.html           # Homepage
│   ├── products.html        # Product catalog
│   ├── cart.html            # Shopping cart
│   ├── checkout.html        # Checkout with payment
│   ├── order_success.html   # Order confirmation
│   ├── orders.html          # Order tracking
│   ├── about.html           # About page
│   ├── contact.html         # Contact page
│   ├── admin_*.html         # Admin panel templates
├── static/css/style.css     # Custom styling
└── raamerfoods.db           # SQLite database
```

### Dependencies
- flask==3.1.2
- flask-sqlalchemy==3.1.1
- flask-login==0.6.3
- razorpay==2.0.0
- qrcode==8.2
- pillow==12.0.0
- python-dotenv==1.1.1

### Workflow Configuration
- **Name**: Server
- **Command**: python app.py
- **Port**: 5000
- **Output**: Webview

## Next Steps / Future Enhancements
- Add customer account registration and login
- Implement email notifications for orders
- Add product reviews and ratings
- Create delivery tracking system
- Implement discount codes/coupons
- Add product search functionality
- Set up production deployment configuration
- Add image upload for products
- Implement advanced inventory management
- Create sales analytics dashboard
