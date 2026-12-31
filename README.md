# My Personal AI Brain (100% On-Device Android App)

Is app mein **koi cloud API key (Gemini/OpenAI) nahi hai** — aapka apna personal AI brain seedha aapke phone ke andar offline chalta hai (**MediaPipe LLM Inference** se).

## Features
- **100% Private Local Brain (`LocalAiEngine.kt`):** Phone ke andar hi sochta aur jawab deta hai, bina internet ke.
- **One-Tap Brain Loader:** App ke andar upar **"Load Brain"** button hai — bas download ki hui `.task` model file select karein, coding ya ADB ki zaroorat nahi!
- **Instant Offline Commands (`CommandHandler.kt`):** Time, Date, Camera, YouTube Play/Search, aur koi bhi installed app kholna.
- **Free Live Weather (`WeatherHelper.kt`):** Open-Meteo (bina API key ke).
- **Multilingual Voice:** Hindi, Hinglish, Gujarati aur English bolta aur sunta hai.

## Setup (3 Easy Steps)
1. **Model File Download Karein (Sirf Ek Baar):**
   Hugging Face se `litert-community/Gemma3-1B-IT` search karke **`gemma-3-1b-int4.task`** (~528 MB) apne phone ke Downloads folder mein save karein.
   *(Requirement: 6 GB+ RAM wala Android phone recommended)*
2. **App Run Karein:**
   Is ZIP ko extract karke **Android Studio** mein open karein → Gradle sync hone dein → phone connect karke **Run (▶)** dabayein.
3. **Brain Load Karein:**
   App kholkar upar **"Load Brain"** button dabayein → apni `.task` file select karein. 10–30 seconds mein aapka **100% Personal Offline AI Brain** ready ho jayega!
