# RAY Photo Booth

A photo and 15-second video booth in one file, `index.html`. No build step.

- Run locally: `python3 -m http.server`, then open http://localhost:8000
- Publish: GitHub Pages, deploy from the `main` branch (the camera needs https).
- Sample photos (optional): add `samples/1.jpg` to `6.jpg`, using only photos you may publish.
- Google login (optional): fill in `SUPABASE_URL` and `SUPABASE_KEY` (publishable key only). Never commit a secret or service-role key.
