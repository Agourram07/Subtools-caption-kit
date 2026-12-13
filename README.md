# Caption Kit Skill for Creators

A free agent Skill plus interactive kit that gives any AI assistant a caption coach brain: 8 caption style recipes with exact colors and sizes, 5 hook angles, safe zone rules for TikTok, Reels and Shorts, ASS and CSS export templates, and a 60 second pre-post checklist.

**Live demo:** https://subtools.me/kit

**Make the actual captions, free:** https://subtools.me

No account. No watermark. The caption maker processes your video on your own device. Nothing is uploaded.

## Install the Skill

Option 1, permanent skill: copy [SKILL.md](SKILL.md) into your agent skills folder (for example `~/.claude/skills/caption-kit/SKILL.md`, or your agent equivalent). It triggers automatically when you ask about captions, subtitles, hooks, caption styles, or safe zones.

Option 2, one paste: open [prompts/copy-for-claude.md](prompts/copy-for-claude.md), copy the prompt, fill in your video details, and paste it into Claude or ChatGPT. You get a full caption plan for that video.

Then ask things like: "Caption plan for a 30 second money tip for TikTok" or "Which caption style fits a calm podcast clip, and where do I place it for Reels?"

## The interactive kit

Prefer clicking to prompting? The same recipes live in a free web page. Try caption styles live on a phone preview, download the preset, build your hook, and check the safe zone before you post: https://subtools.me/kit

## What is inside

- **Style playground.** Pick one of 8 caption styles, type your own words, and watch the highlight move word by word on a 9:16 phone preview. Tune size, height and highlight color. Toggle word animation and all caps.
- **8 style recipes.** Bold Highlight, Big Stroke, Minimal Podcast, Karaoke Words, Neon Gaming, Clean Documentary, Amber Boxes and Purple Pop. Each card lists the colors, font direction, size and position for 1080x1920, and what the style works best for.
- **Copy and download.** Copy a recipe as text, copy the CSS, copy the ASS style line, or download an `.ass` preset and a sample `.srt` file. Files are generated in your browser.
- **Hook builder.** Type your topic and get 5 ready hooks, one per angle: Mistake, Money, Secret, Before and after, and List. Copy one or copy all. A reference grid of 10 hook formulas sits below it.
- **Safe zone checker.** See where TikTok, Reels and Shorts put their buttons and text, move the caption height slider, and get a clear Safe or Danger status. Includes a snap to safe height button and a comparison table.
- **60 second checklist.** 8 checks to run before posting, with a progress bar, copy and reset.

## Screenshot

The page opens on a dark hero with a big "Free Caption Kit for Creators" headline and a phone preview. Below it, the style playground shows your words lighting up word by word inside a phone frame, with style chips and sliders beside it. Recipe cards, the hook builder, the safe zone phone mock and the checklist follow in one scrolling page.

## Use it

Open `index.html` in any browser. That is all. The whole kit is one self contained HTML file with inline CSS and JavaScript, no build step and no dependencies.

To host your own copy, fork this repo and turn on GitHub Pages for the main branch, or drop `index.html` on any static host.

## Fork it

Forks and pull requests are welcome. Good additions: new style recipes, new hook formulas, safe zone updates when platforms move their buttons, and translations.

If you build on it, a credit link back to https://subtools.me is appreciated.

## About SubTools

SubTools is a free caption and subtitle toolkit for creators. Auto captions from video, entirely in your browser. No upload, no account, no watermark. This kit is the free companion page: the styles, hooks and safe zones you need before you export.

Found a bug or have an idea? Email hello@subtools.me

## License

MIT. See [LICENSE](LICENSE).
