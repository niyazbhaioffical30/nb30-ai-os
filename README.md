# 🚀 NB30 Professional AI Workstation

> Enterprise-grade AI platform with Multi-Model Intelligence, Quick Productivity Tools, Notes & Task Management - All in One!

![NB30 Professional](https://img.shields.io/badge/NB30-Professional-gold?style=for-the-badge)
![React](https://img.shields.io/badge/React-19-blue?style=flat-square)
![TypeScript](https://img.shields.io/badge/TypeScript-5.9-blue?style=flat-square)
![Tailwind](https://img.shields.io/badge/Tailwind-4.1-cyan?style=flat-square)

---

## ✨ Features

### 🤖 AI Chat Engine
- **5 Free AI Models** powered by Groq (LLaMA 3.3 70B, LLaMA 3.1 8B, Gemma 2, Mixtral 8x7B, LLaMA 3)
- **Smart Neural Routing** - Automatically selects the best model based on your query
- **Markdown Rendering** with syntax highlighting, code blocks, and line numbers
- **Voice Input** - Speak your prompts using Web Speech API
- **Text-to-Speech** - Listen to AI responses
- **Multi-Session Support** - Manage multiple chat sessions

### 🛠️ Quick Tools Hub
- **QR Code Generator** - Create QR codes for URLs, text, or any data
- **Password Generator** - Secure, customizable password generation
- **Calculator** - Quick mathematical calculations
- **Pomodoro Timer** - Focus productivity timer with notifications
- **Color Converter** - HEX, RGB, HSL color conversions
- **JSON Formatter** - Beautify, minify, and validate JSON
- **Base64 Encoder/Decoder** - Convert text to/from Base64
- **Text Analyzer** - Word count, character count, line count
- **SHA-256 Hash Generator** - Cryptographic hash generation

### 📝 Notes & Tasks
- **Quick Notes** - Create, edit, and organize notes with color coding
- **Todo List** - Task management with completion tracking
- **Local Storage** - All data saved securely in your browser

### 🎨 Premium UI/UX
- **3 Theme Modes** - Professional Dark, Pristine Light, Pure OLED Black
- **PWA Support** - Install as mobile app
- **Responsive Design** - Works on all devices
- **Elegant Animations** - Smooth, professional transitions

### 💼 Monetization Ready
- **Pro Subscription Tiers** - Standard, Professional ($19/mo), Enterprise ($69/mo)
- **SaaS Architecture** - Ready for payment gateway integration

---

## 🚀 Deployment Options

### Option 1: Vercel (Recommended - Free)

1. **Push to GitHub**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin https://github.com/YOUR_USERNAME/nb30-ai.git
   git push -u origin main
   ```

2. **Deploy on Vercel**
   - Go to [vercel.com](https://vercel.com)
   - Click "Import Project"
   - Select your GitHub repository
   - Click "Deploy"
   - Your app is live! 🎉

### Option 2: Netlify (Free)

1. **Build the project**
   ```bash
   npm run build
   ```

2. **Deploy**
   - Go to [netlify.com](https://netlify.com)
   - Drag and drop the `dist` folder
   - Done! 🎉

### Option 3: GitHub Pages (Free)

1. **Install gh-pages**
   ```bash
   npm install -D gh-pages
   ```

2. **Add to package.json scripts**
   ```json
   "predeploy": "npm run build",
   "deploy": "gh-pages -d dist"
   ```

3. **Deploy**
   ```bash
   npm run deploy
   ```

### Option 4: Self-Hosted (VPS/Server)

1. **Build**
   ```bash
   npm run build
   ```

2. **Copy `dist` folder to your server**

3. **Configure Nginx**
   ```nginx
   server {
       listen 80;
       server_name yourdomain.com;
       root /var/www/nb30/dist;
       index index.html;
       
       location / {
           try_files $uri $uri/ /index.html;
       }
   }
   ```

---

## 📱 Mobile App (Play Store / App Store)

### Using Capacitor (Recommended)

1. **Install Capacitor**
   ```bash
   npm install @capacitor/core @capacitor/cli
   npx cap init NB30 com.nb30.app
   ```

2. **Add Android Platform**
   ```bash
   npm install @capacitor/android
   npx cap add android
   ```

3. **Build and Sync**
   ```bash
   npm run build
   npx cap sync
   ```

4. **Open in Android Studio**
   ```bash
   npx cap open android
   ```

5. **Generate Signed APK**
   - In Android Studio: Build > Generate Signed Bundle/APK
   - Follow the wizard to create your keystore
   - Build Release APK

6. **Upload to Play Store**
   - Go to [play.google.com/console](https://play.google.com/console)
   - Create new app
   - Upload your AAB/APK
   - Fill in store listing details
   - Submit for review

### For iOS (App Store)

1. **Add iOS Platform**
   ```bash
   npm install @capacitor/ios
   npx cap add ios
   ```

2. **Open in Xcode**
   ```bash
   npx cap open ios
   ```

3. **Archive and Upload to App Store Connect**

---

## 🔧 Configuration

### Groq API Key (Required for AI)

1. Go to [console.groq.com](https://console.groq.com)
2. Sign up with Google (FREE - no credit card)
3. Create API Key
4. Add key in Settings > API Configuration

### Environment Variables (Optional)

Create `.env` file:
```env
VITE_DEFAULT_API_KEY=your_groq_api_key_here
```

---

## 🛠️ Development

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

---

## 📋 Future Updates

- [ ] Image generation with AI
- [ ] PDF document parsing
- [ ] Voice conversations
- [ ] Team collaboration
- [ ] Cloud sync
- [ ] Custom AI personas
- [ ] API webhooks
- [ ] More productivity tools

---

## 📄 License

MIT License - Feel free to use, modify, and distribute.

---

## 🤝 Support

- 🐛 **Issues**: Open a GitHub issue
- 💬 **Discussions**: Start a discussion
- ⭐ **Star this repo** if you find it useful!

---

Made with ❤️ by NB30 Team
