---
name: "notes-manuscrites"
description: "Turn a typed PDF cheat sheet or notes into a realistic handwritten-looking PDF that keeps every word, fills a fixed page count and leaves a printer-safe bottom margin."
---

# Handwritten notes from a typed PDF

Rebuilds a typed document (usually a 2-page recto/verso cheat sheet) as if it had been written by hand on a tablet, then printed. The text is **reflowed** into hand-written columns, not traced over the original layout, and the writing size is maximised automatically so the content fills the pages.

The look was tuned with Abder over ten iterations. Keep these decisions unless he asks otherwise:

- **Hand**: Covered By Your Grace for the text (looks like real lowercase print, e.g. its "a"), Reenie Beanie (thinner scrawl) for title, headings and sub-headings. No extra stroke around the text glyphs (thinner pen = bigger writing fits).
- **Colours, like his real tablet pages**: title red and centred; section headings green with a wobbly green underline, about a quarter of them with a yellow highlighter swipe; sub-headings and box titles blue; text black; every bold word of the source written in orange (outside tables); in tables the first column and the header row stay black (bold there is just pressed harder), other bold cells orange; in command/code lines bold parts are orange (the digits that change, the results).
- **No background fills anywhere.** Tables, boxes and the column dividers are hand-drawn wobbly lines with overshooting / short ends. Boxes and callouts are green.
- **Human imperfections** (content never changes): letters tilt ±5°, vary in size and spacing, lines drift up to the right, words get cramped at line ends, about 4 small words per page forgotten and added above the line with a ^, a few words started wrong and struck out then rewritten, a few letters written over a wrong letter or traced twice.
- **Layout**: A4, 3 columns per page, 5.3 mm top/left/right, **20 mm blank band at the bottom** (his printer cuts there). Lists and command blocks may continue in the next column. Headings stay with what follows.
- **Content is sacred**: never change, drop, add or reorder words, numbers or table cells. Only presentation changes: headings in normal case instead of ALL CAPS, and the engine swaps typographic signs for hand-written ones (" · " → ", ", "—"/"–"/"−" → "-", "…" → "...", « » → quotes, "×" → "x"; →, ↔, ≥, ≤, ≠, ∞, ∈, ∤, ÷, ①②③ are drawn as pen strokes).

## Workflow

1. **Set up** (once per session): `pip install pymupdf pycairo --break-system-packages` (fontconfig/`fc-cache` must exist; it does in the Cowork sandbox). Write the three scripts at the end of this file into a work folder: `handnotes.py`, `dump_markup.py`, `verify_content.py`. The engine downloads its two Google fonts into `~/.fonts` on first run.
2. **Dump the source**: `python3 -I dump_markup.py source.pdf > dump.txt`. Every line comes out in reading order (`c<column> y<pos> x<pos> <size> text`) with `**bold**`, `_italic_`, `` `mono` ``, `^{sup}`, `_{sub}` markup. Read it fully. Also render the source pages to PNG and look at them to understand the structure (boxes, tables, spans, which bold lines are headings).
3. **Transcribe into `content.py`** with the block API below, one list per page, then `PAGES = [page1, page2]`. Work column by column, top to bottom. Table cells that the dump shows as separate short lines at the same y belong to one row. A cell that spans several columns is written `('text', 2)`. If the user gives back a content.py from an earlier run, skip steps 2 and 3.
4. **Verify**: `python3 -I verify_content.py source.pdf content.py` must print `OK (only list numbers missing)`. Fix every "extra" or non-numeric "missing" word before going on.
5. **Render**: `python3 -I handnotes.py content.py -o out.pdf` (defaults: 3 columns, 20 mm bottom band, seed 7). It prints the writing size per page (≈ 8 pt for a dense 2-page sheet; the original typed sheet was 5.6 pt).
6. **Look at the result** before delivering: `pdftoppm -r 90 -png out.pdf prev` for whole pages and `pdftoppm -r 300 -x … -y … -W 1250 -H 1300 -png` crops for detail. Check: nothing crosses the bottom band, no text over table lines or box edges, no heading orphaned at a column bottom. If something looks off, change the seed (`--seed 8`) or the content structure, never the content itself.
7. **Deliver** the PDF in the chat (name it `<source>_manuscrite_vN.pdf`, bump N on each revision), and the content.py too so it can be reused. Mention the writing size and that the content was verified word for word.

## Block API (content.py)

```python
RECTO = [
    title('GTI611 · Quiz recto — Adressage IPv4 & IPv6 (chapitre 1)'),   # first block of each page
    h('Classes IPv4'),                    # section heading (green)
    sub("Classe d'une adresse"),          # sub-heading (blue)
    p('Texte avec **mot clé** et 2^{24} et l_{IP}'),   # paragraph
    note('Remarque plus petite.'),        # italic notes of the source
    ol('premier', 'deuxième'),            # numbered list (numbers added by the engine)
    ul('puce', 'puce'),                   # bullet list
    code('172.20.12.0/22 → If0', '…18.5 → **If1**'),   # commands / worked examples, left bar, bold = orange
    table([['Cl.', '1^{er} octet'], ['**A**', '0–127'], ['**/17–/24**', ('3^{e} octet', 2)]], header=True),
    box('Titre bleu', p('...'), code('...')),   # framed box with a title (green frame)
    callout(p('**Règle des 4 bits.** ...')),    # framed box without title
    chips('F=1111=4', 'E=1110=3'),        # row of small boxed items
]
PAGES = [RECTO, VERSO]
```

Inline markup: `**x**` bold in the source (orange in text, heavier in table labels), `{x}` force orange for an answer/result that was not bold, `^{x}` superscript, `_{x}` subscript. Superscript characters like ² or ⁿ can also be typed directly.

## Knobs (in handnotes.py) if Abder asks for changes

- Thicker / thinner pen: `PEN = {'body': 0.0, 'head': 0.006}` (0.013–0.028 = felt-tip look of earlier versions; thicker letters need more spacing).
- Tighter writing: letter advance `r.uniform(0.85, 0.97)` in `word_plan`, word space `r.uniform(0.75, 1.3)` in `_write`, line height `lh_k=1.04` in `write`.
- Margins: `--side-mm`, `--bottom-mm`; columns: `--cols 2` (less structured look, slightly smaller writing).
- Mistake frequency: the `pg.mistakes[...] < N` caps and probabilities in `put_word` / `_write`.
- His own handwriting: `--body-font my_font.ttf` (and `--head-font`). A Calligraphr font with several variants per letter only shows one variant here, because the engine draws glyph by glyph without OpenType alternates.

## Scripts

### handnotes.py

```python
"""handnotes.py - turn a structured cheat sheet into a realistic handwritten PDF.

usage: python3 handnotes.py content.py -o out.pdf [--cols 3] [--bottom-mm 20] [--seed 7]
content.py defines PAGES = [page1_blocks, page2_blocks, ...]; each page starts with title(...).
"""
import argparse, math, os, random, re, shutil, subprocess, sys, urllib.request
import cairo
import pymupdf as fitz

FONT_URLS = {
    'CoveredByYourGrace.ttf': 'https://raw.githubusercontent.com/google/fonts/main/ofl/coveredbyyourgrace/CoveredByYourGrace.ttf',
    'ReenieBeanie.ttf': 'https://raw.githubusercontent.com/google/fonts/main/ofl/reeniebeanie/ReenieBeanie.ttf',
}
FONT_DIR = os.path.expanduser('~/.fonts')


def ensure_fonts():
    os.makedirs(FONT_DIR, exist_ok=True)
    new = False
    for fn, url in FONT_URLS.items():
        p = os.path.join(FONT_DIR, fn)
        if not os.path.exists(p):
            urllib.request.urlretrieve(url, p)
            new = True
    if new and shutil.which('fc-cache'):
        subprocess.run(['fc-cache', '-f'], check=False)


ensure_fonts()

ap = argparse.ArgumentParser()
ap.add_argument('content')
ap.add_argument('-o', '--out', default='handwritten.pdf')
ap.add_argument('--seed', type=int, default=7)
ap.add_argument('--cols', type=int, default=3)
ap.add_argument('--bottom-mm', type=float, default=20.0, help='blank band kept at the bottom for printers')
ap.add_argument('--side-mm', type=float, default=5.3)
ap.add_argument('--body-font', help='optional .ttf/.otf for the text (e.g. a font made from your own handwriting)')
ap.add_argument('--head-font', help='optional .ttf/.otf for titles and headings')
ARGS = ap.parse_args()


def install_font(path):
    dst = os.path.join(FONT_DIR, os.path.basename(path))
    if os.path.abspath(path) != os.path.abspath(dst):
        shutil.copy(path, dst)
    subprocess.run(['fc-cache', '-f'], check=False)
    fam = subprocess.run(['fc-scan', '--format', '%{family[0]}', dst], capture_output=True, text=True).stdout.strip()
    return dst, fam
SEED, NCOLS = ARGS.seed, ARGS.cols

PW, PH = 595.28, 841.89
MX = MT = ARGS.side_mm * 72 / 25.4
MB = ARGS.bottom_mm * 72 / 25.4
GUT = 9

# v2 handwriting: thick felt-tip body, thinner scrawl for coloured headings
FONTS = {'body': (os.path.join(FONT_DIR, 'CoveredByYourGrace.ttf'), 'Covered By Your Grace'),
         'head': (os.path.join(FONT_DIR, 'ReenieBeanie.ttf'), 'Reenie Beanie')}
if ARGS.body_font:
    FONTS['body'] = install_font(ARGS.body_font)
if ARGS.head_font:
    FONTS['head'] = install_font(ARGS.head_font)
FM = {k: fitz.Font(fontfile=v[0]) for k, v in FONTS.items()}
FACE = {k: cairo.ToyFontFace(v[1]) for k, v in FONTS.items()}
PEN = {'body': 0.0, 'head': 0.006}      # extra stroke around glyphs (fraction of size)
CUR = {'font': 'body', 'emph': (0.95, 0.52, 0.12)}     # font / emphasis colour used by write()

# ink colours sampled by eye from the reference page
BLACK = (0.07, 0.07, 0.09)
RED = (0.86, 0.14, 0.14)
GREEN = (0.40, 0.66, 0.15)
BLUE = (0.18, 0.34, 0.74)
ORANGE = (0.95, 0.52, 0.12)
YELLOW = (1.0, 0.93, 0.18)


_adv = {}


def adv1(ch, font=None):
    font = font or CUR['font']
    key = (font, ch)
    if key not in _adv:
        _adv[key] = FM[font].text_length(ch, fontsize=1)
    return _adv[key]


# ------------------------------------------------------------------ text normalisation
SUPMAP = {'⁰': '0', '¹': '1', '²': '2', '³': '3', '⁴': '4', '⁵': '5', '⁶': '6', '⁷': '7', '⁸': '8', '⁹': '9',
          'ⁿ': 'n', 'ʰ': 'h'}
DRAWN = set('→↔≥≤≠∞∈∤÷①②③')


def handify(s):
    """typographic characters -> what a hand writes. Content stays the same."""
    s = s.replace(' · ', ', ').replace(' — ', ' - ').replace('—', '-').replace('–', '-').replace('−', '-')
    s = s.replace('…', '...').replace('« ', '"').replace(' »', '"').replace('«', '"').replace('»', '"')
    s = s.replace('×', 'x').replace('’', "'")
    return s


def parse(s, base='n'):
    """markup -> list of (char, style). styles: n, b (emphasis), o (orange), plus flags ^ / _"""
    s = handify(s)
    out = []
    i = 0
    stack = [base]
    while i < len(s):
        if s.startswith('**', i):
            if stack[-1] == 'b':
                stack.pop()
            else:
                stack.append('b')
            i += 2
            continue
        if s[i] in '^_' and s.startswith('{', i + 1):
            j = s.index('}', i)
            for c in s[i + 2:j]:
                out.append((c, stack[-1], s[i]))
            i = j + 1
            continue
        if s[i] == '{':
            stack.append('o'); i += 1; continue
        if s[i] == '}':
            stack.pop(); i += 1; continue
        c = s[i]
        if c in SUPMAP:
            out.append((SUPMAP[c], stack[-1], '^'))
        else:
            out.append((c, stack[-1], ''))
        i += 1
    return out


# ------------------------------------------------------------------ primitives (display list)
class Page:
    def __init__(self, rng):
        self.r = rng
        self.items = []      # drawn in order
        self.under = []      # highlighter, drawn first
        self.mistakes = {'caret': 0, 'strike': 0, 'over': 0}


def wob_pts(r, p0, p1, wob=0.45, bow=None, ext=True):
    x0, y0 = p0; x1, y1 = p1
    L = math.hypot(x1 - x0, y1 - y0)
    if L < 0.05:
        return [p0, p1]
    ux, uy = (x1 - x0) / L, (y1 - y0) / L
    nx, ny = -uy, ux
    s_ext = r.uniform(-0.7, 1.3) if ext else 0
    e_ext = r.uniform(-0.8, 1.6) if ext else 0
    s_off, e_off = r.uniform(-0.5, 0.5), r.uniform(-0.5, 0.5)
    if bow is None:
        bow = r.uniform(-1, 1) * min(1.8, L * 0.012)
    ph1, ph2 = r.uniform(0, 6.3), r.uniform(0, 6.3)
    f1, f2 = r.uniform(0.6, 1.8), r.uniform(2.5, 6)
    n = max(4, int(L / 3))
    pts = []
    for i in range(n + 1):
        t = i / n
        off = (s_off * (1 - t) + e_off * t + bow * math.sin(math.pi * t)
               + wob * 0.5 * math.sin(ph1 + f1 * 2 * math.pi * t)
               + wob * 0.22 * math.sin(ph2 + f2 * 2 * math.pi * t) + r.uniform(-1, 1) * wob * 0.08)
        a = -s_ext + (L + s_ext + e_ext) * t
        pts.append((x0 + ux * a + nx * off, y0 + uy * a + ny * off))
    return pts


def line(pg, p0, p1, w, col, wob=0.45, bow=None, ext=True):
    pg.items.append(('s', wob_pts(pg.r, p0, p1, wob, bow, ext), w * pg.r.uniform(0.85, 1.15), col))


def rect(pg, x0, y0, x1, y1, w, col):
    line(pg, (x0, y0), (x1, y0), w, col)
    line(pg, (x1, y0), (x1, y1), w, col)
    line(pg, (x1, y1), (x0, y1), w, col)
    line(pg, (x0, y1), (x0, y0), w, col)


def stroke(pg, pts, w, col):
    pg.items.append(('s', pts, w, col))


# ------------------------------------------------------------------ symbols drawn by hand
def sym_width(ch, size, r):
    return {'→': size * r.uniform(0.95, 1.35), '↔': size * 1.15, '≥': size * 0.6, '≤': size * 0.6, '≠': size * 0.6,
            '∞': size * 0.8, '∈': size * 0.55, '∤': size * 0.4, '÷': size * 0.6}.get(ch, size * 0.75)


def draw_sym(pg, ch, x, y, w, size, col, heavy=1.0):
    r = pg.r
    lw = size * 0.085 * heavy
    j = lambda a=0.04: r.uniform(-a, a) * size
    ym = y - size * 0.3
    if ch in '→↔':
        a, b = x + size * 0.06, x + w - size * 0.06
        yb = ym + j(0.05)
        stroke(pg, wob_pts(r, (a, ym + j()), (b, yb), wob=size * 0.03, bow=j(0.04), ext=False), lw, col)
        hl, hs = size * r.uniform(0.18, 0.26), r.uniform(0.6, 0.95)
        stroke(pg, [(b - hl + j(), yb - hl * hs), (b + j(0.02), yb), (b - hl + j(), yb + hl * hs)], lw, col)
        if ch == '↔':
            stroke(pg, [(a + hl + j(), ym - hl * hs), (a + j(0.02), ym), (a + hl + j(), ym + hl * hs)], lw, col)
    elif ch in '≥≤':
        L, R = x + size * 0.08, x + w - size * 0.08
        if ch == '≥':
            pts = [(L + j(), ym - size * 0.2), (R + j(), ym - size * 0.05), (L + j(), ym + size * 0.1)]
        else:
            pts = [(R + j(), ym - size * 0.2), (L + j(), ym - size * 0.05), (R + j(), ym + size * 0.1)]
        stroke(pg, pts, lw, col)
        stroke(pg, [(L + j(), ym + size * 0.24), (R + j(), ym + size * 0.22 + j())], lw, col)
    elif ch == '≠':
        L, R = x + size * 0.06, x + w - size * 0.06
        stroke(pg, [(L, ym - size * 0.08 + j()), (R, ym - size * 0.1 + j())], lw, col)
        stroke(pg, [(L, ym + size * 0.1 + j()), (R, ym + size * 0.08 + j())], lw, col)
        stroke(pg, [(x + w * 0.62 + j(), ym - size * 0.3), (x + w * 0.38 + j(), ym + size * 0.3)], lw, col)
    elif ch == '∞':
        cx, a = x + w / 2, w * 0.42
        pts = [(cx + a * math.sin(t) + j(0.015), ym + a * 0.7 * math.sin(2 * t) / 1.1 + j(0.015))
               for t in [i / 26 * 2 * math.pi for i in range(28)]]
        stroke(pg, pts, lw, col)
    elif ch == '∈':
        cx, rr = x + w * 0.6, size * 0.24
        pts = [(cx + rr * math.cos(t) + j(0.015), ym + rr * math.sin(t) + j(0.015))
               for t in [math.pi / 2 + i / 12 * math.pi for i in range(13)]]
        stroke(pg, pts, lw, col)
        stroke(pg, [(cx - rr + j(0.02), ym), (cx + rr * 0.3, ym + j(0.02))], lw, col)
    elif ch == '∤':
        cx = x + w / 2
        stroke(pg, [(cx + j(), ym - size * 0.4), (cx + j(), ym + size * 0.25)], lw, col)
        stroke(pg, [(cx - size * 0.14, ym + size * 0.08), (cx + size * 0.14, ym - size * 0.12)], lw, col)
    elif ch == '÷':
        L, R = x + size * 0.08, x + w - size * 0.08
        stroke(pg, [(L, ym + j()), (R, ym + j())], lw, col)
        for dy in (-0.2, 0.2):
            cxx, cyy = x + w / 2 + j(), ym + dy * size
            stroke(pg, [(cxx, cyy), (cxx + 0.3, cyy + 0.2)], lw * 1.3, col)
    else:  # circled digits
        d = {'①': '1', '②': '2', '③': '3'}[ch]
        cx, rr = x + w / 2, size * 0.34
        st = r.uniform(0, 6.3)
        pts = [(cx + rr * (1 + r.uniform(-0.06, 0.06)) * math.cos(st + i / 16 * 6.8),
                ym + rr * (1 + r.uniform(-0.06, 0.06)) * math.sin(st + i / 16 * 6.8)) for i in range(17)]
        stroke(pg, pts, lw * 0.8, col)
        ds = size * 0.6
        glyph(pg, d, cx - adv1(d) * ds / 2, ym + ds * 0.35, ds, col, 0)


def glyph(pg, ch, x, y, size, col, rot, heavy=1.0):
    r = pg.r
    pg.items.append(('g', CUR['font'], ch, x, y, size, rot, col,
                     r.uniform(0.94, 1.06), r.uniform(-0.07, 0.07),                  # x-scale, shear
                     [r.uniform(0, 6.3) for _ in range(4)], r.uniform(0.9, 1.5),       # noise phases, freq
                     heavy))


# ------------------------------------------------------------------ handwriting of a paragraph
SMALL_WORDS = {'de', 'la', 'le', 'les', 'en', 'à', 'un', 'une', 'du', 'des', 'et', 'par', 'sur'}


class Word:
    def __init__(self, chars):
        self.chars = chars  # list of (ch, style, pos)

    @property
    def text(self):
        return ''.join(c[0] for c in self.chars)


def words_of(chars):
    ws, cur = [], []
    for c in chars:
        if c[0] == ' ':
            if cur:
                ws.append(Word(cur)); cur = []
        else:
            cur.append(c)
    if cur:
        ws.append(Word(cur))
    return ws


def word_plan(pg, w, S):
    """sample per-char geometry. returns list of (ch, style, pos, dx, size) and total width"""
    r = pg.r
    k = r.uniform(0.95, 1.05)
    plan, tot = [], 0.0
    for ch, st, pos in w.chars:
        size = S * k * r.uniform(0.93, 1.08)
        if pos:
            size *= 0.62
        if ch in DRAWN:
            a = sym_width(ch, size, r)
        else:
            a = adv1(ch) * size * r.uniform(0.85, 0.97)
        plan.append((ch, st, pos, tot, size))
        tot += a
    return plan, tot


def colour_of(st, base):
    return {'o': ORANGE}.get(st, base)


def put_word(pg, plan, x, y, base_col, code=False, squeeze=1.0):
    r = pg.r
    for ch, st, pos, dx, size in plan:
        col = colour_of(st, base_col)
        heavy = 1.0
        if st == 'b':
            if code or CUR['emph'] is not None:
                col = ORANGE if code else CUR['emph']      # key words in colour, like v2
            else:
                heavy = 1.35                                # row labels: just pressed harder
        xx = x + dx * squeeze
        yy = y + r.uniform(-0.07, 0.07) * size
        if pos == '^':
            yy -= size * 0.62
        elif pos == '_':
            yy += size * 0.22
        if ch in DRAWN:
            w = sym_width(ch, size, r) * squeeze
            draw_sym(pg, ch, xx, yy, w, size, col, heavy)
            continue
        rot = r.uniform(-5.5, 5.5)
        if ch.isalpha() and ch.islower() and pg.mistakes['over'] < 7 and r.random() < 0.0035:
            wrong = r.choice([c for c in 'aeosnrumc' if c != ch])
            glyph(pg, wrong, xx, yy, size, col, rot)
            glyph(pg, ch, xx + r.uniform(-0.2, 0.2), yy, size * 1.04, col, rot + r.uniform(-3, 3), heavy * 1.6)
            pg.mistakes['over'] += 1
            continue
        glyph(pg, ch, xx, yy, size, col, rot, heavy)
        if r.random() < 0.008:     # letter traced twice
            glyph(pg, ch, xx + r.uniform(-0.25, 0.25), yy + r.uniform(-0.2, 0.2), size, col, rot + r.uniform(-4, 4), heavy)


def write(pg, text, x0, y_top, width, S, col=BLACK, indent=0, first_indent=0, code=False,
          allow_mistakes=True, draw=True, lh_k=1.04, font='body', emph=ORANGE):
    """handwrite text into box; returns height used. Continuation lines indented by `indent`."""
    prev, prev_e = CUR['font'], CUR['emph']
    CUR['font'], CUR['emph'] = font, emph
    try:
        return _write(pg, text, x0, y_top, width, S, col, indent, first_indent, code, allow_mistakes, lh_k)
    finally:
        CUR['font'], CUR['emph'] = prev, prev_e


def _write(pg, text, x0, y_top, width, S, col, indent, first_indent, code, allow_mistakes, lh_k):
    r = pg.r
    chars = parse(text) if isinstance(text, str) else text
    words = words_of(chars)
    space = adv1(' ') * S
    # plan every word (and its mistake) before wrapping, so widths are honest
    toks = []
    for wi, w in enumerate(words):
        plan, ww = word_plan(pg, w, S)
        txt = w.text
        t = {'plan': plan, 'ww': ww, 'mk': None, 'txt': txt}
        if allow_mistakes and not code:
            if (txt in SMALL_WORDS and 0 < wi < len(words) - 1 and pg.mistakes['caret'] < 4
                    and r.random() < 0.05):
                t['mk'] = 'caret'
                t['w_eff'] = S * 0.35
                pg.mistakes['caret'] += 1
            elif len(txt) >= 4 and txt.isalpha() and pg.mistakes['strike'] < 4 and r.random() < 0.006:
                k = r.randint(2, min(4, len(txt)))
                frag = list(txt[:k])
                i = r.randrange(k)
                frag[i] = r.choice([c for c in 'aeinorstlmc' if c != frag[i].lower()])
                fplan, fww = word_plan(pg, Word([(c, 'n', '') for c in frag]), S)
                t['mk'] = 'strike'; t['fplan'] = fplan; t['fww'] = fww
                t['w_eff'] = fww + space + ww
                pg.mistakes['strike'] += 1
        t.setdefault('w_eff', ww)
        toks.append(t)
    lines = []
    cur, cur_w = [], 0.0
    for t in toks:
        sp = space * r.uniform(0.75, 1.3) if cur else 0
        lim = (width - first_indent) if not lines else width - indent
        we = t['w_eff']
        sq = 1.0
        if cur and cur_w + sp + we > lim:
            over = cur_w + sp + we - lim
            if t['mk'] is None and over < we * 0.35 and r.random() < 0.6:   # cramp the last word
                cur.append((t, sp, max(0.6, (we - over - 0.3) / we)))
                lines.append(cur); cur, cur_w = [], 0.0
                continue
            lines.append(cur)
            cur, cur_w, sp = [], 0.0, 0
        if not cur and we > lim:          # a single word wider than the space: squeeze it
            sq = max(0.5, lim / we)
        cur.append((t, sp, sq))
        cur_w += sp + we * sq
    if cur:
        lines.append(cur)
    y = y_top + S * 0.78
    for li, ln in enumerate(lines):
        x = x0 + (first_indent if li == 0 else indent) + r.uniform(-0.5, 0.7)
        slope = r.gauss(-0.006, 0.007)          # lines drift, mostly up to the right
        drift = r.uniform(-0.3, 0.3)
        cx = x
        for t, sp, sq in ln:
            cx += sp
            base = y + drift + (cx - x) * slope + r.uniform(-0.12, 0.12) * S / 7
            plan, ww = t['plan'], t['ww']
            if t['mk'] == 'caret':
                gap = t['w_eff']
                splan = [(c, st, pos, dx * 0.66, size * 0.66) for c, st, pos, dx, size in plan]
                put_word(pg, splan, cx - ww * 0.33 + gap / 2, base - S * 0.72, col, code)
                stroke(pg, [(cx - S * 0.12, base + S * 0.12), (cx + gap * 0.25, base - S * 0.18),
                            (cx + gap * 0.6, base + S * 0.12)], S * 0.07, col)
                cx += gap
                continue
            if t['mk'] == 'strike':
                fplan, fww = t['fplan'], t['fww']
                put_word(pg, fplan, cx, base, col, squeeze=sq)
                if r.random() < 0.6:
                    line(pg, (cx - 0.5, base - S * 0.3), (cx + fww * sq + 0.5, base - S * 0.34), S * 0.09, col,
                         wob=0.2, ext=False)
                else:
                    pts = []
                    for i2 in range(7):
                        tt = i2 / 6
                        pts.append((cx - 0.4 + (fww * sq + 0.8) * tt + r.uniform(-0.3, 0.3),
                                    base - S * (0.6 if i2 % 2 else 0.05) + r.uniform(-0.3, 0.3)))
                    stroke(pg, pts, S * 0.08, col)
                cx += (fww + space) * sq
            put_word(pg, plan, cx, base, col, code, sq)
            cx += ww * sq
        y += S * lh_k * r.uniform(0.95, 1.07)
    return (y - S * 0.78) - y_top + S * 0.25


def max_word_width(text, S):
    best = 0
    for w in handify(text).replace('**', '').split(' '):
        best = max(best, sum(adv1(c) for c in w) * S)
    return best


def text_natural_width(text, S, font='body'):
    return sum(adv1(c, font) * S * (0.62 if pos else 1) for c, st, pos in parse(text)) + S * 0.2


# ------------------------------------------------------------------ blocks
def layout_block(pg, blk, x, y, W, S):
    kind = blk[0]
    r = pg.r
    if kind == 'h':
        size = S * 1.2
        t = blk[1]
        hh = write(pg, t, x, y + S * 0.15, W, size, GREEN, allow_mistakes=False, font='head')
        tw = text_natural_width(t, size, 'head')
        base = y + S * 0.15 + size * 0.78 + size * 0.28
        if pg.hl_next:
            pg.under.append(wob_pts(r, (x - 1.5, y + S * 0.15 + size * 0.45),
                                    (x + min(W, tw) + r.uniform(1, 5), y + S * 0.15 + size * 0.42), wob=0.8, ext=False))
        if r.random() < 0.75:
            line(pg, (x - 0.5, base + r.uniform(-0.3, 0.3)), (x + min(W, tw) + r.uniform(2, 14), base + r.uniform(-0.8, 0.5)),
                 0.65, GREEN, wob=0.4)
        return hh + S * 0.3
    if kind == 'sub':
        return write(pg, blk[1], x, y, W, S * 1.15, BLUE, allow_mistakes=False, font='head') + S * 0.05
    if kind == 'p':
        return write(pg, blk[1], x, y, W, S)
    if kind == 'note':
        return write(pg, blk[1], x, y, W, S * 0.9)
    if kind in ('ol', 'ul'):
        hsum = 0
        start = blk[2] if len(blk) > 2 else 0
        for i, it in enumerate(blk[1]):
            n = start + i + 1
            lab = f'{n}.' if kind == 'ol' else '-'
            lw = S * (1.15 if kind == 'ol' and n >= 10 else 0.85)
            write(pg, lab, x + S * 0.15, y + hsum, lw + S, S, BLACK, allow_mistakes=False)
            hsum += write(pg, it, x + lw + S * 0.35, y + hsum, W - lw - S * 0.35, S) - S * 0.05
        return hsum
    if kind == 'code':
        hsum = 0
        ind = S * 0.75
        for ln in blk[1]:
            hsum += write(pg, ln, x + ind, y + hsum, W - ind, S * 0.97, indent=S * 0.8, code=True) - S * 0.12
        col = BLUE if r.random() < 0.4 else BLACK
        line(pg, (x + S * 0.2, y + S * 0.1), (x + S * 0.2 + r.uniform(-0.6, 0.6), y + hsum), 0.75, col, wob=0.3)
        return hsum + S * 0.12
    if kind == 'box':
        pad = S * 0.45
        hsum = pad * 0.7
        if blk[1]:
            hsum += write(pg, blk[1], x + pad, y + hsum, W - 2 * pad, S * 1.1, BLUE, allow_mistakes=False, font='head')
        for b in blk[2]:
            hsum += layout_block(pg, b, x + pad, y + hsum, W - 2 * pad, S)
        hsum += pad * 0.35
        rect(pg, x, y, x + W, y + hsum, 0.7, GREEN)
        return hsum + S * 0.1
    if kind == 'chips':
        cx = x
        hmax = 0
        for c in blk[1]:
            cw = text_natural_width(c, S) + S * 0.5
            hh = write(pg, c, cx + S * 0.25, y + S * 0.15, cw, S, allow_mistakes=False)
            rect(pg, cx, y, cx + cw, y + hh + S * 0.1, 0.6, BLACK)
            cx += cw + S * 0.3
            hmax = max(hmax, hh + S * 0.1)
        return hmax + S * 0.15
    if kind == 'table':
        return layout_table(pg, blk[1], blk[2], x, y, W, S)
    if kind == 'title':
        return 0
    raise ValueError(kind)


def layout_table(pg, rows, header, x, y, W, S):
    r = pg.r
    ncol = max(sum(c[1] if isinstance(c, tuple) else 1 for c in row) for row in rows)
    pad = S * 0.32
    nat = [S * 1.2] * ncol
    mn = [S * 1.2] * ncol
    for row in rows:
        ci = 0
        for c in row:
            if isinstance(c, tuple):
                ci += c[1]; continue
            nat[ci] = max(nat[ci], text_natural_width(c, S) + 2 * pad)
            mn[ci] = max(mn[ci], max_word_width(c, S) + 2 * pad + S * 0.2)
            ci += 1
    tot = sum(nat)
    if tot <= W:
        # hand-drawn tables tend to fill the column
        extra = (W - tot)
        widths = [n + extra * n / tot for n in nat]
    else:
        # shrink wide columns first
        widths = nat[:]
        while sum(widths) > W + 0.1:
            over = sum(widths) - W
            big = [i for i, w in enumerate(widths) if w > mn[i] + 0.5]
            if not big:
                widths = [w * W / sum(widths) for w in widths]; break
            share = over / len(big)
            for i in big:
                widths[i] = max(mn[i], widths[i] - share)
    widths = [w * r.uniform(0.97, 1.03) for w in widths]
    k = W / sum(widths)
    widths = [w * k for w in widths]
    xs = [x]
    for w in widths:
        xs.append(xs[-1] + w)
    yy = y
    row_tops = []
    spans = []
    for ri, row in enumerate(rows):
        row_tops.append(yy)
        ci = 0
        hmax = 0
        sp = set()
        for c in row:
            n = 1
            if isinstance(c, tuple):
                c, n = c
                for k2 in range(ci + 1, ci + n):
                    sp.add(k2)
            cw = xs[ci + n] - xs[ci]
            if c:
                hh = write(pg, c, xs[ci] + pad + r.uniform(-0.3, 0.6), yy + pad * 0.55, cw - 2 * pad, S,
                           indent=0, allow_mistakes=False, emph=(None if (ci == 0 or (header and ri == 0)) else ORANGE))
            else:
                hh = S
            hmax = max(hmax, hh)
            ci += n
        spans.append(sp)
        yy += hmax + pad * 0.35
    row_tops.append(yy)
    # grid
    lw = 0.62
    for i, ty in enumerate(row_tops):
        w_ = lw * (1.25 if (header and i == 1) else 1)
        line(pg, (x, ty), (x + W, ty + r.uniform(-0.4, 0.4)), w_, BLACK, wob=0.4)
    for ci in range(ncol + 1):
        # vertical, broken where a spanned cell hides it
        seg0 = row_tops[0]
        for ri in range(len(rows)):
            if ci in spans[ri]:
                if row_tops[ri] > seg0:
                    line(pg, (xs[ci], seg0), (xs[ci], row_tops[ri]), lw, BLACK, wob=0.35)
                seg0 = row_tops[ri + 1]
        if row_tops[-1] > seg0:
            line(pg, (xs[ci] + r.uniform(-0.3, 0.3), seg0), (xs[ci] + r.uniform(-0.6, 0.6), row_tops[-1]), lw, BLACK, wob=0.35)
    return yy - y + S * 0.35


# ------------------------------------------------------------------ page flow
def flow(blocks, S, seed):
    pg = Page(random.Random(seed))
    pg.hl_next = False
    title = blocks[0][1].replace(' · ', ' - ')
    top = MT
    # title
    tsize = S * 2.0
    tw = text_natural_width(title, tsize, 'head')
    tx = (PW - tw) / 2 + pg.r.uniform(-8, 8)
    th = write(pg, title, tx, top, PW - 2 * MX, tsize, RED, allow_mistakes=False, font='head')
    y0 = top + th + S * 0.4
    colw = (PW - 2 * MX - (NCOLS - 1) * GUT) / NCOLS
    col, y = 0, y0
    bottom = PH - MB
    body = list(blocks[1:])
    hl_count = 0
    i = 0
    while i < len(body):
        blk = body[i]
        # keep a heading with what follows
        group = [blk]
        if blk[0] in ('h', 'sub') and i + 1 < len(body):
            group.append(body[i + 1])
        x = MX + col * (colw + GUT)
        need = measure(pg, group, x, colw, S)
        if y + need > bottom and y > y0 + 1:
            # try to split a list / code block across the column break instead of moving it whole
            ti = i if splittable(blk) else (i + 1 if len(group) > 1 and splittable(group[1]) else None)
            done = False
            if ti is not None:
                tb = body[ti]
                for k in range(len(tb[1]) - 1, 0, -1):
                    head, tail = split(tb, k)
                    g2 = ([blk, head] if ti == i + 1 else [head])
                    if y + measure(pg, g2, x, colw, S) <= bottom:
                        body[ti] = head
                        body.insert(ti + 1, tail)
                        done = True
                        break
            if done:
                continue
            col += 1
            if col >= NCOLS:
                return None
            y = y0
            x = MX + col * (colw + GUT)
        if blk[0] == 'h':
            y += S * 0.35 if y > y0 + 1 else 0
            pg.hl_next = (pg.r.random() < 0.28 and hl_count < 4)
            hl_count += pg.hl_next
        hgt = layout_block(pg, blk, x, y, colw, S)
        pg.hl_next = False
        y += hgt + S * 0.12
        i += 1
    # column dividers, like the reference page
    for c in range(1, NCOLS):
        gx = MX + c * (colw + GUT) - GUT / 2
        line(pg, (gx, y0 - S * 0.3), (gx + pg.r.uniform(-2, 2), bottom - pg.r.uniform(10, 60)), 0.75, BLACK, wob=0.6)
    pg.used = (col, y)
    return pg


def splittable(b):
    return b[0] in ('ol', 'ul', 'code') and len(b[1]) > 1


def split(b, k):
    if b[0] == 'ol':
        st = b[2] if len(b) > 2 else 0
        return ('ol', b[1][:k], st), ('ol', b[1][k:], st + k)
    return (b[0], b[1][:k]), (b[0], b[1][k:])


def measure(pg, group, x, colw, S):
    st = pg.r.getstate()
    tmp = Page(random.Random()); tmp.r.setstate(st); tmp.hl_next = False
    need = 0
    for b in group:
        need += layout_block(tmp, b, x, 0, colw, S) + (S * 0.45 if b[0] == 'h' else S * 0.12)
    return need


def fit(blocks, seed):
    lo, hi, best = 5.0, 11.0, None
    for _ in range(14):
        mid = (lo + hi) / 2
        pg = flow(blocks, mid, seed)
        if pg:
            best, lo = (mid, pg), mid
        else:
            hi = mid
    return best


# ------------------------------------------------------------------ render
def render_glyph(ctx, it):
    _, font, ch, x, y, size, rot, col, sx, sh, ph, fq, heavy = it
    ctx.save()
    ctx.translate(x, y)
    ctx.rotate(math.radians(rot))
    ctx.transform(cairo.Matrix(sx, 0, sh, 1, 0, 0))
    ctx.set_font_face(FACE[font])
    ctx.set_font_size(size)
    ctx.move_to(0, 0)
    ctx.text_path(ch)
    path = ctx.copy_path_flat()
    ctx.new_path()
    A = size * 0.012
    f = fq / size * 2 * math.pi
    for kind, pts in path:
        if kind == cairo.PATH_CLOSE_PATH:
            ctx.close_path(); continue
        px, py = pts
        dx = A * (math.sin(px * f + ph[0]) + 0.6 * math.sin(py * f * 1.3 + ph[1]))
        dy = A * (math.sin(py * f + ph[2]) + 0.6 * math.sin(px * f * 1.2 + ph[3]))
        if kind == cairo.PATH_MOVE_TO:
            ctx.move_to(px + dx, py + dy)
        else:
            ctx.line_to(px + dx, py + dy)
    ctx.set_source_rgb(*col)
    w = size * PEN[font] * heavy + (size * 0.02 * (heavy - 1))
    if w > 0.001:
        ctx.fill_preserve()
        ctx.set_line_width(w)
        ctx.set_line_join(cairo.LINE_JOIN_ROUND)
        ctx.stroke()
    else:
        ctx.fill()
    ctx.restore()


def render(pages, out):
    surf = cairo.PDFSurface(out, PW, PH)
    ctx = cairo.Context(surf)
    for pg in pages:
        ctx.set_source_rgb(1, 1, 1); ctx.paint()
        for pts in pg.under:           # highlighter swipes
            ctx.set_source_rgba(*YELLOW, 0.55)
            ctx.set_line_width(pg.hl_w)
            ctx.set_line_cap(cairo.LINE_CAP_ROUND); ctx.set_line_join(cairo.LINE_JOIN_ROUND)
            ctx.move_to(*pts[0])
            for q in pts[1:]:
                ctx.line_to(*q)
            ctx.stroke()
        for it in pg.items:
            if it[0] == 'g':
                render_glyph(ctx, it)
            else:
                _, pts, w, col = it
                ctx.set_source_rgb(*col)
                ctx.set_line_width(w)
                ctx.set_line_cap(cairo.LINE_CAP_ROUND); ctx.set_line_join(cairo.LINE_JOIN_ROUND)
                ctx.move_to(*pts[0])
                for q in pts[1:]:
                    ctx.line_to(*q)
                ctx.stroke()
        ctx.show_page()
    surf.finish()


# ------------------------------------------------------------------ content loading
def _blocks_api():
    return dict(
        title=lambda t: ('title', t), h=lambda t: ('h', t), sub=lambda t: ('sub', t),
        p=lambda t: ('p', t), note=lambda t: ('note', t),
        ol=lambda *it: ('ol', list(it)), ul=lambda *it: ('ul', list(it)), code=lambda *ln: ('code', list(ln)),
        table=lambda rows, header=True: ('table', rows, header),
        box=lambda t, *b: ('box', t, list(b)), callout=lambda *b: ('box', None, list(b)),
        chips=lambda *c: ('chips', list(c)))


if __name__ == '__main__':
    ns = _blocks_api()
    with open(ARGS.content, encoding='utf-8') as f:
        exec(compile(f.read(), ARGS.content, 'exec'), ns)
    pages = []
    for n, blocks in enumerate(ns['PAGES']):
        res = fit(blocks, SEED + n)
        if res is None:
            sys.exit(f'page {n + 1}: content does not fit even at 5 pt - split it or use more columns')
        S, pg = res
        pg.hl_w = S * 1.25
        print(f'page {n + 1}: writing size {S:.2f} pt, mistakes {pg.mistakes}')
        pages.append(pg)
    render(pages, ARGS.out)
    print('saved', ARGS.out)
```

### dump_markup.py

```python
"""dump_markup.py source.pdf > dump.txt
Prints every text line of the source PDF in reading order (column, y) with style markup:
**bold**, _italic_, `mono`, ^{sup}, _{sub}. Use it to transcribe the PDF into content.py."""
import sys
import pymupdf as fitz

doc = fitz.open(sys.argv[1])
for pn, page in enumerate(doc):
    W = page.rect.width
    print(f'=== PAGE {pn + 1}')
    rows = []
    for b in page.get_text('dict')['blocks']:
        for l in b.get('lines', []):
            base = max(s['size'] for s in l['spans'])
            segs = []
            for s in l['spans']:
                t, f = s['text'], s['font']
                if s['size'] < base - 0.5:
                    sub = s['origin'][1] > l['spans'][0]['origin'][1] + 0.3
                    t = ('_{%s}' if sub else '^{%s}') % t
                if 'Mono' in f or 'Courier' in f:
                    t = '`%s`' % t
                if 'Bold' in f:
                    t = '**%s**' % t
                if 'Ital' in f or 'Oblique' in f:
                    t = '_%s_' % t
                segs.append(t)
            x0, y0 = l['bbox'][:2]
            rows.append((int(x0 / (W / 3)), round(y0, 1), round(x0, 1), round(base, 1), ''.join(segs)))
    for col, y, x, size, t in sorted(rows):
        print(f'c{col} y{y:<6} x{x:<6} {size:<4} {t}')
```

### verify_content.py

```python
"""verify_content.py source.pdf content.py
Checks that content.py holds exactly the words and numbers of each source page
(list numbers that the engine adds are reported as 'missing' and are expected)."""
import re, sys
from collections import Counter
import pymupdf as fitz

SUP = {'⁰': '0', '¹': '1', '²': '2', '³': '3', '⁴': '4', '⁵': '5', '⁶': '6', '⁷': '7', '⁸': '8', '⁹': '9', 'ⁿ': 'n', 'ʰ': 'h'}


def words(s):
    for a, b in SUP.items():
        s = s.replace(a, b)
    s = re.sub(r'\*\*|\^\{|_\{|[{}]', '', s).lower()
    return Counter(re.findall(r"[a-zà-ÿœæ0-9]+", s))


def flat(blocks):
    out = []
    for b in blocks:
        k = b[0]
        if k in ('title', 'h', 'sub', 'p', 'note'):
            out.append(b[1])
        elif k in ('ol', 'ul', 'code', 'chips'):
            out += b[1]
        elif k == 'table':
            out += [c[0] if isinstance(c, tuple) else c for row in b[1] for c in row]
        elif k == 'box':
            out += ([b[1]] if b[1] else []) + flat(b[2])
    return out


api = dict(title=lambda t: ('title', t), h=lambda t: ('h', t), sub=lambda t: ('sub', t), p=lambda t: ('p', t),
           note=lambda t: ('note', t), ol=lambda *i: ('ol', list(i)), ul=lambda *i: ('ul', list(i)),
           code=lambda *i: ('code', list(i)), table=lambda r, header=True: ('table', r, header),
           box=lambda t, *b: ('box', t, list(b)), callout=lambda *b: ('box', None, list(b)),
           chips=lambda *c: ('chips', list(c)))
exec(open(sys.argv[2], encoding='utf-8').read(), api)
doc = fitz.open(sys.argv[1])
ok = True
for i, blocks in enumerate(api['PAGES']):
    src, mine = words(doc[i].get_text()), words(' '.join(flat(blocks)))
    miss, extra = src - mine, mine - src
    print(f'page {i + 1}: missing {dict(miss) or "none"} | extra {dict(extra) or "none"}')
    ok &= not extra and all(k.isdigit() for k in miss)
print('OK (only list numbers missing)' if ok else 'MISMATCH - fix content.py before rendering')
```
