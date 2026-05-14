# Stripe Integration Setup Guide

This guide will help you set up Stripe payment processing for IronRoot Gym membership plans.

## Prerequisites

- A Stripe account (create one at https://stripe.com)
- Node.js and npm installed
- Your project environment variables configured

## Step 1: Get Your Stripe API Keys

1. Go to https://dashboard.stripe.com
2. Navigate to **Developers** → **API Keys**
3. Copy your keys:
   - **Publishable Key** (starts with `pk_test_` or `pk_live_`)
   - **Secret Key** (starts with `sk_test_` or `sk_live_`)

## Step 2: Configure Environment Variables

Update your `.env` file with the Stripe keys:

```env
# Stripe (https://dashboard.stripe.com → Developers → API Keys)
STRIPE_PUBLIC_KEY=pk_test_your_publishable_key_here
STRIPE_SECRET_KEY=sk_test_your_secret_key_here
STRIPE_WEBHOOK_SECRET=whsec_your_webhook_secret_here

# Other variables
DOMAIN=http://localhost:3000
PORT=3000
SUPABASE_URL=your_supabase_url
SUPABASE_ANON_KEY=your_supabase_key
SMTP_EMAIL=your_email@gmail.com
SMTP_PASS=your_gmail_app_password
```

## Step 3: Update Frontend Config

In `public/script.js`, update the Stripe public key variable:

```javascript
const STRIPE_PUBLIC_KEY = 'pk_test_your_publishable_key_here';
```

## Step 4: Install Dependencies

```bash
npm install
```

This will install the Stripe package (already added to package.json).

## Step 5: Set Up Webhook (For Production)

For production deployments, you'll need to set up a Stripe webhook to handle payment confirmations:

1. Go to **Developers** → **Webhooks**
2. Click **Add endpoint**
3. Enter your endpoint URL: `https://yourdomain.com/stripe-webhook`
4. Select events: `checkout.session.completed`
5. Copy the **Signing Secret** and add it to `.env` as `STRIPE_WEBHOOK_SECRET`

## Step 6: Database Schema Update

Your Supabase `subscriptions` table should have these columns:

```sql
CREATE TABLE subscriptions (
  id BIGINT PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
  user_id UUID NOT NULL REFERENCES auth.users(id),
  plan TEXT NOT NULL,
  stripe_id TEXT NOT NULL UNIQUE,
  amount DECIMAL(10, 2) NOT NULL,
  expires_at TIMESTAMP WITH TIME ZONE NOT NULL,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);
```

## Step 7: Test the Integration

1. Start your server: `npm start`
2. Go to http://localhost:3000
3. Sign in with Google
4. Click on a membership plan
5. Use Stripe's test card: **4242 4242 4242 4242**
   - Expiry: Any future date (e.g., 12/25)
   - CVC: Any 3 digits (e.g., 123)

## Payment Flow

1. User clicks "Get Started" on a membership plan
2. Frontend sends request to `/create-checkout-session`
3. Backend creates a Stripe checkout session
4. User is redirected to Stripe Checkout
5. After payment, Stripe sends webhook to `/stripe-webhook`
6. Subscription record is saved to database (you need to implement this in the webhook handler)

## Important Notes

- **Test vs Live**: Use `pk_test_` and `sk_test_` keys for testing, switch to `pk_live_` and `sk_live_` for production
- **Webhook Signing**: Always verify webhook signatures to ensure authenticity
- **PCI Compliance**: Stripe Checkout handles PCI compliance, so no need to handle raw card data
- **Currency**: This setup uses INR (Indian Rupees). Change to your preferred currency in `stripe.checkout.sessions.create()`

## Troubleshooting

### "Stripe is not defined"
- Make sure `<script src="https://js.stripe.com/v3/"></script>` is in your HTML
- Check that `STRIPE_PUBLIC_KEY` is correctly configured

### Webhook not working
- Verify `STRIPE_WEBHOOK_SECRET` is set correctly
- Check server logs for signature verification errors
- Use Stripe CLI to test webhooks locally: `stripe listen --forward-to localhost:3000/stripe-webhook`

### Payment declined
- For testing, use Stripe test cards: https://stripe.com/docs/testing
- Check Stripe Dashboard for decline codes

## Going to Production

1. Switch to live API keys (remove `_test` from key names)
2. Update `DOMAIN` to your production URL
3. Configure webhook with production domain
4. Update database to save subscription data from webhook
5. Enable email notifications for successful payments
6. Set up refund and cancellation flows

---

For more details, visit: https://stripe.com/docs/payments/checkout
