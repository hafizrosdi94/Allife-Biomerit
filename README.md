# ALLife Quiz Live: setup (free, about 20 minutes)

You need three things: a free Supabase project (the shared data), this index.html (the page), and a free place to host the page (GitHub Pages).

## 1. Supabase (shared data)
1. Go to supabase.com, sign up free, click New project. Pick any name and a database password. Choose a region close to Malaysia (for example Singapore).
2. Open setup.sql in a text editor. Change CHANGE_THIS_SECRET to your own host password (keep the quotes). Save.
3. In Supabase: SQL Editor > New query. Paste the whole setup.sql and click Run. You should see "Success".
4. Project Settings > API (or "Connect"): copy the Project URL and the public key (the "anon" key, or the "publishable" key). Do NOT copy the service_role / secret key.

## 2. Put your Supabase details in the page
Open index.html in a text editor. Near the top, replace
  PASTE_SUPABASE_URL_HERE  with your Project URL (keep the quotes)
  PASTE_SUPABASE_KEY_HERE  with your public key (keep the quotes)
Save.

## 3. Host the page (GitHub Pages)
1. github.com > sign up free > New repository (public) > name it, for example allife-quiz.
2. Add file > Upload files > upload index.html > Commit.
3. Settings > Pages > Build and deployment > Source: Deploy from a branch > Branch: main, folder /root > Save.
4. After a minute the page shows a link like https://YOURNAME.github.io/allife-quiz/

## 4. The two links
- Staff link:  https://YOURNAME.github.io/allife-quiz/
- Host link:   https://YOURNAME.github.io/allife-quiz/#host   (asks for your host password)
Share the staff link only. Staff need no account.

## Before the real session
- Test with the host plus 3 or 4 phones. Run a few questions to the end.
- Open the host link the day before. Free Supabase projects can pause after a period of no use.
- Keep the host tab open and visible during the quiz.
