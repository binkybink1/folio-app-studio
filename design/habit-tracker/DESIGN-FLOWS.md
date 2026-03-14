# Marco Polo - User Flows

## Flow Diagrams (Text Format)

---

## 1. ONBOARDING FLOW

```
START
  ↓
[Welcome Screen]
  - View app value prop
  - Tap "Get Started"
  ↓
[Phone Verification]
  - Enter phone number
  - Receive SMS code
  - Enter 6-digit code
  ↓
[Username Creation]
  - Type username
  - Check availability
  - If taken → See suggestions
  - If available → Continue
  ↓
[Profile Photo] (Optional)
  - Upload photo OR Skip
  ↓
[Permissions]
  - Grant location (required)
  - Grant notifications (optional but encouraged)
  ↓
[Tutorial] (Optional, can skip)
  - Swipe through 3 cards
  - Learn Marco/Polo mechanic
  ↓
[Home Screen - Empty State]
END
```

---

## 2. ADD CONTACT FLOW

```
START: [Home Screen - Empty State]
  ↓
Tap "Add Contacts"
  ↓
[Search Screen]
  - Search by username OR phone
  ↓
[Search Results]
  - Tap on a user
  ↓
[Preview Profile]
  - See avatar, username, mutual connections
  - Optional: Add message
  - Tap "Send Connection Request"
  ↓
[Confirmation]
  - "Request sent!"
  ↓
Return to [Search Screen] or [Home Screen]
END

---

RECEIVING SIDE:
[Push Notification] → "User wants to connect"
  ↓
Open app → [Pending Requests]
  ↓
View request → See profile, message
  ↓
Decision:
  - Accept → [Connection established] → User auto-assigned to Tier 3
  - Decline → [Request disappears]
  - Block → [User blocked]
END
```

---

## 3. SEND MARCO FLOW

```
START: [Home Screen]
  ↓
Tap giant "Marco" button
  ↓
[Choose Recipients]
  ↓
Option A: Select Tier
  - Tap Tier 1 / Tier 2 / Tier 3 / Everyone
  - See how many people in range
  - If none → Adjust radius or cancel
  ↓
Option B: Select Specific People
  - Tap "Select Specific People"
  - Search/browse connections
  - Multi-select individuals
  ↓
Tap "Next"
  ↓
[Set Intention]
  - Choose from grid: Coffee, Lunch, Drink, Walk, Workout, Just Hang
  - OR tap "Custom" → Type custom intention
  - Tap "Next"
  ↓
[Adjust Radius] (Optional)
  - Drag slider: 0.5mi → 10mi
  - See map with radius circle
  - See count update in real-time
  - Tap "Use default" OR "Next"
  ↓
[Review & Send]
  - See summary: "Marco to X people within Y miles for Z"
  - Edit any section if needed
  - Tap "Send Marco"
  ↓
[Confirmation]
  - "Marco sent to X people!"
  - Haptic feedback
  ↓
[Waiting for Polos Screen]
END
```

---

## 4. RECEIVE MARCO & RESPOND FLOW

```
RECEIVING USER:
[Push Notification] → "User Marco'd you for Coffee"
  ↓
Tap notification → Open app
  ↓
[Receive Marco Screen]
  - See sender, intention, distance, time left
  - See map preview (approximate location)
  ↓
Choose response type:
  ↓
[POLO YES]
  - Tap "Polo Yes" → Expand options
  - Select: "Hell yeah!" / "Give me 15 min" / "Give me 30 min" / "Give me 45 min" / "Custom"
  - Tap selection
  ↓
  [Response sent]
  - "You Polo'd [name]!"
  - Chat unlocks
  ↓
  [Active Session Screen] → GO TO FLOW #5
  
---

[POLO NO]
  - Tap "Polo No" → Expand options
  - Select: "Can't right now" / "In the middle of something" / "Next time!" / "Custom"
  - Tap selection
  ↓
  [Response sent]
  - "You declined. Marco dismissed."
  ↓
  Return to [Home Screen]
  END

---

[POLO LATER]
  - Tap "Polo Later" → Expand options
  - Select: "Marco me in 1 hour" / "2 hours" / "3 hours"
  - Tap selection
  ↓
  [Response sent]
  - "You asked [name] to Marco you later"
  - Notification sent to Marco sender
  ↓
  Return to [Home Screen]
  END
```

---

## 5. ACTIVE SESSION FLOW

```
START: User Polo'd "Yes" → Chat unlocks
  ↓
[Active Session Screen]
  - Map section (collapsible)
    - Both users' locations shown
    - Distance between users
    - Midpoint marker
    - Suggested meetup spots
  - Chat section
    - Text messages (real-time)
  - Input bar
    - Type message, tap send
  ↓
Coordination happens via chat:
  - "Meet at Starbucks on 5th?"
  - "Sounds good, see you in 15"
  ↓
Users get close → Check-in button appears
  ↓
[Check-In Flow]
  - User 1 taps "Check In" (within 0.5 mi of User 2)
  - User 2 gets notification: "User 1 checked in"
  - User 2 taps "Check In"
  ↓
[Both checked in]
  - "Meetup confirmed! Have fun 🎉"
  - Chat closes
  - Location sharing stops
  - Meetup logged in history
  ↓
Return to [Home Screen]
END

---

ALTERNATIVE PATHS:

[Plans fall through]
  - Either user taps "End Session"
  - Confirmation: "Plans change? This will close the chat."
  - Options: "We met" / "Plans fell through" / "Cancel"
  - If "Plans fell through" → Session closes, no meetup logged
  ↓
Return to [Home Screen]
END

[Marco expires before meetup]
  - Timer runs out
  - "Marco expired"
  - Session auto-closes
  - No meetup logged
  ↓
Return to [Home Screen]
END
```

---

## 6. WAITING FOR POLOS FLOW (MARCO SENDER SIDE)

```
START: After sending Marco
  ↓
[Waiting for Polos Screen]
  - Timer counts down
  - List of recipients shows delivery status
  ↓
Waiting... (User can leave screen and come back)
  ↓
[Someone Polo's]
  - Push notification: "User Polo'd your Marco"
  - Card updates in real-time
  - Shows response: "Hell yeah!" or "Give me 30 min" or "Can't right now"
  ↓
If response is YES:
  - "Start Chat" button appears on their card
  - Tap "Start Chat"
  ↓
  [Active Session Screen] → GO TO FLOW #5
  
If response is NO:
  - Card shows "Can't make it"
  - No action available
  - Continue waiting for other Polos
  
If response is LATER:
  - Card shows "Marco them in X hours"
  - Lightweight scheduling hint
  - No immediate action
  
---

[Multiple people Polo YES]
  - Sender sees multiple "Start Chat" buttons
  - Sender can chat with ALL responders simultaneously
  - Each chat is independent
  - Sender coordinates with whoever works out
  
---

[Marco expires with no Polos]
  - Timer reaches 0:00
  - Screen shows "Marco expired. No Polos."
  - Option: "Send Another Marco"
  ↓
  Return to [Home Screen]
  END
```

---

## 7. MANAGE CONNECTIONS & TIERS FLOW

```
START: [Home Screen]
  ↓
Tap "Connections" tab (bottom nav)
  ↓
[Connections Screen]
  - View all connections (default: All)
  - Search connections
  - Filter by tier: Tier 1 / Tier 2 / Tier 3
  ↓
Tap on a connection
  ↓
[Contact Profile Screen]
  - View profile details
  - See tier assignment
  - See meetup history
  - Actions available:
    - Send Marco (if in range)
    - Change Tier
    - Remove Connection
    - Block User
  ↓
[Change Tier]
  - Tap "Change Tier"
  - Modal/sheet appears
  - Select new tier: Tier 1 / Tier 2 / Tier 3
  - Tap to confirm
  - Changes immediately (no notification to other user)
  ↓
Return to [Contact Profile Screen]
  - Tier badge updates
  ↓
Return to [Connections Screen]
END

---

[Remove Connection]
  - Tap "Remove Connection"
  - Confirmation: "You won't be able to Marco [username] anymore"
  - Confirm → Connection severed
  - User removed from list
  ↓
Return to [Connections Screen]
END

---

[Block User]
  - Tap "Block User"
  - Confirmation: "This will block [username] completely"
  - Confirm → User blocked
  - User removed from all lists
  - Can unblock from Settings
  ↓
Return to [Connections Screen]
END
```

---

## 8. VIEW ACTIVITY/HISTORY FLOW

```
START: [Home Screen]
  ↓
Tap "Activity" tab (bottom nav)
  ↓
[Activity Screen]
  - View timeline (default: All)
  - Filter: All / Meetups / Sent / Received
  ↓
[Meetups Only]
  - See successful meetups
  - Each entry shows:
    - Date
    - Person
    - Location
    - Intention
  - Tap entry → View contact profile
  
[Sent Marcos]
  - See Marcos you sent
  - Successful vs expired
  
[Received Marcos]
  - See Marcos you received
  - Your responses
  
---

Return to [Home Screen] via bottom nav
END
```

---

## 9. SETTINGS & PROFILE MANAGEMENT FLOW

```
START: [Home Screen]
  ↓
Tap profile icon (top right) OR "Settings" tab
  ↓
[Settings Screen]
  - Edit Profile
  - Notifications settings
  - Privacy settings
  - Account settings
  ↓
[Edit Profile]
  - Tap "Edit Profile"
  - Change photo
  - Change username (once per 30 days)
  - Update bio
  - Save changes
  ↓
Return to [Settings Screen]

---

[Notification Settings]
  - Toggle Tier 1 notifications
  - Toggle Tier 2 notifications
  - Toggle Tier 3 notifications
  - Set quiet hours (time picker)
  ↓
Return to [Settings Screen]

---

[Privacy Settings]
  - View location sharing status
  - Toggle "Pause all location sharing"
  - View blocked users
  - Manage blocked list
  ↓
Return to [Settings Screen]

---

[Account Settings]
  - View phone number (can't change)
  - Change username (if allowed)
  - Log out
  - Delete account (with confirmation)
  ↓
[Delete Account]
  - Confirmation screen
  - Re-enter password or confirm via code
  - Final warning: "This is permanent"
  - Confirm → Account deleted
  ↓
Return to [Welcome Screen]
END
```

---

## 10. INVITE FRIENDS FLOW

```
START: [Home Screen - Empty State] or [Connections Screen]
  ↓
Tap "Invite Friends"
  ↓
[Share Sheet opens]
  - Pre-populated message: "Join me on Marco Polo! @username - [app link]"
  - Choose share method: SMS, WhatsApp, Email, etc.
  - Send invite
  ↓
[Invite sent]
  - No tracking shown in app (to avoid pressure)
  - Recipient gets link
  - If they have app → Opens app
  - If they don't → Opens App Store
  ↓
Return to previous screen
END
```

---

## ERROR STATES & EDGE CASES

### No Location Permission
```
User tries to send Marco
  ↓
[Blocker Screen]
  - "Marco Polo needs your location to work"
  - "Enable in Settings"
  - Button: "Open Settings"
  ↓
Opens system settings
User grants permission
  ↓
Return to app → Can now send Marco
```

### No Connections in Range
```
User selects tier to Marco
  ↓
[Empty State]
  - "No one nearby"
  - "Adjust radius?"
  - Button: "Adjust Radius"
  ↓
Goes to Radius screen
User adjusts slider
  ↓
If people found → Continue
If still none → "Try a different tier or time"
```

### Rate Limited
```
User tries to Marco someone they've already Marco'd too much
  ↓
[Error Message]
  - "You've reached your limit for [Username] today"
  - "Try again tomorrow"
  ↓
Can't send Marco to that person
Can Marco others
```

### Network Disconnection During Chat
```
User types message
Network drops
  ↓
[Message queued]
  - Shows "Sending..." indicator
  - When network reconnects → Message sends
  - If fails after retry → Shows "Failed to send"
  ↓
User can tap to retry
```

---

## NOTIFICATION FLOWS

### Receive Marco Notification
```
[Push Notification arrives]
  - Tap notification
  ↓
Opens app → [Receive Marco Screen]
User responds
```

### Someone Polo'd Your Marco
```
[Push Notification arrives]
  - Tap notification
  ↓
Opens app → [Waiting for Polos Screen]
  - Highlights the person who Polo'd
User taps "Start Chat" (if yes response)
```

### Chat Message During Active Session
```
[Push Notification arrives]
  - Tap notification
  ↓
Opens app → [Active Session Screen]
  - Scrolls to new message
User continues chatting
```

### Connection Request
```
[Push Notification arrives]
  - Tap notification
  ↓
Opens app → [Pending Requests]
User accepts or declines
```

---

## DECISION TREES

### Should I Marco?
```
Do I want company? → YES
  ↓
Do I have connections? → YES
  ↓
Are any in range? → CHECK VIA APP
  ↓
If YES → Send Marco
If NO → Adjust radius or try later
```

### Should I Polo?
```
Received Marco
  ↓
Am I available? → CHECK
  ↓
If YES → Polo Yes (with time estimate)
If NO NOW but LATER → Polo Later
If NO → Polo No (polite decline)
```

### Which Tier?
```
Adding new connection
  ↓
Default: Tier 3
  ↓
Think: How close are we?
  ↓
Very close (top 5 people) → Move to Tier 1
Good friend (happy to see anytime) → Move to Tier 2
Acquaintance → Keep in Tier 3
```

---

## MULTI-USER SCENARIOS

### Multiple Polos to Same Marco
```
Marco Sender sends to 10 people
  ↓
3 people Polo "Yes"
  ↓
Sender sees 3 "Start Chat" buttons
  ↓
Sender chats with all 3 simultaneously
  ↓
Coordinates with whoever works out
  ↓
Meets up with 1 or more people
  ↓
Each meetup is logged separately if both check in
```

### One Person Changes Mind
```
User Polo'd "Yes"
Chat is active
  ↓
User realizes they can't make it
  ↓
User taps "End Session"
  ↓
"Plans fell through" option
  ↓
Other person gets notification: "User ended the session"
  ↓
Chat closes for both
No meetup logged
```

---

## FLOW SUMMARY

**Primary User Journeys:**
1. Onboarding → Add contacts → Ready to Marco
2. Send Marco → Wait for Polos → Chat → Meet up
3. Receive Marco → Respond → Chat → Meet up
4. Manage connections → Organize into tiers
5. View history → See past meetups

**Key Decision Points:**
- Who to Marco (tier vs specific people)
- What intention to set
- How to respond to Marco (Yes/No/Later)
- When to check in vs end session
- Which tier to assign contacts

**Success Metrics by Flow:**
- Onboarding: % who complete all steps
- Send Marco: % who get at least 1 Polo
- Receive Marco: % who Polo "Yes"
- Active Session: % who successfully check in
- Retention: % who Marco at least once per week

