# October Orakel Design Guidelines

## Design Approach
**Reference-Based Approach**: Drawing inspiration from mystical/spiritual apps and atmospheric web experiences to create an immersive, contemplative interface that evokes mystery and wonder.

## Core Design Elements

### Color Palette
**Dark Mode Primary** (mystical atmosphere):
- Background: Deep midnight blue-black (240 15% 8%)
- Text Primary: Soft moonlight white (240 5% 92%)
- Text Secondary: Ethereal silver (240 10% 75%)
- Accent: Mystical purple (270 40% 65%)
- Card Background: Translucent dark overlay (240 20% 12% with opacity)

**Light Mode** (dawn mystique):
- Background: Soft twilight gray (240 8% 15%)
- Text Primary: Deep charcoal (240 10% 20%)
- Card Background: Semi-transparent white (0 0% 100% with 85% opacity)

### Typography
- **Primary Font**: Google Fonts "Crimson Text" - elegant serif for mystical poetry
- **Accent Font**: "Inter" - clean sans-serif for UI elements
- **Message Text**: Large (text-2xl), medium weight, generous line height (1.8)
- **App Title**: Flowing script-like treatment with increased letter spacing

### Layout System
**Tailwind Spacing**: Consistent use of 4, 6, 8, and 12 units
- Padding: p-4, p-6, p-8
- Margins: m-4, m-6, m-8  
- Gaps: gap-4, gap-6, gap-8
- Heights: h-12, h-16, h-24

### Component Library
**Core Components**:
- Mystical message card with glass morphism effect
- Floating "Neue Botschaft" (New Message) button with subtle glow
- Minimalist header with app title
- Fade-in animation container for smooth transitions

**Navigation**: Single-page app with floating refresh action
**Forms**: Not applicable
**Data Displays**: Centered message card with ethereal styling
**Overlays**: Subtle loading states with mystical shimmer

## Visual Treatments

### Mystical Background
- Large hero background image covering full viewport
- Atmospheric scene: misty forest, starry night sky, or ancient stone circle
- Dark overlay (40-60% opacity) to ensure text readability
- Subtle parallax or gentle movement on scroll

### Gradients
- Soft radial gradients around message cards (purple to transparent)
- Subtle background gradients enhancing the mystical atmosphere
- Button hover states with gentle color shifts

### Glass Morphism Effects
- Message cards with frosted glass appearance
- Backdrop blur and subtle border highlighting
- Semi-transparent backgrounds maintaining mystical depth

## Animations
**Minimal and Purposeful**:
- Gentle fade-in for messages (1.5s duration)
- Soft scale animation on button interactions
- Subtle floating animation for the refresh button
- Loading shimmer for message transitions

## Images
**Large Hero Background**: Full-viewport mystical landscape image
- Placement: Fixed background covering entire screen
- Style: Dark, atmospheric (forest at twilight, starry sky, ancient ruins)
- Treatment: Darkened overlay for text readability
- Alternative: Deep gradient background if image unavailable

**No additional images required** - the single hero background creates the complete mystical atmosphere.

## Mobile Responsiveness
- Single-column layout with generous padding
- Touch-friendly button sizing (minimum 44px)
- Optimized typography scaling for mobile screens
- Maintained mystical atmosphere across all devices

## Key Interactions
- Tap/click to reveal new mystical message
- Smooth fade transitions between messages
- Subtle feedback on button interactions
- Contemplative pacing - no rushed animations

This design creates an immersive, mystical experience that encourages contemplation while maintaining clean, accessible functionality across all devices.