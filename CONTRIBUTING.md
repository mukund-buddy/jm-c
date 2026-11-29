# Contributing

Ye course khula hai. Naya section, better example, proofread, translation, bug fix — sab welcome hai. Aapko maintenance karne ki zaroorat nahi, bas ek achha PR bhejiye.

License [LICENSE.md](LICENSE.md) mein hai — contribution bhejte hi aap usse agree karte ho. Koi CLA nahi hai.

---

## Sabse pehle: kya contribute kar sakte ho

| Cheez | Examples | Difficulty |
|---|---|---|
| **Naya course / section** | JSON streaming, YAML vs JSON, MDX, Pandoc deep-dive | Medium |
| **Existing section better karna** | Example clear karna, diagram add karna, missing gotcha | Easy |
| **Exercise / quiz question** | Naya sawaal + sahi explanation | Easy |
| **Translation** | Poori file Hindi / English / regional bhasha | Medium |
| **Bug fix** | Validator edge case, mobile layout, broken link | Easy |
| **Accessibility** | Focus order, ARIA labels, contrast | Easy |
| **Docs** | README, LICENSE, yeh file | Easy |

Chhota aur focused PR sabse pehle merge hota hai. Ek PR mein ek hi topic rakho.

---

## Setup

Koi build step nahi hai.

```bash
git clone https://github.com/mukund-buddy/jm-c.git
cd jm-c
```

`index.html` kholo — bas. Changes turant dikh jate hain.

Test karne ke liye local server (optional):

```bash
python -m http.server 8000
# http://localhost:8000
```

---

## File ka andar kaise navigate kare

`index.html` ek hi file hai (~150 KB), par comments se clearly divided hai:

```text
<html>
  <style>
    TOKENS                    ← colors, 3 themes, spacing
    RESET / BASE
    COMPONENTS                ← cards, tables, code blocks, accordions
    SECTION LAYOUT
    ANIMATIONS
    RESPONSIVE                ← 1080px, 760px, 640px, 420px
    PRINT
  </style>
  <body>
    header.topbar            ← brand, nav, theme switcher
    aside.sidebar            ← progress ring + TOC
    main
      section#start          ← 00 orientation
      section#json-*         ← 01–10 JSON
      section#md-*           ← 11–16 Markdown
      section#combo          ← 17 project
      section#quiz           ← 18 quiz
      section#plan           ← 19 time plan
      section#resources      ← 20 links
      section#done           ← 21 checklist
    footer
    <script>
      0 THEME / 1 NAV / 2 SCROLL / 3 REVEAL / 4 TOC / 5 COPY
      6 TABS / 7 HIGHLIGHT / 8 VALIDATOR / 9 TREE
      10 MD RENDERER / 11 QUIZ / 12 CHECKLIST / 13 TYPER
    </script>
</html>
```

Section boundaries:

```html
<!-- ================= 08 JQ ================= -->
```

---

## Naya section kaise add kare

### Step 1 — section likho

`<main>` ke andar, apne target section ke paas:

```html
<!-- ================= 22 MERA SECTION ================= -->
<section id="mera-section">
  <div class="sec-head reveal">
    <div class="sec-num">22 — label</div>
    <h2>Section ka naam</h2>
    <p>Ek ya do line mein kya milega.</p>
  </div>

  <div class="reveal">
    <p>Content yahan.</p>

    <div class="code">
      <div class="code-head"><span class="lang">json</span><button class="copy" data-copy>copy</button></div>
<pre><code data-lang="json">{
  "key": "value"
}</code></pre>
    </div>

    <div class="callout tip">
      <div class="ic">◆</div>
      <div><p><b>Tip:</b> ek line ka useful note.</p></div>
    </div>
  </div>
</section>

<div class="divider"></div>
```

### Step 2 — TOC mein link add karo

```html
<li><a href="#mera-section">22 · Mera section</a></li>
```

### Step 3 — topbar nav (sirf tabse zyada important ho to)

```html
<a href="#mera-section">Mera section</a>
```

### Step 4 — verify karo

- Section `id` unique hai
- TOC link ka `href` ussi id se match karta hai
- `<div>` aur `<section>` tags balanced hain
- Browser console mein error nahi
- 360px width pe horizontal scroll nahi

---

## Content ke rules

Ye rules merge karne se pehle check kiye jate hain:

1. **Bhasha** — Hinglish. Technical terms (parse, schema, fetch, commit) English mein hi rakho. Unka translation confusion badhata hai.
2. **Har claim ke saath example** — "aisa hota hai" kaafi nahi. Code ya complete request dikhao.
3. **Har feature ke saath gotcha** — kya toot sakta hai, wo bhi likho. Is course ki asli value yahi hai.
4. **Sab examples neutral** — koi real naam, email, API key, local path, ya personal detail nahi. Placeholder names use karo (Aarav, Mira, Kai).
5. **Links verify karo** — PR mein naya link add karne se pehle open karke confirm karo ki 200 aata hai. Dead link merge nahi hoga.
6. **Paid resource flag karo** — agar koi cheez paid hai to saaf likho aur free alternative bhi do.
7. **Ek file hi rakho** — CSS/JS alag files mein mat todna. Single-file portability isko chahiye.
8. **Dependencies nahi** — CDN, framework, external font, analytics mat add karo.
9. **Animation restraint** — naya animation tabhi jab wo kisi concept ko samjhaaye, sirf decoration ke liye nahi. `prefers-reduced-motion` ka dhyan rakho.
10. **Mobile pe test** — 360px, 768px, 1440px.

### Code examples ke liye

```html
<!-- andar < aur > ko escape karo -->
<pre><code data-lang="js">if (a &gt; b) { ... }</code></pre>
```

Supported `data-lang`: `json`, `js`, `python`, `bash`, `text`, `markdown`, `html`.

JavaScript strings mein `</script>` literal mat likho — browser script block yahin khatam kar deta hai.

### Quiz question add karna

`<script>` ke andar `QUIZ` array:

```js
{
  q: "Sawaal?",
  opts: ["A", "B", "C", "D"],
  a: 2,                    // sahi option ka index (0 se shuru)
  why: "Explanation — answer ke baad dikhega."
}
```

Score aur explanation automatically update hote hain. `a` ka index sahi hona chahiye — galat index sabse badha bug hai.

### Checklist item add karna

```html
<li><input type="checkbox" data-track id="c17"><span>Naya goal</span></li>
```

`id` unique hona chahiye — localStorage ussi key se progress save karta hai.

---

## PR bhejne se pehle checklist

- [ ] Browser mein file kholi, page load hua, console clean
- [ ] Naya section TOC mein dikha
- [ ] 360px pe horizontal scroll nahi
- [ ] Teeno themes (Terminal / Paper / Signal) mein dekha
- [ ] Sab naye links open hue
- [ ] Koi personal information nahi
- [ ] PR description mein likha: **kya badla aur kyun**
- [ ] Ek PR = ek topic

---

## Commit message style

```text
add: jsonl section with streaming example
fix: validator leading-zero position
docs: clarify GFM vs CommonMark boundary
refactor: move theme tokens into single block
```

Prefix: `add:`, `fix:`, `docs:`, `refactor:`, `test:`.

---

## Code of conduct

Badhchalaucht nahi. Kisi bhi language, background, ya experience level se aaya hua contribution equally treat hota hai. "Band diksha nahi" — sawaal karne wale ko ignore nahi karna.

Agar koi behavior problem ho to issue kholo ya maintainer se directly baat karo.

---

## Kya expected nahi hai

- Build tooling, bundler, framework — nahi chahiye
- SEO keywords, analytics, tracking — nahi chahiye
- AI-generated filler content — nahi chahiye
- "Resource list" banana — course mein pehle se hi verified links hain; sirf tab add karo jab koi cheez genuinely missing ho

---

**Chota PR bhi bada impact rakhta hai.** Ek galat example theek karne se 100 logon ka confusion hat jata hai. Bas bhejo.
