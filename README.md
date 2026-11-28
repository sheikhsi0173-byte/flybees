# Flybees Trip Enquiry

Build the first polished, responsive website for FlyBees Holidays, an Ahmedabad, Gujarat, India travel agency. This is the Phase 1 launch-ready frontend and enquiry platform, not a fake live booking engine.

BUSINESS DECISIONS:
- Hybrid model: customers can submit enquiries/request assistance now; design the architecture so direct online booking can be added later.
- Audience: individual travellers/families AND corporate clients.
- Flight search: enquiry-based only for now. Never show fabricated live fares, airline inventory, availability, booking confirmations or ticket numbers.
- AI assistant: full travel-planning assistant UX, but do not pretend it has a live LLM/API connection if no key/provider is configured. Build a polished guided assistant interface with safe, useful responses based on supplied business services and collect trip requirements into an enquiry.
- Budget: starter. Avoid paid integrations and unnecessary dependencies. No payment gateway, airline API, hotel API or paid AI API yet.

BRAND:
- Name: FlyBees Holidays.
- Tagline: "Your Journey, Our Priorities."
- Visual identity: navy blue, bright warm yellow, white, subtle sky-blue accents. Premium, trustworthy, modern international travel brand. Use a clean sans-serif typeface, strong spacing, rounded but restrained cards, excellent contrast. Avoid generic purple gradients and overly AI-looking design.
- Use a text-based FlyBees Holidays wordmark/logo treatment if no logo asset is supplied; leave it easy to replace with official logo later.
- Mobile-first and fully responsive. High quality desktop layout inspired by the usability of MakeMyTrip but do not copy its branding or exact design.

BUSINESS DETAILS (from the supplied FlyBees brochure):
- Based in Ahmedabad, India.
- Office: 403, Bagh-e-Mujtaba Complex, Makarba Road, Ahmedabad - 380055, Gujarat, India.
- Phone/WhatsApp: +91 74056 21821.
- Email: support@flybeesholidays.com.
- Website: www.flybeesholidays.com.
- About: FlyBees Holidays offers end-to-end travel solutions for individuals, families and businesses, including flight bookings, visa assistance, holiday packages and international travel services.
- Services to represent: domestic and international flight bookings; visa and immigration assistance (PR, work/study/settlement, visit/business/family/conference visas, tourist visas); domestic and international holiday packages; family vacations, honeymoon packages, group tours, customised itineraries; hotel bookings; cab services and airport transfers; cruise holidays; international cargo; travel insurance; passport services; OCI/PIO card services; Hajj & Umrah packages; corporate travel including business flights, corporate hotels, group/MICE travel, long/short-term travel planning and dedicated support.
- Do not claim visa approval guarantees, guaranteed lowest prices, specific airline partnerships, certifications, or other unprovided facts.

PAGES/ROUTES:
1. Home: premium hero with clear value proposition, booking/search panel, service category navigation, popular destination inspiration (clearly editorial, not live deals), holiday package categories, why FlyBees, corporate travel CTA, AI travel assistant CTA, contact/footer.
2. Flights: tabs One Way / Round Trip / Multi City; fields From, To, departure, return conditionally, travellers, cabin class; validation; submit creates a clear flight enquiry summary and opens WhatsApp with a prefilled message or shows a contact/enquiry success state. Use phone +91 74056 21821. No live fare results.
3. Holiday Packages: browse domestic/international and family/honeymoon/group/customised categories; destination cards with indicative "Request a quote" CTA, no invented prices.
4. Visa & Immigration: service overview and enquiry form; clearly say requirements and outcomes depend on destination/individual eligibility.
5. Hotels & Other Services: hotels, cabs, cruises, cargo, travel insurance, passport, OCI/PIO, Hajj & Umrah service cards with enquiry CTAs.
6. Corporate Travel: business flights, hotel bookings, MICE/group travel, long/short-term planning, corporate enquiry form.
7. AI Travel Assistant: conversational UI to gather origin, destination/interests, dates or flexibility, travellers, budget, travel style; produce a draft itinerary/next steps using transparent illustrative suggestions, clearly labelled as planning guidance not confirmed availability/prices. Offer "Send this plan to FlyBees" enquiry action. Do not expose or request passport/payment details.
8. Contact/About page or sections with provided business details.

FUNCTIONAL REQUIREMENTS:
- Working navigation and all CTAs.
- Reusable enquiry forms with client-side validation, clear success state, and WhatsApp handoff using URL-encoded prefilled text. Do not silently lose data.
- Flight search form works for one-way/round-trip/multi-city at least at UI and enquiry-summary level.
- AI assistant guided multi-turn interaction can be simulated locally with useful rule-based planning, and clearly identify it as an initial assistant experience until connected to an AI provider.
- Add accessible labels, keyboard-friendly controls, responsive menus, loading/empty/error states.
- Do not require sign-in for enquiries.
- Keep service and destination content easy to edit.
- Add basic SEO metadata, page titles, semantic headings and descriptive alt text.
- Do not add Supabase/database or authentication yet unless absolutely necessary. Use local frontend state and WhatsApp enquiry handoff to keep the first version lean.
- No broken placeholder links, no fake testimonials, no fabricated ratings/reviews, no fake bookings.

DESIGN DETAIL:
Create a sophisticated travel-platform homepage with a strong header (logo, Flights, Holidays, Visa, Hotels & Services, Corporate, AI Planner, Contact), a compact booking card with clear tabs, scenic destination photography, service icon grid, premium editorial destination cards, and strong footer. The first viewport should immediately communicate flight enquiries and trip planning. Make the site feel like a credible travel business based in Ahmedabad serving domestic and international travellers.

Before finishing, inspect the responsive layouts and ensure all interactions described above work. Build the actual app now, not just a plan.

This project was built with [Lovable](https://lovable.dev).

## Build with Lovable

Continue developing this project in the [Lovable editor](https://lovable.dev/projects/b014217c-2066-4397-b250-302e47270640).

- **Ship faster**: describe what you want to build and Lovable handles the code.
- **Stay in sync**: every change made in Lovable is committed straight to this repository.
- **Full ownership**: this code is yours. Push to `main` on GitHub and your changes sync back into Lovable, ready for your next prompt.

## Development

Prefer working locally? You need Node.js and npm — [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating).

```sh
git clone <this-repository-url>
cd <repository-name>
npm i
npm run dev
```
