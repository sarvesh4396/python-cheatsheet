<div align="center">

# 🐍 Modern Python Cheat Sheet

**A printable, no-fluff Python reference updated for Python 3.15: 4 dense pages, every new feature tagged with the version that added it.**

[![Python](https://img.shields.io/badge/Python-3.8%E2%80%933.15-3776AB?logo=python&logoColor=white)](https://docs.python.org/3/whatsnew/)
[![Format](https://img.shields.io/badge/format-PDF%20%C2%B7%20A4%20landscape-1f3a5f)](#-download)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![GitHub stars](https://img.shields.io/github/stars/sarvesh4396/python-cheatsheet?style=social)](https://github.com/sarvesh4396/python-cheatsheet/stargazers)

[**⬇ Download the PDF**](python-cheatsheet.pdf)

[![Python Cheat Sheet preview](images/python-cheatsheet-preview.png)](python-cheatsheet.pdf)

</div>

---

## Why another cheat sheet?

Most Python cheat sheets stop at Python 3.6. They miss `match`, the walrus operator, `X | None` types, t-strings, `except*`, `frozendict` and lazy imports, all features you now meet in real code and in interviews.

This one is:

- **Current:** covers Python 3.8 → 3.15, and every newer feature is tagged with the version that added it (`3.12+`, `3.14+`…), so you know what runs on your Python.
- **Dense:** 4 pages that use the whole sheet of paper, no logos and no filler.
- **Checked:** the example outputs were run on Python 3.13, 3.14 and 3.15.
- **Practical:** includes short tips on common mistakes, a Big-O table and a "what's new in each version" summary.
- **Printable:** made for A4 landscape, and it also prints well on US Letter.

## 📄 What's inside

| Page | Topics |
|---|---|
| **1. Basics** | Running Python · REPL · data types & conversion · variables & unpacking · strings, slicing, bytes · f-strings & format specs · t-strings · numbers, `math`, `decimal`, `random`, `statistics` · built-ins · dunder methods |
| **2. Control flow & functions** | `if` / ternary · comparisons · `match`/`case` patterns · loops · `itertools` · parameters (`/`, `*`, `*args`, `**kwargs`) · closures · decorators · `functools` · generators · classes, properties, inheritance · dataclasses · enums |
| **3. Data & types** | Exceptions, `except*`, `add_note` · lists · tuples · sets · dicts · `frozendict` · `collections`, `heapq`, `bisect` · comprehensions · type hints, generics, `TypedDict`, `Protocol`, `TypeIs` · context managers · iterators · ABCs |
| **4. Real-world toolkit** | Files & `pathlib` · JSON / CSV / TOML · dates & time zones · regex · imports & lazy imports · venv & pip · `asyncio`, `TaskGroup`, thread/process pools · debugging, testing, profiling · `os`/`sys`/`subprocess`/`argparse` · operator precedence · Big-O table · PEP 8 · idioms · what's new in 3.8 → 3.15 |

### A taste of the tips

What does this print?

```python
print(round(2.5), round(3.5))
print({True, 1, 1.0})
```

<details>
<summary>Show answer</summary>

```python
2 4
{True}
```

`round()` sends ties to the **even** number, so 2.5 rounds down. And `True == 1 == 1.0` with equal hashes, so the set keeps only the first one. Both tips are on the sheet, next to the topics they belong to.

</details>

## ⬇ Download

[**python-cheatsheet.pdf**](python-cheatsheet.pdf): 4 pages, A4 landscape

**Printing tips**

- Paper: **A4, landscape**, scale **100%** / "Actual size".
- US Letter: choose **"Fit to page"**.
- Double-sided: print it on 2 sheets and keep it next to your keyboard.

## 🗺️ Roadmap

- [x] Python 3.15 edition
- [ ] US Letter edition
- [ ] Dark, screen-friendly edition
- [ ] Python 3.16 update (October 2027)

Want a sheet on another topic? [Open an issue](https://github.com/sarvesh4396/python-cheatsheet/issues/new) and tell me.

## 🤝 Contributing

Found a mistake, an outdated example or a missing topic? Please [open an issue](https://github.com/sarvesh4396/python-cheatsheet/issues/new) with:

1. The page and section (e.g. *page 3, Dictionaries*)
2. What's wrong, plus the Python version you tested on
3. A suggested fix, if you have one

Every accepted correction will be credited in the release notes.

## ⭐ Support this project

If this sheet saved you a search, a bug or an interview question:

- **Star this repo.** It helps other developers find it.
- **Share it** with a friend, your team or your study group.
- **Sponsor me** on [GitHub Sponsors](https://github.com/sponsors/sarvesh4396) to keep the sheet updated for every new Python release.

## 📜 License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): you are free to share, print and adapt this sheet, including for teaching and commercial use, as long as you **credit Sarvesh Dwivedi** and link back to this repo.

---

<div align="center">

Made by **[Sarvesh Dwivedi](https://github.com/sarvesh4396)** · If you print it, star it ⭐

</div>
