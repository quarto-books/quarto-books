# Quarto Books

Umbrella repository for converting Lean 4 textbooks (Verso, mdBook, Sphinx) into standard Quarto Book repositories.

## Directory Structure

```text
quarto-books/
├── converters/          # Format converters (Git submodules)
│   ├── verso2quarto
│   ├── mdbook2quarto
│   └── sphinx2quarto
├── books/               # Converted Quarto Books (Git submodules)
│   ├── functional-programming-in-lean
│   ├── functional-programming-in-lean-zh
│   ├── theorem-proving-in-lean4
│   ├── theorem-proving-in-lean4-zh
│   ├── lean-reference-manual
│   ├── lean4-metaprogramming-book
│   ├── mathematics-in-lean
│   └── mathematics-in-lean-zh
├── upstream/            # Local upstream source clones (gitignored, listed in upstream.json)
├── upstream.json        # Upstream repository & converter mapping
└── .gitmodules
```

## Getting Started

Clone with all converter and book submodules:

```bash
git clone --recursive git@github.com:quarto-books/quarto-books.git
```

If already cloned without `--recursive`:

```bash
git submodule update --init --recursive
```
