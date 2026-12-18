---
trigger: glob
globs: "app/packs/files_docs/**/*.py, app/commercial/**/*.py"
---

# Precision Accounting, Line-by-Line Reader & Billing Rules

1. **Strict `Decimal` Arithmetic:** Never use Python `float` for invoices, taxes, line items, discounts, MRR/ARR, or setup fees. Route all arithmetic checks through `app/core/math_gate.py` using `decimal.Decimal` (`abs((subtotal + tax) - grand_total) <= Decimal("0.01")`).
2. **Pure-Python File Inspection:** Always use pure-Python `filetype` with UTF-8 text sniffing fallback. Never depend on `python-magic` or external libmagic DLLs.
3. **Line-by-Line RLM Document Reader (`line_reader.py`):** Store large PDFs/OCR documents outside the LLM prompt inside a 1-based line-indexed buffer `(line_no, page_no, bounding_box, text)` within the read-only sandbox. Run Pass 1 zero-token regex/`Decimal` jumps before Pass 2 overlapping 40-80 line sliding windows (`read_lines(start, end)`) with exact line citations.
4. **3-Way Commercial Data Separation:** Commercial FastAPI + PostgreSQL endpoints must never ingest or expose customer local files, prompts, scripts, agent memory, or DPAPI keys.
