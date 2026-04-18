# 🚀 120-Day Coding Challenge
### JavaScript → Messenger App (with Audio/Video Call)

![Progress](https://img.shields.io/badge/Progress-Day%201%20of%20120-7F77DD?style=flat-square)
![Phase](https://img.shields.io/badge/Phase-1%20of%207-EF9F27?style=flat-square)
![Status](https://img.shields.io/badge/Status-In%20Progress-1D9E75?style=flat-square)

> আমি চ্যালেঞ্জ নিয়েছি — ১২০ দিনে JavaScript থেকে শুরু করে একটি সম্পূর্ণ Real-time Messenger App বানাবো। Audio/Video Call সহ! 💪

---

## 📊 সামগ্রিক অগ্রগতি

```
দিন ১ ░░░░░░░░░░░░░░░░░░░░ দিন ১২০
█░░░░░░░░░░░░░░░░░░░  1% সম্পন্ন
```

| মোট দিন | সম্পন্ন | বাকি | বর্তমান Phase |
|---------|--------|------|--------------|
| 120 | 1 | 119 | Phase 1 — JS Fundamentals |

---

## 📅 দৈনিক লগ

### ✅ দিন ১ — Variables, Data Types, Operators & Conditions
**তারিখ:** ১৮ এপ্রিল ২০২৫

**আজকে যা শিখেছি:**
- `let`, `const`, `var` এর পার্থক্য
- Data Types — `Number`, `String`, `Boolean`, `Null`, `Undefined`
- `typeof` দিয়ে data type জানা
- Comparison Operators — `==`, `===`, `>`, `<`, `>=`, `<=`
- Logical Operators — `&&`, `||`, `!`
- Conditions — `if`, `else if`, `else`
- Ternary Operator — এক লাইনে if/else
- Switch statement

**আজকের Code:**

```javascript
// ১. Variables
let name = "আমার নাম";
const country = "বাংলাদেশ";
console.log(`আমি ${name}, ${country} থেকে`);

// ২. Data Types
let num = 25;
let text = "হ্যালো";
let isTrue = true;
console.log(typeof num);   // "number"
console.log(typeof text);  // "string"

// ৩. Comparison
let a = 10, b = 5;
console.log(a > b);    // true
console.log(a === 10); // true

// ৪. Conditions
let marks = 75;
if (marks >= 80) {
  console.log("A+");
} else if (marks >= 70) {
  console.log("A");
} else {
  console.log("আরও পড়তে হবে");
}

// ৫. Ternary
let age = 20;
let status = age >= 18 ? "প্রাপ্তবয়স্ক" : "অপ্রাপ্তবয়স্ক";
console.log(status);

// ৬. Switch
let day = "শনিবার";
switch(day) {
  case "শনিবার":
  case "রবিবার":
    console.log("ছুটির দিন!");
    break;
  default:
    console.log("কাজের দিন");
}
```

**আজকের অনুভূতি:**
> শুরু করলাম! Variables এবং Conditions এর বেসিক ধারণা পরিষ্কার হয়েছে। `==` এবং `===` এর পার্থক্যটা গুরুত্বপূর্ণ মনে রাখতে হবে।

---

## 🗓️ সম্পূর্ণ রোডম্যাপ

### Phase 1 — JavaScript Fundamentals (দিন ১–১৪)
- [x] দিন ১ — Variables, Data Types, Operators, Conditions
- [ ] দিন ২ — Loops (for, while, do-while)
- [ ] দিন ৩ — Functions
- [ ] দিন ৪ — Scope, Hoisting
- [ ] দিন ৫–৬ — Arrays
- [ ] দিন ৭–৮ — Objects
- [ ] দিন ৯–১০ — DOM Manipulation
- [ ] দিন ১১–১৪ — Mini Projects

### Phase 2 — JavaScript Advanced (দিন ১৫–২৮)
- [ ] দিন ১৫–১৬ — ES6+, Arrow Functions
- [ ] দিন ১৭–১৮ — Promises, async/await
- [ ] দিন ১৯–২০ — Fetch API, JSON
- [ ] দিন ২১–২৪ — Closures, Prototype, Classes
- [ ] দিন ২৫–২৮ — Error Handling, Project

### Phase 3 — Node.js + Express (দিন ২৯–৪২)
- [ ] দিন ২৯–৩৩ — Node.js basics, Express setup
- [ ] দিন ৩৪–৩৮ — REST API, JWT Auth
- [ ] দিন ৩৯–৪২ — Full Auth API Project

### Phase 4 — MongoDB + Mongoose (দিন ৪৩–৫৬)
- [ ] দিন ৪৩–৪৬ — MongoDB basics, Mongoose
- [ ] দিন ৪৭–৫০ — Relations, Validation
- [ ] দিন ৫১–৫৬ — Full Database Project

### Phase 5 — React (দিন ৫৭–৭৭)
- [ ] দিন ৫৭–৬১ — React basics, Components, State
- [ ] দিন ৬২–৬৮ — Hooks, Router, Context
- [ ] দিন ৬৯–৭৭ — Chat UI তৈরি

### Phase 6 — Socket.io + WebRTC (দিন ৭৮–৯৮)
- [ ] দিন ৭৮–৮৩ — Socket.io, Real-time chat
- [ ] দিন ৮৪–৯৮ — WebRTC, Voice & Video Call

### Phase 7 — Final Project + Deploy (দিন ৯৯–১২০)
- [ ] দিন ৯৯–১১৪ — Full Messenger App
- [ ] দিন ১১৫–১২০ — Testing, Deploy

---

## 🛠️ Tech Stack

```
Frontend  →  React.js + Tailwind CSS
Backend   →  Node.js + Express.js
Database  →  MongoDB + Mongoose
Realtime  →  Socket.io
Call      →  WebRTC + simple-peer
Auth      →  JWT + bcrypt
```

---

## 📌 নিয়ম

1. প্রতিদিন কমপক্ষে **১ ঘণ্টা** কোড করব
2. প্রতিদিন এই README আপডেট করব
3. কোনো দিন বাদ দেওয়া যাবে না
4. সমস্যা হলে থামব না — সমাধান খুঁজব

---

*"A journey of a thousand miles begins with a single step."* 🚀
