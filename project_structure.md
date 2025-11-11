# 📁 kompilinks - Project Structure

*Generated on: 09/11/2025, 01:34:52*

## 📋 Quick Overview

| Metric | Value |
|--------|-------|
| 📄 Total Files | 67 |
| 📁 Total Folders | 36 |
| 🌳 Max Depth | 6 levels |
| 🛠️ Tech Stack | React, Next.js, TypeScript, CSS, Node.js, Docker |

## ⭐ Important Files

- 🟡 🚫 **.gitignore** - Git ignore rules
- 🟡 🐳 **Dockerfile** - Docker container
- 🔴 📖 **README.md** - Project documentation
- 🟡 🐳 **docker-compose.yml** - Docker compose
- 🔵 🔍 **eslint.config.mjs** - ESLint config
- 🟡 ▲ **next.config.ts** - Next.js config
- 🔴 📦 **package.json** - Package configuration
- 🟡 🔷 **tsconfig.json** - TypeScript config

## 📊 File Statistics

### By File Type

- ⚛️ **.tsx** (React TypeScript files): 22 files (32.8%)
- 🔷 **.ts** (TypeScript files): 16 files (23.9%)
- 📄 **.sql** (Other files): 5 files (7.5%)
- 🎨 **.svg** (SVG images): 5 files (7.5%)
- ⚙️ **.json** (JSON files): 3 files (4.5%)
- 📖 **.md** (Markdown files): 2 files (3.0%)
- 📄 **.mjs** (Other files): 2 files (3.0%)
- 📄 **.zip** (Other files): 2 files (3.0%)
- 📄 **.example** (Other files): 1 files (1.5%)
- 🚫 **.gitignore** (Git ignore): 1 files (1.5%)
- 🐳 **.dockerfile** (Docker files): 1 files (1.5%)
- ⚙️ **.yml** (YAML files): 1 files (1.5%)
- ⚙️ **.yaml** (YAML files): 1 files (1.5%)
- ⚙️ **.toml** (TOML files): 1 files (1.5%)
- 📄 **.prisma** (Other files): 1 files (1.5%)
- 📄 **.sh** (Other files): 1 files (1.5%)
- 🖼️ **.ico** (Icon files): 1 files (1.5%)
- 🎨 **.css** (Stylesheets): 1 files (1.5%)

### By Category

- **React**: 22 files (32.8%)
- **TypeScript**: 16 files (23.9%)
- **Other**: 12 files (17.9%)
- **Config**: 6 files (9.0%)
- **Assets**: 6 files (9.0%)
- **DevOps**: 2 files (3.0%)
- **Docs**: 2 files (3.0%)
- **Styles**: 1 files (1.5%)

### 📁 Largest Directories

- **root**: 67 files
- **src**: 38 files
- **src/app**: 19 files
- **src/components**: 15 files
- **src/app/api**: 9 files

## 🌳 Directory Structure

```
kompilinks/
├── 📄 .env.example
├── 🟡 🚫 **.gitignore**
├── ⚙️ components.json
├── 🟡 🐳 **docker-compose.yml**
├── 🟡 🐳 **Dockerfile**
├── 🔵 🔍 **eslint.config.mjs**
├── 📄 kompilinks_existing_targets.zip
├── 📄 kompilinks_snapshot_20251109_010015.zip
├── 🔷 next-env.d.ts
├── 🟡 ▲ **next.config.ts**
├── 🔴 📦 **package.json**
├── ⚙️ pnpm-lock.yaml
├── 📄 postcss.config.mjs
├── 📂 prisma/
│   ├── 📂 migrations/
│   │   ├── 📂 20251108223758_init/
│   │   │   └── 📄 migration.sql
│   │   ├── 📂 20251108224855_add_clicks_to_links/
│   │   │   └── 📄 migration.sql
│   │   ├── 📂 20251108230708_add_click_events/
│   │   │   └── 📄 migration.sql
│   │   ├── 📂 20251108231306_add_bio_page/
│   │   │   └── 📄 migration.sql
│   │   ├── 📂 20251108232240_auth_schema_update/
│   │   │   └── 📄 migration.sql
│   │   └── ⚙️ migration_lock.toml
│   └── 📄 schema.prisma
├── 📖 project_structure.md
├── 🌐 public/
│   ├── 🎨 file.svg
│   ├── 🎨 globe.svg
│   ├── 🎨 next.svg
│   ├── 🎨 vercel.svg
│   └── 🎨 window.svg
├── 🔴 📖 **README.md**
├── 📂 scripts/
│   └── 📄 smoke.sh
├── 📁 src/
│   ├── 🚀 app/
│   │   ├── 📂 [code]/
│   │   │   └── ⚛️ page.tsx
│   │   ├── 🔌 api/
│   │   │   ├── 📂 auth/
│   │   │   │   └── 📂 [...nextauth]/
│   │   │   │   │   └── 🔷 route.ts
│   │   │   ├── 📂 bio/
│   │   │   │   ├── 📂 bootstrap/
│   │   │   │   │   └── 🔷 route.ts
│   │   │   │   ├── 📂 links/
│   │   │   │   │   └── 🔷 route.ts
│   │   │   │   └── 🔷 route.ts
│   │   │   ├── 📂 health/
│   │   │   │   └── 🔷 route.ts
│   │   │   ├── 📂 links/
│   │   │   │   ├── 📂 [id]/
│   │   │   │   │   ├── 📂 analytics/
│   │   │   │   │   │   └── 🔷 route.ts
│   │   │   │   │   └── 🔷 route.ts
│   │   │   │   └── 🔷 route.ts
│   │   │   └── 📂 workspaces/
│   │   │   │   └── 🔷 route.ts
│   │   ├── 🖼️ favicon.ico
│   │   ├── 🎨 globals.css
│   │   ├── ⚛️ layout.tsx
│   │   ├── 📂 links/
│   │   │   └── 📂 [id]/
│   │   │   │   └── ⚛️ page.tsx
│   │   ├── ⚛️ not-found.tsx
│   │   ├── 📂 p/
│   │   │   └── 📂 [slug]/
│   │   │   │   └── ⚛️ page.tsx
│   │   ├── ⚛️ page.tsx
│   │   ├── 📂 r/
│   │   │   └── 📂 [code]/
│   │   │   │   └── 🔷 route.ts
│   │   └── 📂 signin/
│   │   │   └── ⚛️ page.tsx
│   ├── 🧩 components/
│   │   ├── 📂 bio/
│   │   │   └── ⚛️ bio-card.tsx
│   │   ├── 📂 links/
│   │   │   ├── ⚛️ create-link-form.tsx
│   │   │   ├── ⚛️ link-analytics-chart.tsx
│   │   │   └── ⚛️ links-table.tsx
│   │   ├── ⚛️ providers.tsx
│   │   ├── 🎨 ui/
│   │   │   ├── ⚛️ button.tsx
│   │   │   ├── ⚛️ card.tsx
│   │   │   ├── ⚛️ dialog.tsx
│   │   │   ├── ⚛️ input.tsx
│   │   │   ├── ⚛️ select.tsx
│   │   │   ├── ⚛️ skeleton.tsx
│   │   │   ├── ⚛️ sonner.tsx
│   │   │   └── ⚛️ textarea.tsx
│   │   ├── ⚛️ user-menu.tsx
│   │   └── 📂 workspaces/
│   │   │   └── ⚛️ workspace-switcher.tsx
│   ├── 📚 lib/
│   │   ├── 🔷 auth.ts
│   │   ├── 🔷 prisma.ts
│   │   └── 🔷 utils.ts
│   └── 🔷 middleware.ts
└── 🟡 🔷 **tsconfig.json**
```

## 📖 Legend

### File Types
- 📄 Other: Other files
- 🚫 DevOps: Git ignore
- 🐳 DevOps: Docker files
- 📖 Docs: Markdown files
- ⚙️ Config: JSON files
- ⚙️ Config: YAML files
- 🔷 TypeScript: TypeScript files
- ⚙️ Config: YAML files
- ⚙️ Config: TOML files
- 🎨 Assets: SVG images
- ⚛️ React: React TypeScript files
- 🖼️ Assets: Icon files
- 🎨 Styles: Stylesheets

### Importance Levels
- 🔴 Critical: Essential project files
- 🟡 High: Important configuration files
- 🔵 Medium: Helpful but not essential files
