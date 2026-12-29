# Primer proyecto con React

> Proyecto académico de frontend · React + Vite

Una aplicación de práctica que reúne los primeros conceptos de React: componentes reutilizables, composición de interfaces y estilos CSS. Es parte de mi proceso de formación como desarrollador.

## Qué incluye

- Componentes independientes: encabezado, saludo, perfil y pie de página.
- Estructura modular y punto de entrada con React.
- Entorno de desarrollo y compilación con Vite.
- Reglas de calidad de código con ESLint.

## Tecnologías

| Tecnología | Uso |
| --- | --- |
| JavaScript | Lógica y componentes |
| React 19 | Interfaz de usuario |
| Vite 7 | Entorno de desarrollo y build |
| CSS | Presentación y estilos |
| ESLint | Análisis estático |

## Cómo ejecutarlo

Requisitos: Node.js compatible con Vite 7 y npm. Se incluye un archivo de bloqueo de dependencias.

```bash
git clone https://github.com/Zuletaa17/mi-primer-proyecto.git
cd mi-primer-proyecto
npm ci
npm run dev
```

Para analizar o compilar el proyecto:

```bash
npm run lint
npm run build
```

> Nota técnica: en sistemas sensibles a mayúsculas y minúsculas, los imports de los componentes en `src/App.jsx` deben coincidir exactamente con los nombres de archivo. La revisión de documentación detectó esta diferencia; la comprobación de build queda pendiente.

## Estructura

```text
src/
  App.jsx
  App.css
  index.css
  main.jsx
  assets/
    components/
      Header.jsx
      Saludo.jsx
      Perfil.jsx
      Footer.jsx
      Card.css
```

## Estado del proyecto

Ejercicio de aprendizaje. No es una aplicación comercial ni está publicado como servicio.

**Próximo paso:** verificar compilación en un entorno sensible a mayúsculas y minúsculas y añadir una captura del resultado real.

---

Desarrollado por [Juan Zuleta](https://github.com/Zuletaa17).
