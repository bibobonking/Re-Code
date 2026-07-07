# 🔍 Re-Code

**Re-Code** is a free, open-source CLI tool that reviews your code — checking syntax, style, and conventions across multiple programming languages. No accounts, no AI, no limits. Just run it and get clean, actionable feedback.

```bash
pip install re-code
recode review .
```

---

## ✨ Features

| Feature | Details |
|---------|---------|
| **Multi-language** | Python, JavaScript, TypeScript, Go, C#, C/C++ |
| **Syntax checking** | Catches missing brackets, invalid syntax, unbalanced braces |
| **Style checking** | Line length, trailing whitespace, indentation consistency |
| **Convention checking** | Naming rules (snake_case, PascalCase), best-practice violations |
| **Zero dependencies** | Pure Python stdlib — no npm, no gems, no cargo |
| **Works offline** | No cloud, no tracking, no telemetry |
| **Git-aware** | `--git-only` reviews only changed files |
| **JSON output** | `--format json` for CI pipelines |

---

## 🚀 Quick Start

### Install

```bash
pip install re-code
```

Or install from source:

```bash
git clone https://github.com/your-username/re-code.git
cd re-code
pip install .
```

### Run

```bash
# Review current directory
recode review .

# Review a single file
recode review main.py

# Review with JSON output
recode review . --format json

# Review only git-changed files
recode review . --git-only

# Skip specific checks
recode review . --skip-convention
recode review . --skip-style
recode review . --skip-syntax

# Show version
recode --version
```

---

## 📋 Output Example

```
 Re-Code v1.0.0 — Code Review Engine
================================================================================

  [OK] main.py (Python)
     /home/user/project/src/main.py
     [~] WARN (STYLE) @ 42:100
       Line exceeds 100 characters (115 chars)
       -> Split the line or wrap it.
     [~] WARN (CONVENTION) @ 15:0
       Function name 'startProcess' is not snake_case.
       -> Rename to 'start_process'

  [OK] utils.js (JavaScript)
     /home/user/project/src/utils.js
     All checks passed

================================================================================
   Summary: 2 files | All passed | 0 errors | 2 warnings | 0 info
```

---

## 🌐 Language Support

| Language   | Syntax | Style | Convention |
|-----------|:------:|:-----:|:----------:|
| Python    | ✓      | ✓     | ✓          |
| JavaScript| ✓      | ✓     | ✓          |
| TypeScript| ✓      | ✓     | ✓          |
| Go        | ✓      | ✓     | ✓          |
| C#        | ✓      | ✓     | ✓          |
| C/C++     | ✓      | ✓     | ✓          |

Each language checker runs **three layers** of analysis:

1. **External tool** (when available) — e.g., `ast.parse` for Python, `node --check` for JS, `dotnet build` for C#, `go vet` for Go, `gcc -fsyntax-only` for C/C++
2. **Static analysis** — regex-based pattern matching for style and structure
3. **Balance check** — bracket/paren/brace balancing across all languages

---

## 🛠️ Supported File Extensions

| Language     | Extensions                          |
|-------------|-------------------------------------|
| Python      | `.py`                               |
| JavaScript  | `.js`, `.jsx`                       |
| TypeScript  | `.ts`, `.tsx`                       |
| Go          | `.go`                               |
| C#          | `.cs`                               |
| C           | `.c`, `.h`                          |
| C++         | `.cpp`, `.cxx`, `.cc`, `.hpp`, `.h` |

---

## 📦 Installation for Distribution

Re-Code is packaged as a Python wheel. You can distribute the `.whl` file directly:

```bash
# Download from GitHub Releases
pip install re_code-1.0.0-py3-none-any.whl

# Or install from local build
cd re-code/
python -m build
pip install dist/re_code-1.0.0-py3-none-any.whl
```

After installation, the `recode` command is available globally:

- **Windows**: `recode.cmd` (Command Prompt), `recode.ps1` (PowerShell)
- **Linux/macOS**: `recode` (shell)

---

## 🧪 Exit Codes

| Code | Meaning |
|:----:|---------|
| 0    | No errors (warnings/info only) |
| 1    | One or more errors found |

Useful for CI pipelines and pre-commit hooks.

---

## 🧑‍💻 Development

```bash
git clone https://github.com/your-username/re-code.git
cd re-code
pip install -e .    # editable install
```

### Project Structure

```
re-code/
├── recode/
│   ├── cli.py                 # Command-line interface
│   ├── engine.py              # Review engine
│   ├── scanner.py             # File discovery
│   ├── reporter.py            # Output formatter
│   ├── models.py              # Data models
│   ├── languages/
│   │   ├── base.py            # Base checker class
│   │   ├── python_checker.py  # Python rules
│   │   ├── javascript_checker.py  # JS/TS rules
│   │   ├── go_checker.py      # Go rules
│   │   ├── csharp_checker.py  # C# rules
│   │   └── c_cpp_checker.py   # C/C++ rules
├── pyproject.toml
├── README.md
├── recode.cmd                 # Windows CMD wrapper
├── recode.ps1                 # PowerShell wrapper
└── dist/                      # Built packages
    ├── re_code-1.0.0-py3-none-any.whl
    └── re_code-1.0.0.tar.gz
```

---

## 📄 License

**MIT License** — free to use, modify, and distribute.

See [LICENSE](LICENSE) for details.

---

## 🙋 FAQ

**Q: Does Re-Code send my code anywhere?**  
No. Everything runs locally. No internet, no telemetry, no cloud.

**Q: Do I need an account?**  
No. No registration, no API keys, no login.

**Q: What Python version do I need?**  
Python 3.10 or higher.

**Q: Does Re-Code need Node.js / Go / .NET to work?**  
No. All fallback checks work with Python stdlib only. External tools are called only if available, and their absence doesn't break anything.

**Q: Can I use Re-Code in CI/CD?**  
Yes. Use `--format json` for machine-readable output and check the exit code.

---

> Built with ❤️ for developers who want clean code without the hassle.
