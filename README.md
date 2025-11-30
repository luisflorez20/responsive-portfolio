# 💼 Portfolio Website - Luis Flores

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Swiper](https://img.shields.io/badge/Swiper-6332F6?style=for-the-badge&logo=swiper&logoColor=white)](https://swiperjs.com/)

Un portfolio personal moderno, completamente responsive y con una interfaz de usuario elegante. Diseñado para mostrar habilidades, proyectos y experiencia profesional de manera profesional y atractiva.

![Portfolio Preview](preview.png)

## 🌟 Características

- ✨ **Diseño Moderno y Limpio**: Interfaz de usuario intuitiva y profesional
- 📱 **Totalmente Responsive**: Se adapta perfectamente a todos los dispositivos (móvil, tablet, desktop)
- 🌓 **Modo Oscuro/Claro**: Tema alternativo con persistencia en localStorage
- 🎨 **Animaciones Suaves**: Transiciones y efectos visuales elegantes
- 📊 **Secciones Interactivas**: Acordeones de habilidades y pestañas de cualificación
- 🎭 **Carrusel de Testimonios**: Slider con Swiper.js para mostrar reseñas
- 💼 **Galería de Proyectos**: Showcase de trabajos con navegación
- 📬 **Formulario de Contacto**: Sección para que los visitantes se pongan en contacto
- 🔝 **Scroll to Top**: Botón para volver arriba rápidamente
- 🎯 **Navegación Activa**: Resaltado automático de sección actual al hacer scroll

## 🛠️ Tecnologías Utilizadas

- **HTML5**: Estructura semántica y accesible
- **CSS3**: Estilos modernos con variables CSS, Flexbox y Grid
- **JavaScript (ES6+)**: Funcionalidad interactiva y dinámica
- **Swiper.js**: Carruseles/sliders para portfolio y testimonios
- **Unicons**: Biblioteca de iconos para una interfaz moderna
- **Google Fonts**: Tipografía personalizada

## 📂 Estructura del Proyecto

```
responsive-portfolio-website-Luis-main/
│
├── index.html              # Página principal
├── preview.png            # Imagen de vista previa
├── README.md              # Documentación del proyecto
│
└── assets/
    ├── css/
    │   ├── styles.css              # Estilos principales
    │   └── swiper-bundle.min.css   # Estilos de Swiper
    │
    ├── js/
    │   ├── main.js                 # JavaScript principal
    │   └── swiper-bundle.min.js    # Librería Swiper
    │
    ├── img/
    │   ├── perfil1.png            # Imagen de perfil
    │   ├── about1.jpg             # Imagen sección About
    │   ├── portfolio1-3.jpg       # Imágenes de proyectos
    │   ├── testimonial1-3.jpg     # Imágenes de testimonios
    │   ├── project1.png           # Imagen de proyecto destacado
    │   └── blob.svg               # Forma SVG decorativa
    │
    └── pdf/
        └── Alexa-Cv.pdf           # CV descargable
```

## 📋 Secciones del Portfolio

1. **🏠 Home**: Presentación inicial con enlaces a redes sociales
2. **👤 About Me**: Información personal, experiencia y estadísticas
3. **💪 Skills**: Habilidades técnicas organizadas por categorías (Frontend, Backend, Design)
4. **🎓 Qualification**: Educación y experiencia laboral con línea de tiempo
5. **🛠️ Services**: Servicios ofrecidos con modales informativos
6. **💼 Portfolio**: Galería de proyectos con carrusel interactivo
7. **🚀 Project in Mind**: Call-to-action para nuevos proyectos
8. **💬 Testimonial**: Reseñas de clientes con slider
9. **📧 Contact**: Información de contacto y formulario
10. **📄 Footer**: Enlaces rápidos y redes sociales

## 🚀 Instalación y Uso

### Opción 1: Uso Directo

1. **Clona el repositorio**:
   ```bash
   git clone https://github.com/luisflorez20/responsive-portfolio
   ```

2. **Navega al directorio**:
   ```bash
   cd responsive-portfolio-website-Luis-main
   ```

3. **Abre el archivo**:
   - Simplemente abre `index.html` en tu navegador favorito
   - O usa Live Server en VS Code para desarrollo

### Opción 2: Servidor Local

```bash
# Con Python 3
python -m http.server 8000

# Con Node.js (http-server)
npx http-server

# Con PHP
php -S localhost:8000
```

Luego abre tu navegador en `http://localhost:8000`

## 🎨 Personalización

### Cambiar Colores

Edita las variables CSS en `assets/css/styles.css`:

```css
:root {
    --hue-color: 250; /* Cambia el color principal (0-360) */
    --first-color: hsl(var(--hue-color), 69%, 61%);
    --first-color-second: hsl(var(--hue-color), 69%, 61%);
    --first-color-alt: hsl(var(--hue-color), 57%, 53%);
    --first-color-lighter: hsl(var(--hue-color), 92%, 85%);
}
```

### Actualizar Información Personal

1. **Texto e Imágenes**: Edita `index.html`
2. **Redes Sociales**: Actualiza los enlaces en la sección Home y Footer
3. **CV**: Reemplaza `assets/pdf/Alexa-Cv.pdf` con tu propio CV
4. **Imágenes**: Reemplaza las imágenes en `assets/img/` manteniendo los nombres

### Modificar Habilidades

Edita las barras de progreso en `index.html` y los porcentajes en `assets/css/styles.css`:

```css
.skills__html {
    width: 90%; /* Ajusta según tu nivel */
}
```

## 📱 Responsive Breakpoints

- **Mobile**: < 350px
- **Mobile Medium**: 350px - 568px
- **Tablet**: 568px - 768px
- **Desktop**: > 768px
- **Large Desktop**: > 1024px

## ✨ Características Técnicas

### Modo Oscuro
El tema se guarda automáticamente en `localStorage` y persiste entre sesiones.

### Navegación Suave
Scroll suave implementado con JavaScript nativo para una mejor experiencia de usuario.

### Optimización
- Imágenes optimizadas para web
- CSS y JS minificados (versión Swiper)
- Carga rápida y rendimiento optimizado

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Si deseas mejorar este proyecto:

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## 📝 Notas de Versión

### v1.0.0 (2025)
- ✅ Diseño responsive completo
- ✅ Modo oscuro/claro
- ✅ Todas las secciones implementadas
- ✅ Optimización de rendimiento
- ✅ Corrección de errores de código
- ✅ Compatibilidad con Swiper.js moderno

## 🐛 Problemas Conocidos

Si encuentras algún problema, por favor [abre un issue](https://github.com/luisflorez20/responsive-portfolio/issues).

## 📄 Licencia

Este proyecto está bajo la Licencia MIT - ver el archivo [LICENSE](LICENSE) para más detalles.

## 👨‍💻 Autor

**Luis Flores**

- 📧 Email: luisflorez20@yahoo.com
- 📱 Teléfono: 970 196 798
- 📍 Ubicación: Lima, Perú
- 💼 LinkedIn: [www.linkedin.com/in/luis-flores-a0081935a]
- 🐙 GitHub: [https://github.com/luisflorez20]

## 🙏 Agradecimientos

- Diseño inspirado en las mejores prácticas de portfolios modernos
- Iconos por [Unicons](https://iconscout.com/unicons)
- Slider por [Swiper.js](https://swiperjs.com/)
- Tutorial base por [Bedimcode](https://www.youtube.com/c/Bedimcode)

---

⭐ Si este proyecto te fue útil, considera darle una estrella en GitHub!

**Hecho con ❤️ por Luis Flores**
