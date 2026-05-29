# Flower Store | Premium Floral E-Commerce

Welcome to the Premium Floral E-Commerce project! This is a modern, responsive web application for an online floral shopping system built with React, Vite, and TypeScript.

## Features

- **Beautiful Landing Page**: A visually stunning home page featuring modern, smooth animations with Framer Motion.
- **Product Catalog**: Browse our extensive shop with different varieties of premium flowers.
- **Product Details**: Detailed view for each product, including descriptions and sizing/color options.
- **Shopping Cart & Wishlist**: Fully functional cart and wishlist that persist locally in the browser.
- **Authentication System**: Mock API to handle user registration and login.
- **Admin Dashboard**: Exclusive dashboard for admin users to manage the store.
- **Checkout Process**: A smooth and intuitive checkout experience.

## Technologies Used

- **Frontend Framework**: [React 19](https://react.dev/)
- **Programming Language**: [TypeScript](https://www.typescriptlang.org/)
- **Routing**: [React Router v7](https://reactrouter.com/)
- **Animations**: [Framer Motion](https://www.framer.com/motion/)
- **Styling**: [Tailwind CSS](https://tailwindcss.com/) (loaded via CDN)
- **Icons**: [Lucide React](https://lucide.dev/) & FontAwesome
- **Build Tool**: [Vite](https://vitejs.dev/)

## Getting Started

Follow these instructions to run the project locally.

### Prerequisites

Ensure you have [Node.js](https://nodejs.org/) installed on your machine.

### Installation

1. Clone the repository and navigate into the project directory.
2. Install the dependencies using npm:
   ```bash
   npm install
   ```

### Running the Development Server

To start the Vite development server, run:
```bash
npm run dev
```
Once the server is running, you can view the application in your browser at the local URL provided in the terminal (e.g., `http://localhost:3000` or `http://localhost:5173`).

### Building for Production

To build the project for production, run:
```bash
npm run build
```
The optimized static files will be generated in the `dist` directory.

### Previewing the Production Build

You can preview the built files by running:
```bash
npm run preview
```

## Project Structure

```
├── components/       # Reusable React components (Navbar, Footer, CartSidebar, etc.)
├── pages/            # Page-level components (Home, Products, Checkout, Auth, AdminDashboard, etc.)
├── services/         # Services like mockApi for data fetching and user management
├── types.ts          # Global TypeScript interfaces and types
├── App.tsx           # Main application component and routing configuration
├── index.html        # Entry HTML file
├── index.tsx         # Entry React file
├── index.css         # Global styles
└── vite.config.ts    # Vite configuration file
```

## License

This project is open-source and available under the MIT License.
