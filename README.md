# 🍲 Pressure Cooker Whistle Counter

A simple mobile-friendly web app that listens to your pressure cooker and automatically counts the number of whistles.

**Live App → [chinmayaananda.github.io/Whistle-Counter](https://chinmayaananda.github.io/Whistle-Counter/)**

---

## How to Use

1. Open the app link in **Chrome** (Android) or **Safari** (iPhone)
2. Press **▶ Start** and allow microphone permission when asked
3. Place your phone near the pressure cooker
4. The app will automatically count each whistle
5. Press **⏹ Stop** when done

---

## How It Works

The app uses your phone's microphone to listen for loud, sustained sounds. A sound is counted as a whistle only if it lasts **between 2 and 10 seconds** — so short noises like coughs, claps, or finger snaps are automatically ignored.

### Adjusting the Threshold
- Watch the **mic level bar** while cooking
- Move the **threshold slider** so the white line sits just above your background kitchen noise
- During a whistle, the bar should clearly cross the white line

---

## Features

- 🎙️ Real-time microphone detection
- ⏱️ Counts only sustained whistles (2–10 seconds)
- 📱 Optimised for mobile phones (works on all screen sizes)
- 🔢 Big, easy-to-read counter
- 🟡 Visual dots for each whistle counted
- 🔇 Ignores short sounds like coughs and claps
- 🌐 Works in browser — no app install needed

---

## Requirements

- A modern browser — **Chrome** on Android or **Safari** on iPhone
- Microphone permission (asked on first use)
- Must be opened via **https://** link (not a downloaded HTML file)

---

## Built With

- Plain HTML, CSS, and JavaScript — no frameworks, no dependencies
- Web Audio API for microphone access and sound analysis

---

*Built with ❤️ to help mom keep track of her pressure cooker whistles.*
