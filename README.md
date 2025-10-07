# Shivangi Stitches Portfolio Website

A beautiful, modern, and responsive portfolio website for Shivangi, a creative designer and founder of "Shivangi Stitches" - specializing in handmade fashion, embroidery, and custom designs.

## 🌸 Features

- **Modern Design**: Elegant, feminine design with pastel pink, cream, lavender, and gold color scheme
- **Responsive Layout**: Mobile-first responsive design that works perfectly on all devices
- **Smooth Animations**: Beautiful animations using Framer Motion
- **Interactive Portfolio**: Filterable portfolio gallery showcasing different types of work
- **Contact Integration**: EmailJS-powered contact form for client inquiries
- **Professional Sections**: Hero, About, Portfolio, Services, Testimonials, and Contact sections

## 🚀 Tech Stack

- **Framework**: Next.js 14 with App Router
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **Animations**: Framer Motion
- **Icons**: Lucide React
- **Email**: EmailJS for contact form
- **Deployment**: Ready for deployment on Vercel, Netlify, or similar platforms

## 📁 Project Structure

```
src/
├── app/
│   ├── layout.tsx          # Root layout with navbar and footer
│   ├── page.tsx           # Main homepage
│   └── styles/
│       └── globals.css    # Global styles and Tailwind imports
├── components/
│   ├── Navbar.tsx         # Navigation component
│   ├── Hero.tsx          # Hero section
│   ├── About.tsx         # About section
│   ├── Portfolio.tsx     # Portfolio gallery with filtering
│   ├── Services.tsx      # Services offered section
│   ├── Testimonials.tsx  # Client testimonials
│   ├── Contact.tsx       # Contact form and information
│   └── Footer.tsx        # Footer with social links
└── types/
    └── index.ts          # TypeScript type definitions
```

## 🛠️ Getting Started

1. **Clone or download the project**
   ```bash
   git clone <repository-url>
   cd shivangi-portfolio
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm run dev
   ```

4. **Open your browser**
   Navigate to `http://localhost:3000` to see the website

## 📧 Contact Form Setup

To make the contact form functional, you'll need to set up EmailJS:

1. **Create an EmailJS account** at [emailjs.com](https://www.emailjs.com/)

2. **Set up a service** (Gmail, Outlook, etc.)

3. **Create an email template** with these variables:
   - `{{from_name}}` - Sender's name
   - `{{from_email}}` - Sender's email
   - `{{message}}` - Message content

4. **Update the Contact component** with your EmailJS credentials:
   ```typescript
   const serviceId = 'your_service_id'
   const templateId = 'your_template_id'
   const publicKey = 'your_public_key'
   ```

## 🎨 Customization

### Colors
The color scheme can be customized in `tailwind.config.js`:
```javascript
colors: {
  'pastel-pink': '#F8BBD9',
  'cream': '#FDF5E6',
  'lavender': '#E6E6FA',
  'soft-gold': '#F4E4BC',
}
```

### Content
- Update personal information in components
- Replace placeholder images with actual photos
- Modify testimonials and portfolio items
- Update contact information and social media links

### Portfolio Items
Add your actual work to the `portfolioItems` array in `Portfolio.tsx`:
```typescript
{
  id: 1,
  title: 'Your Project Title',
  category: 'suits|hoops|craft|accessories',
  description: 'Project description',
  image: '/path/to/your/image.jpg'
}
```

## 📱 Responsive Design

The website is built with a mobile-first approach and includes:
- Responsive typography and spacing
- Touch-friendly navigation
- Optimized images for different screen sizes
- Accessible design patterns

## 🚀 Deployment

The website is ready for deployment on popular platforms:

### Vercel (Recommended)
```bash
npm run build
# Deploy the .next folder to Vercel
```

### Netlify
```bash
npm run build
npm run export  # For static export
# Deploy the out folder to Netlify
```

## 🔧 Development Commands

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run start` - Start production server
- `npm run lint` - Run ESLint

## 📄 License

This project is created for Shivangi and Shivangi Stitches. All rights reserved.

---

**Designed with ❤️ by Shivangi**
