# Ti-Ping

A fast-paced, modern typing speed game built in React. Type the words before they reach the bottom, unlock power-ups, avoid dangers, and beat your high scores!

## Table of Contents

- [About](#about)
- [How to Play](#how-to-play)
- [Features](#features)
- [Development Setup](#development-setup)
- [Vercel Deployment](#vercel-deployment)
- [License](#license)

## About <a name = "about"></a>

I developed this game to improve my JavaScript skills and have some fun. The game is a fast typing game where you race against time and words fall from above.

### How to Play

- Set up the settings and choose your difficulty level at the beginning of the game.
- Type the words falling from above before they reach the bottom.
- When you correctly type a word, you will earn points and be able to move on to the next word.
- However, since time is limited, you need to be fast. Try to type as many words as possible before time runs out.
- You have 3 lives. The game ends when you exhaust all three lives. If you know all the words within a round, you earn the right to proceed to the next round.

### Features
- Fast and impressive glassmorphic user interface.
- Dynamically falling words with adaptive speed.
- Word power-ups (Slow-Mo, Freeze, +Heart, Bomb Clear) and Dangers.
- Integrated audio effects with settings panel.
- Bilingual Support: English and Turkish.
- Auto-saving high scores and game statistics (WPM, Accuracy, Combos).

## Development Setup

To run this project locally:

```bash
# 1. Clone the repository and install dependencies
npm install

# 2. Run the development server
npm start

# 3. Run the test suite
npm test
```

## Vercel Deployment

This project is configured to deploy directly to Vercel:

1. Push your repository to GitHub.
2. Go to the [Vercel Dashboard](https://vercel.com/) and click **Add New** -> **Project**.
3. Import your `ti-ping` repository.
4. Keep the default settings (Vercel automatically detects the Create React App configuration).
5. Click **Deploy**.

---

Design by Himanshu