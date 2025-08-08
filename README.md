# LiteDB-CPP

LiteDB-CPP — a lightweight, educational C++ mini-database with a desktop UI (Qt).  
**Goal:** learn DB internals + ship a polished demo for GitHub/LinkedIn.

## Features (MVP)
- File-backed key-value store + simple record API (CRUD)
- In-memory index for fast lookup
- Desktop UI (Qt) to view/add/edit/delete records
- Export CSV, search, light/dark theme

## Quick start (dev)
Requirements: CMake >= 3.15, C++17, Qt (if building UI)

```bash
git clone git@github.com:venkatgears/LiteDB-CPP.git
cd LiteDB-CPP
mkdir build && cd build
cmake ..
cmake --build .
