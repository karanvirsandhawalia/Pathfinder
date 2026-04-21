# PathFinder

A career pathway planning application for University of Toronto Mississauga (UTM) students. Explore 13+ career paths, discover course sequences, browse the full course catalog, and ask/answer course-related questions with AI-powered suggestions.

## Features

### Career Paths
- Explore 13+ curated career paths (Full Stack, Cyber Security, AI/ML, Healthcare, Finance, etc.)
- Save favorite career paths to your profile
- View complete course sequence for each path with prerequisites
- Interactive roadmap visualization

### Course Catalog
- Browse all UTM courses with descriptions
- Filter by course code, name, or department
- View prerequisites and corequisites
- Check course ratings and average grades
- Real-time course availability

### Q&A Forum
- Ask course-related questions
- Get AI-powered answers via Groq API
- Community voting system (upvote/downvote)
- Answer tracking with vote counts
- Delete your own questions and answers
- Vote history saved in browser localStorage

### User Authentication
- Email/password login via Supabase
- Session management
- Protected routes for saved paths
- Personalized question submissions

### Course Reviews
- Submit course reviews and ratings
- Rate courses on difficulty/quality
- View aggregate ratings and grade averages
- Community-driven feedback

## Tech Stack

**Frontend**
- React 18+ with hooks
- Next.js (routing, server-side rendering)
- Tailwind CSS (styling)
- React Context API (state management)

**Backend**
- Supabase (PostgreSQL database, auth, real-time)
- Groq API (LLaMA-based AI for question answering)

**Data**
- Course catalog: PostgreSQL table with prerequisites
- Career paths: JavaScript object mapping careers to course codes
- Q&A: Supabase tables (Pending Questions, Answers)

## Project Structure

```
src/
├── controllers/
│   ├── BrowseCoursesController.jsx   # Course catalog entry point
│   ├── CareerPathsController.jsx     # Career exploration & saving
│   ├── CareerRoadmapController.jsx   # Career roadmap visualization
│   └── QandAController.jsx           # Q&A forum coordinator
│
├── models/
│   ├── useApp.js                     # Main app navigation & view state
│   ├── useAuth.js                    # Supabase authentication
│   ├── useBrowseCourses.js           # Course catalog data
│   ├── useCareerPaths.js             # Career path management
│   ├── useCareerRoadmap.js           # Course prerequisites parsing
│   ├── useQandA.js                   # Q&A forum logic
│   └── useCourses.jsx                # Courses context provider
│
├── views/
│   ├── AuthView.jsx                  # Login/signup page
│   ├── BrowseCoursesView.jsx         # Course catalog UI (2 variants)
│   ├── CareerPaths.jsx               # Career selection UI
│   ├── CareerPathView.jsx            # Single career path view
│   ├── CareerRoadmapView.jsx         # Roadmap display (2 variants)
│   ├── DashboardView.jsx             # Main dashboard with 3 cards
│   ├── OnlandView.jsx                # Onboarding view (locked features)
│   ├── QandAView.jsx                 # Forum UI with voting
│   └── SubmitReviewForm.jsx          # Course review submission
│
├── data/
│   ├── jobPaths.js                   # 13+ career paths with courses
│   └── all_courses_prereq.json       # Course prerequisites data
│
└── supabaseClient.js                 # Supabase config
```

## Core Features Explained

### Career Paths System

Each career path maps to a curated list of 20 courses:

```javascript
jobPaths = {
  "Full Stack": ["CSC108H5", "CSC148H5", ..., "CCT412H5"],
  "AI / Machine": ["CSC108H5", "CSC148H5", ..., "CSC485H5"],
  "Cyber Security": [...],
  // ... 10+ more paths
}
```

Users can:
- Explore all available paths
- Save paths to their account
- View full course sequences with prerequisites
- Click into individual courses for details

### Course Prerequisites Parsing

Prerequisites are stored as nested arrays/objects:

```javascript
// Example structure
{
  "OR": [
    "CSC108H5",
    { "AND": ["CSC148H5", "MAT135H5"] }
  ]
}
```

`useCareerRoadmap` recursively parses this tree and marks which courses are in the career path.

### Q&A Forum with AI

**Flow:**
1. User submits question
2. Groq API generates AI answer using LLaMA-3.3-70b
3. Question saved to Supabase with AI response
4. Community can answer & vote
5. Vote history tracked in localStorage

**AI System Prompt:**
Academic advisor at UTM with knowledge of courses, programs, prerequisites. Direct, concise answers with source pointers.

### Voting System

**Question Voting:**
- Upvote/downvote questions
- Vote state tracked in `voteHistory` (localStorage)
- Votes persisted to Supabase
- Posts auto-sorted by votes descending
- Toggle votes: vote again to undo

**Answer Voting:**
- Same system for individual answers
- Separate `answerVoteHistory`
- Answers sorted by votes within each question

### Undo/Redo on Vote Failure

If vote update fails (RLS policy, network, etc.):
1. Rollback optimistic UI update
2. Restore vote history from old state
3. Show error message with hint about RLS policies

## Key Hooks

| Hook | Purpose |
|------|---------|
| `useApp` | Navigate between views, track career selection |
| `useAuth` | Supabase session management |
| `useCourses` | Context provider for course catalog (pagination, ratings) |
| `useCareerPaths` | Fetch/save user's career paths, toggle explore/edit modes |
| `useCareerRoadmap` | Parse prerequisites, build course details for a path |
| `useBrowseCourses` | Wrapper around `useCourses` for catalog view |
| `useQandA` | Q&A forum state: posts, answers, voting, submission |

## Database Schema (Supabase)

**Courses Table**
```sql
Course Code (string) | Name | Description | Prerequisites_parsed | 
  course_rating_stats (joined)
```

**User Saved Paths**
```sql
user_id (uuid) | career_path (string) | created_at
```

**Pending Questions**
```sql
Id (int) | Name | Question | Time | Data | Votes | ai_answer | user_id
```

**Answers**
```sql
id (int) | question_id | Name | Answer | Time | Data | Votes | user_id
```

**RLS Policies**
- Questions: Public read, authenticated insert
- Answers: Public read, authenticated insert
- User Paths: Authenticated read/write own only

## Setup & Installation

```bash
# Install dependencies
npm install

# Set environment variables
# .env.local
VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_ANON_KEY=your_anon_key
VITE_GROQ_API_KEY=your_groq_api_key

# Run dev server
npm run dev

# Build for production
npm run build
```

## Usage

### Dashboard
- Three main cards: Career Paths, Course Reporting, Q&A
- Click to navigate to each section

### Career Paths
1. Click "Explore Career Paths"
2. Browse available careers
3. Click "Add to My Paths"
4. Click career name to view roadmap
5. See all courses with prerequisites marked

### Browse Courses
- View catalog with search/filter
- Click course for details
- Check ratings and grade averages

### Q&A Forum
1. Enter name and question
2. AI generates initial answer
3. Community can reply
4. Vote on questions & answers
5. Expand questions to see answers

## Deployment

**Vercel (Recommended)**
```bash
vercel deploy
```

## Performance Optimizations

- **Course Pagination** — Fetch 1000 courses per request
- **Context Caching** — CoursesProvider caches all courses
- **Optimistic Updates** — Voting UX feels instant
- **Memoization** — useMemo/useCallback in roadmap builder
- **localStorage** — Vote history persists without DB calls

## Requirements

- Node.js 16+
- npm/yarn
- Supabase project
- Groq API key

## License

Educational purposes.
