# BloodPad++

[![Blood v0.0.27](https://img.shields.io/badge/Blood-v0.0.27-blue.svg)](https://blood-lang.org)
[![Windows D3D12](https://img.shields.io/badge/Platform-Windows_D3D12-orange.svg)]()
[![Binary 1.83 MB](https://img.shields.io/badge/Binary_Size-1.83_MB-success.svg)]()
[![0 External DLLs](https://img.shields.io/badge/Dependencies-0_External_DLLs-informational.svg)]()
[![Tests 36/36](https://img.shields.io/badge/Tests-36%2F36_Passed-brightgreen.svg)]()
[![MIT License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**BloodPad++** is a lightning-fast, zero-dependency native text editor written entirely in the **Blood** programming language (`v0.0.27`). Rendering directly through **Direct3D 12 + DirectWrite + Win32/DComp + UIA**, it delivers blistering native performance with zero external DLL dependencies and a single executable footprint of just **1.83 MB**.

---

## 📸 Screenshots

| Dark Mode (OneDark Theme) | Light Mode (High Contrast) | Find & Replace Bar |
|:---:|:---:|:---:|
| ![Dark Mode](docs/screenshots/dark-mode.png) | ![Light Mode](docs/screenshots/light-mode.png) | ![Find & Replace](docs/screenshots/find-replace.png) |

---

## 🧬 What is Blood?
Blood (`anomalyco/blood`) is a next-generation systems programming language featuring:
- **Zero Garbage Collection & Zero Lifetime Annotations** for deterministic performance.
- **Explicit Typed Effects (`needs {}`) & Error Contracts (`fails {}`)** enforced at compile time.
- **Incremental Checking & Native First-Party Packages** (`pkg/ui`, `pkg/syntax`) designed for maximum speed and correctness.

---

## ⚡ What Makes BloodPad++ Stand Out
- **Native Direct3D 12 Engine**: GPU-accelerated rendering using Blood's first-party `ui` and `syntax` packages with **0 external DLLs**.
- **Arabic & UTF-8 Boundary-Safe Editing**: Robust multi-byte character handling and cursor navigation.
- **Deterministic Headless UI Tests & `MemFs`**: Tested rigorously with `36/36` passing tests.
- **Built-in Performance Profiler**: Instant benchmarks via `.\bloodpad.exe --bench`.

---

## 📊 File Performance Benchmarks
Tested on a **13th Gen Intel(R) Core(TM) i7-13620H**, Microsoft Windows 11 Pro (`10.0.26300`). Median of 3 consecutive runs via `.\bloodpad.exe --bench`:

| File Size | Exact Bytes | Lines | Load + Parse | Highlight (Top 45L) | Highlight (Mid 45L) | Find All | Matches | Replace All | Save |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **10 KB** | 10,252 | 529 | 30.29 ms | 0.13 ms | 0.09 ms | 0.02 ms | 44 | 0.10 ms | 15.76 ms |
| **100 KB** | 102,520 | 5,281 | 48.70 ms | 0.01 ms | 0.31 ms | 0.05 ms | 440 | 0.21 ms | 3.33 ms |
| **1 MB** | 1,048,733 | 54,013 | 98.73 ms | 0.03 ms | 3.00 ms | 0.66 ms | 4,501 | 1.87 ms | 19.31 ms |
| **5 MB** | 5,242,966 | 270,025 | 1,031.63 ms | 0.01 ms | 15.27 ms | 3.06 ms | 22,502 | 9.73 ms | 24.75 ms |

> **Honest Technical Notes**:
> - **Top 45L Highlight** is ~0.01–0.13 ms even on 5 MB because Blood's `syntax` lexer scans only visible lines from the top.
> - **Mid 45L** on 270K lines takes ~15.3 ms because it scans stateful multi-line comments/strings from line 0 without checkpoint caching yet.
> - **Load+Parse** on 5 MB takes ~1.0 s because `TextBuffer` splits text into a `Vec<str>` line-by-line rather than a piece table/rope (a clear roadmap item!).

---

## 🏛️ Architecture

```mermaid
flowchart TD
    A["main.blood (CLI & Window Entry)"] --> B["ui_view.blood (UI Layout & Event Dispatch)"]
    B --> C["editor_state.blood (Tabs, Undo/Redo, Find/Replace)"]
    C --> D["buffer.blood (Line-based Text Buffer)"]
    C --> E["highlight.blood (11-Language Syntax Lexer)"]
    B --> F["pkg/ui (Direct3D 12 & DirectWrite)"]
    E --> G["pkg/syntax (Token Rules)"]
    C --> H["bench_files.blood (Performance Suite)"]
```

---

## ⌨️ Features & Shortcuts

### Supported Languages (11)
Plain, Blood, Rust, Python, JS/TS, JSON, C/C++, SQL, Shell, Config, Diff.

### Keyboard Shortcuts
- **File**: `Ctrl+N` (New), `Ctrl+O` (Open), `Ctrl+S` (Save), `Ctrl+Shift+S` (Save As), `Ctrl+W` (Close Tab)
- **Navigation**: `Ctrl+Tab` (Next Tab), `Ctrl+G` (Go to Line), `F3`/`Shift+F3` (Next/Prev Match)
- **Editing**: `Ctrl+Z` (Undo), `Ctrl+Y` (Redo), `Ctrl+A` (Select All), `Ctrl+C`/`X`/`V` (Clipboard)
- **Find & Replace**: `Ctrl+F` (Find), `Ctrl+H` (Replace)
- **Productivity**: `Ctrl+D` (Duplicate Line), `Ctrl+L` (Delete Line), `Ctrl+/` (Toggle Comment), `Alt+Up`/`Down` (Move Line)
- **View & Control**: `Ctrl+=`/`-`/`0` (Zoom In/Out/Reset), `Esc` (Close Bars / Clear Selection)

---

## 🚀 Build & Run on Windows

1. Ensure Blood (`v0.0.27`) and the native LLVM toolchain are installed.
2. Check, test, and build:
   ```cmd
   blood check
   blood lint
   blood test
   blood build -o bloodpad.exe
   ```
3. Run or benchmark:
   ```cmd
   .\bloodpad.exe
   .\bloodpad.exe --bench
   ```

---

## 🎛️ CLI Flags
- `bloodpad.exe` — Launch empty or with default tabs.
- `bloodpad.exe file1.blood file2.rs` — Open specific files.
- `bloodpad.exe --theme light` — Start in light mode.
- `bloodpad.exe --find pub` — Open Find bar with initial query.
- `bloodpad.exe --bench` — Run automated benchmark suite and print results.

---

## ⚠️ Known Limitations & Roadmap
1. Blood is **early pre-alpha**; Windows x86-64 support is experimental.
2. `Wrap: ON/OFF` button currently toggles `word_wrap` state only — visual soft-wrapping is planned.
3. `ui.desktop` (`win/desktop_win.c`) fails Blood v0.0.27 MSVC inline-asm guard, so Open/Save dialogs use PowerShell STA `System.Windows.Forms`.
4. Mid-file highlighting scans lexer state from line 0 (checkpoint caching coming soon), and `TextBuffer` uses `Vec<str>` (rope/piece table planned).

---

## العربية — نظرة سريعة

**BloodPad++** هو محرر نصوص سريع وعالي الأداء مبني بالكامل بلغة **Blood** ويعتمد على رسومات **Direct3D 12** الأصلية دون أي اعتمادية على مكتبات خارجية (`0 External DLLs`).

### الميزات الرئيسية:
- **أداء استثنائي بحجم صغير:** حجم التنفيذي `1.83 MB` واستهلاك ذاكرة لا يتجاوز `~124.5 MB`.
- **دعم كامل لـ 11 لغة برمجة** مع تمييز نحوي فائق السرعة.
- **دعم اللغة العربية والترميز العالمي (UTF-8)** بكفاءة تامة.
- **مجموعة اختبارات شاملة ومعايير أداء مدمجة.**

للمزيد من التفاصيل حول كيفية بناء المشروع وهندسته الداخلية، راجع ملف [HOW_IT_WAS_BUILT.md](HOW_IT_WAS_BUILT.md).
