# Marco Polo - Design Brief for Comps

## Design Principles
- **Playful but not childish** - Appeals to 24-52 year olds
- **Low friction** - Every action should be effortless
- **Privacy-forward** - Never creepy, always transparent
- **Anti-gamification** - No streaks, scores, or performance pressure
- **Honest feedback** - Clear states (waiting, expired, no one nearby)

## Visual Direction
- **Style:** Flat, minimal design
- **Illustrations:** Vector-based (geometric, clean)
- **Animation:** Intentional motion for feedback about actions or state changes
- **Accessibility:** Readable but not ADA compliant

---

## Screen Inventory & Specifications

### 1. ONBOARDING FLOW

#### 1.1 Welcome Screen
**Purpose:** First impression, explain value prop

**Elements:**
- App logo/name
- Hero illustration (Marco Polo game visual metaphor - vector style)
- Headline: "Turn 'we should hang out' into actually hanging out"
- Subheadline: "Send a Marco. Get a Polo. Meet up in real life."
- Primary CTA: "Get Started" button
- Legal: "By continuing you agree to Terms & Privacy"

**Design Notes:**
- Full screen, no navigation
- Illustration should be warm, human, relatable (not tech-y)
- Vector illustration with 2-3 color palette
- CTA button should be impossible to miss

**Animation:**
- Subtle fade-in on load
- Button scale on tap (0.95x)

---

#### 1.2 Phone Verification
**Purpose:** Account creation

**Elements:**
- Progress indicator (Step 1 of 4)
- Headline: "What's your number?"
- Phone number input field (formatted as user types)
- Country code dropdown (default: US +1)
- Primary CTA: "Send Code"
- Back button

**Next Screen:**
- 6-digit code entry (auto-advances when 6 digits entered)
- "Didn't get it? Resend code" link
- Timer: "Resend available in 0:59"

**Design Notes:**
- Large, friendly input field
- Real-time formatting (XXX) XXX-XXXX
- Error state: Red outline + message below field
- Minimal, clean number pad integration

**Animation:**
- Input field focus: Subtle scale up
- Error state: Shake animation
- Code auto-advance: Smooth transition between digits

---

#### 1.3 Username Creation
**Purpose:** Create unique identifier

**Elements:**
- Progress indicator (Step 2 of 4)
- Headline: "Pick a username"
- Subheadline: "This is how friends will find you"
- Username input field
- Character limit indicator (20 chars max)
- Availability indicator (checkmark or X)
- Suggestions if username taken
- Primary CTA: "Continue"
- Back button

**States:**
- Default: Empty field
- Typing: Real-time availability check
- Available: Green checkmark + "Nice! That's available"
- Taken: Red X + "Already taken. Try:" [suggestions]
- Invalid: Red X + "Letters and numbers only"

**Design Notes:**
- Input field is the hero of this screen
- Availability check feels instant (< 0.5s)
- Suggestions appear as tappable chips below input
- Clean, minimal feedback indicators

**Animation:**
- Checkmark: Scale in with bounce
- X icon: Shake on appearance
- Suggestions: Fade in from bottom

---

#### 1.4 Profile Photo (Optional)
**Purpose:** Add visual identity

**Elements:**
- Progress indicator (Step 3 of 4)
- Headline: "Add a photo"
- Subheadline: "Helps friends recognize you"
- Large circular photo placeholder
- "Choose Photo" button (opens camera/gallery)
- "Skip for now" text link
- Primary CTA: "Continue" (only if photo added)

**Design Notes:**
- Photo preview is large (fills ~40% of screen)
- Skip option should be visible but not prominent
- After photo added, show crop/adjust interface
- Placeholder shows simple avatar icon (vector)

**Animation:**
- Photo upload: Fade in with scale
- Crop interface: Slide up from bottom

---

#### 1.5 Permissions
**Purpose:** Request location and notifications

**Elements:**
- Progress indicator (Step 4 of 4)
- Headline: "Two quick permissions"
- Two permission cards:
  - **Location** (required)
    - Icon: Location pin (vector)
    - Title: "Share your location"
    - Description: "Only when you're using the app"
    - Toggle/button to enable
  - **Notifications** (encouraged)
    - Icon: Bell (vector)
    - Title: "Get notified"
    - Description: "When someone wants to hang out"
    - Toggle/button to enable
- Primary CTA: "Let's Go!" (enabled after location granted)

**Design Notes:**
- Cards should feel safe, not invasive
- Use system permission dialogs (don't fake them)
- If location denied, show blocker message
- Cards have subtle borders, clean layout
- Icons are simple vector shapes

**Animation:**
- Permission granted: Checkmark scale in
- Permission denied: Card shake
- CTA enable: Fade in from disabled state

---

#### 1.6 Tutorial (Optional)
**Purpose:** Explain Marco/Polo mechanic

**Elements:**
- Swipeable cards (3-4 screens)
- Progress dots at bottom
- Each card has:
  - Vector illustration
  - Headline
  - 1-2 sentences explanation
- "Skip" button in top right
- Final card has "Get Started" CTA

**Card Content:**
1. **Send a Marco**
   - "You're free and want company? Send a Marco to friends nearby."
2. **Wait for Polos**
   - "They'll see your Marco and respond if they're available."
3. **Chat & Meet Up**
   - "Coordinate where to meet and actually hang out."

**Design Notes:**
- Swipe gestures feel natural
- Vector illustrations should match welcome screen style
- Can skip at any time (saves tutorial state)
- Progress dots show current position

**Animation:**
- Swipe: Smooth horizontal transition
- Dots: Scale active dot, fade others
- Skip: Fade out entire tutorial

---

### 2. HOME SCREEN (Empty State)

**Purpose:** First screen after onboarding, no contacts yet

**Elements:**
- Top: App wordmark/logo (small, minimal)
- Vector illustration: Empty/lonely visual (geometric shapes)
- Headline: "You need friends to Marco"
- Subheadline: "Add people you'd actually want to hang out with"
- Primary CTA: "Add Contacts" button
- Secondary CTA: "Invite Friends" button
- Bottom nav (placeholder tabs visible but inactive)

**Design Notes:**
- Friendly, encouraging tone (not sad/desperate)
- Vector illustration should be lighthearted, simple shapes
- CTAs are stacked vertically, different visual weight
- Lots of white space, minimal design

**Animation:**
- On first load: Illustration fades in
- Empty state pulses gently (1 cycle, then stops)

---

### 3. HOME SCREEN (Active State)

**Purpose:** Central hub when user has connections

**Layout:**
- **Top Bar:**
  - App wordmark (left, minimal)
  - Profile icon (right, circular)
  
- **Hero Section:**
  - Giant "Marco" button (center, hard to miss)
  - Subtext: "Who's around?" or "Send a Marco"
  
- **Active Marcos Section** (if any):
  - Headline: "Waiting for Polos" or "Active Sessions"
  - List of cards (each Marco/active session)
  - Each card shows:
    - Recipient(s) avatar(s)
    - Intention icon + label (Coffee ☕)
    - Status ("2 people Polo'd" or "Expires in 45 min")
    - Tap to expand
    
- **Bottom Nav:**
  - Home (Marco icon, selected)
  - Connections (People icon)
  - Activity (Clock icon - history)
  - Settings (Gear icon)

**States:**
- No active Marcos: Just giant Marco button
- Waiting for Polos: Marco button + "Active Marcos" section
- Active sessions: Marco button + "Active Sessions" section
- Both: Sections stacked

**Design Notes:**
- Marco button should be the most prominent element (large, round)
- Use color to differentiate states (waiting vs active vs expired)
- Cards should be scannable (quick visual understanding)
- Bottom nav icons are simple vector shapes
- Minimal shadows, flat cards with subtle borders

**Animation:**
- Marco button: Gentle pulse on idle (breathing effect)
- New Polo arrives: Card slides in from right
- Card tap: Scale down slightly, then navigate
- Pull to refresh: Standard spinner

---

### 4. SEND MARCO FLOW

#### 4.1 Choose Recipients
**Purpose:** Select who to Marco

**Elements:**
- Header: "Send Marco To..."
- Close/Back button (top left)

**Option A: By Tier**
- Three large cards (stacked vertically):
  - **Tier 1: Inner Circle**
    - Gold accent color
    - "3 people nearby"
    - Shows 3-4 avatars in a row (overlap slightly)
  - **Tier 2: Good Friends**  
    - Blue accent color
    - "5 people nearby"
    - Avatar row
  - **Tier 3: Acquaintances**
    - Gray accent color
    - "12 people nearby"
    - Avatar row
- "Everyone" option at bottom (minimal card)
- "Select Specific People" text link

**Option B: Specific People** (after tapping link)
- Search bar at top (minimal, flat)
- List of all connections
  - Avatar + name
  - Distance indicator ("0.8 mi")
  - Grayed out if out of range (opacity 0.3)
- Multi-select checkboxes (simple circles)
- Bottom bar: "X selected" + "Next" button

**Design Notes:**
- Tier cards use tier color as left border accent (not fill)
- Out-of-range contacts clearly disabled
- Selection feels immediate (no lag)
- Cards have subtle hover/tap state
- Avatar overlaps create depth without shadows

**Animation:**
- Card selection: Border thickens, slight scale
- Checkbox: Checkmark draws in (SVG path animation)
- Bottom bar slides up when selection made

---

#### 4.2 Set Intention
**Purpose:** What do you want to do?

**Elements:**
- Header: "What are you thinking?"
- Grid of intention options (2 columns):
  - Coffee ☕
  - Lunch 🍽️
  - Drink 🍺
  - Walk 🚶
  - Workout 💪
  - Just Hang 🎮
  - Custom ✏️ (opens text input)
- Each option is a tappable card
- Selected state: Highlighted border + slight scale
- Primary CTA: "Next" button (bottom, sticky)

**Custom Intention:**
- Modal/overlay appears (blur background)
- Text input field (30 char max)
- Character counter
- "Done" button

**Design Notes:**
- Icons should be clear, simple vector shapes
- Selected state is obvious (border + scale, no fill change)
- Grid is scannable at a glance
- Cards have equal size, consistent spacing
- Modal has subtle backdrop blur

**Animation:**
- Card tap: Scale to 0.95, then highlight
- Modal: Fade in backdrop, slide up content
- Character counter: Pulse red when at limit

---

#### 4.3 Set Radius (Optional)
**Purpose:** Adjust how far to search

**Elements:**
- Header: "How far should we look?"
- Map view (centered on user, flat minimal style):
  - User location (solid dot)
  - Radius circle (stroke only, no fill)
  - Contact dots within range (small circles)
- Radius slider (bottom):
  - 0.5 mi → 10 mi
  - Current value shown large above slider
  - "X contacts within Y miles" live count below
- Default button: "Use default (5 mi)" (text link)
- Primary CTA: "Next"

**Design Notes:**
- Map is flat, minimal (think Apple Maps minimal style)
- Radius circle should be semi-transparent stroke
- Contact dots don't show names (just presence)
- Slider is custom designed (not system default)
- Live count updates as slider moves

**Animation:**
- Slider drag: Radius circle animates smoothly
- Contact count: Number flips/fades when changed
- Dots appear/disappear as radius changes (fade in/out)

---

#### 4.4 Review & Send
**Purpose:** Confirm before sending

**Elements:**
- Header: "Ready to send?"
- Summary card (single card, not sections):
  - "Marco to **12 people**"
  - "Within **3 miles**"
  - "For **Coffee ☕**"
- Avatar row (shows first 5-6 recipients, overlap)
- "Edit" links for each line (minimal, small)
- Giant "Send Marco" button (primary, large)
- "Cancel" text link

**Design Notes:**
- Summary should be scannable, centered
- Send button is the hero (large, can't miss)
- Edit links are subtle (don't compete with Send)
- Avatar row creates visual interest
- Single card with all info (not multiple cards)

**Animation:**
- Summary loads: Fade in from bottom
- Send button tap: Scale down, then haptic + transition
- Success state: Checkmark animation before transition

---

### 5. WAITING FOR POLOS SCREEN

**Purpose:** Show Marco status and incoming responses

**Elements:**
- Header: "Marco Sent!"
- Timer (large, prominent, centered): "Expires in 1h 42m"
- Subheadline: "Waiting for Polos..."
- Recipient list (scrollable):
  - Each person shows:
    - Avatar + name
    - Status badge: "Delivered" / "Seen" / "Polo'd"
    - If Polo'd: Their response ("Hell yeah!" / "Give me 30 min")
    - If Yes: "Start Chat" button appears
- Pull to refresh
- Bottom: "Send Another Marco" button (secondary)

**States:**
- Initial: All show "Delivered"
- Someone opened it: "Seen" (blue dot or indicator)
- Someone responded: "Polo'd" + response (green indicator)
- Someone said yes: "Start Chat" button (primary)
- Expired: Timer shows "Expired" + "No Polos" message

**Real-time Updates:**
- When someone Polos: Card animates in
- Push notification banner at top (in-app)
- Haptic feedback

**Design Notes:**
- Timer is clear but not anxiety-inducing (soft color)
- Status badges use color coding (subtle)
- "Yes" responses are visually distinct from "No" (green vs gray)
- Multiple "Start Chat" buttons if multiple Polos
- Cards have consistent spacing, minimal borders

**Animation:**
- Timer: Counts down smoothly (no jumpy updates)
- New Polo: Card slides in from right + scale
- Status change: Badge fades in, gentle pulse
- Pull to refresh: Standard spinner

---

### 6. RECEIVE MARCO SCREEN

**Purpose:** Show incoming Marco and respond options

**Elements:**
- Header: "[Name] Marco'd you!"
- Marco card (large, prominent):
  - Sender avatar + name
  - Intention: "Coffee ☕" (icon + label)
  - Distance: "~0.8 miles away"
  - Timer: "Expires in 1h 12m"
  - Map preview (sender's approx location, subtle blur/dot)
- Response section (expandable accordion):
  - **Polo Yes** (expandable)
    - "Hell yeah!"
    - "Give me 15 min"
    - "Give me 30 min"
    - "Give me 45 min"
    - "Custom" (text input)
  - **Polo No** (expandable)
    - "Can't right now"
    - "In the middle of something"
    - "Next time!"
    - "Custom"
  - **Polo Later** (expandable)
    - "Marco me in 1 hour"
    - "Marco me in 2 hours"
    - "Marco me in 3 hours"

**Design Notes:**
- Responses are categorized (Yes/No/Later)
- Tapping category expands options (accordion)
- Selected response highlights (border + scale)
- Map preview doesn't show exact location (just general area)
- Once responded, screen changes to confirmation
- Categories use color coding (Yes=green, No=gray, Later=blue)

**Animation:**
- Accordion expand: Smooth height transition
- Response selection: Scale + highlight
- Confirmation: Checkmark animation + fade transition

---

### 7. ACTIVE SESSION / CHAT SCREEN

**Purpose:** Coordinate meetup after Polo

**Layout:**
- **Top Bar:**
  - Back button
  - Recipient name + avatar (small, circular)
  - "End Session" button (text or icon, subtle)
  
- **Map Section** (collapsible):
  - Shows both users' locations (~1000ft accuracy)
  - Distance between: "0.4 miles apart"
  - Midpoint marker (different color)
  - Suggested meetup spots (3 pins, minimal)
  - Tap to expand full-screen map
  - Collapse/expand toggle (chevron icon)
  
- **Chat Section:**
  - Message thread (scrollable)
  - Messages appear left (them) and right (you)
  - Timestamp on first message of each group
  - No read receipts
  - No typing indicators
  - Clean, minimal bubbles
  
- **Input Bar** (bottom, sticky):
  - Text input field (minimal, flat)
  - Send button (icon only, appears when text entered)
  - Character counter (280 max, only shows at 250+)
  
- **Check-In Button** (appears when close):
  - Sticky button above input
  - "Check In" (only when within 0.5 mi of each other)
  - Primary color, prominent

**States:**
- Map expanded: Full-screen map with minimize button
- Map collapsed: Small preview at top (100-150px height)
- Check-in enabled: Button is active (primary color)
- Check-in disabled: Grayed out + tooltip "Get closer to check in"

**Design Notes:**
- Chat feels lightweight (not like iMessage)
- Message bubbles are minimal (subtle border, no heavy shadows)
- Map is helpful but not intrusive
- Suggested spots are tappable (opens directions)
- No pressure design (no read receipts, no typing)
- Flat, clean design throughout

**Animation:**
- Map expand/collapse: Smooth height transition
- New message: Fade in from bottom
- Send button: Appears with fade when text entered
- Check-in button: Slides up when enabled

---

### 8. CONNECTIONS TAB

**Purpose:** Manage contacts and tiers

**Elements:**
- Header: "Connections"
- Search bar (minimal, flat)
- Filter tabs: All / Tier 1 / Tier 2 / Tier 3
- Connection count: "42 connections" (small, subtle)
- List view:
  - Avatar + name
  - Tier badge (color-coded dot or small pill)
  - Last meetup date ("2 weeks ago" or "Never met")
  - Distance indicator (if in range - small green dot)
  - Tap to view profile
- FAB (Floating Action Button): "+" to add connection

**Tier Badges:**
- Tier 1: Gold dot or small pill
- Tier 2: Blue dot or small pill
- Tier 3: Gray dot or small pill

**Empty State:**
- No connections: Vector illustration + "Add friends to get started"

**Design Notes:**
- List is scannable (avatars help)
- Tier badges are subtle but clear (small, not dominant)
- In-range indicator is helpful (small green dot next to name)
- Search filters in real-time
- FAB is circular, fixed position bottom right
- Minimal dividers between list items

**Animation:**
- Search: Results fade in as typing
- Tab switch: Smooth cross-fade
- FAB tap: Scale down, then navigate
- List item tap: Subtle highlight

---

### 9. CONTACT PROFILE SCREEN

**Purpose:** View individual connection details

**Elements:**
- Header: Back button + "..." menu (block/remove)
- Profile section:
  - Large avatar (centered)
  - Display name + @username (centered)
  - Tier badge (subtle, below name)
  - "Connected since March 2025" (small text)
- Stats section:
  - "You've met up **3 times**" (if applicable)
- Meetup history (scrollable):
  - Each meetup shows:
    - Date (relative: "2 weeks ago")
    - Location name
    - Intention icon
- Actions (buttons, stacked):
  - "Send Marco" (primary, large)
  - "Change Tier" (secondary, outlined)
- Bottom: "Remove Connection" / "Block User" (danger zone, text links)

**States:**
- In range: "Send Marco" button active
- Out of range: Button disabled + "Not nearby" text
- Rate limited: Button disabled + "You've reached your daily limit"
- No meetup history: "Haven't met up yet" (subtle message)

**Design Notes:**
- Profile feels personal but not creepy
- Meetup history is a nice touch (builds relationship)
- Tier change is non-destructive (easy to do)
- Danger actions are separated at bottom
- Clean, minimal layout with good spacing

**Animation:**
- Profile load: Fade in from bottom
- Tier change: Modal slides up
- Action button states: Fade between enabled/disabled

---

### 10. ACTIVITY / HISTORY TAB

**Purpose:** See past meetups and Marco activity

**Elements:**
- Header: "Activity"
- Filter tabs: All / Meetups / Sent / Received
- Timeline view (reverse chronological):
  - Each entry shows:
    - Date (grouped by day/week)
    - Type indicator (icon: checkmark for meetup, arrow for sent/received)
    - Person/people involved (avatars)
    - Details (location, intention)
- Empty state: Vector illustration + "No activity yet. Send a Marco!"

**Design Notes:**
- Timeline feels like a journal (positive, celebratory)
- No failed attempts shown (no "Marco expired, no Polos")
- Celebrates successful meetups
- Clean list design with minimal dividers
- Icons use consistent visual language

**Animation:**
- Tab switch: Cross-fade
- Scroll: Standard smooth scroll
- Empty state: Gentle fade in

---

### 11. SETTINGS SCREEN

**Purpose:** Account and app preferences

**Elements:**
- Header: "Settings"
- Profile section (top):
  - Avatar + name (centered or left-aligned)
  - "Edit Profile" button (subtle)
- Sections (grouped):
  - **Notifications**
    - Tier 1 notifications (toggle)
    - Tier 2 notifications (toggle)
    - Tier 3 notifications (toggle)
    - Quiet hours (time picker)
  - **Privacy**
    - Location sharing status (indicator)
    - "Pause all location sharing" toggle
    - Blocked users (count + list)
  - **Account**
    - Phone number (view only, grayed)
    - Change username (action)
    - Delete account (danger)
    - Log out (secondary)
  - **About**
    - Terms of Service (link)
    - Privacy Policy (link)
    - Version number (gray text)

**Design Notes:**
- Grouped into logical sections (headers for each)
- Toggles are clear (on/off state obvious, minimal design)
- Destructive actions (delete, block) are separated
- Clean list design, consistent spacing
- Section headers are subtle but clear

**Animation:**
- Toggle switch: Smooth slide animation
- Edit profile: Modal slides up
- Delete account: Confirmation modal fades in

---

## Component Specs for Designer

### Buttons
- **Primary:** Large, filled, rounded corners (8-12px radius)
- **Secondary:** Outlined (2px border) or ghost
- **Danger:** Red/warning color, outlined or text
- **Disabled:** Grayed out (opacity 0.4), no interaction

**Size Scale:**
- Large (primary CTAs): 48-56px height
- Medium (secondary actions): 40-44px height
- Small (tertiary/text links): 32-36px height

### Cards
- **Marco Card:** Rounded corners (12px), subtle border (1px), no shadow
- **Connection Card:** List item style, minimal (no border in list)
- **Tier Card:** Larger, color-coded left border (4px accent), rounded corners

**Spacing:**
- Card padding: 16-20px
- Card margin: 12-16px between cards
- Border radius: 12px standard

### Typography Hierarchy
- **H1:** Screen titles (24-28pt, medium weight)
- **H2:** Section headers (18-20pt, medium weight)
- **Body:** Main text (14-16pt, regular weight)
- **Caption:** Timestamps, hints (12pt, regular weight)

**Font Recommendation:**
- System fonts (SF Pro for iOS, Roboto for Android)
- OR single clean sans-serif: Inter, DM Sans, or similar

### Color Coding
- **Tier 1:** Gold/Amber (#FFB800)
- **Tier 2:** Blue (#4A90E2)
- **Tier 3:** Gray (#9B9B9B)
- **Success:** Green (#4CAF50)
- **Warning:** Orange (#FF9800)
- **Error:** Red (#F44336)
- **Neutral:** Gray scale (#000, #333, #666, #999, #CCC, #F5F5F5)

### Icons
- Use simple, consistent vector icon set
- Stroke width: 2px consistent
- Size: 24x24px standard, 20x20px small
- Style: Minimal, geometric (Feather Icons, Heroicons, or similar)

### Spacing System
- Base unit: 4px
- Common values: 8px, 12px, 16px, 20px, 24px, 32px, 48px
- Consistent grid system throughout

### Elevation/Depth
- Minimal shadows (avoid heavy drop shadows)
- Borders preferred over shadows
- Subtle hover states (opacity or border changes, not shadows)

---

## Animation Specifications

### Timing
- Fast: 150-200ms (micro-interactions, toggles)
- Medium: 250-350ms (transitions, modals)
- Slow: 400-500ms (page transitions, complex animations)

### Easing
- Standard: ease-out or cubic-bezier(0.4, 0.0, 0.2, 1)
- Bounce (sparingly): cubic-bezier(0.68, -0.55, 0.265, 1.55)

### Common Animations
- **Button tap:** Scale to 0.95, duration 150ms
- **Modal appear:** Fade backdrop (300ms) + slide up content (350ms)
- **List item tap:** Highlight with opacity change (200ms)
- **Toggle switch:** Slide animation (250ms)
- **Checkbox:** Checkmark draw (300ms, SVG path animation)
- **Pull to refresh:** Standard spinner
- **Loading states:** Subtle skeleton screens or spinners

### Feedback Animations
- **Success:** Checkmark scale in with slight bounce (400ms)
- **Error:** Shake animation (300ms, 2-3 small oscillations)
- **Loading:** Spinner or pulsing dots
- **New notification:** Slide in from top + badge pulse

---

## States & Interactions

### Interactive Elements
All tappable elements should have clear states:
- **Default:** Normal appearance
- **Hover/Pressed:** Subtle opacity (0.8) or scale (0.95)
- **Disabled:** Opacity 0.4, no interaction
- **Loading:** Spinner or skeleton
- **Success:** Checkmark or green indicator
- **Error:** Red border or shake

### Form Inputs
- **Default:** Light border (1px)
- **Focus:** Thicker border (2px, primary color)
- **Error:** Red border + error message below
- **Success:** Green border (optional)
- **Disabled:** Gray background, no interaction

### Lists & Cards
- **Default:** Static
- **Tap:** Subtle highlight (background opacity change)
- **Swipe actions:** Not in v1 (future consideration)

---

## Platform Considerations

### iOS Specific
- Use SF Symbols where appropriate
- Respect iOS safe areas (notch, home indicator)
- Native navigation patterns (back button top left)
- System haptics for feedback

### Android Specific
- Use Material icons where appropriate
- Respect Android safe areas (navigation bar)
- Native navigation patterns (back in system nav)
- System vibration for feedback

### Cross-Platform Consistency
- Keep core flows identical
- Allow platform-specific UI patterns where appropriate
- Test on multiple screen sizes (small, medium, large)

---

## Accessibility Notes

**Not ADA compliant but readable:**
- Minimum text size: 12pt (captions)
- Standard text: 14-16pt
- Tap targets: Minimum 44x44px
- Color contrast: Aim for 3:1+ (not strict WCAG AA)
- No reliance on color alone (use icons + text)

---

## Design Deliverables Expected

1. **Wireframes** (low-fi sketches or Figma frames)
2. **High-fidelity mockups** (pixel-perfect screens)
3. **Prototype** (clickable flow in Figma/similar)
4. **Component library** (buttons, cards, inputs, etc.)
5. **Icon set** (custom or selected from library)
6. **Illustrations** (vector, 3-5 key illustrations)

---

## Questions for Designer

Before starting, please confirm:
1. **Tool preference:** Figma, Sketch, Adobe XD?
2. **Device targets:** iPhone sizes? Android sizes? Both?
3. **Illustration style:** Geometric abstract? Friendly characters? Minimal shapes?
4. **Color palette:** How many colors beyond tier colors?
5. **Timeline:** When do you need initial wireframes vs final comps?

---

## Next Steps

1. Review this brief thoroughly
2. Identify any gaps or questions
3. Create mood board / style exploration
4. Start with wireframes for core flows:
   - Onboarding
   - Send Marco
   - Receive Marco
   - Active Session
5. Present wireframes for feedback
6. Proceed to high-fidelity mockups
7. Build component library
8. Create prototype

