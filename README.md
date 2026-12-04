# Anime Bot (aiogram 3)

## Render'ga joylash
1. Fayllarni GitHub'ga yuklang (bot.py, requirements.txt, render.yaml).
2. Render → New → Web Service (yoki Blueprint) → repo'ni ulang.
3. Build: `pip install -r requirements.txt`, Start: `python bot.py`
4. Environment:
   - BOT_TOKEN — @BotFather tokeni
   - ADMIN_IDS — egalar ID si, vergul bilan (masalan 12345,67890)
   - DB_PATH — `/data/bot.db` (Disk ulangan bo'lsa), aks holda `bot.db`
   - TIMEZONE — `Asia/Tashkent`
5. Bepul rejada Disk yo'q: deploy qilganda baza o'chadi va bot 15 daqiqada uxlaydi.
   UptimeRobot bilan Render URL'ini har 5 daqiqada ping qiling.

## Kanallar
Bot majburiy va post kanallarda ADMIN bo'lishi shart.
