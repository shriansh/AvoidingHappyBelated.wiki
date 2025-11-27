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
- [About the Developer](#about-the-developer)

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

### 🎨 Colour-Coded Events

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

### First Launch

1. **Welcome Screen** - Swipe through 5 beautiful onboarding pages
2. **Add Your First Event** - Manually or import from contacts
3. **Enable Notifications** - So you actually get reminded
4. **Explore The Horizon** - See your next 7 events


---

## About the Developer

Hi, I'm **Shriansh Shrivastava** 👋

I'm a human who got tired of sending "Happy Belated" texts at 11:47 PM and decided to do something about it.

This app was born from genuine need, built with genuine care, and shared with genuine hope that it helps at least one person avoid the awkwardness of forgetting someone they care about.

### Let's Connect

- 🌐 **Website**: [shriansh.com](https://www.shriansh.com) 
- 💼 **LinkedIn**: [linkedin.com/in/shriansh](https://linkedin.com/in/shriansh)
- 📧 **Email**: AvoidingHappyBelated@shriansh.com 


---

## Acknowledgments

- **Apple** - For making iOS development actually enjoyable with SwiftUI
- **SF Symbols** - For the beautiful icons that make the app shine
- **You** - For reading this far. Seriously, thank you. 🙏

---

## FAQ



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



---

<div align="center">

## 🎉 Never Send "Happy Belated" Again

**Download on the App Store** *(coming soon)*

Made with ❤️ (and lots of ☕) by [Shriansh Shrivastava](https://www.shriansh.com)


---

*"First impressions matter. Last impressions matter more. But remembering someone's birthday? That matters most."*

</div>

