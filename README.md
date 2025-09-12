# 🌐 Social Media App

<p align="center">
  <a href="https://github.com/AmanRai8/social-media-app/stargazers">
    <img src="https://img.shields.io/github/stars/AmanRai8/social-media-app?style=social&label=Stars&color=yellow" alt="Stars">
  </a>
  <a href="https://github.com/AmanRai8/social-media-app/network/members">
    <img src="https://img.shields.io/github/forks/AmanRai8/social-media-app?style=social&label=Forks&color=blue" alt="Forks">
  </a>
  <a href="https://github.com/AmanRai8/social-media-app/issues">
    <img src="https://img.shields.io/github/issues/AmanRai8/social-media-app?color=red" alt="Issues">
  </a>
  <a href="https://github.com/AmanRai8/social-media-app/blob/main/LICENSE">
    <img src="https://img.shields.io/github/license/AmanRai8/social-media-app?color=green" alt="License">
  </a>
</p>

A modern, interactive, full-stack **social media web application** built with **Next.js, React, Prisma, PostgreSQL, and Clerk** for authentication. Users can post content, react with emojis, like posts, comment, and follow other users.

---

## 🎬 Demo

Check out the live demo here:  
[🔗 Social Media App](https://nexo69.vercel.app/)

Animated walkthroughs:

![Feed Animation](https://media.giphy.com/media/your-feed-animation.gif)
![Reactions Animation](https://media.giphy.com/media/your-reactions-animation.gif)
![Comments Animation](https://media.giphy.com/media/your-comments-animation.gif)

---

## ✨ Features

- ✅ User authentication via [Clerk](https://clerk.com/)
- 📝 Create, edit, and delete posts with optional images
- ❤️ Like posts
- 😂 React to posts with multiple emoji types
- 💬 Comment on posts
- 👥 Follow/unfollow users
- 🛎️ Real-time notifications for likes, reactions, and comments
- 📱 Responsive design optimized for desktop and mobile

---

## 🛠️ Tech Stack

| Layer          | Tech                               |
| -------------- | ---------------------------------- |
| Frontend       | Next.js, React, Tailwind CSS       |
| Backend        | Next.js Server Actions, Prisma ORM |
| Database       | PostgreSQL                         |
| Authentication | Clerk                              |
| Deployment     | Vercel / Netlify                   |

---

## 🚀 Installation

1. **Clone the repository**

```bash
git clone https://github.com/AmanRai8/social-media-app.git
cd social-media-app
```

2. **Install dependencies**

```bash
npm install
```

3. **Set up environment variables**

```bash
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
CLERK_SECRET_KEY=your_clerk_secret_key
DATABASE_URL=your_prisma_neon_dB_key
UPLOADTHING_TOKEN=your_uploadthing_token
```

4. **Set up Prisma database**

```bash
npx prisma migrate dev --name init
npx prisma generate

```

5. **Run the development server**

```bash
npm run dev
```

## 🤝 Contributing

Contributions are welcome!

1. Fork the repo
2. Create a new branch (`git checkout -b feature-branch`)
3. Commit changes (`git commit -m "Added new feature"`)
4. Push (`git push origin feature-branch`)
5. Open a Pull Request

## [⬆ Back to Top](#-social-media-app)
