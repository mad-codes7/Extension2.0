# NetAcad Assistant

Minimal Manifest V3 extension for course navigation and AI study assistance.

## Installation
Download the repository ZIP, extract it, open `chrome://extensions`, enable Developer mode, choose Load unpacked, and select the extracted folder.

## Usage
Open a NetAcad course and click Scan course. Visible activity links and progress indicators appear when detected. Select Gemini or Groq, enter your own API key, test the connection, select a returned model and save settings. Paste study material into AI Explain.

## Privacy
API keys are stored locally in trusted extension contexts. Manually entered study text is sent to the selected provider. Provider charges and policies apply. No grades or completion records are modified.

## Limitations
Scanning is heuristic and top-frame only. Embedded frames, custom widgets, mandatory/optional classification, and Packet Tracer are not supported or verified. Live browser and provider testing are required before claiming universal compatibility.

## Live monitor (v1.1)
Start live monitor from the popup to display visible activity links and reported progress as the current page changes. Stop from the overlay or popup. The monitor observes the top-level page and does not survive a full navigation unless restarted. It does not submit answers, change completion records, or claim completion. Embedded frames and live course compatibility remain unverified.
