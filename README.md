# 🔍 mgrep

**A fast, native CLI text search tool (`grep` / `ripgrep` alternative) written in [Mirai](https://mirailang.vercel.app/).**
---

## ✨ Features

- **Single-File & Recursive Search** — Search inside a specific file or traverse entire directory trees automatically.
- **Native Performance** — Compiled directly to machine code through Mirai and LLVM with zero runtime overhead.
- **Multithreaded Scanning** — Parallelizes file searches across all CPU cores.
- **Case-Insensitive Search (-i)** — Optional flag to ignore uppercase/lowercase differences.

## 📦 Build & Install

Make sure you have the [Mirai compiler](https://mirailang.vercel.app/) (`v0.5.2+`) and `clang` available in your `PATH`.

```bash
git clone https://github.com/githubSomy/mgrep.git
cd mgrep
mirai build main.mi -o mgrep
```

## 🚀 Usage

```bash
mgrep <pattern> <path> [-i]
```

| Argument | Description | Example |
| :--- | :--- | :--- |
| `<pattern>` | Text substring to search for | `"mirai"` or `mirai` |
| `<path>` | Target file or directory path | `./src` or `text.txt` |
| `[-i]` | Optional case-insensitive search flag | `-i` |

### Examples

```bash
# Search inside a single file
$ mgrep mirai text.txt
2: mirai
4: mirai mirai
5: mirai

# Search recursively across a directory
$ mgrep mirai ./mgrep
./mgrep/text.txt:2: mirai
./mgrep/text.txt:4: mirai mirai
./mgrep/text.txt:5: mirai

# Case-insensitive search
$ mgrep MIRAI text.txt -i
2: mirai
5: MIRAI
6: MiRaI
```

## 🗺️ Roadmap

- [x] **`v0.1.0`** — Single-file pattern search with line numbers
- [x] **`v0.2.0`** — Recursive directory traversal
- [x] **`v0.3.0`** — Case-insensitive search (`-i`) & multithreaded scanning (`parallelFor`)
- [ ] **`v0.4.0`** — Highlighted terminal matches & `.gitignore` support

## 📄 License

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for more information.
