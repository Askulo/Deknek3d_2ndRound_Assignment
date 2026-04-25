# Round2 Auth App

A modern authentication application built with Next.js 15 and Supabase, featuring user login, signup, and protected dashboard functionality.

## 🚀 Features

- **User Authentication**: Secure login and signup with Supabase
- **Protected Routes**: Middleware-based route protection for authenticated users
- **Dashboard**: Private dashboard accessible only to authenticated users
- **OAuth Callback**: Support for social login callback handling
- **Session Management**: Server-side session management with Supabase SSR
- **Responsive Design**: Modern UI with CSS styling

## 📋 Tech Stack

- **Frontend Framework**: [Next.js 15.3.1](https://nextjs.org)
- **React**: 19.1.0
- **Authentication**: [Supabase](https://supabase.com)
- **Supabase Libraries**: 
  - `@supabase/supabase-js` (2.49.4)
  - `@supabase/ssr` (0.5.2)
- **Styling**: CSS
- **Hosting**: Vercel (configured)

## 📦 Prerequisites

- Node.js 18+ and npm/yarn
- Supabase account and project
- Environment variables set up (see Configuration)

## 🔧 Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd round2-auth-app-source
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables** (see Configuration section below)

4. **Start the development server**
   ```bash
   npm run dev
   ```

   Open [http://localhost:3000](http://localhost:3000) in your browser.

## ⚙️ Configuration

Create a `.env.local` file in the root directory with your Supabase credentials:

```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
```

**Where to find these values:**
- Go to your [Supabase Project Dashboard](https://app.supabase.com)
- Click on "Settings" → "API"
- Copy the Project URL and Anon Key

## 📁 Project Structure

```
round2-auth-app-source/
├── app/
│   ├── auth/
│   │   └── callback/
│   │       └── route.js          # OAuth callback handler
│   ├── dashboard/
│   │   ├── page.js               # Dashboard page (protected)
│   │   └── LogoutButton.js        # Logout component
│   ├── login/
│   │   └── page.js               # Login page
│   ├── signup/
│   │   └── page.js               # Signup page
│   ├── globals.css               # Global styles
│   ├── layout.js                 # Root layout
│   └── page.js                   # Home/landing page
├── lib/
│   ├── supabase.js               # Client-side Supabase config
│   └── supabase-server.js        # Server-side Supabase config
├── middleware.js                 # Route protection middleware
├── next.config.js                # Next.js configuration
├── package.json                  # Dependencies and scripts
├── vercel.json                   # Vercel deployment config
└── .env.local                    # Environment variables (not in git)
```

## 🔐 Authentication Flow

1. **Unauthenticated User Flow:**
   - User visits the app
   - If accessing `/dashboard`, redirected to `/login`
   - User can login or navigate to `/signup`
   - After successful authentication, redirected to `/dashboard`

2. **Authenticated User Flow:**
   - User is on `/dashboard` (protected route)
   - User can click logout to sign out
   - After logout, redirected to login page

3. **Middleware Protection:**
   - `middleware.js` intercepts all requests
   - Checks if user is authenticated
   - Redirects based on auth state and requested route

## 📝 Key Files

### `middleware.js`
- Handles route protection using Supabase SSR
- Redirects unauthenticated users from `/dashboard` to `/login`
- Redirects authenticated users away from login/signup pages

### `lib/supabase.js`
- Client-side Supabase configuration
- Used in browser components

### `lib/supabase-server.js`
- Server-side Supabase configuration
- Used in server components and API routes

### `app/dashboard/LogoutButton.js`
- Logout component for authenticated users

## 🚀 Available Scripts

- `npm run dev` - Start development server (http://localhost:3000)
- `npm run build` - Build for production
- `npm start` - Start production server

## 🌐 Deployment

### Deploy to Vercel

1. Push your code to GitHub
2. Connect your repository to [Vercel](https://vercel.com)
3. Set environment variables in Vercel dashboard:
   - `NEXT_PUBLIC_SUPABASE_URL`
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY`
4. Deploy automatically on push

## 🔒 Security Considerations

- Never commit `.env.local` to version control
- Use `.env.local` for local development only
- Set environment variables in your hosting platform (Vercel, etc.)
- Supabase handles password hashing and encryption
- Session tokens are managed via secure cookies

## 📚 Additional Resources

- [Next.js Documentation](https://nextjs.org/docs)
- [Supabase Authentication Docs](https://supabase.com/docs/guides/auth)
- [Supabase SSR with Next.js](https://supabase.com/docs/guides/auth/auth-helpers/nextjs)
- [Next.js Middleware](https://nextjs.org/docs/app/building-your-application/routing/middleware)

## 📄 License

This project is private and proprietary.

## 🤝 Support

For issues and questions, contact the development team.
