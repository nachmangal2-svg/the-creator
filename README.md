# The Creator 🛠️

**Have an idea that's too vague to start? The Creator turns it into a finished idea and a full build plan, from 0 to 100.**

You tell Claude "I want to build something". Claude asks you short multiple-choice questions, one at a time: what area, what kind of thing, who it's for, what it does. Step by step the idea gets clear. Then Claude writes you a full work plan and walks you through building it.

[עברית למטה ⬇️](#עברית)

---

## How it works

1. **Questions** – multiple choice, one at a time, with a recommended pick. Answer with a click or a number.
2. **Idea card** – a one-screen summary of your idea. Approve it or change any part.
3. **Plan 0 → 100** – stages with percentages, clear steps, ready-to-paste prompts for Claude, and a "done when" check for each stage.
4. **Build** – start stage 1 together right away.

Works for apps, websites, automations, bots, games, AI tools and more. Made for beginners; adapts if you already code.

## Install

### Claude Code

Mac / Linux:
```bash
git clone https://github.com/nachmangal2-svg/the-creator.git
mkdir -p ~/.claude/skills && cp -r the-creator/skills/the-creator ~/.claude/skills/
```

Windows (PowerShell):
```powershell
git clone https://github.com/nachmangal2-svg/the-creator.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null; Copy-Item -Recurse the-creator\skills\the-creator "$HOME\.claude\skills\"
```

Then start a new Claude Code session and type `/the-creator`, or just say "I want to build something".

### Claude.ai / Claude Desktop

1. Download [`the-creator.zip`](./the-creator.zip) from this repo.
2. In Claude, open **Settings → Capabilities**, make sure code execution is on, and upload the zip under **Skills**.
3. Start a new chat and say "I want to build something".

## What's inside

```
skills/the-creator/
├── SKILL.md                  # the instructions Claude follows
└── references/
    └── plan-template.md      # the 0→100 plan structure
```

---

<div dir="rtl">

## עברית

**יש לכם רעיון כללי מדי ואתם לא יודעים איך להתחיל? The Creator הופך אותו לרעיון גמור ולתוכנית עבודה מלאה, מ-0 ל-100.**

אתם אומרים לקלוד "אני רוצה לבנות משהו". קלוד שואל אתכם שאלות אמריקאיות קצרות, אחת בכל פעם: באיזה תחום, מה בדיוק, בשביל מי, מה זה עושה. שלב אחרי שלב הרעיון מתבהר, ואז קלוד בונה לכם תוכנית עבודה ומלווה אתכם בבנייה.

### איך זה עובד

1. **שאלות** – אמריקאיות, אחת בכל פעם, עם המלצה. עונים בלחיצה או במספר.
2. **כרטיס רעיון** – סיכום של הרעיון במסך אחד. מאשרים או משנים.
3. **תוכנית 0 → 100** – שלבים עם אחוזים, צעדים ברורים, פרומפטים מוכנים להדבקה, ובדיקה "מתי זה גמור" לכל שלב.
4. **בנייה** – מתחילים את שלב 1 ביחד מיד.

### התקנה

**Claude Code:** מריצים את הפקודות שלמעלה (Mac/Linux או Windows), פותחים שיחה חדשה וכותבים `/the-creator`.

**Claude.ai / האפליקציה:** מורידים את `the-creator.zip`, נכנסים ל-**Settings → Capabilities**, מוודאים ש-code execution פועל, ומעלים את הקובץ תחת **Skills**. פותחים שיחה חדשה ואומרים "אני רוצה לבנות משהו".

</div>

---

MIT License
