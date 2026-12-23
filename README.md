<p align="center"><img src="docs/app-icon.png" width="120" alt="Multi-Language Support App icon"></p>

# 🌐 Multi-Language Support App

### Module 1 · Hands-on 2 — Mobile Application Development using Android

**One app, four languages.** English, తెలుగు (Telugu), हिन्दी (Hindi) and Español (Spanish) — powered by Android string resources and resource qualifiers, exactly the way real internationalized apps are built.

**By Sai Gowtham**

---

## 📖 About

This is **Hands-on 2** from **Module 1: Introduction to Android Development** — an introduction to **internationalization (i18n)**. Every word on screen — title, greeting, welcome message, buttons, feature list and even the quote — comes from string resources. Nothing is hard-coded in the layout or Kotlin code.

| Language | Resource folder | Greeting |
| --- | --- | --- |
| English | `values/` | Hello, Sai Gowtham! 👋 |
| తెలుగు (Telugu) | `values-te/` | హలో, Sai Gowtham! 👋 |
| हिन्दी (Hindi) | `values-hi/` | नमस्ते, Sai Gowtham! 👋 |
| Español (Spanish) | `values-es/` | ¡Hola, Sai Gowtham! 👋 |

## ✨ Highlights

- **4 languages** — English, Telugu, Hindi, Spanish
- **Resource qualifiers** — Android auto-selects translations from the device locale
- **In-app language switcher** — choice saved and restored on next launch
- **Instant transform** — the whole UI switches language immediately

## 📁 Project Structure

```
multi-language-support-app/
├── app/src/main/
│   ├── java/module1/handson2/multilanguagesupportapp/
│   │   └── MainActivity.kt          # Language switcher logic
│   ├── res/
│   │   ├── layout/activity_main.xml # Multi-language UI
│   │   ├── values/strings.xml       # English
│   │   ├── values-te/strings.xml    # Telugu
│   │   ├── values-hi/strings.xml    # Hindi
│   │   └── values-es/strings.xml    # Spanish
│   └── AndroidManifest.xml
├── docs/
│   └── app-icon.png
├── settings.gradle.kts
└── README.md
```

## ▶️ How to Run

1. Clone: `git clone https://github.com/SaiScripts001/multi-language-support-app.git`
2. Open in **Android Studio**
3. Connect an Android phone or start an emulator
4. Click **Run ▶**

## 📚 What I Learned

- Internationalization (i18n) with string resources
- Resource qualifiers (`values-te`, `values-hi`, `values-es`)
- Saving user language preference across launches

## 👨‍💻 Author

**Sai Gowtham** — [@SaiScripts001](https://github.com/SaiScripts001)
