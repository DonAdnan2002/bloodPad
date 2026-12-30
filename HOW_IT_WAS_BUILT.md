# How BloodPad++ Was Built

A technical engineering retrospective on building **BloodPad++** — a high-performance native text editor written entirely in the **Blood** programming language (`v0.0.27`), rendering via Direct3D 12, and executing on Windows x86-64 with zero external DLL dependencies.

---

## 1. Zero-UAC Windows Environment Setup
Building a native GUI application in an experimental language (`anomalyco/blood`) on Windows without Administrator privileges required a completely self-contained, portable toolchain:
- **Blood Compiler**: `v0.0.27` (`#7bcb4607`, store vintage `#b6a0044a`) from [blood-lang.org](https://blood-lang.org).
- **Native Toolchain**: Portable LLVM/Clang `23.1.7` + LLD (`x86_64-pc-windows-msvc`) extracted via Python `zstandard`, paired with MSVC `14.50.35717` headers/libs and Windows SDK `10.0.26100.0`.
- **Zero-UAC Execution**: All compilation, linking (`lld-link`), and test execution (`blood check`, `blood test`) run entirely in user-space without UAC prompts.

---

## 2. Architectural Choices & Key Decisions
1. **Virtual Rendering over Per-Line Widgets**:
   Instead of instantiating thousands of individual widget nodes for a 50,000-line file, `ui_view.blood` calculates visible line ranges and paints text efficiently using Blood's first-party `ui.View.paint_rect` and `ui.View.paint_text` APIs combined with `v.on_input` event handlers.
2. **Deterministic Benchmarking**:
   `bench_files.blood` and `bench_tests.blood` utilize `std.perf.now_ns()` for high-resolution timing without needing `.Clock` structs, ensuring precise nanosecond measurements for load, parse, highlight, find, and save operations.
3. **First-Party UI & Syntax Packages**:
   Leverages Blood's native `ui`, `ui.app`, and `syntax` packages (`12` verified dependencies) to deliver Direct3D 12, DirectWrite, Win32/DComp, and UIA support out of the box with **0 external DLLs**.

---

## 3. 5 Real Blood `v0.0.27` Windows Discoveries & Fixes

During the development and testing of BloodPad++, we encountered and resolved several critical language and platform nuances:

1. **`ui.desktop` (`win/desktop_win.c`) MSVC Inline-Asm Guard**:
   Blood's standard `ui.desktop` module attempts to use `__asm__` in C bindings, which is disallowed by MSVC on x86_64. **Fix:** Replaced native desktop dialog calls with a robust PowerShell STA script runner executing `System.Windows.Forms.OpenFileDialog` and `SaveFileDialog`.
2. **`workspace.blood` Reserved Manifest Filename**:
   Naming a source file `workspace.blood` conflicted with Blood's internal workspace manifest resolution. **Fix:** Renamed the module to `editor_state.blood`.
3. **CLI Arguments Off-by-One**:
   In Blood `v0.0.27`, `std.os.args()[0]` refers to the first *user* argument passed to the executable rather than `argv[0]` (the binary path). **Fix:** Adjusted CLI flag parser index logic accordingly.
4. **UI Event Coordinates**:
   `ui.InputEvent` mouse and scroll coordinates are node-relative rather than absolute window-relative. **Fix:** Accounted for viewport offsets during scrolling and text selection.
5. **Checked Arithmetic Safety**:
   Blood's strict checked arithmetic caught a potential `row.len() - 1` integer underflow on empty lines in `highlight.blood` immediately during test runs, preventing runtime panics.

---

## 4. Quality, Security & Multi-Agent Verification Pipeline
Every build goes through rigorous automated verification:
- **Blood Toolchain**: `blood check` -> `ok: check`, `blood lint` -> `ok: 0 lint findings`, `blood test` -> **`36/36` passed** (`buffer_tests`: 15, `highlight_tests`: 7, `editor_state_tests`: 7, `ui_tests`: 4, `bench_tests`: 3).
- **Security Scans**: `gitleaks --redact` -> `no leaks found`, `semgrep p/default` -> `0 findings`.
- **Orchestration**: Developed using the `/adnanflow` unified pipeline combining prompt upgrading, codebase graphing, and multi-file OpenCode delegation.

---

## 5. Build & Verification Pipeline

```mermaid
flowchart LR
    A["Source Code (.blood files)"] --> B["Blood v0.0.27 (check / lint)"]
    B --> C["LLVM / Clang 23.1.7 + LLD"]
    C --> D["bloodpad.exe (1.83 MB Native Binary)"]
    D --> E["Test Suite (36/36 Passed)"]
    E --> F["gitleaks / semgrep / --bench"]
    F --> G["Release v0.1.0 (Windows x86-64 D3D12)"]
```

---

## 6. العربية — نظرة عامة على الهندسة والبناء

يوثق هذا المستند رحلة تطوير **BloodPad++** وكيفية بناء محرر نصوص أداء عالي بلغة **Blood** (`v0.0.27`) مع واجهة رسومية مباشرة عبر **Direct3D 12** ودعم كامل لنظام **Windows x86-64** دون أي اعتمادية على مكتبات خارجية (`0 External DLLs`).

### أهم الإنجازات التقنية:
- **أداء استثنائي وتصميم خفيف:** حجم الملف التنفيذي `1.83 MB` واستهلاك ذاكرة مستقر (`~124.5 MB`) مع دعم ملفات ضخمة حتى `5 MB` (أكثر من 270 ألف سطر).
- **تجاوز عقود النظام بحلول هندسية نظيفة:** استخدام PowerShell STA لاستعراض ملفات الحفظ والفتح (Open/Save Dialogs) لتجاوز قيود MSVC inline-asm.
- **اختبارات شاملة وتأكيد الأمان:** اجتياز `36/36` اختبار وحدة وبدون أي ثغرات أمنية (`gitleaks` و `semgrep`).
