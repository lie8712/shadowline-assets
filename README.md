# SHADOWLINE — External Assets (`lie8712/shadowline-assets`)

3D WebGL climbing game **SHADOWLINE** with externalized GLB assets (`index.html` ~542 KB).

## Structure

```
shadowline-assets/
├── index.html                  # Lightweight HTML (~542 KB)
└── assets/
    └── models/
        ├── shadow_spirit.glb   # 24-bone rigged Shadow Spirit character (2.26 MB)
        ├── env_kit.glb         # Environment props & architectural kit (2.56 MB)
        └── stage1_unified.glb  # Stage 01 3-Act unified Blender mesh (863 KB)
```

## Push to GitHub

```bash
git init
git add .
git commit -m "Initial commit: SHADOWLINE externalized GLB assets"
git branch -M main
git remote add origin https://github.com/lie8712/shadowline-assets.git
git push -u origin main
```

- **Local preview**: `python3 -m http.server 8080` → `http://localhost:8080/` (uses `./assets/`)
- **GitHub Pages**: `https://lie8712.github.io/shadowline-assets/` (uses `./assets/`)
- **CDN (for Gemini Canvas / standalone HTML)**: `https://cdn.jsdelivr.net/gh/lie8712/shadowline-assets@main/assets/`
