# JSON + Markdown — Zero se Confident tak

**[Live course dekho →]([https://mukund-buddy.github.io/jm-c](https://mukund-buddy.github.io/jm-c/))**

Ek **single-file interactive tutorial** jo JSON aur Markdown dono sikhata hai — syntax se lekar real APIs, `jq`, JSON Schema, GFM aur ek poore project tak. Sab kuch ek HTML file mein: koi build step nahi, koi dependency nahi, koi server nahi. Download karo, double-click karo, padhna shuru karo.

```
index.html      ← poora course: HTML + CSS + JS (150 KB, self-contained)
README.md       ← yeh file — kya hai aur kaise use kare
LICENSE.md      ← code aur content ka license, contribution ke rules
CONTRIBUTING.md ← kaise contribute kare, PR kaise bheje
```

---

## Ye kya hai

Ye ek **resource list nahi hai**. Ye ek course hai — 23 sections, 60+ code blocks, 3 live tools, 8 sawaalon ka quiz aur ek poora cheatsheet. Har concept ke saath example hai, aur har example ke saath wo galti hai jo log actually karte hain.

Do formats, ek hi problem: **structured text**.

| | JSON | Markdown |
|---|---|---|
| Kis ke liye | machine | insaan |
| Kya karta hai | data transport + storage | documents + docs |
| Kahan milta hai | APIs, config files, databases | README, issues, notes, blogs |
| Aap kya seekhenge | parse, validate, query, schema | syntax, GFM, docs structure |

Dono ek saath kyun? Kyunki real kaam mein dono ek saath aate hain — data JSON mein aata hai, output Markdown mein jata hai. Course ke end mein aap wahi project banate hain: JSON file se validate karke Markdown README generate karna.

---

## Kaise kholen

**Option 1 — bas double-click**

`index.html` pe double-click karo. Browser mein khul jayega. Bas.

**Option 2 — local server** (agar aap file:// se bachna chahte ho)

```bash
# Python 3
python -m http.server 8000

# ya Node
npx serve .
```

Phir `http://localhost:8000` kholo.

**Option 3 — host kar do**

GitHub Pages, Netlify, Cloudflare Pages, kisi bhi static host pe ek hi file upload karo. Koi config nahi chahiye.

> Internet ki zaroorat sirf tab hai jab aap resources section ke bahari links pe click karo. Baaki poora course — examples, playgrounds, validator, quiz — offline chalta hai.

---

## Kiske liye hai

- **Beginners** jo JSON aur Markdown ka naam sunte hain par confidently use nahi kar paate
- **Developers** jo API responses, config files aur README likhte hain par edge cases pe atakte hain
- **Students** jo interview ya project se pehle ek clean revision chahte hain
- **Teachers** jo kisi ko ye dono cheezein sikhana chahte hain — file share kar do, bas

Prerequisite: **zero**. Bas ek browser chahiye. Programming ka thoda exposure (variables, functions) help karta hai, par zaroori nahi — JS aur Python ke examples line-by-line explain kiye gaye hain.

---

## Andar kya hai

### JSON — sections 1 se 10

| # | Section | Kya milega |
|---|---|---|
| 1 | JSON kya hai | Serialization pipeline, kahan use hota hai, kahan nahi |
| 2 | 6 data types | Types + JS/Python mapping table, `null` ka trap |
| 3 | 8 syntax rules | Har rule ke saath valid/invalid pair, live validator |
| 4 | Nesting padhna | Objects ke andar objects, path notation, tree explorer |
| 5 | Parse / stringify | JS + Python tabs, round-trip demo, `allow_nan` trap |
| 6 | Errors samajhna | Error message anatomy, common errors ki table |
| 7 | Real APIs | `fetch` with proper error handling, status codes, practice APIs |
| 8 | jq | Install, 12 recipes, flags — terminal se JSON query |
| 9 | JSON Schema | 4-step build, Ajv + Python validation, keyword table |
| 10 | 10 gotchas | Woh cheezein jo silently galat hoti hain |

### Markdown — sections 11 se 16

| # | Section | Kya milega |
|---|---|---|
| 11 | Flavour problem | CommonMark → GFM → extensions, kaun kya support karta hai |
| 12 | 15 core elements | Headings se escaping tak, har ek ka rule |
| 13 | GFM extras | Tables, task lists, callouts, Mermaid diagrams |
| 14 | Live playground | Likho left mein, render dekho right mein |
| 15 | Docs structure | README ka proven pattern, heading hierarchy, writing rules |
| 16 | 8 gotchas | "Render nahi hua" ki har wajah |

### Baaki

| # | Section | Kya milega |
|---|---|---|
| 17 | Combo project | JSON → validate → Markdown generate (zero-dependency script) |
| 18 | Quiz | 8 sawaal, har ek ka explanation |
| 19 | Time plan | 1-day sprint aur 7-day spaced version |
| 20 | Resources | Verified free links, har ek pe "kab use karo" |
| 21 | Cheatsheet | Ek page mein saare rules — print ya bookmark ke liye |
| 22 | Final checklist | 16 checkboxes, progress sidebar mein save hota hai |

---

## 3 live tools — ye actually kaam karte hain

**1. JSON validator**
Apna recursive-descent parser likha hua hai — `JSON.parse` ka error message parse nahi kiya. Isliye exact **line aur column** milta hai, aur specific message: trailing comma, single quotes, comments, leading zero, `NaN`, string ke andar real newline. Type karo, turant feedback.

**2. JSON tree explorer**
Collapsible nodes, type ke hisaab se color-coded. Nested structure ko visually padhne ke liye.

**3. Markdown playground**
Simplified GFM renderer — headings, tables, task lists, code blocks, quotes, links, bold/italic. Side-by-side, live. Practice karne ka sabse tez tareeka.

Plus: 8-question quiz with explanations, 16-item checklist with progress ring (localStorage mein save), aur har code block pe copy button.

---

## 3 themes

Top-right pill se switch karo. Choice browser mein yaad rehti hai.

| Theme | Mood | Kab use karo |
|---|---|---|
| **Terminal** | near-black, lime + cyan, mono accents | default — technical content ke liye |
| **Paper** | cream, serif headings, ink accent | lambi reading, aankhon ke liye aaram |
| **Signal** | deep violet, pink + cyan, saturated | presentation ya projector pe |

Teeno themes same CSS variables se banti hain — ek naya theme add karna 20 lines ka kaam hai.

---

## Technical details

| | |
|---|---|
| **Size** | ~150 KB, ek file |
| **Dependencies** | zero |
| **Build step** | none |
| **Network calls** | none (external links ke alawa) |
| **Fonts** | system fonts — kuch download nahi hota |
| **Storage** | `localStorage` sirf theme aur checklist ke liye |
| **Tracking** | none |
| **JS** | vanilla, no framework |

### Design decisions

**Single file kyun?** Share karna easy ho — email, USB, chat, kisi bhi static host pe upload. `css/` + `js/` mein todne se portability kam hoti hai aur build step aa jata hai. Ek file ka tradeoff: edit karte waqt file lambi lagti hai, par navigation section comments se easy hai.

**Hinglish kyun?** Kyunki technical cheezein apni bhasha mein samajhna tez hota hai. English terms (parse, stringify, schema) waise hi rakhe hain — unka translation karne se confusion badhta hai, kam hota hai.

**No framework kyun?** 150 KB mein poora course + 3 tools aa gaya. React ya Vue add karne se size badhta, build step aata, aur kuch better nahi hota.

---

## File structure

```
json-markdown-course/
├── index.html       ← poora course: HTML + CSS + JS, sab inline
├── README.md        ← overview aur use guide
├── LICENSE.md       ← MIT (code) + CC BY 4.0 (content) + contribution rules
└── CONTRIBUTING.md  ← naya section, exercise, translation, bug fix — sab ka tareeka
```

`index.html` ke andar:

```
<head>
  <style>            ← design tokens, 3 themes, components, responsive, print
</head>
<body>
  <header>           ← topbar + theme switcher
  <aside>            ← sidebar: progress ring + TOC
  <main>
    section 00–10    ← JSON
    section 11–16    ← Markdown
    section 17–21    ← project, quiz, plan, resources, checklist
  </main>
  <script>           ← theme, nav, reveal, validator, tree, MD renderer, quiz, checklist
</body>
```

Section boundaries file mein comment markers se marked hain:

```html
<!-- ================= 07 REAL APIS ================= -->
```

---

## Customize kaise kare

### Colors badalna

File ke top pe `:root` block hai. Bas variables badlo:

```css
:root,[data-theme="terminal"]{
  --bg:#08090c;        /* page background */
  --text:#e9ebf2;      /* body text */
  --lime:#c6f24e;      /* primary accent */
  --cyan:#6ee7ff;      /* secondary accent */
  --maxw:1120px;       /* content width */
  --side:268px;        /* sidebar width */
}
```

Teeno themes ke apne blocks hain — `[data-theme="paper"]`, `[data-theme="signal"]`.

### Naya section add karna

1. `<main>` ke andar ek `<section id="mera-section">` banao
2. Sidebar ke `.toc` mein ek `<a href="#mera-section">` add karo
3. Content ko `.reveal` div mein rakho — scroll animation automatic mil jayegi

```html
<section id="mera-section">
  <div class="sec-head reveal">
    <div class="sec-num">22 — extra</div>
    <h2>Mera section</h2>
    <p>Ek line mein kya milega.</p>
  </div>
  <div class="reveal">
    <p>Content yahan.</p>
  </div>
</section>
```

### Quiz ke sawaal badalna

`<script>` ke andar `QUIZ` array hai. Format:

```js
{
  q: "Sawaal?",
  opts: ["option A", "option B", "option C", "option D"],
  a: 1,                    // correct option ka index (0-based)
  why: "Explanation jo answer ke baad dikhega."
}
```

### Checklist items badalna

HTML mein `data-track` aur unique `id` ke saath checkbox add karo. Progress ring khud count kar lega:

```html
<li><input type="checkbox" data-track id="c17"><span>Mera naya goal</span></li>
```

---

## Deploy kaise kare

**GitHub Pages**

```bash
git init
git add index.html README.md
git commit -m "JSON + Markdown course"
git branch -M main
git remote add origin https://github.com/<username>/<repo>.git
git push -u origin main
```

Repo → Settings → Pages → Source: `main` branch, `/root` → Save. Bas.

**Netlify / Cloudflare Pages / Vercel**
Folder drag-and-drop karo. Build command khaali, publish directory `.` — done.

**Ya bas file bhej do**
Kisi ko `index.html` WhatsApp/email kar do. Unke browser mein khul jayega, offline.

---

## Browser support aur accessibility

| | |
|---|---|
| Chrome / Edge | 90+ |
| Firefox | 88+ |
| Safari | 15+ |
| Mobile | iOS Safari, Chrome Android — responsive 360px se |

Accessibility ke liye jo kiya gaya:

- Semantic HTML — `header`, `nav`, `main`, `section`, `aside`, `footer`
- Keyboard navigation — sab interactive elements focusable
- `aria-live` regions — validator aur playground output announce hote hain
- Focus visible — custom focus rings, hataye nahi
- `prefers-reduced-motion` — animations automatically band ho jati hain
- Contrast — teeno themes WCAG AA target karti hain body text ke liye
- Print stylesheet — Ctrl+P se clean PDF banta hai (nav, buttons, sidebar hide)

---

## Resources ki verification

Resources section ke saare external links **29 November 2026** ko check kiye gaye — sab live, sab free. Jo link dead mila wo hata diya, na ki "maybe kaam karega" soch ke rakha.

Har resource ke saath likha hai **kab use karo**, taaki 10 tabs na kholo:

- **Green** — is page mein cover hai, link optional
- **Cyan** — practice ke liye bahar jao
- **Orange** — sirf lookup / reference

Ek paid item hai jo flag kiya gaya hai: *The Markdown Guide* book ($5). Zaroorat nahi — wahi content website pe free hai.

---

## Contributing

**Sab welcome hai** — correction, naya example, naya course/section, exercise, translation, bug fix. Koi CLA nahi, koi signature nahi. Poori guide: [CONTRIBUTING.md](CONTRIBUTING.md).

Chhota focused PR sabse pehle merge hota hai:

```bash
git clone https://github.com/mukund-buddy/jm-c.git
cd jm-c
# index.html kholo — bas, koi build nahi
```

Guidelines (details CONTRIBUTING.md mein):

- **Hinglish hi rakho** — English technical terms chhod do jaise hain
- **Har claim ke saath example do** — "aisa hota hai" kaafi nahi
- **Har feature ke saath gotcha** — kya toot sakta hai, wo bhi likho
- **Sab examples neutral** — koi real naam, email, API key, ya local path nahi
- **Links verify karo** — dead link mat add karo
- **Ek file hi rakho** — build step aur dependencies mat add karo

Naya section add karne ka exact template, quiz array ka format, checklist pattern, aur PR checklist — sab [CONTRIBUTING.md](CONTRIBUTING.md) mein hai.

Bug report ke liye: browser, screen width, aur kya expect kiya tha — teen line mein kaafi hai.

---

## License

Poori license: [LICENSE.md](LICENSE.md).

- **Code** (HTML/CSS/JS): **MIT** — copy, modify, redistribute, commercial use — sab allowed, bas copyright notice rakho
- **Content** (text, examples, explanations, quiz): **CC BY 4.0** — share + adapt karo, credit do
- **Contributions**: explicitly allowed — PR bhejte hi aap MIT (code) + CC BY 4.0 (content) ke under contribute karte ho. Koi CLA nahi.

Teaching ke liye, apne course mein, apni company ke onboarding mein, YouTube video mein, paid workshop mein — sab allowed hai. Attribution ke liye is page ka link kaafi hai:

```text
Based on "JSON + Markdown — Zero se Confident tak"
https://mukund-buddy.github.io/jm-c
```

---

## Credits

Ye course khud kisi ek source se nahi bana. Jo specs aur docs iske peeche hain:

- [RFC 8259](https://www.rfc-editor.org/rfc/rfc8259) — JSON ka official standard
- [json.org](https://www.json.org/json-en.html) — original grammar
- [CommonMark Spec](https://spec.commonmark.org/) — Markdown ka base
- [GFM Spec](https://github.github.com/gfm/) — GitHub Flavored Markdown
- [JSON Schema](https://json-schema.org/) — validation standard
- [MDN Web Docs](https://developer.mozilla.org/) — JS reference
- [jq Manual](https://jqlang.github.io/jq/manual/) — query language

Aur un sab logon ka kaam jinhone ye specs likhi, maintain ki, aur free rakhi.

---

**Shuru karo:** [live course](https://mukund-buddy.github.io/jm-c) kholo, ya `index.html` download karke section 00 se aage badho. 8 ghante mein poora, ya 7 din mein 1.5 ghante roz.

Agar ye kisi ke kaam aaya, star kar do — taaki doosre bhi dhoondh sakein. Aur agar koi better example ya naya section soojhe to [PR bhejo](CONTRIBUTING.md).
