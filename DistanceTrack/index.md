---
layout: default
app_order: 3
title: Distance Track
description: Go the Distance, Track, Visualize, Achieve!
product:
  theme: distance
  shelf_summary: See your distance goals add up.
  platforms: iPhone · iPad
  availability: App Store
  eyebrow: Distance Track
  hero_title: Go the distance, then see the story.
  subtitle: A goal tracker for walking, running, and cycling progress.
  app_store_url: https://apps.apple.com/us/app/distance-track/id6476840699
  image: /assets/images/distance-track-hero-900.png
  image_srcset: "/assets/images/distance-track-hero-520.png 520w, /assets/images/distance-track-hero-900.png 900w"
  image_sizes: "(max-width: 980px) 80vw, 520px"
  image_alt: Distance Track running on iPhone
  image_width: 900
  image_height: 872
  media_phone: true
  # Match the phone hero on the single-column shelf so both can reuse one download.
  sizes: "(max-width: 760px) min(100vw - 48px, 440px), 33vw"
  hero_sizes: "(max-width: 900px) min(100vw - 48px, 440px), calc((94vw - 48px) * 0.575)"
  intro_lead: Welcome to Distance Track.
  intro_body: Create a goal, choose the workouts that count toward it, and watch your progress build into a simple visual milestone.
  feature_heading: Progress you can glance at.
features:
  - title: Apple Health integration
    body: Import recent walking, running, and cycling workouts from Apple Health.
  - title: Visual goals
    body: See how close you are to each distance milestone without digging through data.
  - title: iPhone and iPad
    body: Keep your goals close whether you are checking progress on a phone or a larger screen.
  - title: Simple setup
    body: Create goals around the workouts that matter to you and get moving.
  - title: Privacy-focused
    body: Your data stays on your device and/or in your iCloud account.
resources:
  - label: Privacy Policy
    url: /DistanceTrack/privacy
  - label: distance.track@g0ld2k.com
    url: mailto:distance.track@g0ld2k.com
  - label: Mastodon
    url: https://techhub.social/@g0ld2k
---

{% include product_page.html product=page.product features=page.features resources=page.resources %}
