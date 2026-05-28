# MVC Electronic - E-Commerce Platform

A modern, scalable e-commerce platform built with **Next.js 14**, **TypeScript**, and **MVC Architecture** pattern. Featuring admin dashboard, product management, customer accounts, and comprehensive analytics.

## 🚀 Features

- **MVC Architecture**: Clean separation of concerns with Models, Views, and Controllers
- **Admin Dashboard**: Complete administrative interface for managing products, orders, categories, promotions, and analytics
- **Product Management**: Full product catalog with images, descriptions, pricing, and inventory
- **Shopping Cart & Checkout**: Seamless customer purchasing experience
- **User Authentication**: Secure login/signup system
- **Search & Filtering**: Advanced product search with category filtering
- **Wishlist**: Customer wishlist functionality
- **Promotions & Discounts**: Bulk discount management and promotion analytics
- **Responsive Design**: Mobile-first UI with Tailwind CSS and Radix UI
- **Database Integration**: PostgreSQL with Neon serverless database
- **Performance Optimized**: Built-in Next.js optimizations and caching

## 📋 Prerequisites

- Node.js 18+ or pnpm
- PostgreSQL database (Neon recommended)
- Git

## 🔧 Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/MVC-Electronic.git
   cd MVC-Electronic
   ```

2. **Install dependencies**
   ```bash
   pnpm install
   # or
   npm install
   ```

3. **Set up environment variables**
   ```bash
   cp .env.example .env.local
   ```
   
   Configure your `.env.local`:
   ```env
   DATABASE_URL=your_neon_postgresql_url
   NEXTAUTH_SECRET=your_secret_key
   NEXTAUTH_URL=http://localhost:3000
   ```

4. **Set up the database**
   ```bash
   pnpm run setup-db
   ```

5. **Start the development server**
   ```bash
   pnpm run dev
   ```

   Open [http://localhost:3000](http://localhost:3000) in your browser.

## 📁 Project Structure

```
mvc/
├── models/                  # Data layer and business logic
│   ├── lib/                # Database connections, utilities
│   ├── types/              # TypeScript type definitions
│   ├── context/            # React context for state management
│   └── hooks/              # Custom React hooks
├── views/                   # Presentation layer
│   ├── components/         # Reusable UI components
│   └── pages/              # Application pages
└── controllers/             # Business logic and API handlers
    ├── api/                # REST API endpoints
    └── actions/            # Server actions and data fetching

app/                        # Next.js app router
├── admin/                  # Admin dashboard routes
├── cart/                   # Shopping cart pages
├── checkout/               # Checkout flow
├── category/               # Category browsing
├── product/                # Product details
├── search/                 # Search functionality
└── auth/                   # Authentication pages
```

## 🛠️ Available Scripts

```bash
# Development
pnpm run dev              # Start development server

# Production
pnpm run build            # Build for production
pnpm run start            # Start production server
pnpm run lint             # Run ESLint

# Database
pnpm run setup-db         # Initialize database
pnpm run seed-database    # Seed database with sample data
```

## 📚 Architecture

This project follows the **MVC (Model-View-Controller)** pattern:

### Models (`/mvc/models/`)
- Database operations and queries
- TypeScript type definitions
- React context for state management
- Custom React hooks

### Views (`/mvc/views/`)
- Reusable UI components
- Page layouts and templates
- Responsive design components

### Controllers (`/mvc/controllers/`)
- REST API routes
- Server-side business logic
- Request validation and response formatting

See [MVC-ARCHITECTURE.md](./MVC-ARCHITECTURE.md) for detailed documentation.

## 🎨 Tech Stack

- **Framework**: Next.js 14
- **Language**: TypeScript
- **Styling**: Tailwind CSS + PostCSS
- **UI Components**: Radix UI
- **Database**: PostgreSQL (Neon)
- **State Management**: React Context + Hooks
- **Forms**: React Hook Form
- **Form Validation**: Zod
- **Carousel**: Embla Carousel
- **Icons**: Lucide React
- **Date Handling**: date-fns

## 🔐 Security

- Environment variables for sensitive data
- Type-safe database queries
- Input validation and sanitization
- CSRF protection
- Secure authentication flow

## 🚀 Deployment

### Deploy to Vercel

1. Push your code to GitHub
2. Connect your repository to Vercel
3. Set environment variables in Vercel dashboard
4. Deploy

```bash
vercel deploy
```

### Deploy to Other Platforms

The project is containerizable and can be deployed to any Node.js hosting platform:

```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package.json pnpm-lock.yaml ./
RUN npm install -g pnpm && pnpm install --frozen-lockfile
COPY . .
RUN pnpm run build
EXPOSE 3000
CMD ["pnpm", "start"]
```

## 📖 Documentation

- [MVC Architecture](./MVC-ARCHITECTURE.md) - Detailed architecture documentation
- [Contributing Guide](./CONTRIBUTING.md) - How to contribute to this project

## 🤝 Contributing

We welcome contributions! Please see our [CONTRIBUTING.md](./CONTRIBUTING.md) for guidelines on:
- Code standards
- Git workflow
- Testing requirements
- Pull request process

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](./LICENSE) file for details.

## 👨‍💻 Author

**Your Name**
- GitHub: [@yourusername](https://github.com/yourusername)
- Email: your.email@example.com

## 🐛 Reporting Issues

Found a bug? Please create an issue on GitHub with:
- Description of the problem
- Steps to reproduce
- Expected behavior
- Actual behavior
- Screenshots (if applicable)

## 📞 Support

For questions or support, please:
1. Check existing documentation
2. Search closed issues
3. Create a new issue with detailed information

## 🎯 Roadmap

- [ ] User reviews and ratings
- [ ] Payment gateway integration (Stripe)
- [ ] Email notifications
- [ ] Advanced analytics dashboard
- [ ] Inventory management system
- [ ] Multi-language support
- [ ] Dark mode theme

---

**Happy coding!** If you found this project helpful, please give it a ⭐
