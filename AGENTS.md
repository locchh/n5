# AGENTS.md

## Rules

- **Do not do anything without the user's permission.** Before creating, moving, renaming, editing, or deleting any file or folder, describe the planned change and wait for the user's explicit approval. Do not make extra changes beyond what was approved.

## Project layout

Japanese N5 study notes (Vietnamese), course "Japanese N5 (JF A2-1.1)", textbooks Marugoto A1 and A2-1.

```
assets/                     raw inputs (class reviews, course files). Never edit or delete.
src/                        published content (Vercel serves this folder)
├── llms.txt                index for AI agents (llmstxt.org format); keep its "Cách đọc tài liệu này (dành cho AI)" block
├── index.html              home page: every link from llms.txt as a real HTML link, so AI browsers can click through (generated, never edit by hand)
├── ui/<book>/<topic>.html  one page per topic with the full text of all its notes, so an AI needs one open per topic (generated, never edit by hand)
├── syllabus.md             course info + 63-session schedule (dates → lessons)
├── fundamentals-cores.md   cross-lesson review: fundamentals + core patterns (Bài 3–10, KTBS 1–2)
└── raw/                    the notes (Markdown)
    ├── a1/topic-NN-<slug>/bai-NN/                  one lesson
    ├── a1/topic-NN-<slug>/kien-thuc-bo-sung-N/     one "Kiến thức bổ sung (N)" session
    └── a2-1/topic-NN-<slug>/bai-NN/
```

Allowed files in a lesson / bổ sung folder (only these names):

| File | Content |
|---|---|
| `tu-vung.md` | detailed vocabulary table |
| `kanji.md` | kanji table |
| `rikai.md` | grammar (also counters, checklists, summaries) |
| `tu-vung-tong-hop.md` | course vocabulary list (Từ vựng, Ý nghĩa only); do not merge other content into it |

### Where each lesson goes

Topic folders live under `src/raw/<book>/` (e.g. `src/raw/a1/topic-02-toi/bai-03/`).

| Book | Topic folder | Lessons / sessions |
|---|---|---|
| a1 | `topic-01-tieng-nhat` | bai-01, bai-02 |
| a1 | `topic-02-toi` | bai-03, bai-04 |
| a1 | `topic-03-do-an` | bai-05, bai-06, kien-thuc-bo-sung-1 |
| a1 | `topic-04-nha-cua` | bai-07, bai-08 |
| a1 | `topic-05-sinh-hoat` | bai-09, bai-10, kien-thuc-bo-sung-2 |
| a1 | `topic-06-ngay-nghi-1` | bai-11, bai-12 |
| a1 | `topic-07-pho-phuong` | bai-13, bai-14, kien-thuc-bo-sung-3 |
| a1 | `topic-08-mua-sam` | bai-15, bai-16 |
| a1 | `topic-09-ngay-nghi-2` | bai-17, bai-18, kien-thuc-bo-sung-4 |
| a2-1 | `topic-01-toi-va-gia-dinh` | bai-01, bai-02 |
| a2-1 | `topic-02-cac-mua-va-thoi-tiet` | bai-03, bai-04, kien-thuc-bo-sung-5 |
| a2-1 | `topic-03-thanh-pho-cua-toi` | bai-05, bai-06 |
| a2-1 | `topic-04-di-ra-ngoai` | bai-07, bai-08 |
| a2-1 | `topic-05-ngon-ngu-va-van-hoa-nuoc-ngoai` | bai-09, bai-10, kien-thuc-bo-sung-6 |

## Procedure: adding a new review from `assets/`

Input looks like `assets/japanese_n5_review_YYYY-MM-DD.md` (sections: Main Vocabulary, Main Kanji, Main Grammar, Counters, Review Checklist / Summary).

1. **Check it is new.** Skip files already listed in "Processed reviews" below.
2. **Find the lesson.** Look up the date in the schedule table of `src/syllabus.md`. A session usually covers two half-lessons (e.g. "Kiến thức bổ sung (3) + Bài 15 Katsudoo"), so confirm by matching the review's content against the schedule's topics and the lesson's `tu-vung-tong-hop.md`. If one review covers two lessons, split it. If still unclear, ask the user.
3. **Propose the plan and wait for approval** (see Rules): target folder(s), which files will be created or appended to, and any folder that must be created.
4. **Convert each section** into the allowed files using the formats below:
   - Main Vocabulary → `tu-vung.md`
   - Main Kanji → `kanji.md`
   - Main Grammar, Counters/Counting, Review Checklist, Summary → `rikai.md`
5. **If a target file already exists, append; never overwrite.**
   - Tables: add new rows at the end, continue the `No.` numbering, skip a word/kanji already in the table.
   - `rikai.md`: add new `### Ngữ pháp:` sections at the end; skip a grammar point already present. Checklists and summaries go last, titled with the review date: `### Review Checklist (DD/MM/YYYY)`, `### Tổng kết (DD/MM/YYYY)`.
6. **Fill missing columns** (pitch accent, word type, Âm Hán Việt, Onyomi, Kunyomi, kanji examples). Afterwards tell the user exactly what was filled in, so they can check it.
7. **Update `src/llms.txt`** in that topic's `##` section using the entry formats below (add new lines, or update the word count / grammar list of existing ones). Keep the link order: Từ vựng, Kanji, Ngữ pháp, Từ vựng tổng hợp per lesson, then Kiến thức bổ sung. Links start with `/` (see below).
8. **Regenerate `src/index.html` and `src/ui/`** with the script in "Generating index.html and topic pages" below. Always regenerate them from `llms.txt`; never edit them by hand.
9. **Verify:**
    - every link in `llms.txt` (with the leading `/` removed) points to an existing file under `src/`, and every `.md` file under `src/` is linked;
    - `index.html` lists the same URLs as `llms.txt`, plus one `ui/<book>/<topic>.html` page per topic section;
    - each topic page contains the full text of every note linked in that topic's `llms.txt` section.
10. **Record it** in "Processed reviews" below. Leave the original in `assets/`.

## File formats

H1 of every note: `# Bài N: <Japanese title> — Từ vựng|Kanji|Rikai` (A2-1: `# A2-1 Bài N: …`), or `# Kiến thức bổ sung N — Từ vựng|Kanji|Rikai`. Japanese titles are in the first line of each `tu-vung-tong-hop.md`.

`tu-vung.md`:

```
| No. | Từ vựng | Trọng âm | Phiên âm Romaji | Ý nghĩa | Loại từ |
|---|---|---|---|---|---|
| 1 | かえります（帰ります） | かえりま￢す | Kaerimasu | Trở về | Động từ |
```

- Từ vựng: kana; if the source gives kanji, add it in full-width brackets after the kana.
- Trọng âm: ￢ after the mora where pitch drops; ￣ at the end for flat (heiban). `—` for suffixes/particles whose pitch depends on the word before.
- Romaji: capitalised, long vowels written double (Kaerimasu, Boushi, Tanjoubi, Tii kappu), never macrons.
- Loại từ: Danh từ, Động từ, Tính từ đuôi i, Tính từ đuôi na, Phó từ, Trợ từ, Từ để hỏi, Tiếp vĩ ngữ.

`kanji.md`:

```
| No. | Kanji | Âm Hán Việt | Onyomi | Kunyomi | Ý nghĩa | Ví dụ |
|---|---|---|---|---|---|---|
| 1 | 帰 | Quy | き | かえ-ります | Trở về | 帰ります（かえります）: Trở về |
```

- Kunyomi okurigana after `-`, verbs in ます form; `―` when there is no reading.
- Compound words: one row, per-kanji readings as `時: じ<br>計: けい`.
- Several examples separated by `<br>`.

`rikai.md` (one block per grammar point):

```
### Ngữ pháp: <pattern>

**Câu cơ bản:**
- <Japanese>  
  <romaji (optional)>  
  <Vietnamese>

**Cách dùng:** <when to use>

**Mẫu câu 1:**
- <Japanese>  
  <Vietnamese>

**Giải thích:**
- <notes, tables>
```

`llms.txt` entries (inside the topic's `##` section). Links are root-relative (start with `/`, no domain), so the site works on any domain. Tradeoff: ChatGPT's browsing tool may refuse URLs it has to build from relative links. `<path>` is the file's path under `src/`.

```
- [Bài N — Từ vựng](/<path>/tu-vung.md): <count> từ — <themes>
- [Bài N — Kanji](/<path>/kanji.md): <kanji separated by spaces>
- [Bài N — Ngữ pháp](/<path>/rikai.md): <grammar points separated by ;>
- [Kiến thức bổ sung N — Ngữ pháp](/<path>/rikai.md): <grammar points>
```

## Generating index.html and topic pages

ChatGPT's browser can click real `<a href>` links on an HTML page, but usually won't open URLs it only sees as text in a `.txt` or `.md` file, and each page it opens may fail. So `index.html` repeats `llms.txt` as an HTML page (same sections and links), each topic section also gets `ui/<book>/<topic>.html` with the full text of all its notes (one open per topic). Run from the repo root:

```bash
python3 - <<'EOF'
import html, re
from pathlib import Path
src = Path("src"); B = "/"
idx = (src / "llms.txt").read_text(encoding="utf-8")
title = idx.splitlines()[0].lstrip("# ").strip()
summary = re.search(r"^> (.+)$", idx, re.M).group(1)
esc = lambda s: html.escape(s, quote=True)
code = lambda s: re.sub(r"`([^`]+)`", r"<code>\1</code>", esc(s))  # `x` → <code>x</code>
LINK = re.compile(r"- \[([^\]]+)\]\((" + re.escape(B) + r"[^)]+)\)(?::\s*(.*))?")
STYLE = "body{max-width:46rem;margin:0 auto;padding:1rem;font:16px/1.6 system-ui,sans-serif}li{margin:.3rem 0}pre{white-space:pre-wrap;overflow-wrap:anywhere}"

def page(page_title, description, body):
    return f"""<!doctype html>
<html lang="vi">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>{esc(page_title)}</title>
<meta name="description" content="{esc(description)}">
<style>{STYLE}</style>
</head>
<body>
<!-- Generated from llms.txt (see AGENTS.md). Do not edit by hand. -->
{body}
</body>
</html>
"""

home, topics = [], 0
for block in re.split(r"^## ", idx, flags=re.M)[1:]:
    head, *lines = block.splitlines()
    intro = " ".join(l for l in lines if l.strip() and not l.startswith("- ["))
    links = [m.groups() for m in map(LINK.match, lines) if m]
    home.append(f"<h2>{esc(head)}</h2>")
    if intro:
        home.append(f"<p>{code(intro)}</p>")
    # A topic section (its notes live in raw/<book>/<topic>/...) also gets one page with all its notes
    notes = [(n, u, d) for n, u, d in links if u[len(B):].startswith("raw/") and u[len(B):].count("/") == 4]
    if notes:
        book, topic = notes[0][1][len(B):].split("/")[1:3]
        topic_url = f"{B}ui/{book}/{topic}.html"
        parts = [f"<h1>{esc(head)}</h1>", f"<p>{code(intro)}</p>" if intro else "",
                 f'<p><a href="{B}">← Mục lục</a></p>', "<ul>"]
        parts += [f'  <li><a href="#{esc(u[len(B):])}">{esc(n)}</a></li>' for n, u, _ in notes] + ["</ul>"]
        for n, u, _ in notes:
            text = (src / u[len(B):]).read_text(encoding="utf-8").rstrip()
            parts += [f'<h2 id="{esc(u[len(B):])}">{esc(n)}</h2>', f'<p>Nguồn: <a href="{esc(u)}">{esc(u)}</a></p>', f"<pre>{esc(text)}</pre>"]
        out = src / "ui" / book / f"{topic}.html"
        out.parent.mkdir(parents=True, exist_ok=True)
        out.write_text(page(f"{head} — toàn bộ ghi chú", f"Toàn bộ ghi chú của {head}: " + intro, "\n".join(p for p in parts if p)), encoding="utf-8")
        home.append(f'<p><b><a href="{esc(topic_url)}">Toàn bộ {esc(head)} trên một trang</a></b></p>')
        topics += 1
    items = []
    for name, url, desc in links:
        items.append(f'  <li><a href="{esc(url)}">{esc(name)}</a>' + (f": {code(desc)}" if desc else "") + "</li>")
    if items:
        home += ["<ul>", *items, "</ul>"]

intro_html = [f"<h1>{esc(title)}</h1>", f"<p>{code(summary)}</p>",
              f'<p>Dành cho AI: mọi link bên dưới là link thật, mở trực tiếp được. Mỗi topic có một trang "Toàn bộ … trên một trang" chứa mọi ghi chú của topic đó. Bản văn bản của trang này: <a href="{B}llms.txt">llms.txt</a>.</p>']
(src / "index.html").write_text(page(title, summary, "\n".join(intro_html + home)), encoding="utf-8")
print("index.html and", topics, "topic pages written")
EOF
```

## Processed reviews

| Source | Added to |
|---|---|
| `assets/japanese_n5_review_2026-12-02.md` | `src/raw/a1/topic-08-mua-sam/bai-15/` (tu-vung, kanji, rikai) |
| `assets/japanese_n5_review_2026-12-04.md` | `src/raw/a1/topic-07-pho-phuong/kien-thuc-bo-sung-3/` (tu-vung, kanji, rikai) |
| `assets/2026-12-08.md` | `src/raw/a1/topic-08-mua-sam/bai-16/` (tu-vung, kanji, rikai) |
