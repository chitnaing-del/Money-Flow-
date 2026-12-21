# MoneyFlow – Loan Management Website

Responsive React + Vite frontend with Supabase Auth and PostgreSQL/RLS schema.

## Included
- Admin / Staff sign-in and role-aware access
- Customer register
- Loan register with collection day 10, 15, 20 or 30
- Payment entry (including partial payments) and principal/interest split
- Expense entry (Admin only)
- Dashboard and financial summary

## Setup
1. Create a Supabase project.
2. Open Supabase **SQL Editor** and run `supabase/schema.sql`.
3. In Supabase Authentication, create the first user (email/password).
4. Run the SQL comment at the bottom of `schema.sql`, replacing `YOUR_EMAIL`, to promote the first user to Admin.
5. Copy `.env.example` to `.env` and fill in your Supabase Project URL and anon/public key.
6. Install Node.js, then run:

```bash
npm install
npm run dev
```

7. For production hosting, deploy this Vite project to Vercel and add the same two environment variables in the project settings.

## Business calculation assumptions in this starter
- Each loan has a principal and a fixed agreed total repayment.
- The selected monthly collection day is one of 10, 15, 20, or 30.
- Payments are split in the same principal/interest ratio as the loan contract. Example: principal 100,000 Ks and total repayment 120,000 Ks means 5/6 principal and 1/6 interest for each payment.
- Net interest profit shown = interest actually collected minus recorded expenses.

## Important before live use
This is a starter build, not a deployed production service. Review the interest allocation and installment schedule against your actual lending contracts before entering live financial records. The initial UI does not yet enforce per-installment due balances, automatic overdue reminders, audit logs, or downloadable reports. Add those before production use. Staff can add customers, loans and payments; Admin controls expenses and data administration through database policies.
