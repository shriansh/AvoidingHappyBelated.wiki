# 🗓️ Avoiding Happy Belated

> **The anti-calendar for people who care (but sometimes forget)**

[![iOS](https://img.shields.io/badge/iOS-15.0+-blue.svg)](https://www.apple.com/ios/)
[![Swift](https://img.shields.io/badge/Swift-5.9+-orange.svg)](https://swift.org/)
[![SwiftUI](https://img.shields.io/badge/SwiftUI-4.0+-green.svg)](https://developer.apple.com/xcode/swiftui/)
[![CloudKit](https://img.shields.io/badge/CloudKit-Enabled-purple.svg)](https://developer.apple.com/icloud/cloudkit/)

---

## 📖 Table of Contents

- [What is This?](#what-is-this)
- [Why Does This Exist?](#why-does-this-exist)
- [Features](#features)
- [The Smart Stuff](#the-smart-stuff)
- [Privacy First](#privacy-first)
- [Technical Architecture](#technical-architecture)
- [Getting Started](#getting-started)
- [Screenshots](#screenshots)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [About the Developer](#about-the-developer)
- [License](#license)

---

## What is This?

**Avoiding Happy Belated** is an iOS app that makes sure you never send another "Happy Belated Birthday! 🎂 (Sorry I'm 3 days late 😅)" text ever again.

It's not a calendar. It's not a reminder app. It's a **memory stream** for the important people in your life—birthdays, anniversaries, milestones, and all those dates that matter but somehow slip through the cracks of your busy life.

### In a Nutshell

- 📅 Track birthdays, anniversaries, and important dates
- 🔔 Get notified at **7 days**, **3 days**, and **on the day** (that's it—no spam)
- 📝 Private notes for each event (gift ideas, what they liked last year, etc.)
- 🎨 Vibe-coded events (birthdays are blue 🔵, anniversaries are pink 💕, milestones are purple 🟣)
- 📤 Export & AirDrop events to friends (as `.ahb` files)
- ☁️ CloudKit sync across all your devices
- 🎁 Widget support for your home screen
- 🌙 Beautiful dark mode support

---

## Why Does This Exist?

### The Origin Story

Picture this: It's 11:47 PM. You're scrolling through Instagram and see "BIRTHDAY BOY 🎉" in someone's story. Your heart drops. *Oh no.* It's your friend's birthday. And you forgot. Again.

You scramble to send a message: "HAPPY BIRTHDAY! Hope you had an amazing day! ❤️ (totally didn't forget, I was just... busy... all day...)"

We've all been there. And it sucks.

**So I built this app.**

### The Problem with Existing Solutions

- **Calendar apps** are cluttered with work meetings, dentist appointments, and that yoga class you keep skipping
- **Facebook** reminds you... if you still check Facebook (and if your friend still has an account)
- **Contact birthdays** sit in your phone, silently judging you for never looking at them
- **Traditional reminder apps** spam you into oblivion until you turn them off entirely

### The Solution

An app that:
- ✅ Shows you **only** the dates that matter (your "Horizon" of next 7 events)
- ✅ Notifies you **just enough** (3 times per event, max)
- ✅ Lets you **prep** (private notes, gift ideas, thoughtful messages)
- ✅ Respects your **privacy** (no accounts, no tracking, no ads, no BS)
- ✅ Syncs **everywhere** (iCloud, baby)
- ✅ Looks **gorgeous** (because ugly apps don't get used)

---

## Features

### 🌅 The Horizon

Your next 7 events, displayed in a beautiful, scrollable view. Each event shows:
- Name & date
- Event type (birthday, anniversary, milestone, or custom)
- Days until the event
- Your private prep notes (tap to expand)
- Quick actions (edit, share, delete)

**Why 7 events?** Because that's the sweet spot between "I can plan ahead" and "I'm not overwhelmed by scrolling through 47 birthdays."

---

### 🔔 Smart Notifications (Not Spam)

You get **exactly 3 notifications** per event:

#### 🤔 7 Days Before
> "Alex's birthday is coming up in one week. Time to start thinking."

Perfect for:
- Ordering gifts online
- Planning a surprise party
- Brainstorming thoughtful messages

#### 🎯 3 Days Before
> "Alex's birthday is three days away. Time to prepare."

Perfect for:
- Buying a card
- Getting that gift wrapped
- Double-checking your plans

#### 🎉 Day Of
> "It's Alex's birthday today! Make it count."

Perfect for:
- Actually sending the message
- Posting that embarrassing throwback photo
- Being the first to wish them

**That's it.** No spam. No hourly reminders. No "YOU FORGOT AGAIN" guilt trips.

---

### 📝 Private Prep Notes

Each event has a secret vault where you can store:
- Gift ideas ("She mentioned wanting that cookbook")
- What they loved last year ("The coffee subscription was a hit")
- Inside jokes ("Remember to reference the llama incident")
- Random thoughts ("Avoid surprises—he hates surprises")

**Your notes stay private.** When you share events, the notes don't go with them (unless you explicitly want them to in a future update—let me know!).

---

### 🎨 Vibe-Coded Events

Not all dates are created equal. That's why we use color psychology:

| Color | Event Type | Vibe |
|-------|-----------|------|
| 🔵 Blue | Birthday | Joy, celebration, cake |
| 💕 Pink | Anniversary | Love, romance, "remember when..." |
| 🟣 Purple | Milestone | Achievement, significance, big deal |
| 🎨 Custom | Your Choice | You do you |

Scroll through your Horizon and instantly know what's coming up without reading a word.

---

### 📤 Export & AirDrop Events

Got a friend who *also* always forgets birthdays? Help them out.

**How it works:**
1. Tap the share button on any event
2. Select which events to export
3. AirDrop the `.ahb` file to your friend
4. They tap the file → opens directly in their app
5. Boom. Event added.

**Cool use cases:**
- Send a friend their own birthday (so they can remind themselves next year)
- Share your entire family's birthdays with your sibling
- Export work anniversaries for your team
- Create a "friend group events" pack and distribute it

---

### 👥 Contact Magic

Import birthdays from your iPhone contacts with one tap. The app:
- ✅ Finds all contacts with birthdays
- ✅ Lets you select which ones to import
- ✅ Automatically sets them as "Birthday" type events
- ✅ Uses their contact photo (if they have one)
- ✅ Keeps them in sync (optional)

Or add events manually. Your choice. No judgment.

---

### ☁️ CloudKit Sync

- iPhone? ✅
- iPad? ✅
- Multiple devices? ✅
- No manual sync button needed? ✅

Add an event on your iPhone, see it on your iPad instantly. That's the magic of CloudKit.

**No accounts required.** Just sign in with your iCloud and you're golden.

---

### 🎁 Widget Support

Two widget styles:

#### Next Event Widget (Small/Medium)
Shows your next upcoming event with:
- Name & photo
- Days remaining
- Event type indicator
- Countdown timer

#### Next 3 Events Widget (Large)
Shows your next three events in a compact list.

**Both widgets:**
- Update automatically
- Match your system theme (light/dark)
- Tap to open the app

---

### 🎨 Beautiful Design

Built with SwiftUI and modern iOS design principles:
- Smooth animations and transitions
- Glassmorphic UI elements
- Color-coded gradients throughout
- Haptic feedback (feels good to tap stuff)
- Dark mode that actually looks good
- SF Symbols for crisp, native icons

**Accessibility:**
- VoiceOver support
- Dynamic Type scaling
- High contrast mode compatible
- Reduced motion respect (for animation-sensitive users)

---

## The Smart Stuff

### 🧠 Intelligent Features

#### Age Calculation
The app automatically calculates ages for birthdays:
- "Sarah's 30th Birthday" (for birthdays with known birth year)
- "Sarah's Birthday" (for birthdays without birth year)

#### Recurring Events
All events repeat annually. Set it once, forget about it forever (well, not forget—you'll get notified).

#### Smart Sorting
Events are sorted by:
1. Days until event (soonest first)
2. Then by name (alphabetically)

#### Days Counter
See at a glance:
- "In 7 days"
- "In 3 days"
- "TODAY" (in big, bold letters)
- "TOMORROW" (get ready!)

---

## Privacy First

Let's talk about what this app **doesn't do**:

❌ **No accounts** - Just your iCloud (which you already have)  
❌ **No tracking** - I don't know who you are or what events you're saving  
❌ **No analytics** - Zero data collection. Zilch. Nada.  
❌ **No ads** - Never. Ever.  
❌ **No selling your data** - There's no data to sell!  
❌ **No third-party SDKs** - Pure Apple tech only  

### What *Does* Get Stored?

Your events are stored in **your private CloudKit database**. That means:
- Only you can see them
- They're encrypted in transit
- Apple can't see them either (they're in your personal iCloud container)
- They sync across your devices securely

**When you export events:** The `.ahb` file is just JSON. You can open it in a text editor and see exactly what's being shared. Full transparency.

---

## Technical Architecture

### Built With

- **SwiftUI** - Modern, declarative UI framework
- **CloudKit** - Private database with automatic sync
- **Core Data** - Local persistence
- **WidgetKit** - Home screen widgets
- **Contacts Framework** - Birthday import
- **UserNotifications** - Local notifications (3 per event)
- **UniformTypeIdentifiers** - Custom `.ahb` file type

### App Structure

```
Avoiding Happy Belated/
├── Models/
│   ├── Event.swift              # Core data model
│   ├── EventCategory.swift       # Event types & colors
│   ├── RelationalEvent.swift     # CloudKit relationships
│   └── Notification.swift        # Notification scheduling
│
├── Services/
│   ├── CloudKitService.swift     # iCloud sync
│   ├── NotificationService.swift # Notification scheduling
│   ├── ContactService.swift      # Contact importing
│   ├── EventService.swift        # Business logic
│   ├── FileExportService.swift   # .ahb file handling
│   └── HapticService.swift       # Tactile feedback
│
├── Views/
│   ├── HorizonView.swift         # Main event list
│   ├── EventDetailView.swift     # Event details & notes
│   ├── AddEventView.swift        # Create new events
│   ├── EditEventView.swift       # Edit existing events
│   ├── ContactImportView.swift   # Import from contacts
│   ├── SettingsView.swift        # App settings
│   └── OnboardingView.swift      # First-time user experience
│
├── Components/
│   ├── EventCard.swift           # Reusable event UI
│   ├── GradientBackground.swift  # Color gradients
│   └── CategoryPicker.swift      # Event type selector
│
└── Utilities/
    ├── DateExtensions.swift      # Date formatting
    ├── ColorExtensions.swift     # Color helpers
    └── ViewExtensions.swift      # SwiftUI modifiers
```

### Data Flow

1. **Create Event** → Core Data → CloudKit → Other Devices
2. **Import Contact** → Contacts Framework → Core Data → CloudKit
3. **Schedule Notifications** → NotificationService (7d, 3d, 0d)
4. **Export Event** → JSON → `.ahb` File → AirDrop/Share Sheet
5. **Import `.ahb` File** → Parse JSON → Core Data → CloudKit

### Custom File Type

The app registers `.ahb` (Avoiding Happy Belated) file types:
- **UTI**: `com.shriansh.avoiding-happy-belated.event`
- **Format**: JSON with event data
- **Opens with**: Avoiding Happy Belated app
- **Shareable**: Via AirDrop, Messages, Email, etc.

---

## Getting Started

### Requirements

- iOS 15.0 or later
- iCloud account (for sync)
- Notification permissions (for reminders)
- Contacts access (optional, for importing)

### Installation

#### From TestFlight (Beta)
1. Join the beta program [link coming soon]
2. Install TestFlight from the App Store
3. Open the invitation link
4. Install "Avoiding Happy Belated"

#### From Source (Developers)
```bash
# Clone the repository
git clone https://github.com/[username]/avoiding-happy-belated.git

# Open in Xcode
cd avoiding-happy-belated
open "Avoiding Happy Belated.xcodeproj"

# Update bundle identifier & team
# 1. Select project in navigator
# 2. Select target "Avoiding Happy Belated"
# 3. Signing & Capabilities → Team → Select your team
# 4. Bundle Identifier → Change to your domain

# Run on simulator or device
# Cmd + R
```

### First Launch

1. **Welcome Screen** - Swipe through 5 beautiful onboarding pages
2. **Add Your First Event** - Manually or import from contacts
3. **Enable Notifications** - So you actually get reminded
4. **Explore The Horizon** - See your next 7 events

---

## Screenshots

### The Horizon (Main View)
```
┌─────────────────────────────────────┐
│  🗓️  Your Horizon                   │
│  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━   │
│                                     │
│  ┌─────────────────────────────┐   │
│  │ 👤 Alex Johnson             │   │
│  │ 🔵 Birthday                 │   │
│  │ 📅 January 15, 2025         │   │
│  │ ⏰ In 7 days                │   │
│  │ 📝 "Loves coffee & books"   │   │
│  └─────────────────────────────┘   │
│                                     │
│  ┌─────────────────────────────┐   │
│  │ 💕 Sarah & Tom              │   │
│  │ 💕 Anniversary              │   │
│  │ 📅 January 20, 2025         │   │
│  │ ⏰ In 12 days               │   │
│  └─────────────────────────────┘   │
│                                     │
│  [+ Add Event]                      │
└─────────────────────────────────────┘
```

### Event Detail View
```
┌─────────────────────────────────────┐
│  ← Alex's 30th Birthday        ⋮    │
│  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━   │
│                                     │
│      👤                             │
│   Alex Johnson                      │
│                                     │
│  🔵 Birthday                        │
│  📅 January 15, 2025                │
│  ⏰ In 7 days                       │
│  🎂 Turning 30                      │
│                                     │
│  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━   │
│                                     │
│  📝 Private Notes                   │
│  ┌─────────────────────────────┐   │
│  │ • Loves specialty coffee    │   │
│  │ • Mentioned wanting the     │   │
│  │   "Flour Water Salt Yeast"  │   │
│  │   cookbook                  │   │
│  │ • Favorite color: navy blue │   │
│  └─────────────────────────────┘   │
│                                     │
│  [📤 Share] [✏️ Edit] [🗑️ Delete]  │
└─────────────────────────────────────┘
```

---

## Roadmap

### ✅ Shipped (v1.0)
- Core event management
- CloudKit sync
- Notifications (7d, 3d, 0d)
- Contact import
- File export/import
- Widgets
- Onboarding experience

### 🚧 In Progress (v1.1)
- [ ] iPad optimization
- [ ] macOS app
- [ ] Siri shortcuts
- [ ] Calendar integration
- [ ] Event templates

### 🔮 Future Ideas (v2.0+)
- [ ] Gift suggestions (using AI)
- [ ] Photo memories ("On this day last year...")
- [ ] Group events (birthdays for friend groups)
- [ ] Social features (opt-in event sharing with friends)
- [ ] Apple Watch app
- [ ] Message drafts (pre-write birthday messages)
- [ ] Budget tracking (how much you've spent on gifts)
- [ ] Relationship insights ("You've celebrated 5 birthdays together!")

**Want something else?** [Open an issue](https://github.com/[username]/avoiding-happy-belated/issues) and let me know!

---

## Contributing

### Found a Bug? 🐛

Please [open an issue](https://github.com/[username]/avoiding-happy-belated/issues) with:
1. What you expected to happen
2. What actually happened
3. Steps to reproduce
4. iOS version & device type
5. Screenshots (if relevant)

### Want to Contribute Code? 💻

1. Fork the repo
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

**Coding Guidelines:**
- Follow Apple's Swift style guide
- Use SwiftUI for all UI
- Write self-documenting code (clear names > comments)
- Test on both light and dark mode
- Respect existing architecture

### Want to Help Non-Code? 🎨

- **Design**: UI/UX improvements, icon designs, animations
- **Copy**: Better wording, witty taglines, help text
- **Testing**: Try the app, report bugs, suggest improvements
- **Documentation**: Fix typos, improve guides, write tutorials
- **Translations**: Future multi-language support (coming soon!)

---

## About the Developer

Hi, I'm **Shriansh Shrivastava** 👋

I'm a human who got tired of sending "Happy Belated" texts at 11:47 PM and decided to do something about it.

By day, I'm a software engineer who builds things with Swift, SwiftUI, and an unhealthy amount of coffee ☕. By night, I'm... also a software engineer (but in dark mode).

This app was born from genuine need, built with genuine care, and shared with genuine hope that it helps at least one person avoid the awkwardness of forgetting someone they care about.

### Let's Connect

- 🌐 **Website**: [shrianshshrivastava.com](https://shrianshshrivastava.com) *(coming soon)*
- 💼 **LinkedIn**: [linkedin.com/in/shriansh](https://linkedin.com/in/shriansh) *(update with real link)*
- 🐦 **Twitter**: [@shriansh_dev](https://twitter.com/shriansh_dev) *(update with real link)*
- 📧 **Email**: shriansh@example.com *(update with real email)*
- ☕ **Buy Me a Coffee**: [ko-fi.com/shriansh](https://ko-fi.com/shriansh) *(if you really love the app)*

---

## License

**Avoiding Happy Belated** is released under the MIT License.

```
MIT License

Copyright (c) 2025 Shriansh Shrivastava

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

**Translation**: Do whatever you want with the code, just don't sue me if something breaks. 😅

---

## Acknowledgments

- **Apple** - For making iOS development actually enjoyable with SwiftUI
- **SF Symbols** - For the beautiful icons that make the app shine
- **You** - For reading this far. Seriously, thank you. 🙏

---

## FAQ

### Is this free?

Yes! The app is completely free with no ads, no subscriptions, no in-app purchases. I built it because I needed it, and I'm sharing it because others might too.

### Will you add Android support?

Not anytime soon. I'm a SwiftUI/iOS developer, and honestly, I don't have an Android device. If someone wants to port it, the architecture documentation is here and the license is MIT—go wild!

### Why not just use Calendar.app?

You *can*. But then you'd miss out on:
- Private prep notes
- Smart 3-notification system (not 1, not 100)
- Vibe-coded events
- The Horizon view
- Easy event sharing
- Widgets designed specifically for this
- An app built with love, not corporate feature bloat

### Can I use this for work events?

Sure! Though it's designed for personal relationships, nothing stops you from tracking:
- Coworker birthdays
- Work anniversaries
- Project deadlines
- Team milestones

Just remember: your boss might not appreciate a notification that says "YOUR BOSS'S BIRTHDAY - TIME TO SUCK UP" 😂

### Does this work offline?

Yes! Events and notifications work offline. CloudKit sync happens when you're back online.

### Can I backup my events?

Yes! Export all your events as `.ahb` files and save them somewhere safe. Import them anytime.

### I have a feature request!

Amazing! [Open an issue](https://github.com/[username]/avoiding-happy-belated/issues) or email me. I read every single one.

### Can I hire you?

Maybe! Reach out via LinkedIn or email. I'm always open to interesting opportunities.

---

<div align="center">

## 🎉 Never Send "Happy Belated" Again

**Download on the App Store** *(coming soon)*

Made with ❤️ (and lots of ☕) by [Shriansh Shrivastava](https://github.com/[username])

⭐ Star this repo if you found it useful!

---

*"First impressions matter. Last impressions matter more. But remembering someone's birthday? That matters most."*

</div>

