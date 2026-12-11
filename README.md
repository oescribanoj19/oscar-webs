# oscar-webs

Webs estáticas de Óscar Escribano, desplegadas desde este repositorio público en EasyPanel.

## Estructura

Una carpeta por servicio. Cada carpeta contiene los archivos exactos que sirve su web (HTML, imágenes, vídeos y fuentes), su `Dockerfile` (nginx) y, cuando el servicio usa una configuración propia de nginx, su `default.conf`.

| Carpeta | Dominio(s) | Servicio |
|---|---|---|
| `desc/` | desconectatrail.com | Desconecta Trail |
| `zeklo/` | zeklo.es y clubes.miagente360.es | Zeklo: un solo `index.html` que elige el ID de Google Analytics según el dominio |
| `enlaces/` | enlaces.miagente360.es | Enlaces de Óscar Escribano |
| `web/` | miagente360.es | Mi Agente 360 |
| `demos/` | demos.miagente360.es | Demos de Mi Agente 360 |
| `apps/` | apps.miagente360.es | Apps de Mi Agente 360 |
| `webs/` | webs.miagente360.es | Webs de Mi Agente 360 |
| `ficha/` | ficha.miagente360.es | Ficha de Mi Agente 360 |
| `tumodoavion/` | tumodoavion.desconectatrail.com | Tu Modo Avión |

## Despliegue

Cada servicio en EasyPanel tiene como fuente este repositorio (rama `main`), con la ruta de compilación en su carpeta y su `Dockerfile`. Los IDs de Google Analytics de cada web se conservan tal cual en sus archivos.

Nota: en `enlaces/` el tag de Google Analytics `G-KZSNXKQEH7` se añadió en el `<head>` al migrar, porque el `index.html` de origen no lo incluía.
