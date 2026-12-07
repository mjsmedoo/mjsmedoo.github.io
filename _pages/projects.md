---
title: "Projects"
permalink: /projects/
---

A selection of the apps and tools I've been building. Most of them started as "I need this myself" and grew from there.

## Android

<div class="project-grid">
  <div class="project-card">
    <h3>Battery Info</h3>
    <p>Live battery details (health, temperature, voltage, charge rate) with a floating overlay and a home-screen widget that always show the same numbers.</p>
    <span class="stack">Java · Android widgets · Overlays</span>
    <div class="stack"><a href="https://play.google.com/store/apps/details?id=medo.batteryinfo" target="_blank" rel="noopener">Get it on Google Play</a></div>
  </div>
  <div class="project-card">
    <h3>ClipCut</h3>
    <p>A simple video editor: import clips, trim them, and export one combined video, all on the phone.</p>
    <span class="stack">Kotlin · Media3 Transformer</span>
    <div class="stack"><a href="https://play.google.com/store/apps/details?id=medo.clipcut" target="_blank" rel="noopener">Get it on Google Play</a></div>
  </div>
  <div class="project-card">
    <h3>Gallery</h3>
    <p>A fast photo and video gallery with its own thumbnail cache and smooth scrolling through large libraries.</p>
    <span class="stack">Java · MediaStore</span>
    <div class="stack"><a href="https://play.google.com/store/apps/details?id=medo.Gallery" target="_blank" rel="noopener">Get it on Google Play</a></div>
  </div>
  <div class="project-card">
    <h3>ToneSet</h3>
    <p>Pick any audio file and set it as the ringtone, notification sound or alarm in a couple of taps.</p>
    <span class="stack">Java · MediaStore · Storage Access Framework</span>
    <div class="stack"><a href="https://play.google.com/store/apps/details?id=medo.ToneSet" target="_blank" rel="noopener">Get it on Google Play</a></div>
  </div>
  <div class="project-card">
    <h3>Code Scanner</h3>
    <p>A fast, private QR and barcode scanner and generator. It suggests the right action for each code (open a link, join Wi-Fi, add a contact) and keeps a scan history on the device. No ads, no tracking.</p>
    <span class="stack">Java · CameraX · ML Kit · ZXing</span>
    <div class="stack"><a href="https://play.google.com/store/apps/details?id=medo.codescanner" target="_blank" rel="noopener">Get it on Google Play</a></div>
  </div>
  <div class="project-card">
    <h3>Brightness</h3>
    <p>Precise screen-brightness control from one compact panel, with presets, a slider, an auto mode and four home-screen widgets. The screen never dims while you adjust, so you always see the real brightness.</p>
    <span class="stack">Java · Android widgets · System settings API</span>
    <div class="stack"><a href="https://play.google.com/store/apps/details?id=medo.brightness" target="_blank" rel="noopener">Get it on Google Play</a></div>
  </div>
</div>

## Windows

<div class="project-grid">
  <div class="project-card">
    <h3>Windows Suit</h3>
    <p>Finds duplicate pictures (by visual similarity) and duplicate files (by hash), and cleans Windows cache folders, QR Generator & Scanner.</p>
    <span class="stack">C# · WPF · .NET 9</span>
    <div class="stack"><a href="https://drive.google.com/drive/folders/1X2MZyPy4rLgmx4LzZqW1NcF-YPtJT-G5" target="_blank" rel="noopener">Get it on Google Drive</a></div>
  </div>
  <div class="project-card">
    <h3>Batch File Renamer</h3>
    <p>Rename hundreds of files at once with previews, patterns and undo. Also ported to macOS.</p>
    <span class="stack">C# · WPF · Avalonia</span>
  </div>
</div>

## What I try to do in every project

- **Ask for as few permissions as possible**, and explain why each one is needed.
- **Keep data on the device**: no tracking, no unnecessary network calls.
- **Handle failure cleanly**: a half-written file should never replace a good one.

These habits line up closely with the DevSecOps ideas I'm studying; see my [DevSecOps notes]({{ "/devsecops/" | relative_url }}).
