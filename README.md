# BlogAdham

A modern full-stack blog platform built with Next.js. Browse published articles on the homepage, sign in to manage your own posts, and share your writing with the world.

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Installation](#installation)
- [Usage](#usage)
- [Contributing](#contributing)
- [Live Demo](#live-demo)
- [Contact Me](#contact-me)

## Overview

**BlogAdham** is a personal blogging application that lets authenticated users create, publish, and manage blog posts while visitors can browse all articles on a responsive, card-based homepage.

The app is built on the **Next.js App Router** with **React 19**, styled with **Tailwind CSS** and **shadcn/ui**, backed by **PostgreSQL** via **Prisma**, and secured with **Kinde** authentication. Server actions handle post creation, and pages use incremental static regeneration for fast, up-to-date content.

## Features

- **Public blog feed** — Grid layout of latest posts with title, excerpt, cover image, author info, and publish date
- **Individual post pages** — Full article view with hero image, author avatar, and formatted content
- **User authentication** — Sign up, log in, and log out powered by Kinde
- **Author dashboard** — View and manage all posts you have published
- **Create posts** — Server-side form to add a title, content, and cover image URL
- **Protected routes** — Middleware guards dashboard and create pages for authenticated users only
- **Loading states** — Skeleton placeholders while blog posts are fetched on the homepage
- **Responsive design** — Mobile-friendly layout from navigation to post cards

## Installation

### Prerequisites

- [Node.js](https://nodejs.org/) 18 or later
- [npm](https://www.npmjs.com/) (or yarn, pnpm, bun)
- A [PostgreSQL](https://www.postgresql.org/) database
- A [Kinde](https://kinde.com/) account and application

### Steps

1. **Clone the repository**

   ```bash
   git clone https://github.com/Adhamxiii/adhamzblog.git
   cd adhamzblog
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Configure environment variables**

   Create a `.env` file in the project root:

   ```env
   DATABASE_URL="postgresql://USER:PASSWORD@HOST:PORT/DATABASE"
   KINDE_CLIENT_ID="your_kinde_client_id"
   KINDE_CLIENT_SECRET="your_kinde_client_secret"
   KINDE_ISSUER_URL="https://your-subdomain.kinde.com"
   KINDE_SITE_URL="http://localhost:3000"
   KINDE_POST_LOGOUT_REDIRECT_URL="http://localhost:3000"
   KINDE_POST_LOGIN_REDIRECT_URL="http://localhost:3000/dashboard"
   ```

4. **Set up the database**

   ```bash
   npx prisma db push
   ```

5. **Start the development server**

   ```bash
   npm run dev
   ```

   Open [http://localhost:3000](http://localhost:3000) in your browser.

## Usage

| Command         | Description                          |
| --------------- | ------------------------------------ |
| `npm run dev`   | Start the dev server with Turbopack  |
| `npm run build` | Create a production build            |
| `npm run start` | Run the production server            |
| `npm run lint`  | Run ESLint                           |

### App routes

| Route                 | Description                              |
| --------------------- | ---------------------------------------- |
| `/`                   | Homepage — all published blog posts      |
| `/post/[id]`          | Single post detail page                  |
| `/dashboard`          | Your posts (requires authentication)     |
| `/dashboard/create`   | Create a new blog post                   |

### Creating a post

1. Sign up or log in from the navbar.
2. Go to **Dashboard** and click **Create Post**.
3. Fill in the title, content, and cover image URL.
4. Submit the form — you are redirected to the dashboard and the homepage is revalidated.

## Contributing

Contributions are welcome. To get started:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature-name`
3. Commit your changes: `git commit -m "Add your feature"`
4. Push to the branch: `git push origin feature/your-feature-name`
5. Open a Pull Request against the `main` branch

Please keep changes focused, follow the existing code style, and run `npm run lint` before submitting.

## Live Demo

> Replace the URL below with your deployed application once it is live.

**[View Live Demo](https://your-demo-url.vercel.app)**

You can deploy this project to [Vercel](https://vercel.com) or [Render](https://render.com). Remember to set all environment variables in your hosting provider's dashboard and run database migrations against your production PostgreSQL instance.

## Contact Me

**Adham**

- GitHub: [@Adhamxiii](https://github.com/Adhamxiii)
- Email: [adhamxiii22@gmail.com](mailto:adhamxiii22@gmail.com)
- Repository: [github.com/Adhamxiii/adhamzblog](https://github.com/Adhamxiii/adhamzblog)
