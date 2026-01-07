# AI Code Assistant - Setup Guide

## Overview
A production-ready web-based code editor with integrated AI assistant for real-time debugging and code explanations.

## Features
- Monaco Editor with syntax highlighting and auto-indent
- AI-powered code help and error explanations
- Save and load code snippets
- Clean, responsive UI

## Setup Instructions

### 1. OpenAI API Key Configuration

To enable the AI assistant feature, you need to add your OpenAI API key:

1. Get your API key from [OpenAI Platform](https://platform.openai.com/api-keys)
2. In your Supabase project dashboard, go to: **Project Settings → Edge Functions → Secrets**
3. Add a new secret:
   - Name: `OPENAI_API_KEY`
   - Value: Your OpenAI API key

### 2. That's It!

The application is fully configured and ready to use. All other environment variables are automatically set up.

## How to Use

1. **Write Code**: Use the Monaco editor on the left to write JavaScript code
2. **Ask AI**:
   - Type a question in the input box at the bottom
   - Or simply click "Ask AI" to get an explanation of your code
3. **Save Snippets**: Click "Save Snippet" to store your code
4. **Load Snippets**: Click "Snippets" to view and load previously saved code

## Resume Bullet Points

You can use these for your resume:

- Built a web-based live code editor with integrated AI assistant for real-time debugging and code explanations
- Implemented context-aware AI help using OpenAI API by analyzing user-written code and errors
- Developed full-stack architecture using React, Node.js, Supabase Edge Functions, and PostgreSQL
- Designed a clean, responsive developer-focused UI using TailwindCSS and Monaco Editor

## Tech Stack

- **Frontend**: React, TypeScript, TailwindCSS
- **Editor**: Monaco Editor
- **Backend**: Supabase Edge Functions (Deno)
- **Database**: Supabase (PostgreSQL)
- **AI**: OpenAI GPT-3.5 Turbo
