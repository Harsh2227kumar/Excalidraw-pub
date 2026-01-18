Step 1: Sign Up for Supabase

Go to https://supabase.com
Click "Start your project" or "Sign In"
Sign up using:

GitHub (recommended)
Google
Email



Step 2: Create a New Project

After logging in, click "New Project"
Fill in the project details:
Name: excalidraw-auth (or any name you prefer)
   Database Password: [Generate a strong password - SAVE THIS!]
   Region: Choose closest to your users
   Pricing Plan: Free tier (perfect for development)
Click "Create new project"
Wait 1-2 minutes for project setup

Step 3: Get Your API Credentials

Once the project is ready, go to Settings (gear icon in sidebar)
Click "API" in the settings menu
You'll see:
    Project URL: https://xxxxxxxxxxxxx.supabase.co
   anon public key: eyJhbGc...very long key...
   service_role key: eyJhbGc...another long key... (keep secret!)


IMPORTANT:

anon key = Safe to use in frontend (use this one)
service_role key = NEVER expose publicly (admin access)


Part 2: Configuring Authentication
Step 1: Enable Email Authentication

Go to Authentication → Providers in the left sidebar
Find "Email" provider
Make sure it's enabled (should be by default)



### **Step 3: Configure Site URL**

1. Go to **Authentication** → **URL Configuration**
2. Set your URLs:
```
Site URL: http://localhost:5173 (for development)
         https://yourdomain.com (for production)

Redirect URLs: 
  http://localhost:5173/**
  http://localhost:5173/auth/callback
  https://yourdomain.com/**


-- Create a table for user profiles
CREATE TABLE public.profiles (
  id UUID REFERENCES auth.users ON DELETE CASCADE PRIMARY KEY,
  full_name TEXT,
  avatar_url TEXT,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT TIMEZONE('utc', NOW()),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT TIMEZONE('utc', NOW())
);

-- Enable Row Level Security
ALTER TABLE public.profiles ENABLE ROW LEVEL SECURITY;

-- Create policies
CREATE POLICY "Users can view their own profile" 
  ON public.profiles 
  FOR SELECT 
  USING (auth.uid() = id);

CREATE POLICY "Users can update their own profile" 
  ON public.profiles 
  FOR UPDATE 
  USING (auth.uid() = id);

-- Create a trigger to automatically create profile on signup
CREATE OR REPLACE FUNCTION public.handle_new_user()
RETURNS TRIGGER AS $$
BEGIN
  INSERT INTO public.profiles (id, full_name, avatar_url)
  VALUES (
    NEW.id,
    NEW.raw_user_meta_data->>'full_name',
    NEW.raw_user_meta_data->>'avatar_url'
  );
  RETURN NEW;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

-- Trigger the function every time a user is created
CREATE TRIGGER on_auth_user_created
  AFTER INSERT ON auth.users
  FOR EACH ROW
  EXECUTE FUNCTION public.handle_new_user();


-- Create a table for storing user drawings
CREATE TABLE public.drawings (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID REFERENCES auth.users ON DELETE CASCADE NOT NULL,
  title TEXT NOT NULL DEFAULT 'Untitled Drawing',
  data JSONB NOT NULL, -- Excalidraw scene data
  thumbnail TEXT, -- Base64 or URL to thumbnail
  is_public BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT TIMEZONE('utc', NOW()),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT TIMEZONE('utc', NOW())
);

-- Enable Row Level Security
ALTER TABLE public.drawings ENABLE ROW LEVEL SECURITY;

-- Create policies
CREATE POLICY "Users can view their own drawings" 
  ON public.drawings 
  FOR SELECT 
  USING (auth.uid() = user_id);

CREATE POLICY "Users can insert their own drawings" 
  ON public.drawings 
  FOR INSERT 
  WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users can update their own drawings" 
  ON public.drawings 
  FOR UPDATE 
  USING (auth.uid() = user_id);

CREATE POLICY "Users can delete their own drawings" 
  ON public.drawings 
  FOR DELETE 
  USING (auth.uid() = user_id);

CREATE POLICY "Anyone can view public drawings" 
  ON public.drawings 
  FOR SELECT 
  USING (is_public = TRUE);

-- Create index for faster queries
CREATE INDEX drawings_user_id_idx ON public.drawings(user_id);
CREATE INDEX drawings_created_at_idx ON public.drawings(created_at DESC);

-- Create function to update updated_at timestamp
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = TIMEZONE('utc', NOW());
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Create trigger to auto-update updated_at
CREATE TRIGGER update_drawings_updated_at
  BEFORE UPDATE ON public.drawings
  FOR EACH ROW
  EXECUTE FUNCTION update_updated_at_column();