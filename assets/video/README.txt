Hero background videos
======================
The four Azryon Play section pages use Pexels-hosted MP4 clips as their
background videos. The HTML points directly to Pexels video CDN files so the ZIP
stays lightweight; an internet connection is required for the video backgrounds.

  index.html       -> User-selected Pexels clip (video ID 36096869)
                     https://www.pexels.com/video/36096869/
                     4K (3840 x 2160) | 24 fps (as indicated by the CDN rendition)
                     The exact download URL supplied for the Home hero is used directly.
  watch.html       -> Existing Home hero space/Earth footage (moved from index.html)
                     https://www.pexels.com/video/34707820/
                     4K (3840 x 2160) | 30 fps
  immersive.html   -> Pexels: Woman Wearing Virtual Reality Headset
                     https://www.pexels.com/video/woman-wearing-virtual-reality-headset-7547584/
                     Creator: SHVETS production | 4K | 9 seconds
  simulators.html  -> Pexels: A Woman Fixing Trouble Inside The Spacecraft
                     https://www.pexels.com/video/a-woman-fixing-trouble-inside-the-spacecraft-7664768/
                     Creator: Mikhail Nilov | 1080p | 20 seconds

The Home and Watch hero clips were swapped as requested. The Home page now uses the exact Pexels video selected by the site owner (video ID 36096869). The supplied download URL resolves to a 4K 3840 x 2160 MP4 rendition at 24 fps. The source page preview and creator details were not available to verify during this update; confirm the clip content and current Pexels license/credit details before republishing.

The existing hero video loader respects reduced-motion preferences and data-saver
settings; if a video cannot load, the static dark hero background remains as the
fallback. The Azryon Games page (games.html) was intentionally left unchanged.

Hero rendering note (November 2026): the Home, Simulators, Immersive and Watch
heroes use a single video layer. Their former canvas hero animations were removed
to prevent overlapping layers. Each video fades in only after playback starts and
a decoded frame is available; reduced-motion/data-saver users keep the static dark
fallback.
