# Deploying to Vercel

This guide walks you through deploying your application to Vercel and configuring the necessary environment variables.

## Prerequisites

- A [Vercel account](https://vercel.com/signup)
- Your project repository on GitHub, GitLab, or Bitbucket
- Your environment variables ready (see Environment Setup Guide)

## Deployment Steps

1. **Connect to Vercel**

   - Go to [Vercel Dashboard](https://vercel.com/dashboard)
   - Click "New Project"
   - Import your repository
   - Select the repository you want to deploy

2. **Configure Project**

   - Vercel will automatically detect that you're using Next.js
   - You'll need to modify the build settings to include Prisma migrations
   - In your project settings, navigate to "Build & Development Settings"
   - Update the "Build Command" to include Prisma setup:

   ```bash
   npx prisma generate && npx prisma migrate deploy && next build
   ```

   > **Note**: This command will:
   >
   > 1. Generate Prisma Client
   > 2. Apply any pending migrations to your production database
   > 3. Build your Next.js application

3. **Environment Variables Setup**
   [Previous env vars section remains the same]

4. **Prisma Database Setup**

   - Ensure your production database is ready
   - Your `schema.prisma` file should use environment variables:

   ```prisma
   datasource db {
     provider = "postgresql"
     url      = env("DATABASE_URL")
   }
   ```

   - Add the following to your `package.json`:

   ```json
   {
     "scripts": {
       "postinstall": "prisma generate"
     }
   }
   ```

5. **Update OAuth Settings**
   [Previous OAuth section remains the same]

## Production Database Considerations

1. **Connection Pooling**

   - For serverless deployments, add connection pooling to your `DATABASE_URL`:

   ```plaintext
   DATABASE_URL=postgres://...?pgbouncer=true&connection_limit=1&pool_timeout=20
   ```

2. **Prisma Schema Adjustments**

   - Add the following to your `schema.prisma` for better serverless performance:

   ```prisma
   datasource db {
     provider  = "postgresql"
     url       = env("DATABASE_URL")
     directUrl = env("DIRECT_URL") // Used for migrations
   }
   ```

3. **Environment Variables for Database**
   - Add both connection strings to your Vercel environment variables:
   ```plaintext
   DATABASE_URL=postgres://...?pgbouncer=true&connection_limit=1&pool_timeout=20
   DIRECT_URL=postgres://...  # Direct connection URL without pooling
   ```

## Troubleshooting

[Previous troubleshooting sections remain the same, plus:]

4. **Prisma Related Issues**

   - If migrations fail:

     - Check the build logs for specific migration errors
     - Verify that `DATABASE_URL` has proper permissions for migrations
     - Try running `prisma migrate reset` locally if needed

   - If you see connection errors:
     - Verify your connection pooling settings
     - Check if your database accepts connections from Vercel's IP ranges
     - Ensure your `schema.prisma` matches your production setup

## Useful Commands

```bash
# Deploy with Vercel CLI
vercel

# Deploy to production
vercel --prod

# Pull env variables locally
vercel env pull

# Check Prisma database status
npx prisma migrate status

# Reset database (use with caution)
npx prisma migrate reset
```

## Production Considerations

[Previous sections remain the same, plus:]

- **Database Management**
  - Regularly backup your production database
  - Monitor database connection limits
  - Set up database alerts for high usage
  - Consider using a database proxy for connection pooling
  - Use appropriate database scaling based on your needs

For more detailed information, visit:

- [Vercel Documentation](https://vercel.com/docs)
- [Prisma Deployment Guide](https://www.prisma.io/docs/guides/deployment/deployment-guides/deploying-to-vercel)
