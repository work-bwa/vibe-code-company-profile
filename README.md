# BuildWithAngga Digital Agency - Company Profile Website

[![BuildWithAngga](https://img.shields.io/badge/BuildWithAngga-Tutorial-blue)](https://buildwithangga.com)
[![TailwindCSS](https://img.shields.io/badge/TailwindCSS-v4-38B2AC)](https://tailwindcss.com)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

## 📖 Tentang Project

Project ini adalah **tutorial lengkap** untuk membuat company profile website modern menggunakan **HTML, TailwindCSS v4, dan Vanilla JavaScript**. Project ini dibuat sebagai bagian dari artikel tutorial di **BuildWithAngga**.

### 🎯 Tujuan Tutorial
- Belajar membuat website company profile yang professional
- Memahami penggunaan TailwindCSS v4 dengan fitur terbaru
- Implementasi JavaScript vanilla untuk interactivity
- Menerapkan prinsip responsive design dan accessibility
- Membuat animasi dan micro-interactions yang smooth

## 🔗 Link Tutorial

**📚 Artikel Tutorial**: [Membuat Company Profile Website dengan TailwindCSS v4](https://buildwithangga.com/tutorial/company-profile-tailwindcss-v4)

*Artikel ini berisi step-by-step tutorial lengkap untuk membuat website ini dari awal hingga selesai.*

## ✨ Fitur Website

### 🎨 Design & UI/UX
- ✅ **Modern Design** - Design professional dengan color palette yang konsisten
- ✅ **Fully Responsive** - Compatible dengan semua device (mobile, tablet, desktop)
- ✅ **Dark Theme Footer** - Footer dengan theme gelap yang elegant
- ✅ **Smooth Animations** - Scroll-triggered animations dan micro-interactions
- ✅ **Professional Typography** - Typography hierarchy yang baik dan readable

### 🧭 Navigation & Layout
- ✅ **Sticky Navigation** - Header navigation yang sticky dengan shadow effect
- ✅ **Mobile Menu** - Hamburger menu untuk mobile devices
- ✅ **Smooth Scrolling** - Navigasi dengan smooth scroll ke section
- ✅ **Logo Animations** - Logo dengan hover effects dan animations

### 📱 Sections
- ✅ **Hero Section** - Landing section dengan powerful headline dan CTA
- ✅ **About Section** - Informasi company dengan team highlights dan statistics
- ✅ **Services Section** - 3 layanan utama dengan pricing dan features
- ✅ **Contact Section** - Form kontak dengan validasi dan contact information
- ✅ **Footer** - Footer lengkap dengan navigation, contact, dan social media

### 🔧 Functionality
- ✅ **Contact Form** - Form dengan client-side validation dan error handling
- ✅ **Social Media Integration** - Floating dan integrated social media buttons
- ✅ **Statistics Counter** - Animated counter untuk achievement statistics
- ✅ **Loading States** - Button loading states dan form submission feedback
- ✅ **Mobile Social Menu** - Expandable social media menu untuk mobile

### 🎯 Interactive Elements
- ✅ **Hover Effects** - Comprehensive hover effects pada semua interactive elements
- ✅ **Click Feedback** - Visual feedback untuk user interactions
- ✅ **Form Validation** - Real-time validation dengan error messages
- ✅ **Success Messages** - User-friendly success dan error notifications

## 🛠 Tech Stack

| Technology | Version | Purpose |
|------------|---------|---------|
| **HTML5** | Latest | Semantic markup dan structure |
| **TailwindCSS** | v4.0 | Modern CSS framework untuk styling |
| **JavaScript** | ES6+ | Interactive functionality dan animations |
| **Heroicons** | v2.0.18 | Professional icon library |

## 🚀 Quick Start

### Prerequisites
- Web browser modern (Chrome, Firefox, Safari, Edge)
- Text editor/IDE (VS Code, Sublime Text, dll)
- Basic knowledge HTML, CSS, dan JavaScript

### Installation

1. **Clone repository**
   ```bash
   git clone https://github.com/buildwithangga/company-profile-tutorial.git
   cd company-profile-tutorial
   ```

2. **Buka project**
   ```bash
   # Buka dengan VS Code
   code .
   
   # Atau buka index.html di browser
   open index.html
   ```

3. **Live Server (Opsional)**
   ```bash
   # Jika menggunakan VS Code Live Server extension
   # Klik kanan pada index.html → Open with Live Server
   ```

## 📁 Project Structure

```
company-profile/
├── index.html          # Main HTML file
├── README.md           # Project documentation
└── assets/             # (Future: Images, additional assets)
    ├── images/         # Company images, team photos, etc.
    └── icons/          # Custom icons (if any)
```

### 🔍 File Overview

- **`index.html`** - Single-page application dengan semua sections, styling (TailwindCSS), dan JavaScript functionality

## 🎨 Design System

### Colors
```css
Primary: #3B82F6 (Blue-500)
Secondary: #1E40AF (Blue-700)
Accent: #2563EB (Blue-600)
Success: #10B981 (Green-500)
Warning: #F59E0B (Amber-500)
Error: #EF4444 (Red-500)
```

### Typography
- **Font Family**: System font stack (Inter, sans-serif)
- **Headings**: Font weight 700-900
- **Body**: Font weight 400-500
- **Line Heights**: Optimized untuk readability

### Breakpoints
```css
sm: 640px    # Small tablets
md: 768px    # Tablets
lg: 1024px   # Small laptops
xl: 1280px   # Desktop
2xl: 1536px  # Large desktop
```

## 🧪 Features Explained

### 1. Responsive Navigation
```html
<!-- Sticky header dengan mobile hamburger menu -->
<header class="bg-white fixed w-full top-0 z-50">
  <!-- Desktop menu dan mobile toggle -->
</header>
```

### 2. Scroll Animations
```javascript
// Intersection Observer untuk smooth animations
const scrollAnimations = {
  init() {
    this.createObserver();
  }
};
```

### 3. Contact Form Validation
```javascript
// Real-time validation dengan error handling
validateField(field) {
  // Validation logic untuk setiap field
}
```

### 4. Social Media Integration
```html
<!-- Floating buttons untuk desktop dan mobile expandable menu -->
<div class="fixed right-6 top-1/2 transform -translate-y-1/2">
  <!-- Social media buttons -->
</div>
```

## 🎓 Learning Outcomes

Setelah mengikuti tutorial ini, Anda akan belajar:

1. **TailwindCSS v4 Advanced**
   - Menggunakan fitur terbaru TailwindCSS v4
   - Custom configuration dan theming
   - Responsive design best practices

2. **JavaScript Modern**
   - ES6+ syntax dan features
   - DOM manipulation yang efficient
   - Event handling dan user interactions

3. **Web Development Best Practices**
   - Semantic HTML struktur
   - Accessibility considerations
   - Performance optimization

4. **UI/UX Implementation**
   - Micro-interactions dan animations
   - User feedback dan error handling
   - Mobile-first responsive design

## 🤝 Contributing

Project ini adalah bagian dari tutorial BuildWithAngga. Jika Anda ingin berkontribusi:

1. Fork repository ini
2. Buat feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push ke branch (`git push origin feature/amazing-feature`)
5. Buat Pull Request

## 📚 Additional Resources

- 📖 [TailwindCSS v4 Documentation](https://tailwindcss.com/docs)
- 🎨 [Heroicons Library](https://heroicons.com)
- 🌐 [MDN Web Docs](https://developer.mozilla.org)
- 🎓 [BuildWithAngga Courses](https://buildwithangga.com/kelas)

## 📝 Tutorial Series

Project ini adalah bagian dari series tutorial BuildWithAngga:

1. **[HTML & CSS Fundamentals](https://buildwithangga.com/tutorial/html-css-fundamentals)** 
2. **[TailwindCSS Complete Guide](https://buildwithangga.com/tutorial/tailwindcss-guide)**
3. **[JavaScript Modern Development](https://buildwithangga.com/tutorial/javascript-modern)**
4. **[Company Profile Website](https://buildwithangga.com/tutorial/company-profile-tailwindcss-v4)** ← **You are here**
5. **[Advanced Frontend Techniques](https://buildwithangga.com/tutorial/advanced-frontend)**

## 📞 Support & Community

- 💬 **Discord Community**: [BuildWithAngga Discord](https://discord.gg/buildwithangga)
- 📧 **Email Support**: hello@buildwithangga.com
- 🐦 **Twitter**: [@buildwithangga](https://twitter.com/buildwithangga)
- 📘 **Instagram**: [@buildwithangga](https://instagram.com/buildwithangga)

## 📄 License

Project ini dibuat untuk keperluan educational dan tutorial. Silakan gunakan untuk belajar dan mengembangkan portfolio Anda.

---

**Made with ❤️ by [BuildWithAngga](https://buildwithangga.com)**

*Bergabunglah dengan ribuan developer yang telah belajar dan berkarir di tech industry bersama BuildWithAngga!*

## 🏆 About BuildWithAngga

**BuildWithAngga** adalah platform pembelajaran programming terpercaya di Indonesia yang telah membantu **50,000+ students** mengembangkan karir di bidang teknologi.

### 🎯 Why Choose BuildWithAngga?

- ✅ **Industry-Ready Curriculum** - Kurikulum yang disesuaikan dengan kebutuhan industri
- ✅ **Expert Instructors** - Mentor berpengalaman dari perusahaan teknologi terkemuka
- ✅ **Hands-on Projects** - Project nyata untuk portfolio yang impressive
- ✅ **Career Support** - Job placement dan career guidance
- ✅ **Community** - Network dengan 50,000+ developers Indonesia

### 📈 Student Success Stories

> *"Berkat BuildWithAngga, saya berhasil mendapat kerja sebagai Frontend Developer di startup unicorn dengan gaji 15jt/bulan!"* - **Andi, Frontend Developer**

> *"Kursus di BuildWithAngga sangat praktikal. Dalam 6 bulan saya sudah bisa freelance dan earning 20jt/bulan."* - **Sari, Fullstack Developer**

### 🚀 Start Your Journey

**[🎓 Lihat Semua Kelas](https://buildwithangga.com/kelas)** | **[💼 Career Track Program](https://buildwithangga.com/career-track)** | **[🆓 Free Resources](https://buildwithangga.com/tutorial)**