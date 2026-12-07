# How to install this profile design

1. Create a repo named exactly **`Yoga-DataEngineer-2696`** (same as your username), public.
2. Upload the contents of this folder into it (README.md, `profile/`, `.github/`). Keep the folder structure.
3. In `README.md`, replace the placeholder links (`YOUR_EMAIL@gmail.com`, `YOUR_LINKEDIN`, `YOUR_LEETCODE`, `YOUR_GFG`, `YOUR_HACKERRANK`, `YOUR_DOCKERHUB`) with your real URLs. Also fix the `?q=` repo search links if you renamed your projects.
4. In `profile/render.py`, adjust anything you want personalised:
   - `roles` — the typing headlines in the header
   - `chips` — the three lines under your name
   - `RINGS` — the three tech-stack rings
   - `REPOS` — the four project cards
   - `P` (in the "coding" function) — the learning-roadmap card
   - `LINKS` — the contact buttons (order + labels); file names are generated from labels, so update `README.md` if you change labels
5. Go to **Actions** in the repo, enable workflows, and run **Render profile cards** manually once. It will commit animated cards with your real stats (the `GITHUB_TOKEN` is provided automatically).
6. Run **Contribution snake** once too — it creates the `output` branch with the snake animation. You can then embed it in your README with:
   ```html
   <img src="https://raw.githubusercontent.com/yogatech-dataengineer/yogatech-dataengineer/output/github-contribution-grid-snake-dark.svg" />
   ```
7. Both workflows then refresh automatically on a schedule — you never touch it again.

## Local preview

```bash
pip install fonttools pillow
python profile/render.py        # animated cards (needs GITHUB_TOKEN for real data)
STATIC=1 python profile/render.py   # final-frame only
```

## Credits

Design system and renderer adapted from [lohithadamisetti123](https://github.com/lohithadamisetti123) — charcoal + tangerine animated SVG cards.
