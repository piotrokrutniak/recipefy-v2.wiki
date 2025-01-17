# Environment Setup Guide

This document outlines the environment variables required to run the project. Create a `.env` file in the root directory of your project and configure the following variables:

## Authentication Configuration
| Variable | Description | Example |
|----------|-------------|---------|
| `GOOGLE_CLIENT_ID` | Client ID from Google OAuth credentials | `123456789-example.apps.googleusercontent.com` |
| `GOOGLE_CLIENT_SECRET` | Client Secret from Google OAuth credentials | `YYYYYY-xxxxxxxxxxxxxxxxxxxx` |
| `NEXTAUTH_URL` | The base URL of your application | `http://localhost:3000` |
| `NEXTAUTH_SECRET` | Secret key for NextAuth.js sessions | Generate a random string |

## API Configuration
| Variable | Description | Example |
|----------|-------------|---------|
| `NEXT_PUBLIC_BACKEND_URL` | URL for backend API endpoints | `http://localhost:3000/api` |

## Database Configuration
| Variable | Description | Example |
|----------|-------------|---------|
| `DATABASE_URL` | PostgreSQL connection string | `postgresql://postgres:example@localhost:5432/mydb?schema=public&connection_limit=5&pool_timeout=2` |

## Image Upload Configuration
| Variable | Description | Example |
|----------|-------------|---------|
| `CLOUDINARY_CLOUD_NAME` | Your Cloudinary cloud name | `recipefy` |
| `CLOUDINARY_UPLOAD_PRESET` | Cloudinary upload preset name | `default` |

## Setup Instructions

1. **Google OAuth Setup**:
   - Go to the [Google Cloud Console](https://console.cloud.google.com)
   - Create a new project or select an existing one
   - Enable the Google OAuth API
   - Create credentials (OAuth client ID)
   - Copy the Client ID and Client Secret to your `.env` file

2. **NextAuth Setup**:
   - Set `NEXTAUTH_URL` to your application's base URL
   - Generate a secure random string for `NEXTAUTH_SECRET`
   - You can generate a secure string using: `openssl rand -base64 32`

3. **Database Setup**:
   - Install PostgreSQL locally or use a hosted service
   - Update the `DATABASE_URL` with your database credentials
   - The current configuration includes:
     - Connection limit: 5
     - Pool timeout: 2 seconds

The db connection pooling is key for the app to work properly on the dev setup due to how hot reloading affects prisma.

4. **Cloudinary Setup**:
   - Create a [Cloudinary account](https://cloudinary.com)
   - Get your cloud name from the dashboard
   - Create or use the default upload preset
   - Add these credentials to your `.env` file