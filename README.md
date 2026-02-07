# 💼 Freelance Rate Calculator

A beautiful, single-page calculator to help freelancers determine what they should charge based on their desired income, expenses, working hours, and target market.

**Live Demo:** [https://freelance-rate-calculator-alpha.vercel.app](https://freelance-rate-calculator-alpha.vercel.app)

## 🎯 Purpose

Help freelancers worldwide (especially in emerging markets like Pakistan, Nigeria, Egypt, and Turkey) calculate realistic and fair rates that account for:
- Desired take-home income
- Business expenses
- Taxes
- Vacation time
- Non-billable hours

## ✨ Features

### Core Calculations
- **Minimum Hourly Rate** - Your break-even point
- **Recommended Hourly Rate** - With 20% buffer for sustainability
- **Project Rates** - Daily, weekly, and monthly rates
- **Annual Breakdown** - Clear view of income, expenses, and taxes

### Smart Features
- **Country-Specific Tax Rates** - Pre-loaded for 11 countries
- **Currency Support** - PKR, NGN, EGP, TRY, USD, GBP, EUR, INR, BDT, PHP
- **Market Comparisons** - See how your rate compares to global platforms
- **Pro Tips** - Context-aware advice for rate negotiation
- **Share Results** - Copy or share your calculated rates
- **Save as PDF** - Print-friendly results

### Supported Countries
🇵🇰 Pakistan (PKR) - 25% tax  
🇳🇬 Nigeria (NGN) - 24% tax  
🇪🇬 Egypt (EGP) - 22.5% tax  
🇹🇷 Turkey (TRY) - 20% tax  
🇺🇸 United States (USD) - 30% tax  
🇬🇧 United Kingdom (GBP) - 20% tax  
🇪🇺 European Union (EUR) - 25% tax  
🇮🇳 India (INR) - 30% tax  
🇧🇩 Bangladesh (BDT) - 25% tax  
🇵🇭 Philippines (PHP) - 25% tax  
🌍 Other

## 🚀 Quick Start

### Option 1: Direct Use
Simply open `index.html` in any modern browser. No installation, no dependencies, no build process.

### Option 2: Deploy to Vercel

1. **Fork or clone this repo**
   ```bash
   git clone https://github.com/cenoa/freelance-rate-calculator.git
   cd freelance-rate-calculator
   ```

2. **Deploy to Vercel**
   ```bash
   vercel
   ```

   Or use the Vercel dashboard:
   - Import the GitHub repository
   - Click "Deploy"
   - Done! ✅

### Option 3: Deploy Anywhere
This is a static HTML file. Deploy to:
- Netlify (drag & drop)
- GitHub Pages
- Cloudflare Pages
- Any web server

## 📖 How It Works

### The Formula

```
Total Revenue Needed = (Desired Income / (1 - Tax Rate)) + Annual Expenses
Minimum Hourly Rate = Total Revenue Needed / Billable Hours Per Year
Recommended Rate = Minimum Rate × 1.2 (20% buffer)
```

### Example Calculation

**Inputs:**
- Country: Pakistan (PKR)
- Desired annual income: ₨3,000,000
- Monthly expenses: ₨50,000
- Billable hours/week: 30
- Vacation days: 20
- Tax rate: 25%

**Working Days:**
- Total days: 365
- Minus weekends: 104
- Minus vacation: 20
- Working days: 241
- Working weeks: 48.2
- Billable hours/year: 1,446

**Calculations:**
- Gross income needed: ₨3,000,000 / 0.75 = ₨4,000,000
- Annual expenses: ₨50,000 × 12 = ₨600,000
- Total revenue: ₨4,600,000
- Minimum hourly: ₨4,600,000 / 1,446 = ₨3,181
- **Recommended hourly: ₨3,817** ✅

## 🎨 Design Philosophy

### Clean & Modern
- Gradient cards for visual hierarchy
- Smooth animations and transitions
- Mobile-first responsive design
- High contrast for accessibility

### Consistent with Cenoa Brand
- Primary color: Indigo (#6366f1)
- Professional typography
- Card-based layout
- Friendly, approachable tone

### Zero Dependencies
- No jQuery, no React, no frameworks
- Pure HTML, CSS, and vanilla JavaScript
- Loads instantly
- Works offline after first load

## 🔧 Customization

### Change Colors
Edit CSS variables in the `<style>` section:

```css
:root {
    --primary: #6366f1;
    --primary-dark: #4f46e5;
    --success: #10b981;
    /* ... */
}
```

### Add New Countries
Update the `countryData` object in JavaScript:

```javascript
'XX': { 
    currency: 'ABC', 
    symbol: '$', 
    taxRate: 25, 
    marketMultiplier: 0.5 
}
```

### Modify Market Rates
Adjust multipliers in `updateMarketComparison()` function.

## 📱 Mobile Support

Fully responsive design:
- Single column layout on mobile
- Touch-friendly inputs
- Optimized for iOS and Android
- Native share functionality on supported devices

## 🌐 SEO & Performance

- Semantic HTML5
- Meta descriptions included
- Fast load time (<50kb total)
- No external requests
- Perfect Lighthouse scores possible

## 🤝 Contributing

Contributions welcome! Ideas for improvement:

- [ ] Add more countries and currencies
- [ ] Currency conversion API integration
- [ ] Save calculations to localStorage
- [ ] Export to Excel/CSV
- [ ] Dark mode toggle
- [ ] Multi-language support
- [ ] Detailed tax brackets by country
- [ ] Industry-specific rate benchmarks

## 📄 License

MIT License - feel free to use, modify, and distribute.

## 💬 Support

Questions? Reach out:
- Website: [cenoa.com](https://cenoa.com)
- GitHub Issues: [Report a bug](https://github.com/cenoa/freelance-rate-calculator/issues)

## 🙏 Acknowledgments

Built to empower freelancers in emerging markets. Special focus on Pakistan, Nigeria, Egypt, and Turkey where freelancing is growing rapidly but rate-setting guidance is limited.

## 📊 Tech Stack

- **HTML5** - Semantic structure
- **CSS3** - Modern layouts (Grid, Flexbox)
- **Vanilla JavaScript** - No dependencies
- **Vercel** - Deployment platform

## 🎯 Use Cases

1. **New Freelancers** - Calculate your first rates
2. **Rate Review** - Check if you're charging enough
3. **Market Research** - Compare with global standards
4. **Client Negotiation** - Justify your rates with data
5. **Business Planning** - Understand revenue requirements

---

**Built with ❤️ by [Cenoa](https://cenoa.com)**  
*Empowering freelancers worldwide*
