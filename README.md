QuickMart — 10-Minute Delivery Storefront
​A fast, mobile-responsive, single-file grocery and daily essentials storefront inspired by Blinkit and Swiggy Instamart. Built with HTML, Tailwind CSS, and vanilla JavaScript.
​Features
​Instant Search & Category Filtering: Search products by name/category and filter using horizontal scrollable category chips.
​Product Grid: Clean product cards featuring discount badges, MRP strikethrough pricing, delivery time tags, and dynamic ADD / - qty + steppers.
​Persistent Cart Drawer: Slide-over cart that saves items in localStorage, calculates free delivery above ₹199 + ₹4 handling fee, and includes a sticky mobile cart bar.
​Checkout Flow: Collects customer name, phone number, delivery address, and payment method (Cash on Delivery / UPI on Delivery) with instant order ID confirmation.
​Admin-Ready Data Structure: All categories and products are stored in clean arrays at the top of the <script> tag for easy backend/API integration later.
​Quick Start (Local)
​1. Download index.html and README.md.
​2. Double-click index.html to open it in any web browser—no build tools or servers required.
​Hosting & Deployment
​Option 1: GitHub Pages
​1. Upload index.html to the root of your GitHub repository.
​2. Go to Settings > Pages.
​3. Under Build and deployment, select the main branch and / (root) folder, then click Save.
​Option 2: Cloudflare Pages
​1. Push index.html to your GitHub repository.
​2. In the Cloudflare Dashboard, go to Workers & Pages > Create application > Pages > Connect to Git.
​3. Select your repository, leave the Build command blank, and click Save and Deploy.
​Roadmap
​[ ] Connect an Admin Panel for adding/editing products and managing stock.
​[ ] Integrate a cloud backend (e.g., Firebase Firestore or Supabase) for live orders across all devices.
​[ ] Add real product image URLs and customer order history.
​License
​Free to use and customize for your store.
