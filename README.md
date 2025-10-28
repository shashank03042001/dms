# 🚗 Dealer Management System (DMS) - Frontend

A comprehensive full-stack Dealer Management System built with Next.js 14, featuring a modern UI with shadcn/ui components and complete vehicle booking workflow management.

## 🌟 Features

### 📊 Dashboard

- **Overview Statistics**: Total customers, active orders, pending enquiries, available models
- **Quick Actions**: Direct access to common tasks
- **Recent Activities**: Real-time activity feed
- **Responsive Design**: Mobile-friendly interface

### 👤 Customer Management

- **Complete Customer Profiles**: Name, contact, address, occupation details
- **Form Validation**: Real-time validation with error messages
- **Search & Filter**: Quick customer lookup
- **CRUD Operations**: Create, read, update, delete customers

### 🔍 Enquiry Management

- **Customer Enquiry Processing**: Convert enquiries to orders
- **Model & Color Selection**: Dynamic dropdowns with availability
- **Status Tracking**: Pending, converted status management
- **Auto-populated Data**: Available dates from color details

### 📋 Order Management

- **Comprehensive Order Forms**: Order type, payment options, delivery details
- **Payment Processing**: Cash/loan options with finance details
- **Date Management**: Tentative vs expected delivery dates
- **Status Tracking**: Pending, confirmed order status

### 🚚 Shipping & Delivery

- **Delivery Scheduling**: Date and time slot management
- **Address Management**: Separate shipping addresses with billing copy option
- **Contact Information**: Delivery contact details
- **Special Instructions**: Custom delivery notes

### 🚘 Vehicle Model Management

- **Detailed Specifications**: Engine, transmission, dimensions
- **Fuel Type Management**: Petrol, diesel, electric, hybrid, CNG
- **Feature Documentation**: Complete feature lists
- **Model Variants**: Multiple variants per model

### 🎨 Color Management

- **Color Availability**: Track color availability by model
- **Pricing Information**: Additional costs for premium colors
- **Visual Color Codes**: Hex color codes with previews
- **Availability Dates**: Approximate availability tracking

### 💰 Price & Payment Management

- **Comprehensive Pricing**: Selling price, discounts, additional charges
- **Tax Calculations**: GST, insurance, registration amounts
- **Payment Tracking**: Received amounts vs balance
- **Real-time Calculations**: Automatic balance calculations

## 🛠️ Technology Stack

- **Framework**: Next.js 14 (App Router)
- **Language**: JavaScript (ES6+)
- **Styling**: Tailwind CSS
- **UI Components**: shadcn/ui
- **Form Handling**: React Hook Form + Zod validation
- **Icons**: Lucide React
- **Date Handling**: Native JavaScript Date API

## 📁 Project Structure

```
dms-frontend/
├── src/
│   ├── app/                    # Next.js App Router pages
│   │   ├── customers/          # Customer management
│   │   ├── enquiries/         # Enquiry management
│   │   ├── orders/            # Order management
│   │   ├── shipping/          # Shipping management
│   │   ├── models/            # Model management
│   │   ├── colors/            # Color management
│   │   ├── prices/            # Price management
│   │   ├── layout.js          # Root layout
│   │   └── page.js            # Dashboard
│   ├── components/
│   │   ├── ui/                # shadcn/ui components
│   │   └── layout/            # Layout components
│   ├── lib/
│   │   └── utils.js           # Utility functions
│   └── hooks/
│       └── use-mobile.js       # Mobile detection hook
├── public/                     # Static assets
└── package.json               # Dependencies
```

## 🚀 Getting Started

### Prerequisites

- Node.js 18+
- npm or yarn

### Installation

1. **Clone the repository**

   ```bash
   git clone <repository-url>
   cd dms-frontend
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Run the development server**

   ```bash
   npm run dev
   ```

4. **Open your browser**
   Navigate to [http://localhost:3000](http://localhost:3000)

## 📱 Responsive Design

The application is fully responsive and works seamlessly across:

- **Desktop**: Full-featured interface with sidebar navigation
- **Tablet**: Optimized layout with collapsible sidebar
- **Mobile**: Mobile-first design with touch-friendly interactions

## 🎨 UI Components

Built with shadcn/ui components for consistency and accessibility:

- **Forms**: Comprehensive form validation and error handling
- **Tables**: Sortable, searchable data tables
- **Dialogs**: Modal forms for data entry
- **Cards**: Information display and statistics
- **Badges**: Status indicators and labels
- **Buttons**: Consistent action buttons throughout

## 🔄 Workflow

The DMS follows a logical workflow:

1. **Customer Registration** → Create customer profiles
2. **Enquiry Processing** → Handle customer enquiries with model/color preferences
3. **Order Creation** → Convert enquiries to orders with payment details
4. **Price Management** → Set pricing, discounts, and track payments
5. **Shipping Setup** → Schedule deliveries and manage addresses
6. **Order Fulfillment** → Complete the delivery process

## 📊 Data Management

### Mock Data

The application includes comprehensive mock data for demonstration:

- **Customers**: Sample customer profiles
- **Models**: Vehicle specifications and details
- **Colors**: Color options with availability
- **Orders**: Sample orders with different statuses
- **Prices**: Pricing information and calculations
- **Shipping**: Delivery schedules and addresses

### State Management

- **Local State**: React useState for component state
- **Form State**: React Hook Form for form management
- **Data Persistence**: Mock data arrays (replace with API calls)

## 🔧 Customization

### Adding New Modules

1. Create new page in `src/app/[module-name]/page.js`
2. Add navigation item in `src/components/layout/Sidebar.jsx`
3. Follow existing patterns for forms and tables

### Styling

- **Tailwind CSS**: Utility-first CSS framework
- **Custom Classes**: Add custom styles in `globals.css`
- **Component Variants**: Use shadcn/ui variant system

### Form Validation

- **Zod Schemas**: Define validation rules
- **React Hook Form**: Handle form state and validation
- **Error Messages**: Custom error messages for better UX

## 🚀 Deployment

### Vercel (Recommended)

1. Push code to GitHub
2. Connect repository to Vercel
3. Deploy automatically

### Other Platforms

- **Netlify**: Static site deployment
- **AWS Amplify**: Full-stack deployment
- **Railway**: Node.js deployment

## 🔮 Future Enhancements

- **Backend Integration**: Replace mock data with real API calls
- **Authentication**: User login and role management
- **Real-time Updates**: WebSocket integration for live updates
- **Advanced Reporting**: Analytics and reporting dashboard
- **Mobile App**: React Native mobile application
- **Multi-language Support**: Internationalization

## 📝 License

This project is licensed under the MIT License.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## 📞 Support

For support and questions, please open an issue in the repository.

---

**Built with ❤️ using Next.js and shadcn/ui**
