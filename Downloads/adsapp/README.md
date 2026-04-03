# AdSofmoney 🪙

A complete full-stack virtual coin reward platform. Users earn coins by watching ads, completing daily tasks, spinning a wheel, and referring friends.

> ⚠️ **Academic Project** — All coins are virtual rewards with no monetary value. No real money is involved.

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18 + Vite, Tailwind CSS |
| Backend | Node.js + Express.js |
| Database | MongoDB + Mongoose |
| Auth | JWT + bcrypt |

---

## 🚀 Quick Start

### 1. Install Dependencies

```bash
# Backend
cd server && npm install

# Frontend
cd ../client && npm install
```

### 2. Configure Environment

```bash
cd server
cp .env.example .env
# Edit .env — set MONGO_URI to your MongoDB Atlas or local connection string
```

### 3. Seed Database

```bash
cd server
npm run seed
```

This creates the admin account + 10 sample ads.

### 4. Start Backend

```bash
cd server
npm run dev    # development (nodemon)
# or
npm start      # production
```

### 5. Start Frontend

```bash
cd client
npm run dev
```

### 6. Open App

- **Frontend:** http://localhost:5173
- **API health:** http://localhost:5000/api/health

---

## 🔐 Admin Credentials

```
Email:    vbhalse143@gmail.com
Password: Admin@123
URL:      http://localhost:5173/admin/login
```

> Note: The login form placeholder shows `admin@adsofmoney.com` (for display), but the actual admin account uses `vbhalse143@gmail.com`.

---

## 🪙 Coin Earning System

| Activity | Coins |
|---|---|
| Daily login | 0.5 🪙 |
| Watch ad (bonus) | 0.5 🪙 |
| Watch ad (task claim) | 1 🪙 |
| Complete profile | 2 🪙 |
| Spin wheel (max) | 1 🪙 |
| Refer a friend | 5 🪙 |
| Referral commission | 10% of referee's ad coins |

**Daily limits:** 20 ads max · 10 coins from ads max · 3 spins/day

**Minimum redemption:** 200 coins

---

## 📁 Project Structure

```
adsofmoney/
├── client/src/
│   ├── pages/
│   │   ├── Dashboard.jsx        # Coin overview, quick actions
│   │   ├── DailyTasks.jsx       # Daily task system
│   │   ├── SpinWheel.jsx        # Animated spin wheel
│   │   ├── WatchAds.jsx         # Bonus ad watching
│   │   ├── Referral.jsx         # Referral program
│   │   ├── Wallet.jsx           # Coin wallet
│   │   ├── Transactions.jsx     # History with filters
│   │   ├── Redeem.jsx           # Coin redemption
│   │   ├── Profile.jsx          # Account settings
│   │   ├── admin/               # Full admin panel
│   │   └── legal/               # Privacy, Terms, About, Contact
│   ├── components/layout/
│   │   ├── AppLayout.jsx        # User sidebar layout + Footer
│   │   ├── AdminLayout.jsx      # Admin sidebar layout
│   │   └── Footer.jsx           # Global footer with legal links
│   ├── context/                 # AuthContext, ThemeContext
│   └── services/api.js          # All API calls
│
└── server/
    ├── models/                  # User, Ad, Transaction, Redemption, Referral, ContactMessage, Admin
    ├── controllers/             # auth, ads, tasks, spin, wallet, user, admin, contact
    ├── routes/                  # 8 route files
    ├── middleware/auth.js        # JWT protect + adminProtect
    └── config/seed.js           # DB seeder
```

---

## 🔗 API Reference

### Auth
| Method | Route | Description |
|---|---|---|
| POST | `/api/auth/register` | Register (with optional referralCode) |
| POST | `/api/auth/login` | Login (auto daily-login bonus) |
| POST | `/api/auth/admin/login` | Admin login |
| GET | `/api/auth/me` | Get current user |

### Tasks
| Method | Route | Description |
|---|---|---|
| GET | `/api/tasks` | Get today's tasks + status |
| POST | `/api/tasks/complete` | Complete a task, claim coins |

### Spin
| Method | Route | Description |
|---|---|---|
| GET | `/api/spin/status` | Spins left today |
| POST | `/api/spin` | Spin the wheel |

### Ads
| Method | Route | Description |
|---|---|---|
| GET | `/api/ads` | List active ads |
| POST | `/api/ads/:id/start` | Start watching |
| POST | `/api/ads/:id/complete` | Complete & claim coins |

### Wallet
| Method | Route | Description |
|---|---|---|
| GET | `/api/wallet` | Balance + recent transactions |
| GET | `/api/wallet/transactions` | Paginated history |
| POST | `/api/wallet/redeem` | Submit redemption request |
| GET | `/api/wallet/redemptions` | Redemption history |

### User
| Method | Route | Description |
|---|---|---|
| GET | `/api/users/dashboard` | Dashboard stats |
| GET | `/api/users/referral` | Referral info + history |
| PUT | `/api/users/profile` | Update profile |
| PUT | `/api/users/password` | Change password |

### Contact
| Method | Route | Description |
|---|---|---|
| POST | `/api/contact` | Send contact message |

### Admin (JWT required)
| Method | Route | Description |
|---|---|---|
| GET | `/api/admin/stats` | Platform stats |
| GET | `/api/admin/users` | All users |
| PUT | `/api/admin/users/:id/ban` | Toggle ban |
| POST/PUT/DELETE | `/api/admin/ads/:id` | CRUD ads |
| GET | `/api/admin/redemptions` | Redemption requests |
| PUT | `/api/admin/redemptions/:id` | Approve/reject redemption |
| GET | `/api/admin/messages` | Contact messages |

---

## ✨ Features

### User Features
- JWT register/login with daily login bonus
- Daily task system (4 tasks, resets each day)
- Animated SVG spin wheel (3 spins/day)
- Bonus ad watching (0.5 coins, 30s cooldown)
- Referral program (5 coins invite + 10% commission)
- Coin wallet with full transaction history
- Redemption system (200 coins min, 3 reward types)
- Dark mode toggle
- Mobile-responsive sidebar layout

### Admin Features
- Platform statistics dashboard
- CRUD ad management with coin rewards
- User management + ban/unban
- Redemption approval/rejection with notes
- Contact message inbox with email reply

### Legal Pages
- Privacy Policy (data, referrals, AdMob ready)
- Terms & Conditions (virtual coins disclaimer)
- About (tech stack, features)
- Contact form (stored in MongoDB)

### Security
- JWT authentication (7-day expiry)
- bcrypt password hashing (12 rounds)
- Rate limiting (100 req/15min, 15 auth/15min)
- Session tokens for ad completion verification
- Anti-fraud: daily limits, cooldowns, once-per-ad-per-day
- Input validation

---

## ⚠️ Legal Disclaimer

This is an **academic/demonstration project**. Coins are virtual and have no monetary value. No real money is earned or transferred under any circumstances. Built to demonstrate full-stack development skills.
