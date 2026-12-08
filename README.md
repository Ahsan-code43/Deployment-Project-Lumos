# LUMOS – React Mini Project
LUMOS merupakan website Learning Management System (LMS) sederhana untuk pembelajaran bahasa Inggris. Project ini dibuat sebagai bagian dari Assignment Day 30 – Mini Project React pada Full Stack Web Development Bootcamp Dibimbing.

Link Vercel = https://deployment-project-lumos-5s0c5o3j2-ahsan-4d21.vercel.app/

## 1. Project Overview

Project ini merupakan pengembangan dari mini project React Styling sebelumnya dengan menambahkan integrasi API, daftar mentor, halaman detail mentor, dan pagination.

Aplikasi menggunakan React, Tailwind CSS, React Router, dan DummyJSON sebagai sumber data mentor.

## 2. Features

### Main Features

- **Mentor Listing** – Menampilkan daftar mentor dari DummyJSON API.
- **Mentor Detail** – Menampilkan profil mentor berdasarkan ID.
- **Pagination** – Menampilkan 6 mentor per halaman dengan maksimal 18 mentor pada daftar.
- **Responsive UI** – Mendukung tampilan mobile, tablet, dan desktop.

### Additional Features

- Loading state saat mengambil data dari API.
- Error handling ketika request API gagal.
- Reusable Mentor Card dan Pagination.
- Hover effect sederhana pada card dan tombol.
- Tombol navigasi kembali ke bagian Mentor Kami.
- Disabled button pada batas pagination dan saat loading.

Fitur authentication, authorization, dan operasi tambah, edit, serta hapus data tidak diimplementasikan dalam scope project ini.

## 3. Technology Stack

| Technology | Usage |
|---|---|
| React 19 | Frontend library |
| JavaScript | Application logic |
| Vite | Development server dan build tool |
| Tailwind CSS 4 | Styling dan responsive layout |
| React Router DOM 7 | Client-side routing |
| DummyJSON | REST API integration |
| Oxlint | Code linting |
| Git & GitHub | Version control |

## 4. API Integration

Project ini menggunakan [DummyJSON](https://dummyjson.com/) untuk mengambil data mentor.

**Base URL:** `https://dummyjson.com`

| Method | Endpoint | Description |
|---|---|---|
| GET | `/users?limit=6&skip=0` | Menampilkan 6 mentor pertama |
| GET | `/users?limit=6&skip=6` | Menampilkan 6 mentor berikutnya |
| GET | `/users?limit=6&skip=12` | Menampilkan 6 mentor pada halaman ketiga |
| GET | `/users/:id` | Menampilkan detail mentor berdasarkan ID |

Pagination menggunakan parameter `limit` dan `skip` dari API. Jumlah halaman dihitung berdasarkan total data dengan batas maksimal 18 mentor pada daftar.

Nama, foto, email, nomor telepon, universitas, dan kota diambil dari data simulasi DummyJSON, bukan profil pengajar sungguhan. Role akun tidak ditampilkan karena tidak menunjukkan profesi mentor.

## 5. Project Structure

```text
src/
├── components/
│   ├── Footer.jsx
│   ├── Hero.jsx
│   ├── MentorCard.jsx
│   ├── MentorSection.jsx
│   ├── Navbar.jsx
│   ├── Pagination.jsx
│   └── ProgramSection.jsx
├── data/
│   └── lumosData.js
├── pages/
│   ├── Home.jsx
│   └── MentorDetail.jsx
├── services/
│   ├── api.js
│   └── mentorService.js
├── App.jsx
├── main.jsx
└── style.css

public/
└── assets/
```

Struktur di atas menampilkan file utama yang digunakan dalam aplikasi.

## 6. Installation and Setup

### Prerequisites

- Node.js
- npm
- Git
- Koneksi internet untuk mengakses DummyJSON API

### Clone Repository

```bash
git clone https://github.com/Ahsan-code43/-ASSIGNMENT-Day-30---Mini-Project-React.git
```

### Navigate to Project Directory

```bash
cd ./-ASSIGNMENT-Day-30---Mini-Project-React
```

### Install Dependencies

```bash
npm install
```

### Run Development Server

```bash
npm run dev
```

## 7. Application Routes

| Route | Description |
|---|---|
| `/` | Landing page LUMOS |
| `/mentors/:id` | Halaman detail mentor |

## 8. Learning Implementation

- Functional Components
- Props and Destructuring
- State Management with `useState`
- Side Effects with `useEffect`
- API Integration using Fetch
- Dynamic Rendering with `.map()`
- Conditional Rendering
- React Router and Dynamic Routes
- Reusable Components
- Server-side Pagination
- Component-Based Styling with Tailwind CSS

## 9. Repository

[GitHub Repository – LUMOS](https://github.com/Ahsan-code43/-ASSIGNMENT-Day-30---Mini-Project-React)
