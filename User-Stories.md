# 📚 CardFlux – User Stories (MVP)

This document defines the functional scope of the **CardFlux** .  
All stories map directly to the official database schema:

**Tables Used:** `Users`, `Decks`, `Flashcards`, `Study_sessions`, `Ai_generations`

---

## 🔐 Authentication & Accounts

### US-1 — Create Account
As a user, an account can be created so decks and study progress are saved.
- Registration requires email and password
- A new record is created in `Users`
- The user is logged in after successful signup

### US-2 — Log In
As a user, authentication allows access to saved decks and progress.
- Valid credentials authenticate the session
- Invalid credentials display an error message

### US-3 — Log Out
As a user, the session can be ended to maintain security.
- Authentication token is cleared
- User is returned to the login screen

---

## 📦 Deck Management

### US-4 — Create Deck
As a user, a new deck can be created to organize flashcards by topic.
- The ⊕ button on the Home screen opens the deck creation modal
- Deck title is required
- A new record is created in `Decks`
- The deck is immediately visible on the dashboard

### US-5 — Edit Deck
As a user, an existing deck can be edited.
- Title, description, and visibility may be updated
- Changes persist after refresh
- Only the deck owner has edit permissions

### US-6 — Delete Deck
As a user, a deck may be deleted when no longer needed.
- A confirmation popup is required
- The deck and all related flashcards are removed

---

## 🧠 Flashcard Management

### US-7 — Add Flashcard
As a user, flashcards can be added to a deck.
- Front and back text are required
- The flashcard is linked to the selected deck in `Flashcards`

### US-8 — Edit Flashcard
As a user, a flashcard can be edited.
- Front, back, and difficulty may be updated
- Changes persist immediately

### US-9 — Delete Flashcard
As a user, a flashcard can be deleted from a deck.
- A confirmation popup is required
- The flashcard is removed from the deck

---

## ▶️ Study Mode

### US-10 — Start Study Session
As a user, a deck can be studied to practice flashcards.
- “Study Now” loads cards from `Flashcards`
- A new `Study_sessions` record is prepared

### US-11 — Mark Answers
As a user, answers can be marked as correct or incorrect during study.
- Each tap updates session counters
- The next card is automatically displayed

### US-12 — View Session Summary
As a user, performance can be reviewed after a study session.
- Summary displays correct, incorrect, and accuracy percentage
- Results are saved to `Study_sessions`
- XP is calculated and displayed as a derived value

---

## 🤖 AI Flashcard Generation

### US-13 — Generate Flashcards with AI
As a user, flashcards can be generated from notes using AI.
- Input text is required
- A new row is recorded in `Ai_generations`
- Generated flashcards are previewed before saving

### US-14 — Save AI Flashcards
As a user, AI-generated flashcards can be saved into a deck.
- Each generated flashcard creates a new row in `Flashcards`
- `generated_count` is stored in `Ai_generations`

### US-15 — AI Usage Warning
As a user, a warning is shown when the AI usage limit is reached.
- A popup is displayed
- Further generation is temporarily disabled until reset

---

## 📊 Analytics & Progress

### US-16 — View Accuracy
As a user, accuracy can be viewed to track improvement.
- Accuracy is calculated from `correct` and `incorrect`
- Displayed as a percentage

### US-17 — View Daily Streak
As a user, a daily streak can be viewed for motivation.
- Streak is derived from consecutive `studied_at` dates

### US-18 — View Deck Mastery
As a user, mastery per deck can be viewed to identify weaker topics.
- Mastery is derived from recent study sessions
- Displayed on the Home and Deck Details screens

---

## 🏆 Achievements (Derived Only)

### US-19 — Unlock Achievements
As a user, achievements can be unlocked based on study activity.
- Achievements are derived from `Study_sessions` and `Ai_generations`
- No additional database tables are required
- Example achievements:
  - First Study Session
  - 5-Day Streak
  - 100 Cards Studied

---

## ⚙️ Settings & Profile

### US-20 — Update Profile
As a user, profile information can be updated.
- First and last name may be edited
- Changes persist in `Users`

### US-21 — Set Daily Study Goal
As a user, a daily study goal can be configured.
- The goal is used to display daily progress on the Home dashboard

### US-22 — Application Preferences
As a user, notification and display preferences can be adjusted.
- Notification and dark mode settings persist between sessions

---

## ✅ Notes
- All progress, streaks, mastery, and XP values are **derived values**.
