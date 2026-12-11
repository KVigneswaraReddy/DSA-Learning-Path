# C & DSA Mastery (SNIST)

A static learning site: 50 C problems in 5 levels, hints, solutions, test cases, quizzes and progress tracking.

## Step 1: Publish on GitHub Pages (no coding tools needed)
1. Sign in at github.com. Click **+** then **New repository**.
2. Name it `snist-c-dsa-learning-platform`, choose **Public**, click **Create repository**.
3. On the empty repository page click **uploading an existing file**.
4. Unzip the download (GitHub does not unpack zip files). Select **everything that came out** and drag it into the page.
5. Click **Commit changes**. Check that `index.html` is at the top level of the repository.
6. Open **Settings > Pages**. Under *Build and deployment* choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
7. Wait a few minutes. The site is at `https://YOUR-USERNAME.github.io/snist-c-dsa-learning-platform/`

## Step 2: Test it
Open a problem, reveal hints, write code, mark it Completed, then check the Dashboard.
To preview on your own computer: `python -m http.server` in this folder, then open http://localhost:8000

## Daily updates
**Company problems** rotate automatically: 3 per day from `data/company.json` (30 problems: new for 10 days, then daily revision picks). All released problems stay on the site.
To add more, copy an entry, give it a new `id` above 130 and edit it. No other change is needed.

**LeetCode daily challenge** (title and link) is fetched by a GitHub Action:
1. In the repository, check that `.github/workflows/daily.yml` exists. Uploading by drag and drop can skip folders starting with a dot.
   If it is missing: **Add file > Create new file**, type `.github/workflows/daily.yml` as the name,
   paste the contents of `daily-workflow-copy.txt`, and commit.
2. Open the **Actions** tab, choose **Daily problem**, click **Run workflow**.
3. A green tick means it works; it then runs every morning.

Every unique challenge is kept permanently.

This uses an unofficial LeetCode address. If LeetCode changes or blocks it, the run fails and the rest of the site is unaffected.

## Step 3: Edit content
Problems are in `data/problems.json`, test cases in `data/testcases.json`, quiz questions in `data/quiz.json`.
Edit on GitHub with the pencil icon and commit.

## Compiler (already works)
**Run code** and **Submit** work as soon as the site is published. They use the free public services
Wandbox (wandbox.org), with ce.judge0.com as a backup. No key or server is needed.
These services have no guarantee of uptime or capacity. Test with a few students before a full class or lab session.

## Step 4 (optional): your own Judge0 compiler
1. Get a Judge0 instance: self-host (https://github.com/judge0/judge0) or use a hosted plan.
2. Install Node.js and create a free Cloudflare account.
3. Edit `backend/wrangler.toml`: set `ALLOWED_ORIGIN` and `JUDGE0_URL`.
4. In the `backend` folder run:

        npx wrangler login
        npx wrangler deploy
        npx wrangler secret put CLASS_CODE
        npx wrangler secret put JUDGE0_TOKEN     # self-hosted with a token
        npx wrangler secret put RAPIDAPI_KEY     # only if using RapidAPI

5. In `assets/js/config.js` set `API_URL` to the Worker URL and `USE_OWN_COMPILER: true`.

## Step 5: Connect the AI tutor (Gemini)
1. Create a key at https://aistudio.google.com
2. Create a free Cloudflare account, install Node.js, and set `ALLOWED_ORIGIN` in `backend/wrangler.toml`.
3. In `backend` run `npx wrangler login`, `npx wrangler deploy`, `npx wrangler secret put CLASS_CODE` and `npx wrangler secret put GEMINI_API_KEY`.
4. Set `API_URL` in `assets/js/config.js` to the Worker URL.

## Step 6 (later): Login and faculty dashboard
Not included. Use Supabase or Firebase for login and a database.

## Important limits
- Never commit API keys. Everything in a public repository is visible.
- Solutions, test cases and quiz answers are public, so do not use this site for graded exams.
- Progress is stored per browser, not per student.
- A shared class code is basic protection only. Change it if it leaks and set rate limits in Cloudflare.
