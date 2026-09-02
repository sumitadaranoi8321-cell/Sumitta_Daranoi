# AURA Events - Event Booking System (Supabase Connected)

ระบบจองวันกิจกรรมและงานอีเว้นท์ระดับพรีเมียม (Premium Event Booking System) พร้อมเชื่อมต่อฐานข้อมูลคลาวด์ **Supabase** แบบ Realtime

---

## 🌟 ฟีเจอร์หลัก (Features)

- ⚡ **Supabase Cloud Integration & Realtime Sync**:
  - เชื่อมต่อโปรเจกต์ Supabase (`https://fajrezwlfqpsalholixc.supabase.co`)
  - ซิงก์ข้อมูลกิจกรรม (`events`) และการจองตั๋ว (`bookings`) แบบ Real-time ทันที
  - ระบบ Fallback ทำงานแบบ Offline/Local ได้อัตโนมัติหากยังไม่ได้สร้างตารางในคลาวด์
- 🗄️ **Database Manager & 1-Click SQL Schema**:
  - เมนูตั้งค่าฐานข้อมูลในตัวเว็บ พร้อมปุ่มทดสอบการเชื่อมต่อ (Ping Test)
  - ปุ่ม 1-Click Seed Sample Events ขึ้นฐานข้อมูลคลาวด์
  - โค้ด SQL สำเร็จรูปพร้อมคัดลอกไปรันใน Supabase SQL Editor
- 📅 **ระบบปฏิทินและตารางงาน (Interactive Calendar)**: แสดงกิจกรรม วันที่จัดงาน และสถานะการจอง
- 🎟️ **ระบบจองตั๋ว 4 ขั้นตอน (Multi-Step Booking Flow)**:
  1. เลือกรอบเวลา (Session)
  2. ผังที่นั่งแบบ Interactive (Seating Map) + เลือกแพ็กเกจ/ตั๋ว และบริการเสริม (Add-ons)
  3. กรอกข้อมูลผู้เข้าร่วมงาน + ใส่โค้ดส่วนลดโปรโมชั่น (เช่น `EARLYBIRD`, `AURA500`)
  4. จำลองการชำระเงิน (PromptPay Dynamic QR Code / Virtual Credit Card)
- 📱 **QR Code E-Ticket & iCalendar (.ics)**:
  - สร้างบัตร E-Ticket พร้อม Dynamic QR Code ทันทีหลังจองสำเร็จ
  - ปุ่ม Export ปฏิทิน `.ics` เพื่อนำเข้า Google Calendar / Apple Calendar
  - ปุ่มสั่งพิมพ์ / บันทึก PDF
- ➕ **Host / Create Event**: ผู้ใช้สามารถสร้างกิจกรรมใหม่และเผยแพร่ขึ้นฐานข้อมูลคลาวด์ได้ทันที
- 🎨 **Modern Glassmorphism UI**: ดีไซน์หรูหรา แอนิเมชันลื่นไหล สลับภาษา TH/EN และเปิด/ปิดเสียง Effect ได้

---

## 🚀 การเริ่มต้นใช้งาน (Getting Started)

เปิดไฟล์ `index.html` หรือ `Event Booking System1.html` บนเว็บเบราว์เซอร์ได้ทันที ไม่จำเป็นต้องติดตั้ง Node.js หรือ build process

---

## 🗄️ การตั้งค่า Supabase Database (SQL Schema)

หากต้องการสร้างตารางและเปิดใช้งาน Realtime บน Supabase ให้ไปที่ **[Supabase Dashboard](https://supabase.com/dashboard) ➔ SQL Editor ➔ New Query** แล้วรันคำสั่ง SQL ต่อไปนี้:

```sql
-- 1. สร้างตาราง Events (กิจกรรม)
create table if not exists public.events (
  id text primary key,
  title text not null,
  title_en text,
  category text,
  type text default 'in-person',
  date text,
  time text,
  venue text,
  venue_en text,
  price numeric default 0,
  capacity integer default 100,
  booked integer default 0,
  image text,
  badge text,
  badge_type text,
  has_seating_map boolean default false,
  description text,
  description_en text,
  sessions jsonb default '[]'::jsonb,
  tiers jsonb default '[]'::jsonb,
  addons jsonb default '[]'::jsonb,
  created_at timestamp with time zone default timezone('utc'::text, now()) not null
);

-- 2. สร้างตาราง Bookings (ประวัติการจอง)
create table if not exists public.bookings (
  id text primary key,
  ref_id text unique not null,
  event_id text references public.events(id) on delete cascade,
  event jsonb,
  session text,
  tier jsonb,
  seats jsonb default '[]'::jsonb,
  qty integer default 1,
  addons jsonb default '[]'::jsonb,
  attendee_name text,
  attendee_email text,
  attendee_phone text,
  notes text,
  promo_code text,
  discount numeric default 0,
  payment_method text,
  total numeric default 0,
  created_at timestamp with time zone default timezone('utc'::text, now()) not null
);

-- 3. เปิดระบบ Row Level Security (RLS) & Policies
alter table public.events enable row level security;
alter table public.bookings enable row level security;

drop policy if exists "Allow public read events" on public.events;
drop policy if exists "Allow public insert events" on public.events;
drop policy if exists "Allow public update events" on public.events;
drop policy if exists "Allow public delete events" on public.events;

create policy "Allow public read events" on public.events for select using (true);
create policy "Allow public insert events" on public.events for insert with check (true);
create policy "Allow public update events" on public.events for update using (true);
create policy "Allow public delete events" on public.events for delete using (true);

drop policy if exists "Allow public read bookings" on public.bookings;
drop policy if exists "Allow public insert bookings" on public.bookings;
drop policy if exists "Allow public update bookings" on public.bookings;

create policy "Allow public read bookings" on public.bookings for select using (true);
create policy "Allow public insert bookings" on public.bookings for insert with check (true);
create policy "Allow public update bookings" on public.bookings for update using (true);

-- 4. เปิด Realtime สำหรับทั้งสองตาราง
alter publication supabase_realtime add table public.events;
alter publication supabase_realtime add table public.bookings;
```

---

## 🛠️ เทคโนโลยีที่ใช้ (Tech Stack)

- **Cloud Backend**: Supabase (PostgreSQL, Realtime Subscriptions, REST API)
- **Frontend**: Vanilla JavaScript (ES6+), HTML5, Modern Vanilla CSS Tokens & Glassmorphism
- **Typography**: Google Fonts (*Plus Jakarta Sans*, *Prompt*, *JetBrains Mono*)
- **Libraries**:
  - `@supabase/supabase-js` v2 (CDN)
  - `canvas-confetti` (CDN)
  - `qrcode.js` (CDN)
