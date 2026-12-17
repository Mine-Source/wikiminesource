# Mine-Source Wiki

Wiki oficial de Mine-Source creada con [Zensical](https://zensical.org/).

## Desarrollo local

Requiere Python y pip.

```bash
python -m venv .venv
source .venv/bin/activate
pip install zensical
zensical serve
```

En Windows, activa el entorno con:

```powershell
.venv\Scripts\Activate.ps1
```

## Compilar

```bash
zensical build
```

El sitio generado queda en `site/`.

## Publicación

Cada push a `main` ejecuta el workflow de GitHub Actions y publica la wiki en GitHub Pages.
