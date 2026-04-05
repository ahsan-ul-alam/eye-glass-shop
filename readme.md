# Spex Nation - Premium Eyewear E-commerce Platform

Spex Nation is a modern, full-featured e-commerce application specialized in high-quality optical glasses and accessories. Built with Next.js 15+, it offers a seamless shopping experience with a focus on precision lens fitting and stylish vision correction.

![Spex Nation Logo](/public/logo.png)

## 🚀 Features

- **🛍️ Extensive Product Catalog:** Browse a wide range of eyeglasses categorized by Men, Women, and Accessories.
- **🔍 Advanced Filtering:** Filter products by brand, gender, material, price range, lens width, and bridge width.
- **👓 Complex Lens Selection Flow:** A multi-step process for selecting vision types, lens thickness, protective coatings, and entering prescriptions.
- **👤 User Dashboard:** Manage orders, track shipments, and update profile settings.
- **🛠️ Admin Dashboard:** Comprehensive management of products, orders, coupons, and users with data visualization.
- **🔒 Secure Authentication:** JWT-based authentication for secure user and admin access.
- **📊 Data Visualization:** Integrated charts for sales and order analysis using ApexCharts.
- **📄 Order Reports:** Generate and download PDF order reports using jsPDF.
- **📱 Fully Responsive:** Optimized for all devices from mobile to desktop.

## 🛠️ Tech Stack

- **Frontend:** [Next.js](https://nextjs.org/) (App Router), [React 19](https://react.dev/)
- **Styling:** [Tailwind CSS](https://tailwindcss.com/), [Framer Motion](https://www.framer.com/motion/)
- **State Management:** [Zustand](https://docs.pmnd.rs/zustand/getting-started/introduction)
- **Icons:** [Lucide React](https://lucide.dev/), [React Icons](https://react-icons.github.io/react-icons/)
- **Forms & Validation:** [Zod](https://zod.dev/)
- **Authentication:** [Jose](https://github.com/panva/jose) (JWT)
- **Charts:** [React ApexCharts](https://apexcharts.com/docs/react-charts/)
- **PDF Generation:** [jsPDF](https://github.com/parallax/jsPDF)
- **Notifications:** [React Hot Toast](https://react-hot-toast.com/)

## 📂 Project Structure

```text
├── app/                  # Next.js App Router routes
│   ├── (deshboard)/      # Admin and User dashboard routes
│   └── (site)/           # Public site routes (shop, accessories, auth)
├── components/           # Reusable UI components
│   ├── Deshboard/        # Dashboard-specific components
│   ├── skalaton/         # Loading skeleton components
│   └── step/             # Multi-step lens selection components
├── Data/                 # Static data and selection options
├── hooks/                # Custom React hooks
├── lib/                  # Utility functions and library configurations
├── public/               # Static assets (images, logos)
├── store/                # Zustand state stores
└── tailwind.config.ts    # Tailwind CSS configuration
```

## 🚦 Getting Started

### Prerequisites

- Node.js 18.x or later
- npm or yarn

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/ahsan-ul-alam/eye-glass-shop.git
   cd eye-glass-shop
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Set up environment variables:
   Create a `.env.local` file in the root directory and add the following:

   ```env
   NEXT_PUBLIC_BASE_URL=your_api_base_url
   # Add other environment variables as needed
   ```

4. Start the development server:

   ```bash
   npm run dev
   ```

5. Open [http://localhost:3000](http://localhost:3000) in your browser.

## 🧪 Navigation Guide

- **Home:** `/`
- **Shop All:** `/shop`
- **Men's Collection:** `/mens`
- **Women's Collection:** `/womens`
- **Accessories:** `/accessories`
- **User Dashboard:** `/dashboard/user`
- **Admin Dashboard:** `/dashboard/admin`
- **Sign In:** `/signin`
- **Sign Up:** `/signup`

---

Built with ❤️ by Ahsan Alam.
