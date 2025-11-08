# Instagram Redirect Page

A simple HTML page that helps users open content in their default browser instead of Instagram's in-app browser.

## Features
- Beautiful, responsive design
- Detects Instagram's in-app browser
- Redirects users to their default phone browser
- Works on both Android and iOS

## How to Deploy on Render

1. **Create a GitHub Repository**
   - Go to [GitHub](https://github.com) and create a new repository
   - Upload these files to the repository

2. **Deploy on Render**
   - Go to [Render.com](https://render.com) and sign up/login
   - Click "New +" and select "Web Service"
   - Connect your GitHub account
   - Select the repository you just created
   - Configure the service:
     - **Name**: instaredirect (or any name you like)
     - **Environment**: Node
     - **Build Command**: `npm install`
     - **Start Command**: `npm start`
     - **Plan**: Free
   - Click "Create Web Service"

3. **Get Your Link**
   - Once deployed, Render will give you a URL like: `https://instaredirect.onrender.com`
   - Use this link in your Instagram bio!

## Alternative: Deploy Without GitHub

If you don't want to use GitHub, you can also:
- Use Render's "Deploy from Git" option with a public repo
- Or use alternatives like Vercel, Netlify (even easier - just drag and drop!)

## Local Testing

To test locally:
```bash
npm install
npm start
```

Then visit `http://localhost:3000`

