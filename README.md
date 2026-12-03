# Verso — Bilingual Book Translator & Reading Workbench

**Local-First desktop workbench** for long-form eBook translation and bilingual reading (**Windows** & **macOS**).

- **Download Latest Release**: [GitHub Releases](https://github.com/Tx77/verso-releases/releases/latest)
- **Bug Reports & Feedback**: [Open an Issue](https://github.com/Tx77/verso-releases/issues) *(you can export sanitized logs from **Settings → General → Export Diagnostic Logs** — all API keys and license keys are automatically stripped)*

---

## Highlights

- **Book Bible & Glossary Memory**: Pin a global Book Bible across chapters (KV/Prefix Cache friendly) and keep character, place, and terminology translations consistent.
- **12+ Languages & Genre Presets**: Tailored flows for **Novels**, **Magazines & News**, and **Non-Fiction** — including CJK ↔ English chunking and glossary extraction.
- **Layout-Preserving Monolingual & Bilingual EPUB / PDF Export**: Export interleaved bilingual EPUBs preserving original covers, images, CSS, and table of contents.
- **Local Free or Cloud BYOK**: Auto-detects local **Ollama** and **LM Studio**, or connect your own key for **OpenRouter / DeepSeek / OpenAI / Claude / Gemini / GLM / Qwen**.
- **Built-in Zero-Config Sample Book**: Launch Verso and open the bundled sample book immediately — no API key needed.
- **3 Themes & Reader Typography**: **Dark**, **Parchment**, and **Daylight** themes with adjustable Serif/Sans fonts, line height, column width, and contextual `Explain` selection lookup.

---

## First-Launch Security Prompts (Unsigned Community Builds)

Early public builds are not yet EV code-signed, so your OS may display an unrecognized publisher warning on first launch:

### Windows — Microsoft Defender SmartScreen

1. Click **"More info"** below the warning text.
2. Click **"Run anyway"** at the bottom right.

### macOS — Gatekeeper

1. Open `/Applications` in Finder, **Control-click (Right-click)** `Verso.app`, choose **Open**, and confirm **Open**.
2. Or go to **System Settings → Privacy & Security → Open Anyway** after trying once.
3. Terminal fallback if macOS reports the app is damaged:
   ```bash
   xattr -cr /Applications/Verso.app
   ```
