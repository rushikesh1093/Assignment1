# Quick Fix: Configure Environment Variables in Vercel Dashboard

## The Issue
The error occurred because `vercel.json` referenced secrets that don't exist yet. Environment variables should be configured in the Vercel dashboard, not in the config file.

## Solution: Add Environment Variables in Vercel Dashboard

### Step 1: Navigate to Environment Variables
1. In your Vercel deployment screen, look for **"Environment Variables"** section
2. Or go to: Project Settings → Environment Variables

### Step 2: Add These Three Variables

Add each of these environment variables:

#### Variable 1: MONGODB_URL
- **Key**: `MONGODB_URL`
- **Value**: `mongodb+srv://dbuser:Userdb@cluster0.3m1j26p.mongodb.net/?appName=Cluster0`
- **Environment**: Select all (Production, Preview, Development)

#### Variable 2: DATABASE_NAME
- **Key**: `DATABASE_NAME`
- **Value**: `master_db`
- **Environment**: Select all (Production, Preview, Development)

#### Variable 3: SECRET_KEY
- **Key**: `SECRET_KEY`
- **Value**: Generate a secure random string (see below)
- **Environment**: Select all (Production, Preview, Development)

### Generate a Secure SECRET_KEY

**Option 1: Use Python** (if you have Python installed)
```bash
python -c "import secrets; print(secrets.token_urlsafe(32))"
```

**Option 2: Use PowerShell**
```powershell
-join ((48..57) + (65..90) + (97..122) | Get-Random -Count 32 | ForEach-Object {[char]$_})
```

**Option 3: Use an online generator**
- Go to: https://randomkeygen.com/
- Copy a "Fort Knox Password" or "CodeIgniter Encryption Key"

### Step 3: Save and Redeploy

1. Click **"Add"** or **"Save"** for each variable
2. After adding all three variables, click **"Deploy"** or **"Redeploy"**

## Visual Guide

```
┌─────────────────────────────────────────┐
│  Environment Variables                   │
├─────────────────────────────────────────┤
│                                          │
│  Key: MONGODB_URL                        │
│  Value: mongodb+srv://dbuser:Userdb@...  │
│  ☑ Production ☑ Preview ☑ Development   │
│  [Add]                                   │
│                                          │
│  Key: DATABASE_NAME                      │
│  Value: master_db                        │
│  ☑ Production ☑ Preview ☑ Development   │
│  [Add]                                   │
│                                          │
│  Key: SECRET_KEY                         │
│  Value: your-generated-secure-key        │
│  ☑ Production ☑ Preview ☑ Development   │
│  [Add]                                   │
│                                          │
└─────────────────────────────────────────┘
```

## Important Notes

⚠️ **MongoDB Atlas Configuration**
Before deploying, ensure MongoDB Atlas allows connections from Vercel:
1. Go to MongoDB Atlas → Network Access
2. Click "Add IP Address"
3. Add `0.0.0.0/0` (allows all IPs)
4. Click "Confirm"

✅ **After Configuration**
Once you've added all environment variables, the deployment should proceed successfully!

## Troubleshooting

**If deployment still fails:**
- Double-check all variable names are EXACTLY as shown (case-sensitive)
- Ensure no extra spaces in values
- Verify MongoDB Atlas network access is configured
- Check Vercel deployment logs for specific errors
