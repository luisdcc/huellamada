# 🐾 Plataforma de Mascotas Perdidas - HTML Templates

## 📄 Archivos Incluidos (11 páginas HTML)

1. **`index.html`** - Página principal con dos botones centrales
2. **`encontre-mascota.html`** - Formulario para reportar mascota encontrada
3. **`perdi-mascota-paso1.html`** - Paso 1: Selección de mascota registrada o no
4. **`perdi-mascota-paso2.html`** - Paso 2: Selección de mascota de la lista
5. **`perdi-mascota-paso3.html`** - Paso 3: Detalles de la pérdida
6. **`mascota-no-registrada.html`** - Formulario para mascota no registrada
7. **`gracias.html`** - Página de confirmación/agradecimiento
8. **`voluntarios.html`** - Formulario de registro de voluntarios
9. **`registrar-mascota.html`** - Formulario de registro de mascotas
10. **`mi-cuenta.html`** - Página de login
11. **`mi-cuenta-dashboard.html`** - Dashboard de usuario con mascotas y reportes
12. **`mapa-comunidad.html`** - Mapa interactivo con reportes

---

## 🚀 Cómo Usar

### Opción 1: Ver Localmente
1. Descarga todos los archivos HTML
2. Abre `index.html` en tu navegador
3. Navega entre páginas usando los enlaces

### Opción 2: Subir a Servidor Web
1. Sube todos los archivos `.html` a tu servidor
2. Asegúrate de mantener los nombres exactos
3. La página principal es `index.html`

---

## 🎨 Paleta de Colores

Los templates usan esta paleta específica:

| Color | Hex | Uso |
|-------|-----|-----|
| **Crema claro** | `#fefaf1` | Fondos principales |
| **Crema oscuro** | `#edece8` | Fondos alternativos |
| **Púrpura** | `#d0bcff` | Botones principales |
| **Rojo** | `#e63946` | Alertas y mascotas perdidas |
| **Azul claro** | `#C7F1FD` | Fondos adicionales, login |
| **Lima** | `#E8F782` | Botones secundarios |
| **Rosa** | `#F6C8E4` | Página de voluntarios |
| **Marrón oscuro** | `#3D2117` | Bordes, texto, logo |

---

## 🔗 Flujo de Navegación

```
index.html (Inicio)
│
├─► encontre-mascota.html → gracias.html
│
├─► perdi-mascota-paso1.html
│   ├─► perdi-mascota-paso2.html → perdi-mascota-paso3.html → gracias.html
│   └─► mascota-no-registrada.html → perdi-mascota-paso3.html → gracias.html
│
├─► voluntarios.html → index.html (después de enviar)
├─► registrar-mascota.html → mi-cuenta-dashboard.html
├─► mi-cuenta.html → mi-cuenta-dashboard.html
└─► mapa-comunidad.html
```

---

## ✨ Características

### ✅ Diseño Responsive
- **Desktop**: Navegación horizontal completa
- **Tablet**: Layout adaptado
- **Mobile**: Menú hamburguesa en todas las páginas

### ✅ Interactividad con JavaScript Vanilla
- Menú hamburguesa funcional
- Upload de imágenes con preview
- Validación básica de formularios
- Navegación entre páginas
- Parámetros URL para datos dinámicos

### ✅ Estilos con Tailwind CSS CDN
- No requiere instalación
- Clases utility-first
- Totalmente personalizable

---

## 📱 Componentes Principales

### Navegación
Todas las páginas incluyen:
- Logo (SVG de huella)
- Menú desktop con 3 enlaces
- Menú hamburguesa para móvil
- Enlaces a: Voluntarios, Registrar Mascota, Mi Cuenta

### Formularios
Todos los formularios incluyen:
- Validación HTML5
- Estilos consistentes con borde #3D2117
- Botones con hover effects
- Campos responsive

### Botones
Colores según función:
- **Púrpura (#d0bcff)**: Acciones principales
- **Rojo (#e63946)**: Alertas de mascotas perdidas
- **Lima (#E8F782)**: Acciones secundarias
- **Todos con borde 2px #3D2117**

---

## 🛠️ Personalización

### Cambiar el Logo
Reemplaza el código SVG de la huella en cada archivo por tu propio logo:
```html
<svg class="h-6 sm:h-8 md:h-10" ...>
  <!-- Tu logo aquí -->
</svg>
```

### Cambiar Colores
Busca y reemplaza los códigos hex:
- `#d0bcff` → Tu color principal
- `#e63946` → Tu color de alerta
- `#3D2117` → Tu color de bordes/texto

### Agregar Mapa Real
En `encontre-mascota.html`, `perdi-mascota-paso3.html` y `mapa-comunidad.html`:
```html
<!-- Reemplaza esto: -->
<div class="w-full h-64 bg-[#C7F1FD] rounded-xl ...">
  Mapa placeholder
</div>

<!-- Por un mapa real (Google Maps, Leaflet, Mapbox): -->
<div id="map" class="w-full h-64 rounded-xl"></div>
<script>
  // Tu código de mapa aquí
</script>
```

### Conectar con Backend
Los formularios están listos para conectarse. Agrega tu endpoint:

```javascript
document.getElementById('found-pet-form').addEventListener('submit', async (e) => {
  e.preventDefault();
  const formData = new FormData(e.target);
  
  // Enviar a tu backend
  const response = await fetch('https://tu-api.com/reportes', {
    method: 'POST',
    body: formData
  });
  
  if (response.ok) {
    window.location.href = 'gracias.html';
  }
});
```

---

## 🔧 Tecnologías Usadas

- **HTML5**: Estructura semántica
- **Tailwind CSS v3**: Estilos via CDN
- **JavaScript Vanilla**: Interactividad sin librerías
- **SVG**: Logo e iconos vectoriales

---

## 📦 Sin Dependencias

Estos templates son **100% standalone**:
- ✅ No requieren Node.js
- ✅ No requieren npm install
- ✅ No requieren compilación
- ✅ No requieren servidor especial
- ✅ Funcionan directamente en el navegador

---

## ⚠️ Notas Importantes

### Redirecciones
Los enlaces entre páginas son relativos:
```html
<a href="encontre-mascota.html">...</a>
```

Si subes a subcarpeta, agrega la ruta:
```html
<a href="/mascotas/encontre-mascota.html">...</a>
```

### Datos Dinámicos
Algunas páginas usan parámetros URL:
```javascript
// perdi-mascota-paso3.html?pet=Max
const petName = new URLSearchParams(window.location.search).get('pet');
```

### Imágenes de Placeholder
Los mapas y algunas secciones usan placeholders. Reemplázalos con:
- Tu API de mapas preferida
- Tus propias imágenes
- Contenido real de tu base de datos

---

## 🎯 Próximos Pasos Recomendados

1. **Conectar con Base de Datos**
   - Guardar reportes de mascotas
   - Sistema de usuarios
   - Notificaciones

2. **Agregar Mapa Real**
   - Google Maps API
   - Leaflet.js (gratis)
   - Mapbox

3. **Sistema de Autenticación**
   - Login real con backend
   - Sesiones de usuario
   - Recuperación de contraseña

4. **Notificaciones**
   - Email cuando se encuentra mascota
   - SMS/WhatsApp alerts
   - Push notifications

5. **Subir Imágenes Reales**
   - Cloudinary
   - AWS S3
   - Firebase Storage

---

## 📧 Soporte

Si tienes dudas sobre cómo implementar algo específico, revisa:
- Los comentarios en el código HTML
- La consola del navegador para errores
- El flujo de navegación en este README

---

## 🎉 ¡Listo para Usar!

Estos templates están **100% completos y funcionales**. Solo necesitas:
1. Subir a tu servidor
2. Opcionalmente conectar con tu backend
3. Personalizar colores/logo si deseas

**¡Éxito con tu plataforma de mascotas perdidas! 🐾**
