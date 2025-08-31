# SelfLove Storefront Launch Checklist

Use this checklist to ensure your SelfLove clothing brand storefront is ready for launch!

## Branding & Content
- [ ] Update site name, logo, and favicon
- [ ] Replace all Medusa references with SelfLove branding
- [ ] Update colors, fonts, and imagery to match your brand
- [ ] Update homepage and about page content
- [ ] Add social media links and contact information

## Product & Collection Setup
- [ ] Remove demo products and collections
- [ ] Add your own products with images, descriptions, and prices
- [ ] Organize products into collections (e.g., T-Shirts, Hoodies, Accessories)
- [ ] Set up product variants (sizes, colors, etc.)

## Payments & Shipping
- [ ] Set up a Stripe account and obtain your public key
- [ ] Configure Stripe in both Medusa backend and storefront
- [ ] Set up shipping options and rates in Medusa admin
- [ ] Test checkout and payment flow

## Environment Variables & API Keys
- [ ] Set `NEXT_PUBLIC_MEDUSA_BACKEND_URL` in `.env.local` (and in your deployment platform)
- [ ] Set `NEXT_PUBLIC_STRIPE_KEY` in `.env.local` (and in your deployment platform)
- [ ] Set `NEXT_PUBLIC_MEDUSA_API_KEY` if using publishable API keys
- [ ] Set any other required environment variables (see README)

## Testing
- [ ] Test browsing, cart, and checkout as a customer
- [ ] Test order management in Medusa admin
- [ ] Test email notifications (if enabled)
- [ ] Test on mobile and desktop devices

## Deployment
- [ ] Choose a deployment platform (Vercel, Netlify, etc.)
- [ ] Set environment variables in the deployment dashboard
- [ ] Set up a custom domain and SSL
- [ ] Deploy the storefront
- [ ] Verify everything works in production

## Post-Launch
- [ ] Monitor orders and customer feedback
- [ ] Update products and content as needed
- [ ] Promote your store on social media and other channels 