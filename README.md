# RedFlag Radar 🚩

AI that reads *between the texts*. Specially built for Gen Z to provide dating tips, suggestions, and instant relationship clarity powered by AI.

## Project Overview
RedFlag Radar is a validation landing page designed to test the market demand for an AI-powered relationship analysis tool. It features:
- **Waitlist Signup**: Early access registration for users.
- **Market Validation Survey**: Collecting user pain points and pricing preferences.
- **Supabase Integration**: Real-time data collection for waitlist and survey responses.

## Tech Stack
- **Frontend**: HTML5, CSS3 (Modern UI with animations), Vanilla JavaScript.
- **Backend/Database**: Supabase (PostgreSQL).
- **Fonts**: Space Mono & DM Serif Display via Google Fonts.

## Setup Instructions

### 1. Database Configuration
This project uses Supabase for data collection. 
1. Create a project at [supabase.com](https://supabase.com).
2. Create the following tables:
   - `waitlist` (Columns: `id`, `email`, `created_at`)
   - `survey_responses` (Columns: `id`, `frequency`, `frustrations`, `pricing`, `top_feature`, `additional`, `created_at`)
3. Set up RLS policies to allow `INSERT` for `anon` users.

### 2. Connect the Landing Page
Update the following constants in `validation_landing_page.html`:
```javascript
const SUPABASE_URL = 'YOUR_SUPABASE_URL';
const SUPABASE_ANON_KEY = 'YOUR_SUPABASE_ANON_KEY';
```

## License
MIT
