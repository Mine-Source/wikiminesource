# Mine-Source Wiki

Wiki oficial del ecosistema **Mine-Source**, construida con [Zensical](https://zensical.org/) y publicada en GitHub Pages.

## Desarrollo local

Requisitos: Python 3.11 o posterior y pip.

Crea un entorno virtual:

```bash
python -m venv .venv
```

En Windows:

```powershell
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
zensical serve
```

En macOS o Linux:

```bash
source .venv/bin/activate
python -m pip install -r requirements.txt
zensical serve
```

## Compilar

```bash
zensical build --clean
```

El sitio generado queda en `site/`.

## Publicación

El workflow `.github/workflows/deploy.yml` compila y publica la wiki en GitHub Pages cuando se actualiza la documentación o su configuración. También puedes ejecutarlo manualmente desde **Actions**.

En **Settings → Pages → Build and deployment → Source**, selecciona **GitHub Actions**.

## Funciones

La wiki incorpora tema claro/oscuro con detección del sistema, navegación avanzada, búsqueda, tarjetas sociales, exportación `llms.txt` y Markdown, feed RSS, imágenes ampliables, optimización y minificación, y modo sin conexión.

La versión de Zensical está fijada en `requirements.txt`. Dependabot revisa semanalmente las dependencias de Python y GitHub Actions.

## Estructura

- `docs/`: contenido de la wiki en Markdown.
- `zensical.toml`: configuración, navegación y tema.
- `requirements.txt`: versión fijada de Zensical.
- `.github/workflows/deploy.yml`: compilación y despliegue.
