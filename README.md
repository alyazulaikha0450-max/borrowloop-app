# BorrowLoop 🔄

**Student-to-student borrowing platform for USIM students.**

BorrowLoop helps students in need borrow items among themselves — and lets students lend what they have. Built as a hackathon project.

## Features

- **Login / Sign up** — first-time users register with full name, USIM email, faculty and password; accounts persist in the browser, so the same email works after logging out and back in
- **Browse page** — all available items, sortable by item name (A–Z/Z–A), lender's faculty, or category; filter by faculty
- **Request flow** — click Request to reveal item details (lender's name, faculty, per-item P/S note), set borrow duration with start & return dates
- **Chat Lender** — ask about pickup location or item details before submitting; Back returns to your half-filled request
- **Add Item** — strict 4-step form: item name, quantity, lender's faculty, per-item P/S
- **Borrow History** — see everything you borrowed; one-click **Reborrow** if the item is still available (disabled if not)
- **Lender profiles** — hover any avatar to see username + faculty; click to view all items from that lender
- **Sharing Score** — top 5 lenders leaderboard (10 pts per completed lend, 2 pts per item listed)
- **Appreciation page** — celebrate the top 5 lenders, browse and request their items
- **Guide page** — searchable step-by-step help for first-time users

## Run it

No build, no dependencies. Open `index.html` in any browser.

Demo accounts: `2314002@raudah.usim.edu.my` … `2314007@raudah.usim.edu.my` (password `Password1!`).

## Tech

Pure HTML/CSS/JavaScript. Data is seeded and persisted in `localStorage`. Chat replies are simulated (front-end prototype).

## Team

Hackathon project by USIM students.
