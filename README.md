# UI Kit — Sistema de Gestión de Incidentes

Proyecto correspondiente a la **Actividad #5: Desarrollo de una Librería de Componentes UI (Design System)**. Contiene una página HTML de demostración y una hoja de estilos CSS3 puro con componentes reutilizables para un sistema Help Desk.

## Archivos

- `index.html`: demostración organizada de fundamentos, botones, formularios, tarjetas, badges y alertas.
- `style.css`: variables, reglas base, componentes, estados interactivos y media queries.
- `evidencias/`: capturas de la interfaz y del flujo local de ramas.

## Componentes disponibles

### Botones

```html
<button class="btn btn--primary">Crear ticket</button>
<button class="btn btn--secondary">Guardar borrador</button>
<button class="btn btn--danger">Eliminar ticket</button>
```

### Campos de formulario

```html
<div class="form-field">
  <label for="correo">Correo</label>
  <input id="correo" type="email" placeholder="usuario@ejemplo.com">
</div>
```

### Tarjetas y prioridades

```html
<article class="ticket-card">
  <h3>Error al iniciar sesión</h3>
  <span class="badge badge--high">Alta</span>
</article>
```

Las variantes de prioridad son:

- `.badge--high`
- `.badge--medium`
- `.badge--low`

## Principios aplicados

- Variables CSS definidas en `:root`.
- Regla global `box-sizing: border-box`.
- Clases comunes para evitar repetición.
- Selectores avanzados como `:is()`, `:not()`, `:focus-visible` y pseudoelementos.
- Estados `:hover`, `:focus`, `:active` y `:disabled`.
- Diseño responsive mediante Grid, Flexbox y media queries.
- Etiquetas de formulario asociadas y foco visible para navegación por teclado.
- Compatibilidad con `prefers-reduced-motion`.

## Ejecución local

Abra `index.html` directamente en un navegador moderno. También puede usar la extensión **Live Server** de Visual Studio Code.

## Flujo Git solicitado

```bash
git init
git branch -M main
git add README.md
git commit -m "docs: iniciar proyecto del UI Kit"

git switch -c develop
git switch -c feature/ui-kit

git add index.html style.css
git commit -m "feat: crear librería de componentes UI"

git switch develop
git merge --no-ff feature/ui-kit -m "merge: integrar UI Kit en develop"
```

Para publicar el repositorio, cree un repositorio vacío en GitHub y ejecute:

```bash
git remote add origin URL_DEL_REPOSITORIO
git push -u origin main
git push -u origin develop
git push -u origin feature/ui-kit
```

> Sustituya `URL_DEL_REPOSITORIO` por la dirección de su repositorio personal. No se incluye un enlace real porque debe quedar asociado a la cuenta del estudiante.

## Autoría

Actividad individual. Complete los datos personales en el informe antes de entregar.
