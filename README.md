# Kisan Saathi – किसान साथी

**Your farming partner, just one voice away.**

Kisan Saathi is a multilingual, voice-first AI assistant for small and marginal farmers in India. Farmers ask out loud, in Hindi, Bhojpuri or Punjabi, about mandi prices, weather, government schemes and farming practices, and hear a short, simple answer back.

**Live site:** https://avnkkit.github.io/kisan-saathi/

## What's in the prototype

- Landing page covering the problem, target users, how it works, features, impact, roadmap and business model
- A working voice demo:
  - **Listen:** tap the mic and speak (browser speech recognition; works best in Chrome)
  - **Understand:** answers mandi price, weather, scheme, fertiliser and pest questions, with follow-ups like "aur aalu ka?"
  - **Speak:** replies in an Indian Hindi voice installed on the device, with a female / male voice choice
  - Languages: हिन्दी, भोजपुरी, ਪੰਜਾਬੀ · Areas: Patna, Lucknow, Hisar, Ludhiana

> Mandi prices and weather in the demo are **sample data dated 30 Nov 2026**, not live. The full product will use Agmarknet and a weather API, and always state the market, date and source.

## Run locally

It's a single static page, no build step:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000. Voice input needs a browser with speech recognition (Chrome or Edge) and microphone permission.

## Tech

HTML, CSS and vanilla JavaScript · Web Speech API (speech recognition + speech synthesis) · Google Fonts (Baloo 2, Mukta, Yatra One)
