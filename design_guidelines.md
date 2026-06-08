# Visual Search App Design Guidelines

## Design Approach
**Hybrid System + Reference**: Apple HIG foundation for content-focused clarity, combined with Pinterest/Instagram-inspired visual discovery patterns. This creates a professional productivity tool with engaging visual browsing capabilities optimized for mobile-first business use.

## Core Design Principles
1. **Immediate Action**: Camera/upload functionality front and center
2. **Visual Clarity**: Product images are the star - clean backgrounds, generous whitespace
3. **Business-Ready**: Professional polish that builds trust with small business users
4. **Mobile-First**: Optimized for on-the-go product discovery

---

## Typography
**Font Stack**: Inter (via Google Fonts CDN)
- **Headings**: 600-700 weight, sizes: text-2xl to text-4xl for major sections
- **Body Text**: 400-500 weight, text-base for descriptions, text-sm for metadata
- **Labels**: 500 weight, text-xs to text-sm for UI labels and categories
- **Line Heights**: leading-tight for headings, leading-relaxed for body text

---

## Layout System
**Spacing Primitives**: Tailwind units of 2, 4, 6, and 8
- **Micro spacing**: p-2, gap-2 for tight groupings
- **Component spacing**: p-4, m-4 for cards and buttons
- **Section spacing**: py-6 to py-8 for vertical rhythm
- **Container padding**: px-4 on mobile, px-6 on desktop

**Responsive Breakpoints**:
- Mobile-first base design (< 768px)
- md: (768px+) for tablets
- lg: (1024px+) for desktop

---

## Component Library

### Navigation
**Mobile Bottom Tab Bar** (Primary Navigation)
- Fixed bottom position with 4 tabs: Search, History, Catalog, Profile
- Icon + label combination, active state with accent indicator
- Height: h-16 with safe-area padding

**Top Header Bar**
- Logo/brand on left, sync status indicator on right
- Sticky positioning (sticky top-0)
- Minimal height: h-14 to maximize content area

### Camera/Upload Interface
**Floating Action Button (FAB)**
- Large circular button (w-16 h-16) with camera icon
- Fixed positioning: bottom-24 right-4 (above tab bar)
- Prominent visual treatment as primary CTA
- Opens modal with dual options: "Take Photo" and "Upload Image"

**Upload Modal**
- Full-screen overlay with semi-transparent backdrop
- Two large touch targets for camera vs. file upload
- Preview area showing selected/captured image before search
- Clear action buttons: "Search This Image" and "Cancel"

### Product Grid
**Masonry-Style Grid Layout**
- 2 columns on mobile (grid-cols-2), 3-4 on tablet/desktop (md:grid-cols-3 lg:grid-cols-4)
- Variable height cards based on image aspect ratio
- Minimal gap: gap-2 for visual density
- Each card: image with subtle shadow, product name overlay on hover/tap

**Product Card Structure**
- Full-bleed product image with 4:3 or 1:1 aspect ratio
- Gradient overlay at bottom for text legibility
- Product name in text-sm, 500 weight
- Price badge in top-right corner (if applicable)
- Quick view icon button on tap/hover

### Search History
**Timeline List Design**
- Chronological list with date dividers
- Each history item: thumbnail of searched image (96x96px) + results count + timestamp
- Swipe-to-delete gesture on mobile
- Tap to view full search results again

### Detailed Product View
**Full-Screen Modal**
- Large hero image carousel at top (60% viewport height)
- Scroll area below with: product title, description, specifications
- Sticky bottom bar with action buttons: "Save to Catalog" and "Share"
- Swipe-down gesture to dismiss on mobile

### Search Results Page
**Mixed Layout**
- Hero section showing the searched image (h-48 to h-64)
- "Found X similar products" count banner
- Product grid below (same masonry layout as catalog)
- Empty state: friendly illustration + "Try another image" CTA if no results

### Sync Indicator
**Status Badge**
- Small component in top-right header
- States: "Synced", "Syncing...", "Offline"
- Icon + text on desktop, icon-only on mobile
- Subtle pulse animation during sync

---

## Images

### Hero Image
**Search Page Hero** (when no search is active):
- Full-width, h-72 image showing diverse products in a professional setting
- Overlay with centered headline: "Find Any Product with a Photo"
- CTA buttons with backdrop-blur background for legibility
- Image description: Professional photograph of various business inventory items (electronics, tools, office supplies) arranged attractively on a clean surface with soft lighting

### Empty States
**No Search History**:
- Centered illustration (max-w-xs) showing a camera or search icon
- Description: Simple line art illustration of a smartphone camera scanning a product

**No Results Found**:
- Illustration (max-w-sm) showing a magnifying glass with a question mark
- Description: Friendly illustration of a magnifying glass searching through floating product silhouettes

### Product Placeholders
- When images load: skeleton loading state with subtle shimmer animation
- Image description for catalog: Mix of products relevant to small businesses - office supplies, inventory items, equipment, merchandise

---

## Animations
**Minimal, Purposeful Motion**:
- Page transitions: Simple fade (200ms) between views
- Button presses: Scale transform (scale-95) on active state, 150ms
- Modal entry: Slide-up from bottom (300ms ease-out) on mobile
- Loading states: Gentle skeleton shimmer for image loading
- NO scroll-triggered animations
- NO parallax effects
- NO elaborate hover animations

---

## Accessibility
- Minimum touch target: 44x44px for all interactive elements
- Color contrast: WCAG AA compliance for all text
- Focus indicators: 2px outline offset for keyboard navigation
- Alternative text for all product images and search results
- Screen reader labels for icon-only buttons
- Semantic HTML throughout

---

## Key Screens

1. **Search Home**: Hero image, prominent FAB, recently searched items preview
2. **Upload Flow**: Full-screen modal with camera preview, capture button, confirm/retry options
3. **Results Grid**: Searched image header + masonry product grid + filtering options
4. **Search History**: Timeline list with thumbnails, dates, and result counts
5. **Product Detail**: Image carousel, product info, save/share actions
6. **Catalog View**: Saved products in organized grid with search/filter bar

This design balances professional utility with engaging visual discovery, ensuring small business owners can quickly find products while maintaining a polished, trustworthy interface across all devices.