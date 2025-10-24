# Raamer Foods - E-Commerce Website

A complete e-commerce website for Raamer Foods, featuring online shopping for quality food products including vermicelli (samiya), noodles, flour, and instant food products.

## Features

### Customer Features
- **Product Catalog**: Browse products by categories (Vermicelli, Noodles, Flour, Instant Products, Rava)
- **Shopping Cart**: Add products to cart with quantity management
- **Multiple Payment Options**:
  - UPI Payment (Google Pay, PhonePe, Paytm) with QR code
  - Razorpay integration (Cards, Net Banking, UPI, Wallets)
- **Order Tracking**: Track orders using email or phone number
- **Responsive Design**: Mobile-friendly interface

### Admin Features
- **Dashboard**: Overview of orders, products, and revenue
- **Product Management**: Add, edit, and delete products
- **Order Management**: View and update order status
- **Inventory Control**: Manage product stock levels

## Technology Stack

- **Backend**: Python Flask
- **Database**: SQLite (SQLAlchemy ORM)
- **Frontend**: HTML5, CSS3, Bootstrap 5, JavaScript
- **Payment**: Razorpay API, UPI QR Code generation
- **Authentication**: Flask-Login for admin panel

## Installation & Setup

### Prerequisites
- Python 3.11 or higher

### Local Setup

1. Install dependencies:
```bash
pip install flask flask-sqlalchemy flask-login razorpay qrcode pillow python-dotenv
```

2. Run the application:
```bash
python app.py
```

3. Access the website:
- Website: http://localhost:5000
- Admin Panel: http://localhost:5000/admin/login

### Admin Login Credentials
```
Username: admin
Password: admin123
```

## Payment Configuration

### UPI Payment
- UPI ID: `raamerfood@paytm`
- QR codes are automatically generated for each order

### Razorpay Setup (Optional)
To enable Razorpay payments, set environment variables:

```bash
export RAZORPAY_KEY_ID=your_razorpay_key_id
export RAZORPAY_KEY_SECRET=your_razorpay_key_secret
```

Or add them to Replit Secrets if deploying on Replit.

## Contact Information

- **Phone**: 6369672003
- **Email**: rlsujithr@gmail.com
- **Location**: Chennai, Tamil Nadu, India
- **UPI ID**: raamerfood@paytm

## Project Structure

```
raamer-foods/
├── app.py                 # Main Flask application
├── models.py              # Database models
├── templates/             # HTML templates
│   ├── base.html
│   ├── index.html
│   ├── products.html
│   ├── cart.html
│   ├── checkout.html
│   ├── order_success.html
│   ├── orders.html
│   ├── about.html
│   ├── contact.html
│   ├── admin_base.html
│   ├── admin_login.html
│   ├── admin_dashboard.html
│   ├── admin_products.html
│   ├── admin_orders.html
│   └── admin_order_detail.html
├── static/
│   └── css/
│       └── style.css
└── raamerfoods.db         # SQLite database (auto-generated)
```

## Sample Products

The application comes pre-loaded with sample products:
- Vermicelli 200g - ₹25
- Vermicelli 500g - ₹58
- Noodles with Masala 200g - ₹30
- Noodles with Masala 100g - ₹14
- Roasted Sooji 500g - ₹36
- Roasted Sooji 250g - ₹20
- Maida 500g - ₹35
- Instant Parotta 200g - ₹30
- Ragi Vermicelli 200g - ₹30
- Millet Noodles 200g - ₹60

## Usage

### For Customers

1. **Browse Products**: Visit the homepage and click on product categories
2. **Add to Cart**: Select products and quantities, add to cart
3. **Checkout**: Proceed to checkout, fill in delivery information
4. **Payment**: Choose payment method (UPI or Razorpay)
   - For UPI: Scan QR code or use UPI ID: raamerfood@paytm
   - For Razorpay: Complete payment through secure gateway
5. **Track Orders**: Use "My Orders" page with email/phone to track

### For Admin

1. **Login**: Visit /admin/login (Username: admin, Password: admin123)
2. **Dashboard**: View statistics and recent orders
3. **Manage Products**: Add/edit/delete products, set prices and stock
4. **Process Orders**: Update order status, view customer details
5. **View Website**: Quick link to view the customer-facing website

## Security Notes

- Change the admin password after first login
- Use environment variables for sensitive data (Razorpay keys)
- The default SECRET_KEY should be changed in production
- Use HTTPS in production deployment

## Deployment on Replit

This project is ready to run on Replit:
1. The workflow is already configured
2. Add Razorpay credentials to Replit Secrets if needed
3. Click "Run" to start the server

## License

© 2024 Raamer Foods. All rights reserved.

## Support

For any issues or questions:
- Email: rlsujithr@gmail.com
- Phone: 6369672003
