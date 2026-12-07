<div align="center">

# Origen Restaurante

**Volver al origen.**

Restauración y gastronomía · Proyecto demostrativo de NOVARYUM

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black) ![Estado](https://img.shields.io/badge/Estado-Prototipo-10B981)

[Desarrollado por NOVARYUM](https://github.com/novaryum)

</div>

## Sobre el proyecto

Una carta digital de temporada acompañada de un flujo demostrativo de reserva de mesa. El proyecto forma parte del portfolio de NOVARYUM y utiliza exclusivamente escenarios ficticios. Su objetivo es mostrar cómo una interfaz adaptada al sector puede combinar presentación comercial e interacción sencilla.

## Funcionalidades actuales

- Página de presentación y navegación por secciones.
- Catálogo de tres opciones con información específica del sector.
- Formulario interactivo con campos obligatorios y referencia ficticia.
- Creación de registros con estado inicial Pendiente.
- Listado y contador de registros, opción de completar y eliminar.
- Persistencia local mediante `localStorage`.
- Diseño adaptable a pantallas pequeñas e ilustración SVG propia.

### Catálogo de demostración

| Plato | Precio | Categoría |
|---|---:|---|
| Tomates de temporada | 9 € | Entrante |
| Arroz meloso | 19 € | Principal |
| Tarta de queso | 7 € | Postre |

Los precios, horarios y nombres, cuando aparecen, son ficticios.

## Diseño y tecnologías

Identidad visual: **Crema y terracota**. La interfaz utiliza CSS Grid, Flexbox, variables CSS y una adaptación para pantallas de hasta 700 px.

| Tecnología | Uso |
|---|---|
| HTML5 | Estructura semántica y formulario |
| CSS3 | Estilos, distribución y adaptación responsive |
| JavaScript | Interacción y gestión de registros |
| localStorage | Persistencia en el navegador |
| SVG | Ilustración del proyecto |

No requiere frameworks, npm ni base de datos externa.

## Estructura del repositorio

```text
origen-restaurante/
├── assets/
│   └── illustration.svg
├── screenshots/
│   └── inicio.webp
├── index.html
├── style.css
├── app.js
├── .gitignore
└── README.md
```

## Instalación y ejecución

Requisitos: navegador moderno, Git (para clonar) y Python 3 (para el servidor local).

```bash
git clone https://github.com/novaryum/origen-restaurante.git
cd origen-restaurante
python -m http.server 8000
```

En Windows, si `python` no está disponible, prueba `py -m http.server 8000`. Abre [http://localhost:8000](http://localhost:8000). Detén el servidor con `Ctrl+C`.

## Cómo probarlo

1. Explora el catálogo.
2. Seleccionar una opción de la carta, fecha y número de comensales (2, 3, 4 o 6).
3. Introduce una referencia ficticia, por ejemplo `Demo 01`, y pulsa Guardar.
4. Comprueba que aparece un registro pendiente y que aumenta el contador.
5. Recarga la página para comprobar la persistencia.
6. Pulsa Completar y después Eliminar para probar ambos controles.

Esta es una guía de comprobación manual, no un informe de pruebas ejecutadas.

## Capturas

Vista de inicio en escritorio, capturada durante la ejecución de la demostración.

![Captura de inicio del proyecto](screenshots/inicio.webp)

Las capturas de móvil y de los flujos de gestión quedan pendientes.

## Estado y próximos pasos

La versión actual es un prototipo local. No dispone de backend, autenticación, pagos ni sincronización entre dispositivos. No realiza reservas reales ni debe utilizarse con datos personales.

Posibles ampliaciones: Disponibilidad de mesas, franjas horarias y gestión centralizada de reservas.

## Autoría y licencia

**NOVARYUM** — Diseño · Desarrollo · Innovación

[Perfil oficial de GitHub](https://github.com/novaryum) · [Repositorio del proyecto](https://github.com/novaryum/origen-restaurante)

La licencia de reutilización está pendiente de definición por el titular. La publicación del código no implica una autorización expresa de reutilización.

---

<div align="center"><strong>El futuro empieza contigo.</strong></div>
