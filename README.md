# Banco Aurora — Trabajo Práctico Intermedio (Maquetación Profesional)

Sitio one-page para un banco ficticio, hecho con HTML semántico y CSS puro (Flexbox), sin frameworks.

## Estructura
```
/banco-aurora
├── /assets/img      -> logo, fondo del hero, ilustraciones de cards y galería (SVG)
├── /css/styles.css  -> hoja de estilos global
└── index.html
```

## Cómo verlo localmente
Abrí `index.html` en el navegador, o si preferís un servidor local:
```
python3 -m http.server 8000
```
y entrá a `http://localhost:8000`.

## Cómo publicarlo (para la entrega)
1. Creá un repositorio nuevo en GitHub y subí esta carpeta:
   ```
   git init
   git add .
   git commit -m "Trabajo práctico: Banco Aurora"
   git branch -M main
   git remote add origin https://github.com/TU-USUARIO/banco-aurora.git
   git push -u origin main
   ```
2. En GitHub: **Settings → Pages → Branch: main → /(root) → Save**.
3. Copiá el link que te da GitHub Pages (algo como `https://TU-USUARIO.github.io/banco-aurora/`).
4. Entregá en la plataforma de la UTN: el link del repositorio + el link de GitHub Pages.

## Checklist contra la consigna
- [x] Header con nav, Main con 4 secciones, Footer
- [x] Hero con imagen de fondo, único `<h1>` y CTA
- [x] 3 Cards (imagen, `<h3>`, párrafo, botón) alineadas con Flexbox
- [x] Galería con 8 imágenes en mosaico con `flex-wrap`
- [x] Formulario con nombre, email, teléfono, textarea, select (3+ opciones), radio y checkbox, submit + reset
- [x] Google Fonts (Fraunces + Work Sans) y Font Awesome (íconos)
- [x] Responsive con media queries (menú hamburguesa en mobile, galería y cards reacomodadas)
- [x] Sin Bootstrap/Tailwind en el layout principal
