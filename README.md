# MUNAtlas — Discover. Connect. Debate.

MUNAtlas is a static HTML5 platform for discovering Model United Nations (MUN) conferences, reading and writing delegate reviews, and participating in community discussions via **Tea Vlog**.

Initial launch hub: **Ahmedabad, India**.

## Technology Stack

- **HTML5** only (`<style>` and `<script>` embedded inside each HTML file)
- **No** external CSS or JS files, **no** npm, **no** build tools, **no** frameworks
- **localStorage** for demonstration persistence

## Pages

- `index.html` — Homepage with hero search, upcoming & featured MUNs, Ahmedabad spotlight, Tea Vlog preview
- `explore.html` — Conference discovery with multi-filter sidebar, mobile filter toggle, and sorting
- `mun-details.html` — Individual conference details, official links, reviews, and related discussions
- `tea-vlog.html` — Reddit-inspired community feed with categories, voting, sorting, and post editor
- `discussion.html` — Individual discussion thread with nested replies
- `reviews.html` — 5-category star rating & review system
- `add-mun.html` — Conference submission form (enters pending approval state)
- `contact.html` — Organiser promotion, listing updates, and partnership inquiries

## Deploying to GitHub Pages

1. **Create a GitHub repository**: Go to GitHub and create a new public repository (e.g., `MUNAtlas`).
2. **Upload files**: Upload all `.html` files and `README.md` to the root of the repository.
3. **Enable GitHub Pages**: Open **Settings → Pages** in your repository.
4. **Select branch & folder**: Under *Build and deployment*, choose **Deploy from a branch**, select `main` (or `master`), and set the folder to `/ (root)`. Click **Save**.
5. **Access your site**: GitHub will publish your site at `https://<your-username>.github.io/MUNAtlas/`.
6. **Updating the website**: Commit and push any updated `.html` files to `main`; GitHub Pages will automatically redeploy.

## Optional Supabase Configuration (Production)

Currently, MUNAtlas runs in **Demonstration Mode** using browser `localStorage`. To enable shared accounts, persistent reviews, Tea Vlog posts, voting, and admin-approved conference submissions:

1. Create a free project at [supabase.com](https://supabase.com).
2. Create tables for `conferences`, `reviews`, `posts`, and `comments` with Row Level Security (RLS) policies.
3. Include the Supabase JS CDN (`@supabase/supabase-js`) in the `<head>` of your HTML files and initialize it using your **public `anon` key** only (never expose `service_role` keys in frontend code).
