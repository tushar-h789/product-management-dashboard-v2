# Product Management Dashboard

A modern, responsive product management dashboard built with Next.js 16, featuring product browsing, search, filtering, and detailed product views. This application provides a seamless shopping experience with real-time search, category filtering, and pagination.

## 🚀 Features

- **Product Catalog**: Browse and explore a comprehensive product catalog with detailed information
- **Advanced Search**: Real-time search functionality with debouncing for optimal performance
- **Category Filtering**: Filter products by category with an intuitive sidebar interface
- **Product Details**: Detailed product pages with image galleries, specifications, and customer reviews
- **Responsive Design**: Fully responsive design that works seamlessly on desktop, tablet, and mobile devices
- **Pagination**: Efficient pagination system for large product lists
- **Loading States**: Skeleton loaders and loading indicators for better UX
- **Error Handling**: Comprehensive error handling with user-friendly messages
- **Modern UI**: Built with Tailwind CSS and Radix UI components for a polished interface

## 🛠️ Tech Stack

- **Framework**: [Next.js 16.1.1](https://nextjs.org/) (App Router)
- **Language**: TypeScript 5
- **Styling**: Tailwind CSS 4.1.18
- **UI Components**: 
  - Radix UI (Avatar, Dropdown Menu)
  - Lucide React (Icons)
  - React Icons
- **HTTP Client**: Axios 1.13.2
- **State Management**: React Hooks (useState, useEffect, useMemo, useCallback)
- **Fonts**: Geist Sans & Geist Mono (via Next.js Font Optimization)
- **Build Tool**: Next.js built-in bundler

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js**: Version 18.x or higher
- **npm**: Version 9.x or higher (or yarn/pnpm/bun)
- **Git**: For version control

## 🔧 Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd product-management-dashboard
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   # or
   pnpm install
   # or
   bun install
   ```

3. **Set up environment variables** (optional)
   
   Create a `.env.local` file in the root directory:
   ```env
   NEXT_PUBLIC_API_URL=https://dummyjson.com
   ```
   
   > **Note**: The application uses `https://dummyjson.com` as the default API endpoint. You can override this by setting the `NEXT_PUBLIC_API_URL` environment variable.

4. **Run the development server**
   ```bash
   npm run dev
   # or
   yarn dev
   # or
   pnpm dev
   # or
   bun dev
   ```

5. **Open your browser**
   
   Navigate to [http://localhost:3000](http://localhost:3000) to see the application.

## 📁 Project Structure

```
product-management-dashboard/
├── app/                          # Next.js App Router directory
│   ├── about-us/                # About Us page
│   ├── contact-us/              # Contact Us page
│   ├── products/                # Products pages
│   │   ├── details/            # Product details page
│   │   └── page.tsx            # Products listing page
│   ├── hooks/                   # Custom React hooks
│   │   └── use-debounced-search.ts
│   ├── layout.tsx               # Root layout
│   ├── page.tsx                 # Home page
│   ├── loading.tsx              # Loading UI
│   ├── not-found.tsx            # 404 page
│   └── globals.css              # Global styles
├── components/                  # React components
│   ├── common/                  # Shared components
│   │   └── navbar.tsx
│   ├── home-page/               # Home page components
│   │   └── products-section.tsx
│   ├── products-page/           # Products page components
│   │   ├── category-sidebar.tsx
│   │   ├── product-card.tsx
│   │   ├── product-card-item.tsx
│   │   ├── product-skeleton.tsx
│   │   └── products-grid-skeleton.tsx
│   ├── ui/                      # UI components (Radix UI)
│   │   ├── avatar.tsx
│   │   ├── button.tsx
│   │   └── dropdown-menu.tsx
│   ├── pagination.tsx           # Pagination component
│   └── search-input.tsx         # Search input component
├── lib/                         # Utility libraries
│   ├── api/                     # API client and services
│   │   ├── client.ts           # Axios instance configuration
│   │   └── products.ts         # Product API functions
│   ├── types/                   # TypeScript type definitions
│   │   └── products.ts
│   └── utils.ts                 # Utility functions
├── public/                      # Static assets
├── components.json              # shadcn/ui configuration
├── next.config.ts               # Next.js configuration
├── tsconfig.json                # TypeScript configuration
├── package.json                 # Project dependencies
└── README.md                    # Project documentation
```

## 🔌 API Integration

The application integrates with the [DummyJSON API](https://dummyjson.com) for product data. The API client is configured in `lib/api/client.ts` and can be customized via environment variables.

### Available API Functions

- `getProducts(params?)`: Fetch products with optional pagination, search, and category filters
- `getProductById(id)`: Fetch a single product by ID
- `getProductsByCategory(category)`: Fetch products by category
- `searchProducts(query)`: Search products by query string
- `getFeaturedProducts()`: Fetch featured products (limited to 8)

### API Configuration

The base URL can be configured via the `NEXT_PUBLIC_API_URL` environment variable:

```env
NEXT_PUBLIC_API_URL=https://your-api-url.com
```

## 📜 Available Scripts

- `npm run dev` - Start the development server
- `npm run build` - Build the application for production
- `npm run start` - Start the production server (after build)
- `npm run lint` - Run ESLint to check code quality

## 🎨 Key Features Explained

### Debounced Search
The application uses a custom `useDebouncedSearch` hook to optimize search performance by delaying API calls until the user stops typing (300ms delay).

### Category Filtering
Products can be filtered by category using the sidebar. The filter state is managed locally and works in combination with search.

### Pagination
Products are paginated with 9 items per page. The pagination component provides navigation controls and displays current page information.

### Responsive Design
The application is fully responsive with breakpoints for:
- Mobile (< 640px)
- Tablet (640px - 1024px)
- Desktop (> 1024px)

## 🚀 Deployment

### Deploy on Vercel

The easiest way to deploy this Next.js application is using [Vercel](https://vercel.com):

1. Push your code to GitHub
2. Import your repository in Vercel
3. Configure environment variables (if needed)
4. Deploy!

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/yourusername/product-management-dashboard)

### Other Deployment Options

This application can be deployed to any platform that supports Next.js:

- **Netlify**: Connect your Git repository and deploy
- **AWS Amplify**: Use the Next.js preset
- **Docker**: Build a containerized version
- **Self-hosted**: Use `npm run build` and `npm run start`

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is private and proprietary. All rights reserved.

## 👥 Authors

- Your Name - [Your GitHub](https://github.com/yourusername)

## 🙏 Acknowledgments

- [Next.js](https://nextjs.org/) for the amazing framework
- [DummyJSON](https://dummyjson.com) for providing the API
- [Radix UI](https://www.radix-ui.com/) for accessible component primitives
- [Tailwind CSS](https://tailwindcss.com/) for the utility-first CSS framework
- [Lucide](https://lucide.dev/) for the beautiful icons

## 📞 Support

For support, please open an issue in the GitHub repository or contact the development team.

---

**Built with ❤️ using Next.js and TypeScript**
