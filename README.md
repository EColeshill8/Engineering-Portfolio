# Elias Coleshill’s engineering portfolio

I put this site together to show what I’ve worked on in mechatronics, robotics, and embedded systems. In each project, I explain what I was trying to solve, what I worked on, and what I learned when I built or tested it. I also call out where I worked with a team and where a project is still in progress.

You can browse all twelve projects in the gallery. If you’re looking for a place to start, the Baker Bot page has a clip of my jaw and eyelid bench test and an interactive exploded view of the head. The weather lights page has a simulator you can use to see how the forecast changes the light pattern. [Visit my portfolio](https://eliascoleshill.ca/)

## Run the site locally

This is a static Astro site. I use **Node 24** and **pnpm 11.25.0**, the same versions used by the GitHub Actions workflow. Run these from the repository folder.

```sh
pnpm install --frozen-lockfile
pnpm dev
```

Open the local URL printed in the terminal. It’s usually [127.0.0.1:4321](http://127.0.0.1:4321/). The dev server updates the preview as you edit the source.

To check what will actually be deployed, build and verify the site, then preview the result.

```sh
pnpm build
pnpm verify
pnpm preview --port 4322
```

The build writes the static site to `dist/`. The images, models, videos, and résumé needed for the build are already in the repository.

## Where I make changes

| File or folder | What I keep there |
| --- | --- |
| [Project data](src/data/projects.ts) | Project order, summaries, case-study text, photos, and related projects. The first three entries are featured. |
| [Shared site data](src/data/site.ts) | My name, contact links, and the `href()` helper for internal links. |
| [Home](src/pages/index.astro) and [About](src/pages/about.astro) | My introduction, background, timeline, and personal photos. |
| [Case-study template](src/pages/projects/%5Bslug%5D.astro) | The page layout shared by the projects. |
| [Site styles](src/styles/global.css) and [browser scripts](src/scripts/) | Layout, typography, navigation, galleries, video, and CAD controls. |
| [Public assets](public/) | Web-ready photos, models, videos, fonts, and my [résumé](public/files/Elias_Coleshill_Resume.pdf). |

The gallery and case studies read from the same project data. Each new project needs its own slug and a list of related projects. If I add or remove a project, I update the expected case-study count in [the site verifier](scripts/verify-site.mjs). I use `href()` so internal links work on my custom domain and under a GitHub Pages repository path.

## Photos, CAD, and video

I keep my original files in a separate, ignored `Portfolio Content/` folder. When I update the site, I prepare smaller web copies and commit those. These commands are for replacing media on my machine when the original files are available.

- **Photos.** I use Pillow and run `python scripts/prepare-media.py "Portfolio Content"` after updating the filename mapping in [the image script](scripts/prepare-media.py). It writes 640 px and 1400 px WebP copies and updates the [image manifest](src/data/media.json).
- **CAD.** For a full conversion I use Python 3.12, install the native converter with `python -m pip install --target .tools/cad-native --no-deps cadquery-ocp-novtk==7.8.1.1.post1`, then run `pnpm convert:cad`. The pipeline converts the original geometry into three Meshopt-compressed GLBs. The [web model manifest](src/data/models-web.json) records the settings and geometry counts.
- **Baker Bot head.** The order and travel of individual parts are defined in [the explosion script](scripts/head-explosion.mjs). The head separates in stages as you scroll, so you can see how the jaw and eyelid assemblies fit inside the shell. To regenerate just the head with the CAD sources available, I use `node scripts/prepare-cad.mjs baker-head-exploded` and run the collision check.
- **Video.** I use Pillow and FFmpeg to make the silent MP4s and posters with [the Baker Bot script](scripts/prepare-project-video.py) and [the RI3D script](scripts/prepare-ri3d-video.py). I pass the FFmpeg executable to the RI3D script with `--ffmpeg`. The Baker Bot script also accepts it or finds FFmpeg on PATH. The Baker Bot clip shows the head moving on the bench. RI3D has a prototype test clip and a separate team reveal video.
- **Reference media.** I credit the FIO logo and the BotBrawl photos and video in [Media credits](MEDIA-CREDITS.md). The combat robotics page identifies the competition footage and photos of other teams.

The weather lights simulator uses the [display calculations](src/lib/weather-engine.mjs) from my firmware. You can change the forecast, cloud cover, and playback speed to see how they affect the colours. I label the screen glow and randomized effects as approximations.

## How I publish it

GitHub Actions builds and deploys the site when I push to `main`. The [deployment workflow](.github/workflows/deploy.yml) installs locked dependencies, builds the site, runs `pnpm verify`, and publishes `dist/` to GitHub Pages. The workflow takes the origin and base path from the Pages configuration. My domain is registered with Porkbun, and GitHub Pages serves it over HTTPS. [View deployment runs](https://github.com/EColeshill8/Engineering-Portfolio/actions/workflows/deploy.yml)

I check visitor stats in Cloudflare Web Analytics. The analytics script is included in production through the shared page layout. I use the manually installed script with my existing Porkbun DNS and GitHub Pages setup.

## What I check before publishing

`pnpm verify` checks the built pages, internal links, image variants, metadata, and media files. It also tests video playback behaviour, CAD loading and collision checks, and the weather simulator’s calculations and controls. For visual or interactive changes, I check the affected page in a browser as well.

I keep the detailed [verification notes](VERIFICATION.md), [launch checklist](LAUNCH-CHECKLIST.md), and [editing and media handbook](portfolio-implementation-handbook.md) in this repository.
