# N8N AI Automation SaaS

> A modern AI-powered workflow automation platform built with Next.js 15, React 19, and a powerful tech stack. Create, manage, and execute automated workflows with AI integrations.

![Application Screenshot](/public/placeholder.png "Application Screenshot")
![Application Screenshot](/public/placeholder-2.png "Application Screenshot")

## 🚀 Features

- **Modern Stack**: Built with Next.js 15 and React 19
- **Authentication**: Secure auth system with better-auth (GitHub & Google OAuth)
- **Visual Workflow Editor**: Build workflows with a visual node-based editor using React Flow
- **AI Integrations**: Connect with OpenAI, Anthropic (Claude), and Google Gemini
- **Trigger Support**: Manual triggers, HTTP requests, Google Forms, and Stripe webhooks
- **App Integrations**: Discord and Slack integrations for notifications
- **Real-time Execution**: Powered by Inngest for reliable workflow execution
- **Credentials Management**: Securely store and manage API credentials
- **Subscription Management**: Polar.sh integration for subscriptions
- **Modern UI**: Built with Radix UI components and TailwindCSS
- **Responsive Design**: Works seamlessly on desktop and mobile
- **Dark Mode**: Built-in theme support via next-themes
- **Charts & Analytics**: Execution analytics with Recharts
- **Form Handling**: Robust forms with react-hook-form and Zod validation
- **Error Monitoring**: Sentry integration for error tracking

## 🛠️ Tech Stack

- **Framework**: Next.js 15, React 19
- **Styling**: TailwindCSS, CVA, tailwind-merge
- **UI Components**: Radix UI, Lucide Icons, cmdk
- **Database**: Prisma ORM with PostgreSQL
- **Authentication**: better-auth
- **Forms**: react-hook-form, Zod
- **API Layer**: tRPC with TanStack Query
- **Workflow Editor**: React Flow (@xyflow/react)
- **AI SDK**: Vercel AI SDK (ai)
- **Background Jobs**: Inngest
- **Subscriptions**: Polar.sh
- **Analytics**: Recharts
- **Error Tracking**: Sentry
- **Development**: TypeScript, Biome (linting/formatting)

## 📂 Project Structure

```
src/
├── app/                    # Next.js app directory
│   ├── (auth)/            # Authentication routes (login, signup)
│   ├── (dashboard)/       # Dashboard routes
│   │   ├── (editor)/      # Workflow editor
│   │   └── (rest)/        # Other dashboard pages
│   └── api/               # API routes
│       ├── auth/          # Auth endpoints
│       ├── inngest/       # Inngest functions
│       ├── trpc/          # tRPC router
│       └── webhooks/      # Webhook handlers
├── components/            # Reusable components
│   ├── react-flow/        # Flow editor components
│   └── ui/                # UI components library
├── features/              # Feature modules
│   ├── auth/              # Authentication feature
│   ├── credentials/       # Credentials management
│   ├── editor/            # Workflow editor
│   ├── executions/        # Workflow executions
│   ├── subscriptions/     # Subscription management
│   ├── triggers/          # Trigger handlers
│   └── workflows/         # Workflow management
├── hooks/                 # Custom React hooks
├── inngest/               # Inngest functions and channels
├── lib/                   # Utility functions
└── trpc/                  # tRPC setup and routers
prisma/                    # Database schema and migrations
public/                    # Static assets
```

## ⚡ Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/KayqueGoldner/nodebase-n8n-ai-automation-saas-nextjs.git
   cd nodebase-n8n-ai-automation-saas-nextjs
   ```

2. **Install dependencies**
   ```bash
   pnpm install
   ```

3. **Set up environment variables**
   Create a `.env` file with your configuration (see Environment Variables section below)

4. **Set up the database**
   ```bash
   pnpm prisma generate
   pnpm prisma db push
   ```

5. **Run the development server**
   ```bash
   pnpm dev
   ```
   Open [http://localhost:3000](http://localhost:3000) with your browser.

6. **Run all services (dev server + Inngest)**
   ```bash
   pnpm dev:all
   ```

## 🔐 Environment Variables

Create a `.env` file in the root with the following:

```env
# app
NEXT_PUBLIC_APP_URL=http://localhost:3000

# database
DATABASE_URL=

# better-auth
BETTER_AUTH_SECRET=
BETTER_AUTH_URL=http://localhost:3000
GITHUB_CLIENT_ID=
GITHUB_CLIENT_SECRET=
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=

# ai providers
GOOGLE_GENERATIVE_AI_API_KEY=
OPENAI_API_KEY=
ANTHROPIC_API_KEY=

# sentry
SENTRY_AUTH_TOKEN=

# polar (subscriptions)
POLAR_ACCESS_TOKEN=
POLAR_SUCCESS_URL=http://localhost:3000

# encryption
ENCRYPTION_KEY=
```

## 📜 Available Scripts

- `pnpm dev` - Run development server with Turbopack
- `pnpm build` - Build for production
- `pnpm start` - Start production server
- `pnpm lint` - Run Biome linter
- `pnpm format` - Format code with Biome
- `pnpm inngest:dev` - Run Inngest dev server
- `pnpm dev:all` - Run all services concurrently (uses mprocs)

## 🤝 Contributing

1. Fork this repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to your branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request
