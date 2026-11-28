# FitClub — GitHub Pages

Файлҳо:
- `index.html` — саҳифаи мизоҷон (админ нест)
- `admin.html` — саҳифаи админ (алоҳида, ба мизоҷон пайванд нест)

## Танзими база (як маротиба, ройгон)
1. firebase.google.com → Create project → Build → **Realtime Database** → Create database → "Start in test mode".
2. URL-и базаро нусха кунед (мисол: `https://fitclub-123-default-rtdb.firebaseio.com`).
3. Дар ҳар ду файл сатри `const DB='https://YOUR-PROJECT-default-rtdb.firebaseio.com'` -ро бо URL-и худ иваз кунед.
4. Дар `admin.html` рамзи `const PIN='1234'` -ро иваз кунед.

## GitHub Pages
Repo созед → ҳар ду файлро боргузорӣ кунед → Settings → Pages → Branch: main.
Мизоҷон: `https://НОМ.github.io/REPO/`
Админ: `https://НОМ.github.io/REPO/admin.html`
