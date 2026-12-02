# Dubbodu Privacy Policy

## Overview
Dubbodu is an independent campus companion application developed by Team Navishka for students and campus residents.

This repository hosts the static privacy policy page (`index.html`) published for the application.

## Policy Principles & Architecture
- **On-Device Permissions**: GPS location and orientation/gyroscope motion sensor capabilities are processed in real-time on the device and never transmitted or saved remotely.
- **Google Sign-In & Firebase Authentication**: Collects user email, display name, and Firebase UID for campus access control, authenticated Cloudflare Worker CDN requests, and abuse prevention.
- **Device Metadata & Diagnostics**: Collects Android ID, Firebase Installation ID, OS/hardware metadata, app version, and 24-hour asset request diagnostics in Cloud Firestore and Firebase Analytics (analytics deferred until consent).
- **No Ads or Data Selling**: No third-party ad networks, commercial tracking SDKs, or data brokers are integrated.
- **Third-Party Processors**: Google Firebase / Google Play Services, Cloudflare Workers & R2 (CDN asset delivery + token/ban verification over HTTPS), and Open-Meteo (campus weather at fixed coordinates).

## Recent Updates
- **2 December 2026**: Updated `index.html` to disclose Google Sign-In (`email`, `display_name`, `uid`), device/app metadata (`android_id`, `installation_id`, OS/hardware, app version), 24-hour request diagnostics, Firebase Analytics, Cloudflare Workers & R2, Open-Meteo, and account/data deletion instructions; added dedicated `delete-account.html` for Google Play Console Data Safety.
