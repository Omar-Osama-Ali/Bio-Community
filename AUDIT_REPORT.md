# BIO COMMUNITY — Update Record

## BIO SHORTS / Reels removal
- Removed the BIO SHORTS homepage section and its navigation/footer references.
- Deleted the dedicated `shorts.html` page and Shorts JSON data.
- Removed Shorts rendering, autoplay, intersection-observer, and playback-coordination JavaScript.
- Removed Shorts-specific CSS and responsive layout rules.
- Removed portrait Shorts MP4s and their dedicated thumbnail images from the website package.
- Removed Shorts associations from experiment records and removed the Shorts URL from the sitemap and `llms.txt`.
- Updated experiment detail metadata and removed the related-Shorts panel.
- The original full-length landscape video was subsequently replaced by the supplied 1920 × 1080 featured MP4, which is now the homepage and Experiment 01 source.
- Kept the Community Activities page as a text-led destination; it no longer republishes portrait Shorts as activity cards.

## Remaining focus
Laboratory experiments, the full-length featured educational video, microscopy discoveries, student activities, Biology education, and community learning.


## 27 November 2026 — Supplied featured video integration

- Added the original `BIO_COMMUNITY_YouTube_1920x1080.mp4` to `assets/videos/experiments/` without transcoding or resizing.
- Updated the homepage featured video player and Experiment 01 data record to reference the supplied file.
- Updated duration metadata to 01:41 (101.23 seconds).
- Removed the previous lower-resolution `experiment-01.mp4` asset to avoid an outdated duplicate.
- BIO SHORTS / Reels remain excluded from navigation, homepage, footer, and site content.


## 27 November 2026 — Both supplied videos retained
- Added `BIO_COMMUNITY_Original_Video.mp4` (1280 × 784, 77.34 seconds) as the original recording.
- Retained `BIO_COMMUNITY_YouTube_1920x1080.mp4` (1920 × 1080, 101.23 seconds) as the new version.
- Added two separate accessible video players to the homepage; both videos are also listed in the Experiments library and have individual detail pages.
- Both players use native controls, `playsinline`, and metadata preload; neither autoplays.

## Thumbnail and video-card correction — 27 November 2026

- Created two distinct 16:9 thumbnails from representative frames in the corresponding source videos.
- Assigned the original recording and microscope/cell video separate thumbnail files and cache-busted asset paths.
- Updated homepage video cards, embedded video posters, detail-page posters, and dynamic Open Graph/Twitter preview metadata to use the matching thumbnail.
- Renamed the published cards to `Inside the Biology Lab` and `Microscope & Cell Discoveries` and replaced generic experiment wording with video-specific labels and actions.
- Confirmed unique content IDs and valid local video/thumbnail paths.


## 1 December 2026 — Official two-video collection

- Replaced the generic video labels with the two approved titles and their supplied descriptions, preserving paragraph breaks and punctuation.
- Added a dedicated, crawlable page for each published video under `/videos/`.
- Added distinct 16:9 video thumbnails and separate 1200 × 630 social preview graphics using authentic supplied video imagery and the BIO COMMUNITY identity.
- Updated homepage and video-library cards to show the two videos at equal visual weight, with category labels, excerpts, play indicators, and individual page links.
- Added per-video canonical URLs, Open Graph and Twitter metadata, VideoObject structured data, share controls, and WhatsApp sharing with the title, description, and page URL.
- Updated the sitemap with the two published video URLs only.
- The third video has intentionally not been added; it can be integrated when its MP4 is supplied.
- The BIO SHORTS / Reels feature remains removed.
