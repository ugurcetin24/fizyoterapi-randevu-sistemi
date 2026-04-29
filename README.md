# FizyoStüdyo — Randevu Sistemi

A single-file appointment management system built for physiotherapy studios. No backend, no dependencies — just open `index.html` in a browser.

## Features

### 3 Views

**📱 Editör (Admin Panel)**
- Weekly calendar grid (Monday–Sunday, 09:00–18:00, 30-minute slots)
- Click any empty slot to instantly create an appointment at that time
- Color-coded appointment cards by status (green = confirmed, amber = pending, red = cancelled)
- 60-minute services span 2 slots visually
- Click any appointment card to view details, change status, or delete
- Lunch break (12:00–12:30) blocked off automatically
- Today's column highlighted in the calendar
- Week navigation with previous/next arrows
- Stats bar: today's appointments, weekly total, confirmation rate, today's revenue

**🌐 Web Sitesi (Landing Page)**
- Customer-facing marketing page inside a browser mockup
- Hero section with CTA buttons
- Features section (expert team, easy booking, modern equipment)
- Services grid with pricing
- Contact info (address, hours, phone)
- Promotional CTA section

**🎯 Tam UI (Customer Booking)**
- Full booking flow inside a browser mockup
- Step 1: Select a service
- Step 2: Pick a date (current week)
- Step 3: Pick an available time slot (booked slots are greyed out)
- Step 4: Enter name, phone, and optional notes
- Submitted bookings appear immediately in the Editör view with "Beklemede" status

### Services

| Service | Duration | Price |
|---|---|---|
| Manuel Terapi | 60 min | 600 TL |
| Elektroterapi | 30 min | 300 TL |
| Ultrason Terapisi | 30 min | 250 TL |
| Masaj Terapisi | 60 min | 500 TL |
| Egzersiz Terapisi | 60 min | 400 TL |
| İlk Değerlendirme | 30 min | 350 TL |

### Data & Storage

- All data is stored in `localStorage` — no server required
- Pre-loaded with 13 sample appointments spread across the current week
- Data persists across page refreshes and browser restarts
- Conflict detection prevents double-booking the same slot

## How to Use

### Setup
1. Download or clone this repository
2. Open `index.html` in any modern browser — no install needed

### Managing Appointments (Editör)

**Create an appointment**
- Click any empty slot on the calendar, or click **+ Yeni Randevu** in the top right
- Fill in the customer name, phone, service, date, time, and optional notes
- Choose status: Onaylandı (confirmed) or Beklemede (pending)
- Click **Kaydet** — the calendar updates instantly

**View or edit an appointment**
- Click any appointment card on the calendar
- A detail popup shows full info: customer, service, date, time, price, notes
- Use the status buttons to move it between Onaylandı / Beklemede / İptal Edildi
- Click **Sil** to permanently delete it

**Navigate weeks**
- Use the **‹** and **›** arrows to move between weeks
- Click **Bu Hafta** to jump back to the current week

**Today's sidebar**
- Shows all of today's appointments in chronological order
- Past appointments are dimmed
- The next upcoming appointment is highlighted with a purple border
- Shows available slot count and estimated daily revenue

### Customer Booking (Tam UI)
1. Switch to the **🎯 Tam UI** tab
2. Select a service from the grid
3. Choose a date from the current week
4. Pick an available time (grey = already booked)
5. Enter name, phone, and optional complaint notes
6. Click **Randevu Oluştur** — the booking is saved with "Beklemede" status and immediately visible in the Editör

### Reset Data
To clear all appointments and reload the sample data, run this in the browser console:
```js
localStorage.removeItem('fizyo_r'); location.reload();
```

## Tech Stack

- Vanilla HTML / CSS / JavaScript — zero frameworks
- Google Fonts (DM Sans)
- localStorage for persistence
- Single file: `index.html`
