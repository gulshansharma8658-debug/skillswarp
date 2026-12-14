# skillswarp
education
Conversation Log

I have built the complete SkillSwap application in /Users/gulshankumar/.gemini/antigravity/scratch/skillswap (recommended: set this directory as your active workspace).

What Was Built
Design System & Responsive Shell (globals.css, layout.tsx, AppShell.tsx):
Configured the #090E1B / #101827 / #151F30 / #1B263B surface hierarchy, #4F8CFF & #35D6C0 accents, and Inter + Manrope typography.
Responsive navigation bar with SkillSwap branding, primary routes (Dashboard, Explore Skills, My Sessions, Mentor Desk, Credit Wallet), live credit badge, interactive notifications dropdown, demo member switcher (Rahul Sharma, Aman Verma, Priya Nair), profile menu, and mobile drawer.
Pages Implemented:
Dashboard (page.tsx): Personalized greeting, credit balance, completed sessions, skills taught/learned, upcoming sessions, recent ledger activity, recommended skills, featured campus mentors, and "Explore Skills" / "Share Your Skills" CTAs.
Skill Marketplace (marketplace/page.tsx): 15 realistic campus skill offers across all 7 categories (seed.ts), search by title/mentor, category and level filters, sort by featured/credits/rating, non-bookable fully booked and self-owned states, and quick booking.
Skill Details (skills/[id]/page.tsx): Full offer metadata, mentor summary, 7-day slot selector, real-time booking eligibility checks, confirmation modal (BookingModal.tsx), and learner reviews.
Credit Wallet (wallet/page.tsx): Ledger-derived balance (10 + Earnings + Refunds - Bookings), earned/spent/refunded metrics, live reconciliation check, and filterable transaction table (Booking, Refund, Earning).
My Sessions (sessions/page.tsx, SessionRow.tsx): Upcoming, Completed, and Cancelled tabs with role filtering, refund-policy cancellation confirmation (>= 2h: 100%, < 2h: 50% rounded down + slot release), and one-time 1–5 star rating modal.
Mentor Desk (mentor/page.tsx, OfferFormModal.tsx): React Hook Form + Zod offer creation/editing, future non-duplicate slot management, learner booking queue, and session completion payouts (>= scheduledStartAt).
Member Profile (profile/page.tsx, profile/[id]/page.tsx, ProfileView.tsx): Public mentor profile view, active member profile editing, taught offers, and peer reviews.
Settings (settings/page.tsx): Persistence mode status, demo account switcher, notification toggles, live verifyAllWallets ledger audit, and Reset Demo Data action.
Core Business Logic & Supabase Readiness:
Authoritative rules in engine.ts, ledger.ts, and validation.ts, persisted via localStorage in repository.ts when Supabase credentials are not configured.
Full PostgreSQL schema, constraints, indexes, RLS policies, and atomic RPC functions (book_session, cancel_booking, complete_session, submit_review) in schema.sql, plus .env.example and README.md.
Verification Results
npm test (engine.test.ts): 12/12 tests passed covering starting 10 credits, ledger reconciliation, 15 seeded offers + fully booked detection, self-booking rejection, duplicate/booked slot rejection, insufficient balance protection, max 3 active bookings, overlapping bookings, 100% and 50% rounded-down refunds + slot release, mentor completion timing & cancelled-session guard, single rating + average rating recalculation, and offer/slot validation.
npx tsc --noEmit: Passed with 0 errors.
npm run lint: Passed with 0 errors and 0 warnings.
npm run build: Production build succeeded cleanly across all 11 App Router routes (/ through /wallet and /api/health).
Browser Check Note: The production server is running at http://localhost:3010; automated browser walkthrough was stopped when you took over the browser tab, so live interactive browser QA was left for your direct inspection.

I have updated the SkillSwap UI in /Users/gulshankumar/.gemini/antigravity/scratch/skillswap to align with the editorial layout and visual patterns from your uploaded skill-swap-product-design.zip while preserving all 8 routes, form validations, Supabase schema, and business logic:

UI & Layout Updates
Application Shell (AppShell.tsx):
Added the swap-arrows monogram mark, centered desktop pill navigation (Dashboard, Explore Skills, My Sessions, Mentor Desk, Credit Wallet), inline quick-search popover (?q= routing to /marketplace), unread notification dot, credit pill, and compact member switcher / profile menu.
Dashboard (page.tsx):
Refined into an asymmetrical editorial hero paired with a single unified Available credits summary and 3-column metrics (Sessions done, Skills taught, Skills learned).
Converted Recommended skills this week into a clean divided list row layout instead of another card grid, Featured mentors into borderless directory rows linking to /profile/[id], and Recent activity into a vertical timeline with status dots.
Credit Wallet (wallet/page.tsx):
Updated to an editorial balance hero with inflow/outflow ratio bar, hairline breakdown bars (Starting allocation, Earned by teaching, Refunded from cancellations, Spent on learning), and day-grouped ledger entries with chronological running balances.
Skill Marketplace (marketplace/page.tsx, SkillOfferCard.tsx):
Added ?q= URL query support from the navbar search, an Open slots only filter toggle, and a 2-column featured spotlight layout for the primary featured offer.
Verification
npm test: 12/12 unit tests passed (engine.test.ts).
npx tsc --noEmit: Passed with 0 errors.
npm run lint: Passed with 0 errors and 0 warnings.
npm run build: Production build succeeded cleanly for all 11 routes.
Live Server: Restarted the production server at http://localhost:3010 — you can refresh your open browser tab to see the updated interface.
# SKILLSWAP — COMPLETE SUPABASE BACKEND & DATABASE IMPLEMENTATION

Act as a senior backend engineer, PostgreSQL database architect, Supabase specialist and application security engineer.

I have an existing SkillSwap frontend. Implement its complete backend and database using Supabase.

PRIMARY OBJECTIVE:
Transform the existing frontend into a fully functional, database-connected peer-to-peer skill exchange application.

IMPORTANT EXECUTION RULES:
- Inspect the existing project before editing.
- Preserve the existing frontend design and components.
- Do not rebuild the application from scratch.
- Do not remove working features.
- Implement actual database operations.
- Do not use fake API responses.
- Do not show fake success messages.
- Do not stop after creating SQL files.
- Connect every required frontend page to the backend.
- Minimize unnecessary dependencies and repeated operations.
- Complete the implementation in the existing project.

==================================================
1. TECHNOLOGY
==================================================

Use:
- Supabase PostgreSQL
- Supabase JavaScript SDK
- Next.js App Router
- TypeScript
- Server Actions or Route Handlers
- PostgreSQL transactions
- PostgreSQL RPC functions
- Row Level Security
- Zod validation

Follow the existing project's architecture.

==================================================
2. APPLICATION REQUIREMENTS
==================================================

SkillSwap allows students to teach skills and learn skills using credits instead of money.

The application must work through a public demo without mandatory sign-in.

Create three fictional demo members:
- Rahul
- Aman
- Priya

Each member starts with exactly 10 credits.

Provide a member selector in the existing navigation.

The selected member must control the displayed:
- Wallet
- Transactions
- Bookings
- Sessions
- Mentor Desk

Important:
This is a shared fictional demo environment, not private authentication. Clearly document this limitation. Do not use real personal data.

==================================================
3. DATABASE TABLES
==================================================

Create these seven tables.

PROFILES:
- id UUID primary key
- display_name
- avatar_url
- bio
- created_at
- updated_at

OFFERS:
- id UUID primary key
- mentor_id foreign key
- title
- description
- category
- level
- duration_minutes
- credit_cost
- average_rating
- rating_count
- created_at
- updated_at

TIME_SLOTS:
- id UUID primary key
- offer_id foreign key
- start_at TIMESTAMPTZ
- end_at TIMESTAMPTZ
- status
- created_at

BOOKINGS:
- id UUID primary key
- booking_code unique
- offer_id foreign key
- slot_id foreign key
- learner_id foreign key
- mentor_id foreign key
- credits_charged
- status
- created_at
- updated_at

WALLETS:
- member_id primary key
- balance
- created_at
- updated_at

TRANSACTIONS:
- id UUID primary key
- member_id foreign key
- booking_id nullable foreign key
- transaction_type
- amount
- description
- idempotency_key unique
- created_at

REVIEWS:
- id UUID primary key
- booking_id foreign key
- learner_id foreign key
- offer_id foreign key
- rating
- comment
- created_at

Add appropriate:
- Primary keys
- Foreign keys
- Unique constraints
- Check constraints
- Indexes
- Timestamps

==================================================
4. DATABASE SEED DATA
==================================================

Create fictional demo data.

Members:
- Rahul
- Aman
- Priya

Offers:
Create at least 12 realistic skill offers.

Include:
- Java Programming
- Python Programming
- React Development
- UI/UX Design
- Graphic Design
- Public Speaking
- Mathematics
- Excel
- Video Editing
- Data Structures
- English Communication
- Web Development

Each offer must have:
- Mentor
- Category
- Level
- Duration
- Credit cost
- Rating
- Multiple future time slots

Create 10 welcome credits for every member and corresponding ledger entries.

Seed data must use valid relationships and realistic timestamps.

==================================================
5. CREDIT WALLET ENGINE
==================================================

Starting balance: 10 credits per member.

Implement a reliable ledger-based wallet.

Formula:

Wallet Balance = Starting Credits + Sum of All Transaction Amounts

Transaction types:
- Welcome
- Booking
- Refund
- Earning

Rules:
- Booking deducts credits.
- Refund returns credits.
- Earning credits the mentor.
- Every wallet change must have a transaction record.
- Never allow a negative balance.
- Prevent duplicate credit operations.
- Never update wallet balance without a matching ledger entry.

Use atomic PostgreSQL transactions or secure database functions.

Wallet balance and transaction ledger must always remain consistent.

==================================================
6. SESSION BOOKING ENGINE
==================================================

Create a secure booking database function.

Input:
- learner_id
- offer_id
- slot_id

Validate all of the following:

1. Learner exists.
2. Offer exists.
3. Slot belongs to the selected offer.
4. Slot is in the future.
5. Slot is within the next 7 days.
6. Slot is available.
7. Learner is not the mentor.
8. Learner has sufficient credits.
9. Learner has fewer than 3 active bookings.
10. Learner has no overlapping active booking.

On success:
- Generate unique booking ID.
- Deduct credits immediately.
- Create booking record.
- Insert Booking transaction.
- Reserve the slot.
- Return booking confirmation.

Prevent race conditions using row locking and database constraints.

Two learners must never successfully book the same slot.

==================================================
7. CANCELLATION AND REFUNDS
==================================================

Cancellation is permitted only when booking status is Booked.

Calculate refund using actual database server time.

RULES:

At least 2 hours before session:
Full refund.

Less than 2 hours before session:
50% refund rounded down.

Examples:
3 credits, early cancellation = 3 refunded.
3 credits, late cancellation = 1 refunded.
5 credits, late cancellation = 2 refunded.

On cancellation:
- Change status to Cancelled.
- Calculate correct refund.
- Insert Refund transaction.
- Update wallet atomically.
- Release the slot.
- Prevent duplicate refunds.

A Completed session cannot be cancelled.

==================================================
8. SESSION COMPLETION AND MENTOR EARNING
==================================================

Only the mentor of the offer can complete its booking.

Validate:
- Booking exists.
- Status is Booked.
- Current database time is at or after session start.
- Mentor is the correct offer owner.

On successful completion:
- Update status to Completed.
- Add credits to mentor wallet.
- Insert Earning transaction.
- Prevent duplicate earnings.

A cancelled session cannot be completed.

Credits must reach the mentor only after completion, never immediately after booking.

==================================================
9. RATING SYSTEM
==================================================

Implement ratings from 1 to 5.

Rules:
- Only the learner can rate their completed session.
- Only Completed bookings can be rated.
- One rating per booking.
- Reject duplicate ratings.

After successful review:
- Insert review.
- Update offer average rating.
- Update rating count.

Use database-level validation.

==================================================
10. MENTOR DESK BACKEND
==================================================

Implement:
- Create offer.
- Edit offer.
- View mentor offers.
- Add time slots.
- View bookings on mentor offers.
- Sort bookings by start time.
- Complete eligible sessions.

Offer validation:
- Title required.
- Description required.
- Category required.
- Valid level.
- Duration must be 30 or 60 minutes.
- Credit cost must be between 1 and 5.
- At least one valid future slot.

Prevent one demo member from modifying another member's offers.

==================================================
11. MARKETPLACE BACKEND
==================================================

Connect marketplace to PostgreSQL.

Implement:
- Fetch offers.
- Search by skill title.
- Search by mentor name.
- Filter by category.
- Filter by level.
- Sort by credit cost.
- Sort by rating.
- Fetch available slots.
- Calculate available slot counts.
- Show Fully Booked status.

Search, filters and sorting must work together.

Do not display stale or hardcoded availability.

==================================================
12. SECURITY AND PUBLIC DEMO MODE
==================================================

The challenge requires a public application without mandatory sign-in.

Implement a restricted public demo architecture.

Security requirements:
- Enable RLS on all tables.
- Public reads must be limited to intended demo data.
- Do not permit unrestricted direct table writes.
- Route mutations through validated server-side operations or carefully restricted database functions.
- Validate demo member IDs against the three predefined members.
- Validate every input server-side.
- Use database constraints.
- Prevent duplicate requests with idempotency keys.
- Add reasonable rate limiting to public mutation endpoints.
- Keep privileged credentials server-only.
- Never expose service-role keys in browser code.
- Never trust credit amounts or mentor identities supplied by the browser.

Document clearly that public demo-member switching does not provide private user authentication.

Do not claim production-grade private account security for this shared demo.

==================================================
13. BACKEND API
==================================================

Implement appropriate server-side operations for:

Members:
- Get demo members.

Marketplace:
- Get offers.
- Search offers.
- Filter and sort offers.
- Get available slots.

Wallet:
- Get wallet.
- Get transaction history.

Bookings:
- Create booking.
- Cancel booking.
- Get member bookings.

Mentor:
- Create offer.
- Edit offer.
- Add slots.
- Get mentor bookings.
- Complete session.

Reviews:
- Submit review.
- Get offer reviews.

Use consistent response formats, proper HTTP status codes and meaningful errors.

Use existing project conventions instead of creating unnecessary duplicate APIs.

==================================================
14. CONNECT EXISTING FRONTEND
==================================================

Dashboard:
- Real member information.
- Real credit balance.
- Upcoming sessions.
- Recent activity.
- Completed session count.

Marketplace:
- Real offers.
- Search and filters.
- Available slots.
- Booking action.

Wallet:
- Live balance.
- Total earned.
- Total spent.
- Refund total.
- Full transaction ledger.

My Sessions:
- Real booking records.
- Booking IDs.
- Session status.
- Cancellation action.
- Refund information.
- Rating form.

Mentor Desk:
- Offer creation.
- Slot management.
- Booking list.
- Completion action.
- Mentor earning history.

Add:
- Loading states.
- Error messages.
- Empty states.
- Success notifications.
- Refresh/revalidation after mutations.

Do not show fake success when the database operation fails.

==================================================
15. PERSISTENCE AND RESET
==================================================

All application data must survive page refresh.

Use Supabase as the source of truth.

Create a safe Reset Demo Data operation.

It must restore:
- Original demo members.
- Initial offers.
- Initial time slots.
- Initial 10-credit balances.
- Initial transaction history.

Reset must be clearly confirmed because it affects shared demo data.

Prevent accidental reset.

==================================================
16. REQUIRED FILES
==================================================

Create or update:

supabase/
  migrations/
    001_initial_schema.sql
    002_constraints_indexes.sql
    003_wallet_functions.sql
    004_booking_functions.sql
    005_cancellation_functions.sql
    006_completion_review_functions.sql
    007_rls_policies.sql

  seed.sql

Also create:
- .env.example
- Supabase client configuration
- Server-side Supabase configuration
- Typed database models
- Backend service functions
- Validation schemas
- Error handling utilities
- README.md

Use NEXT_PUBLIC_SUPABASE_URL and NEXT_PUBLIC_SUPABASE_ANON_KEY for browser-safe configuration.

Keep privileged secrets server-only. Never use NEXT_PUBLIC_ for service-role keys.

==================================================
17. TEST ALL REQUIREMENTS
==================================================

Verify:

1. Every member starts with 10 credits.
2. 3-credit booking changes balance from 10 to 7.
3. Insufficient balance is rejected.
4. Own offer booking is rejected.
5. Past slot booking is rejected.
6. Occupied slot booking is rejected.
7. Fourth active booking is rejected.
8. Overlapping booking is rejected.
9. Unique booking ID is generated.
10. Every booking creates a ledger entry.
11. Early cancellation returns full refund.
12. Late cancellation returns 50% rounded down.
13. Cancelled slot becomes available again.
14. Completed booking cannot be cancelled.
15. Mentor cannot complete before start time.
16. Mentor can complete after start time.
17. Mentor receives credits after completion.
18. Cancelled booking cannot be completed.
19. Duplicate earning is prevented.
20. Learner can rate only once.
21. Offer average rating updates.
22. Wallet always matches ledger.
23. Data survives page refresh.
24. Member switching updates all pages.
25. Concurrent booking attempts cannot reserve the same slot twice.

Fix all discovered issues.

==================================================
18. FINAL DELIVERY
==================================================

Complete the implementation, not just the plan.

Deliver:
- Working Supabase database.
- Complete SQL migrations.
- Seed data.
- Secure backend operations.
- Connected frontend.
- Working wallet.
- Working booking engine.
- Working refund system.
- Working mentor earnings.
- Working reviews.
- README setup instructions.
- Environment variable documentation.
- Test results.
- Known limitations.

If Supabase credentials are unavailable:
- Do not pretend the database is connected.
- Create the implementation files.
- Clearly identify what still requires configuration.
- Never silently fall back to fake database data.

FINAL PRIORITY:

Correctness first.
Database integrity second.
Security third.
Frontend integration fourth.
Performance and maintainability fifth.

Preserve the existing visual design and make the entire SkillSwap application work using real, persistent database data.
export type BookingStatus = "Booked" | "Completed" | "Cancelled";
export type TransactionType = "Welcome" | "Booking" | "Refund" | "Earning";
export type AvailabilityStatus = "Available" | "Limited Slots" | "Fully Booked";
export interface MemberProfile {
  id: string;
  fullName: string;
  email: string;
  college: string;
  major: string;
  academicYear: string;
  bio: string;
  avatarInitials: string;
  avatarUrl?: string | null;
  skillsLearning: string[];
  isDemoMember: boolean;
  startingCredits: number;
  createdAt: string;
  updatedAt: string;
}
export interface TimeSlot {
  id: string;
  offerId: string;
  startAt: string;
  endAt: string;
  isBooked: boolean;
  createdAt: string;
  updatedAt: string;
}
export interface SkillOffer {
  id: string;
  mentorId: string;
  mentorName: string;
  title: string;
  description: string;
  category: SkillCategory;
  level: SkillLevel;
  durationMinutes: SessionDuration;
  creditCost: number;
  isFeatured: boolean;
  averageRating: number;
  reviewCount: number;
  createdAt: string;
  updatedAt: string;
}
export interface Booking {
  id: string;
  bookingCode: string;
  offerId: string;
  slotId: string;
  mentorId: string;
  learnerId: string;
  status: BookingStatus;
  creditCost: number;
  scheduledStartAt: string;
  scheduledEndAt: string;
  durationMinutes: SessionDuration;
  refundAmount?: number;
  cancelledAt?: string;
  completedAt?: string;
  createdAt: string;
  updatedAt: string;
}
export interface CreditTransaction {
  id: string;
  memberId: string;
  bookingId?: string;
  amount: number;
  type: TransactionType;
  description: string;
  idempotencyKey?: string;
  createdAt: string;
}
export interface Review {
  id: string;
  bookingId: string;
  offerId: string;
.env.example
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap
schema.sql
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/supabase
domain.ts
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/src/types
validation.ts
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/src/lib
ledger.ts
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/src/lib
engine.ts
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/src/lib
seed.ts
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/src/lib
client.ts
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/src/lib/supabase
repository.ts
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/src/lib
utils.ts
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/src/lib
format.ts
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/src/lib
server.ts
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/src/lib/supabase
globals.css
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/src/app
button.tsx
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/src/components/ui
badge.tsx
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/src/components/ui
input.tsx
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/src/components/ui
textarea.tsx
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/src/components/ui
label.tsx
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/src/components/ui
dialog.tsx
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/src/components/ui
select.tsx
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/src/components/ui
tabs.tsx
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/src/components/ui
dropdown-menu.tsx
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/src/components/ui
skeleton.tsx
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/src/components/ui
SkillSwapContext.tsx
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/src/context
StatusBadge.tsx
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/src/components/shared
EmptyState.tsx
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/src/components/shared
ConfirmDialog.tsx
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/src/components/shared
AppShell.tsx
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/src/components/layout
layout.tsx
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/src/app
route.ts
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/src/app/api/health
SkillOfferCard.tsx
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/src/components/skills
BookingModal.tsx
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/src/components/skills
SessionRow.tsx
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/src/components/sessions
OfferFormModal.tsx
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/src/components/mentor
page.tsx
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/src/app/marketplace
page.tsx
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/src/app/skills/[id]
page.tsx
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/src/app/wallet
page.tsx
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/src/app
page.tsx
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/src/app/sessions
page.tsx
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/src/app/mentor
ProfileView.tsx
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/src/components/profile
page.tsx
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/src/app/profile
page.tsx
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/src/app/profile/[id]
page.tsx
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/src/app/settings
engine.test.ts
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/src/lib/__tests__
tsconfig.test.json
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap
next.config.ts
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap
.gitignore
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap
package.json
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap
README.md
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap
eslint.config.mjs
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap
001_initial_schema.sql
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/supabase/migrations
002_constraints_indexes.sql
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/supabase/migrations
003_wallet_functions.sql
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/supabase/migrations
004_booking_functions.sql
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/supabase/migrations
005_cancellation_functions.sql
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/supabase/migrations
006_completion_review_functions.sql
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/supabase/migrations
007_rls_policies.sql
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/supabase/migrations
seed.sql
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/supabase
database.ts
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/src/types
errors.ts
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/src/lib/server
demo-members.ts
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/src/lib/server
rate-limit.ts
/Users/gulshankumar/.gemini/antigravity/scratch/skillswap/src/lib/server