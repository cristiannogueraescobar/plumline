# Plumline — ficha de tienda y pasos de publicación

---

## 1. Texto de la ficha

**Nombre de la aplicación** (máx. 50 caracteres)

```
Plumline — Solver & Optimization for Sheets
```

Las palabras que la gente teclea van delante del guion en importancia, no en
posición: *Solver* y *Optimization* son las que capturan la búsqueda.

**Descripción corta** (máx. 300 caracteres)

```
Find the best allocation your spreadsheet allows — how much to make, buy, ship
or spend. Plumline reads the model straight from your sheet, shows you what it
understood before solving, and proves the answer against your own formulas.
Two permissions, no external servers.
```

**Descripción larga**

```
Plumline solves resource allocation problems inside Google Sheets™: linear and
mixed-integer optimisation, with the model read directly from the formulas you
already have.

► NOTHING TO SET UP
Open the panel and the model is already there. Plumline works out which cells
are the quantities to decide, which total is the goal, and which limits apply.
It names them using the labels written in your sheet, not cell addresses. If it
reads something wrong you correct it — you never build it from nothing.

► IT PROVES THE ANSWER
A solver is one of the few tools whose output you cannot check by looking at
it. So Plumline does not ask to be trusted: it writes the solution, lets Sheets
recalculate on its own, and shows you that both numbers agree. Every constraint
is listed with how much you used and how much is left, so you can see which
limit is actually holding you back.

► IT SAYS WHY, NOT JUST NO
When a model cannot be solved, Plumline names the cell and the cause in plain
terms: a cell multiplying two decision variables, a total that does not move
when the quantities move, limits that contradict each other. It will not return
a confident number it cannot stand behind.

► IT REMEMBERS
The model is saved per sheet. Come back tomorrow and solving is one click.

► TWO PERMISSIONS, AND NO SERVER
Plumline can see the spreadsheet it is installed in, and nothing else. Not your
Drive, not your other spreadsheets, not your email. It connects to no external
service, because the whole calculation runs inside your own spreadsheet.

► WHAT IT IS FOR
Production planning, purchasing, blending and mixing, staffing rotas, transport
and routing volumes, budget allocation across channels, and any other problem
shaped as "how much of each, given these limits".

► WHAT IT DOES NOT DO
Plumline solves linear models. Where two decision variables multiply each
other, or a condition tests a quantity being decided, the problem is genuinely
non-linear and Plumline says so rather than approximating in silence.

Plumline is an independent add-on, not affiliated with or endorsed by Google.
Google Sheets™ is a trademark of Google LLC.
```

**Categoría:** Business tools → Accounting & finance
**Idiomas de la ficha:** English primero. Español y Portugués (BR) después,
igual que hiciste con Dozr.

---

## 2. Las tres capturas

Se ven antes que el texto y deciden la instalación. En este orden:

1. **El recibo completo tras resolver**, con la línea verde de comprobación
   visible. Es la promesa del producto en una imagen.
2. **La comparativa de permisos.** Captura de la pantalla de consentimiento de
   Plumline al lado de la de Frontline Solver. Dos líneas contra siete, y una
   de las suyas dice "todos tus archivos de Google Drive". No hace falta
   añadir texto.
3. **El aviso de no linealidad**, señalando la celda concreta. Vende honestidad,
   que en esta categoría es lo escaso.

Formato: 1280 × 800 px. Fondo limpio, sin flechas ni bocadillos.

---

## 3. URLs que exige el Marketplace

Las tres salen de la carpeta `site/` publicada en GitHub Pages:

| Campo | URL |
|---|---|
| Página principal | `https://<usuario>.github.io/plumline/` |
| Política de privacidad | `https://<usuario>.github.io/plumline/privacy.html` |
| Términos del servicio | `https://<usuario>.github.io/plumline/terms.html` |
| Soporte | la misma página principal, o un correo |

---

## 4. Publicar el sitio en GitHub Pages

1. Crea un repositorio público llamado `plumline`.
2. Sube el contenido de la carpeta `site/` a la raíz del repositorio:
   `index.html`, `privacy.html`, `terms.html`, `style.css`.
3. **Settings → Pages → Source: Deploy from a branch → main → / (root)** → Save.
4. Espera un par de minutos y comprueba que las tres páginas cargan.

Es exactamente lo mismo que ya hiciste para la política de privacidad de Dozr.

---

## 5. Publicar el add-on

1. En el editor de Apps Script: **Implementar → Nueva implementación → Tipo:
   complemento**. Anota el ID de implementación.
2. Ve a **Google Cloud Console** con el proyecto asociado al script:
   - **APIs y servicios → Pantalla de consentimiento de OAuth**: tipo Externo,
     nombre de la app `Plumline`, correo de asistencia, dominio de la página
     principal, enlaces a privacidad y términos, correo del desarrollador.
   - **APIs y servicios → Biblioteca**: habilita **Google Workspace Marketplace SDK**.
   - En el SDK, pestaña **Configuración de la app**: pega el ID de
     implementación y marca la extensión de Hojas de cálculo.
   - Pestaña **Listado de la tienda**: el texto de arriba, las capturas, el
     icono (128 × 128) y las tres URLs.
3. **Publicar**. La revisión tarda de unos días a un par de semanas.

---

## 6. Lo que NO hay que hacer todavía

- **Nada de pasarela de pago.** Se lanza gratis y sin muro. El objetivo de esta
  fase son las reseñas, no los ingresos: quince reseñas lideran la categoría.
- **Nada de scopes de más.** Si alguna función futura pide un permiso nuevo,
  se piensa dos veces: la comparativa de permisos es la captura número dos.
- **No pedir la reseña al instalar.** Se pide justo después del primer
  "Optimum found" con la comprobación en verde, una sola vez, y con opción de
  no volver a preguntar. Es el instante de máxima confianza de todo el ciclo.
