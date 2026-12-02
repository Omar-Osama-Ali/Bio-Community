# BIO COMMUNITY — Website

**Where Biology Comes to Life.** Discover. Explore. Experiment.

A static, multi-page educational website built with HTML5, CSS3, and Vanilla JavaScript for GitHub Pages.

## Project contents

- Home, About, Video Library, two individual video pages, The Microscopic World, Community Activities, Privacy & Media Information, and 404 pages.
- Two published educational videos, each with its own detail page, distinct thumbnail, and original MP4 asset.
- Two published video entries; no invented third video or Mitosis placeholder.
- Three authentic microscope images with neutral observation labels. Specimen identity and magnification remain unverified.
- BIO COMMUNITY logo and school logo supplied for the project.
- Responsive navigation, native video playback, accessible image viewer, content loading/error states, reduced-motion support, SEO metadata, sitemap, robots.txt, and llms.txt.
- Footer credit: Created by Omar Osama, linking to the portfolio site.

## Run locally

The website fetches JSON data files, so serve the project over HTTP instead of opening pages with `file://`.

```bash
python -m http.server 8000
```

Then open `http://localhost:8000/`.

## Deploy to GitHub Pages

1. Open the `Bio-Community` repository.
2. Upload the **contents** of this folder to the repository root. Do not upload the enclosing folder as another nested directory.
3. In repository **Settings → Pages**, choose **Deploy from a branch**.
4. Select the deployment branch (usually `main`) and folder `/ (root)`.
5. Save and wait for GitHub Pages to publish.
6. The site is configured for the project-site base path `/Bio-Community/`. Internal paths are resolved relative to each deployed page, so the site remains compatible with a repository subdirectory.

Public URL: https://omar-osama-ali.github.io/Bio-Community/

## Content configuration

All published content and reserved positions are managed in JSON files under `data/`.

### Add a full experiment

1. Add its MP4 to `assets/videos/experiments/` (H.264 MP4 recommended).
2. Add a representative poster to `assets/images/thumbnails/`.
3. Open `data/experiments.json` and replace the next Coming Soon record.
4. Keep a unique `id`; set `status` to `published`; fill the title, description, category, video, thumbnail, and duration.
5. Add only verified objective, materials, procedure, observations, and explanation text. The reusable page is `experiment.html?id=YOUR-ID`.


### Add microscope images

1. Add the original photograph to `assets/images/microscopy/`.
2. Add a record to `data/specimens.json` with a unique ID, neutral name if the specimen is not verified, image path, and accurate description.
3. Add magnification and preparation notes only when confirmed.

### Community activities

The activities page is currently text-led. Add a new activity feature only when authentic, approved documentation is available. Do not add identifiable student media unless the appropriate permissions have been obtained.

## GitHub Pages paths and SEO

- Canonical URLs use the actual deployed site: `https://omar-osama-ali.github.io/Bio-Community/`.
- `robots.txt` points to the project-site `sitemap.xml`.
- The sitemap lists existing public pages and the currently published experiment detail route only.
- The dynamic experiment page updates its canonical URL based on the selected experiment ID and marks unpublished experiment routes `noindex`.
- Relative asset/data paths resolve from the project-site root, not the GitHub account root.

## Media and privacy notes

- Featured video playback uses the supplied original 1920 × 1080 H.264 MP4 with native HTML5 controls, `playsinline`, `preload="metadata"`, and no autoplay.
- Videos are compressed H.264 MP4 files with fast-start metadata. GitHub Pages is suitable for this initial small library but is not a dedicated video CDN; move large future media to an approved external host if the library grows significantly.
- The website has no login, registration, payment, analytics, advertising trackers, or non-essential cookies.
- Confirm school approval and permissions for all identifiable student photographs and videos before public distribution.
- Do not infer scientific facts, experiment results, specimen identities, or magnification values from the supplied media alone.

## QA performed for this delivery

- JavaScript syntax validation.
- JSON parsing for all content files.
- XML parsing for `sitemap.xml`.
- Local path/reference audit for HTML, CSS, JS, JSON, image, poster, and video assets.
- Video stream/duration checks for the published full-length experiment.
- Static responsive/accessibility review of navigation, focus states, touch targets, reduced motion, image viewer controls, and error states.

A live browser-based Lighthouse run and GitHub Pages deployment cannot be claimed from this local package; run those checks after uploading the files to the repository.


## Published videos
- `BIO_COMMUNITY_Original_Video.mp4` — original recording, 1280 × 784, 01:17.
- `BIO_COMMUNITY_YouTube_1920x1080.mp4` — new high-resolution version, 1920 × 1080, 01:41.
Both videos are available on the homepage and in the Experiments library.

## Video thumbnails and card labels

The two published videos use separate, frame-derived thumbnails:
- `assets/images/thumbnails/video-original-thumb.jpg` — Inside the Biology Lab.
- `assets/images/thumbnails/video-microscope-thumb.jpg` — Microscope & Cell Discoveries.

The homepage, video library cards, detail-page video poster, and social preview metadata use the matching thumbnail for each video. Published cards are labelled as BIO COMMUNITY videos rather than different versions of one experiment.


## Published video collection (December 2026)

The current public collection contains two official videos, each with its own page, canonical URL, Open Graph/Twitter preview image, share controls, and related-video link. The planned third video has intentionally been left out until its actual MP4 is supplied.


See `UX_PRINCIPLES_IMPLEMENTATION.md` for the implementation of the 19 additional UX principles.


## Content status

- BIO SHORTS / Reels are intentionally excluded from the current website, despite appearing in earlier brand-deck concepts.
- The main Video Library uses complete cards in a single-column mobile layout, two columns on medium screens, and three columns on wide screens.
- Horizontal scroll snap is reserved for optional featured-content rows, not the main library.


## Image integration
See `IMAGE_INTEGRATION_REPORT.md` for the asset-by-asset placement decisions, intentionally unused assets, optimization notes, and validation scope.
