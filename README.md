# 🔗 URL Shortener

> A simple and efficient URL shortening service built with Node.js, Express, and MongoDB

[![Node.js](https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org/)
[![Express.js](https://img.shields.io/badge/Express.js-404D59?style=for-the-badge)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)

## ✨ Features

- 🚀 **Fast & Efficient** - Convert long URLs to short codes instantly
- 💾 **Persistent Storage** - MongoDB database for reliability
- 🎯 **Simple API** - Easy-to-use REST endpoints
- 🔄 **Redirect Service** - Automatic redirection from short to original URL
- 📊 **Clean UI** - Simple and intuitive interface
- ⚡ **Server-Side Rendering** - Fast page loads with EJS templates

---

## 🎯 How It Works

```
Long URL (https://example.com/very/long/url)
        ↓
   Generate Short Code
        ↓
  Store in MongoDB
        ↓
Short URL (http://localhost:3000/abc123)
        ↓
  Click & Redirect!
```

---

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| Node.js | Runtime Environment |
| Express.js | Web Framework |
| MongoDB | Database |
| Mongoose | ODM for MongoDB |
| EJS | Template Engine |
| ShortID | Unique ID Generation |

---

## 📁 Project Structure

```
URL shortner/
├── model/
│   └── url.js              # MongoDB schema
├── views/
│   ├── index.ejs           # Homepage
│   └── url.ejs             # URL management page
├── node_modules/
├── .env                    # Environment variables
├── .env.example            # Example env file
├── .gitignore             # Git ignore file
├── .nvmrc                 # Node version
├── index.js               # Main server file
├── package.json           # Dependencies
├── package-lock.json      # Lock file
├── vercel.json            # Vercel deployment config
└── README.md              # This file
```

---

## 🚀 Quick Start

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local or Atlas)
- npm or yarn

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/varungupta132/URL_Shortner.git
cd "URL shortner"
```

2. **Install dependencies**
```bash
npm install
```

3. **Set up environment variables**

Create a `.env` file:
```env
PORT=3000
MONGODB_URI=mongodb://localhost:27017/url-shortener
BASE_URL=http://localhost:3000
```

4. **Start MongoDB**
```bash
# If using local MongoDB
mongod
```

5. **Run the application**
```bash
npm start
```

6. **Open in browser**
```
http://localhost:3000
```

---

## 📡 API Endpoints

### 1. Create Short URL

**POST** `/api/shorten`

**Request Body:**
```json
{
  "longUrl": "https://www.example.com/very/long/url"
}
```

**Response:**
```json
{
  "success": true,
  "shortUrl": "http://localhost:3000/abc123",
  "shortCode": "abc123"
}
```

### 2. Redirect to Original URL

**GET** `/:shortCode`

Automatically redirects to the original long URL.

### 3. Get All URLs

**GET** `/api/urls`

Returns list of all shortened URLs.

---

## 💻 Usage Example

### Using cURL:
```bash
curl -X POST http://localhost:3000/api/shorten \
  -H "Content-Type: application/json" \
  -d '{"longUrl":"https://www.example.com/long/url"}'
```

### Using JavaScript (Fetch):
```javascript
fetch('http://localhost:3000/api/shorten', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({
    longUrl: 'https://www.example.com/long/url'
  })
})
.then(response => response.json())
.then(data => console.log(data));
```

---

## 🎨 Screenshots

### Homepage
Simple interface to shorten URLs instantly.

### URL Management
View and manage all your shortened URLs.

---

## 📊 Database Schema

```javascript
{
  longUrl: String,     // Original URL
  shortCode: String,   // Generated short code
  clicks: Number,      // Number of redirects
  createdAt: Date      // Creation timestamp
}
```

---

## 🔧 Configuration

### Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| PORT | Server port | 3000 |
| MONGODB_URI | MongoDB connection string | mongodb://localhost:27017/url-shortener |
| BASE_URL | Base URL for short links | http://localhost:3000 |

---

## 🚀 Deployment

### Deploy to Vercel

1. Install Vercel CLI:
```bash
npm install -g vercel
```

2. Deploy:
```bash
vercel
```

3. Set environment variables in Vercel dashboard

### Deploy to Heroku

1. Create Heroku app:
```bash
heroku create your-app-name
```

2. Add MongoDB addon:
```bash
heroku addons:create mongolab
```

3. Deploy:
```bash
git push heroku main
```

---

## 🛡️ Security Features

- ✅ Input validation
- ✅ XSS protection
- ✅ Rate limiting (can be added)
- ✅ Environment variables for sensitive data

---

## 📈 Future Enhancements

- [ ] Custom short codes
- [ ] QR code generation
- [ ] Analytics dashboard
- [ ] User authentication
- [ ] Expiry dates for URLs
- [ ] Click statistics
- [ ] API rate limiting
- [ ] Custom domains

---

## 🐛 Known Issues

None currently. Report issues on GitHub!

---

## 🤝 Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Open a Pull Request

---

## 📝 License

This project is open source and available for learning purposes.

---

## 👨‍💻 Author

**Varun Gupta**  
B.Tech CSE (AI/ML & IoT) @ GLA University

- GitHub: [@varungupta132](https://github.com/varungupta132)
- Email: guptavarun132@gmail.com

---

## 🙏 Acknowledgments

- Node.js community
- Express.js team
- MongoDB team
- All contributors

---

## ⭐ Show Your Support

Give a ⭐️ if this project helped you!

---

**Made with ❤️ for the developer community**

*Last Updated: June 2026*
