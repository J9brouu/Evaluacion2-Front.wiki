# Documentación del Proyecto: Municipalidad de Cholchol

## Descripción General

Este proyecto es una página web desarrollada con React y Material UI para la Municipalidad de Cholchol. El sitio es completamente responsivo y está orientado a informar, facilitar trámites y mostrar recursos municipales a la comunidad. Incluye banners, noticias, encuestas, formularios de contacto, galerías de imágenes, afiches y enlaces útiles.

---

## Estructura del proyecto

```bash

src/
│
├── assets/                  # Imágenes y recursos gráficos
│
├── components/              # Componentes reutilizables de la UI
│   ├── Afiches.jsx
│   ├── Banner.jsx
│   ├── Becas.jsx
│   ├── ContactForm.jsx
│   ├── Divider.jsx
│   ├── DynamicList.jsx
│   ├── Encuestas.jsx
│   ├── Footer.jsx
│   ├── Header.jsx
│   └── Noticias.jsx
│
├── App.jsx                  # Componente principal de la aplicación
├── App.css                  # Estilos globales
├── index.css                # Estilos base
└── main.jsx                 # Punto de entrada de React
```
---

## Componentes Principales

### 1. **Header**
- Barra de navegación superior con logo y enlaces.
- Menú hamburguesa responsivo para móviles (Drawer).
- Enlaces a secciones internas y a Webmail.

### 2. **Banner**
- Imagen de portada con título y subtítulo.
- Botón "Conoce más" que hace scroll suave a la sección de Becas.

### 3. **Becas**
- Sección informativa sobre becas municipales.
- Carrusel de imágenes responsivo usando `react-slick`.
- Totalmente adaptado a móviles y escritorio.

### 4. **Noticias**
- Sección de noticias destacadas.
- Uso de acordeones (`Accordion`) para mostrar contenido y galería de imágenes.
- Imágenes y textos adaptados a cualquier tamaño de pantalla.

### 5. **Encuestas**
- Muestra enlaces a encuestas de Google Forms.
- Imágenes de las encuestas, apiladas en columna en móvil y en fila en escritorio.

### 6. **Afiches**
- Galería de afiches municipales.
- Permite agrandar afiches y ver un carrusel modal para algunos.
- Totalmente responsivo y con animaciones suaves.

### 7. **ContactForm**
- Formulario de contacto validado.
- Campos: nombre, correo, teléfono y mensaje.
- Mensaje de éxito tras envío.
- Adaptado a pantallas pequeñas y grandes.

### 8. **DynamicList**
- Lista dinámica donde el usuario puede agregar y eliminar elementos.
- Diseño responsivo y amigable.

### 9. **Divider**
- Separador visual que ocupa todo el ancho de la pantalla, responsivo.

### 10. **Footer**
- Información de contacto: dirección, correo y teléfono.
- Mapa de Google Maps embebido.
- Adaptado a móviles y escritorio.

---

## Responsividad

- Todos los componentes usan breakpoints (`xs`, `sm`, `md`) de Material UI.
- Imágenes y contenedores usan `width: 100%` y `maxWidth` para adaptarse a cualquier dispositivo.
- Menús y galerías cambian su disposición según el tamaño de pantalla.
- El formulario y las listas se adaptan a móviles.

---

## Dependencias Principales

- **React**: Librería principal para la UI.
- **Material UI**: Componentes y estilos responsivos.
- **react-slick** y **slick-carousel**: Carrusel de imágenes en Becas.
- **@mui/icons-material**: Íconos para la interfaz.

---

## Cómo ejecutar el proyecto

1. Instala las dependencias:
   ```bash
   npm install
2. Inicia el servidor de desarrollo:
   ```bash
   npm run dev
3. Abre http://localhost:5173 en tu navegador

---

## Personalización
- Puedes cambiar imágenes en la carpeta src/assets/.
- Los textos y enlaces se pueden editar en los componentes correspondientes.
- Los estilos globales están en App.css e index.css.



