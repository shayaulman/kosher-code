# Kosher Code 👨🏻‍💻

[![Netlify Status](https://api.netlify.com/api/v1/badges/kosher-code/deploy-status)](https://app.netlify.com/sites/kosher-code)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](http://makeapullrequest.com)

Dev resources reviewed by [NetFree](https://netfree.link/) — a curated collection of programming tutorials, courses, blogs, and podcasts suitable for filtered internet users.

🌐 **[View Live Site](https://kosher-code.netlify.app/)**

## 📚 What's Included

- **Video Tutorials** — Curated YouTube playlists and courses
- **Learning Platforms** — Online courses and educational sites
- **Blogs** — Development blogs in Hebrew and English
- **Podcasts** — Tech podcasts for developers
- **YouTube Channels** — Approved programming channels
- **Reddit Channels** — Filtered Reddit communities

## 🚀 Getting Started

### Prerequisites

- Node.js >= 16.0.0
- npm or yarn
- YouTube Data API key (for video metadata)

### Installation

```bash
# Clone the repository
git clone https://github.com/shayaulman/kosher-code.git
cd kosher-code

# Install dependencies
npm install

# Set up environment variables
cp .env.example .env
# Add your GRIDSOME_API_KEY (YouTube Data API key)

# Start development server
npm start
```

The site will be available at `http://localhost:8080`

### Building for Production

```bash
npm run build
```

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

### Adding New Resources

1. Fork the repository
2. Find the appropriate data file in `/data`:
   - `blogs.js` — Blog sites
   - `podcasts.js` — Podcast shows
   - `learningPlatforms.js` — Course platforms
   - `videoTutorials.js` — YouTube tutorials
   - `youtubeChannels.js` — YouTube channels
3. Add your resource following the existing format
4. Submit a pull request

### Resource Format Example

```javascript
{
  name: "Resource Name",
  desc: "Brief description",
  link: "https://example.com",
  hebrew: false,  // true if Hebrew content
  color: "#hexcolor",
}
```

### Guidelines

- All resources must be accessible through NetFree-filtered internet
- Include both Hebrew and English resources when available
- Verify links are working before submitting

For more details, see the [prog.co.il discussion](https://www.prog.co.il/threads/%D7%9E%D7%AA%D7%9B%D7%A0%D7%AA%D7%99%D7%9D-%D7%9E%D7%90%D7%92%D7%A8-%D7%9E%D7%99%D7%95%D7%97%D7%93-%D7%9C%D7%97%D7%95%D7%9E%D7%A8%D7%99-%D7%9C%D7%9E%D7%99%D7%93%D7%94.523947/#post-7357839) (Hebrew).

## 🛠 Tech Stack

- [Gridsome](https://gridsome.org/) — Vue.js static site generator
- [Tailwind CSS](https://tailwindcss.com/) — Utility-first CSS framework
- [Netlify](https://www.netlify.com/) — Hosting and deployment
- [YouTube Data API](https://developers.google.com/youtube/v3) — Video metadata

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

<div align="center">
  <sub>Built with ❤️ for the kosher developer community</sub>
</div>
