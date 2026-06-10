# AI Chat — GitHub Pages

Chat con IA estilo Instagram DM. Un solo archivo HTML, sin dependencias.

## 🚀 Subir a GitHub Pages (paso a paso)

### 1. Extrae el zip y entra a la carpeta
```
deploy/
├── index.html
├── README.md
└── .github/
    └── workflows/
        └── deploy.yml
```

### 2. Sube al repo con Git
```bash
git init
git add .
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/TU_REPO.git
git push -u origin main
```

### 3. Activa GitHub Pages
1. Ve a tu repo → **Settings** → **Pages**
2. En **Source** elige **GitHub Actions**
3. Guarda — el workflow se ejecuta solo

### 4. Accede en:
```
https://TU_USUARIO.github.io/TU_REPO/
```

---

## 🔑 API Keys (dentro de la app → ⚙️ → Modelos)

| Proveedor | Dónde obtener | ¿Gratis? | ¿Funciona en GitHub Pages? |
|-----------|--------------|----------|---------------------------|
| Groq | console.groq.com | ✅ Sí | ✅ Sí |
| Gemini | aistudio.google.com | ✅ Con límites | ✅ Sí |
| Claude | console.anthropic.com | 💳 De pago | ✅ Sí |
| OpenAI | platform.openai.com | 💳 De pago | ❌ Requiere proxy |
| Grok | console.x.ai | 💳 De pago | ❌ Requiere proxy |
| Mistral | console.mistral.ai | 💳 De pago | ❌ Requiere proxy |

**Recomendado:** Groq (gratis y rápido) o Gemini (gratis con límites).
