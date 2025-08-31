# SelfLove Clothing Storefront

Welcome to the official storefront for **SelfLove**, a clothing brand dedicated to promoting self-love and positivity through fashion.

## Overview

This is a modern, high-performance e-commerce storefront built with:
- **Next.js 15**
- **Tailwind CSS**
- **TypeScript**
- **Medusa backend** (for product, order, and customer management)

## Features

- Beautiful product pages and collections
- Shopping cart and checkout with Stripe
- Customer accounts and order history
- Fully customizable for your brand

## Getting Started

### Prerequisites

- Node.js (v18+ recommended)
- Medusa backend running (locally or remote)
- Stripe account for payments

### Setup

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd selflove-08-storefront
   ```

2. **Configure environment variables**
   - Copy `.env.template` to `.env.local`
   - Set the following variables:
     ```
     NEXT_PUBLIC_MEDUSA_BACKEND_URL=http://localhost:9000
     NEXT_PUBLIC_STRIPE_KEY=<your-stripe-public-key>
     NEXT_PUBLIC_MEDUSA_API_KEY=<your-publishable-api-key>
     ```

3. **Install dependencies**
   ```bash
   npm install
   # or
   yarn
   ```

4. **Run the development server**
   ```bash
   npm run dev
   # or
   yarn dev
   ```
   Visit [http://localhost:8000](http://localhost:8000) to view your store.

## Deployment

- Deploy easily to Vercel, Netlify, or your preferred platform.
- Set all environment variables in your deployment dashboard.

## Customization

- Update branding, colors, and images in the `/public` and `/src` folders.
- Replace demo products with your own in the Medusa admin dashboard.
- Update site content and messaging to reflect your brand’s mission.

## Resources

- [Next.js Documentation](https://nextjs.org/docs)
- [Medusa Documentation](https://docs.medusajs.com/)
- [Stripe Documentation](https://stripe.com/docs)
