# Mon Mon HTML Prototype Implementation Plan

## Goal Description
The goal is to build a responsive HTML prototype leveraging the mockups and code pieces present in the various `mon_mon_...` subdirectories. This prototype needs to include exact colors, images, fonts, and designs from both the `_prototype` (desktop) and `_mobile` folders. The end product will be a set of static HTML files (built with TailwindCSS via CDN) that can be easily hosted on Netlify as a demonstration for the client.

## Proposed Changes

We will create a new directory named `prototype_build/` at the root of the project to hold the deployable prototype. The files to be created include:

### `prototype_build/`
This folder will serve as the root for Netlify deployment.

#### [NEW] `prototype_build/index.html`
- **Source**: `mon_mon_homepage_prototype/code.html` & `mon_mon_homepage_mobile/code.html`
- **Changes**: Consolidate the desktop hero/services layout with mobile-specific CTA layouts and floating action buttons. Ensure the Tailwind configuration matches exactly and uses `md:` prefixes. Link the navigation accurately to other pages.

#### [NEW] `prototype_build/services.html`
- **Source**: `mon_mon_services_prototype/code.html` & `mon_mon_services_mobile/code.html`
- **Changes**: Provide the service listings, integrating mobile and desktop views appropriately for responsiveness.

#### [NEW] `prototype_build/booking.html` (Checkout)
- **Source**: `mon_mon_checkout_prototype/code.html` & `mon_mon_checkout_mobile/code.html`
- **Changes**: Build out the checkout / booking flow forms.

#### [NEW] `prototype_build/dashboard.html`
- **Source**: Consolidate `mon_mon_dashboard_prototype_1`, `mon_mon_dashboard_prototype_2`, and `mon_mon_dashboard_mobile`.
- **Changes**: Provide the main customer dashboard view showing order status or service requests. We can create tabs or multiple pages if the two desktop prototypes represent different states.

#### [NEW] `prototype_build/my_bookings.html`
- **Source**: `mon_mon_my_bookings_prototype/code.html` & `mon_mon_my_bookings_mobile/code.html`
- **Changes**: The user's order history page.

### `docs/`
As per the project rules, we will store all documentation here.

#### [NEW] `docs/implementation_plan.md`
- Store a permanent copy of this implementation plan.

#### [NEW] `docs/task.md`
- Store task list permanently.

#### [NEW] `docs/walkthrough.md`
- Will be created upon completion.

---

## Technical Details
- **Styling**: Tailwind CSS via CDN plugin (as seen in the mockups). The exact `tailwind.config` will be placed in the `<head>` of all pages to match the Figma colors.
- **Responsiveness**: Elements uniquely designed for mobile (e.g., floating buttons, bottom navs) will use `block md:hidden`. Desktop sidebars or navs will use `hidden md:flex`.
- **Interactivity**: Minimal Vanilla JavaScript to handle mobile menu toggles and basic mock tab switching if necessary for the dashboard.
- **Images**: Remote Google User Content image links provided in the prototypes will be retained.
