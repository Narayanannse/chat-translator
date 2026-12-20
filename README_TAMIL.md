# 💬 Chat Translator (தமிழ் ⇄ ஹிந்தி/ஆங்கிலம்...)

## எப்படிப் பயன்படுத்துவது
- **✍️ எழுதி அனுப்பு:** தமிழில் தட்டச்சு செய்யுங்கள் அல்லது 🎤 அழுத்திப் பேசுங்கள் → மொழிபெயர்ப்பு கீழே தெரியும் (திருத்தலாம்) → **📲 WhatsApp-க்கு அனுப்பு** அழுத்தினால் WhatsApp திறக்கும், அங்கே Send அழுத்துங்கள்.
- **📖 வந்ததைப் படி:** WhatsApp-இல் வந்த செய்தியை Copy செய்து → **📋 Clipboard-இலிருந்து ஒட்டு** → தமிழில் தெரியும். **↩ பதில் எழுது** அழுத்தினால் அவர் மொழியிலேயே பதில் எழுதலாம்.

## APK உருவாக்க (முந்தைய அதே படிகள்)
1. GitHub-இல் புதிய repository (எ.கா: chat-translator) உருவாக்கவும்.
2. ZIP-ஐ extract செய்து `app` folder-ஐ upload செய்யவும்.
3. `.github` folder ஏறவில்லை என்றால்: Add file → Create new file → பெயர்: `.github/workflows/build-apk.yml` → உள்ளடக்கத்தை paste → Commit.
4. Actions tab → Build APK → முடிந்ததும் Artifacts-இல் `chat-translator-apk` பதிவிறக்கி, APK-ஐ நிறுவவும்.
