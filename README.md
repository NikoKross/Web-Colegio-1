# 🛍️ Delfy Store - Tienda Web para Principiantes

## 📋 Descripción
Esta es una tienda web simple creada con HTML y CSS, perfecta para principiantes en programación web. No utiliza JavaScript, solo HTML y CSS básico.

## 📁 Estructura del Proyecto
```
📂 Web Colegio/
├── 📄 index.html              (Página principal)
├── 📄 cuidado-personal.html   (Página de Cuidado Personal)
├── 📄 maquillaje.html         (Página de Maquillaje)
├── 📄 perfumeria.html         (Página de Perfumería)
├── 📄 style.css               (Estilos CSS)
├── 📂 img/                    (Carpeta para imágenes)
└── 📄 README.md               (Este archivo)
```

## 🎯 Características
- ✅ **Sin JavaScript** - Solo HTML y CSS
- ✅ **Diseño Responsive** - Se adapta a móviles y tablets
- ✅ **Fácil de entender** - Código bien comentado
- ✅ **Colores personalizables** - Variables CSS
- ✅ **Estructura clara** - Organización lógica
- ✅ **Animaciones avanzadas** - Efectos visuales atractivos
- ✅ **Hover effects** - Interacciones dinámicas
- ✅ **Gradientes y sombras** - Diseño moderno
- ✅ **Navegación funcional** - Múltiples páginas conectadas
- ✅ **Hero sections** - Diseño inspirado en páginas profesionales
- ✅ **Badges de productos** - Etiquetas especiales (Más Vendido, Nuevo, etc.)
- ✅ **Ratings y reseñas** - Sistema de calificaciones visual
- ✅ **Barra de búsqueda** - Interfaz de búsqueda elegante y animada

## 🖼️ Imágenes Incluidas
Tu proyecto ya incluye todas las imágenes necesarias en la carpeta `img/`:

### Productos de Cuidado Personal:
- `Serum facial.jpg` - Sérum facial hidratante
- `limpiador facial.jpg` - Limpiador facial suave
- `Toallitas desmaquillantes.jpg` - Toallitas desmaquillantes
- `Mascara puntos negros.jpg` - Mascarilla para puntos negros
- `Polvos de hadas.jpg` - Polvos mágicos para acabado perfecto
- `Mascarilla de pelo.jpg` - Mascarilla nutritiva para el cabello
- `Ampolla de pelo.jpg` - Ampolla de tratamiento intensivo
- `Espejos C.S Peine.jpg` - Kit de espejos y peines

### Productos de Maquillaje:
- `lapiz labios.jpg` - Lápiz de labios profesional
- `Tinta de labios.jpg` - Tinta de labios duradera
- `Voluminizador.jpg` - Voluminizador de pestañas
- `Brochas.jpg` - Kit de brochas profesional
- `gloss.jpg` - Gloss labial hidratante
- `Balsamos de labios.jpg` - Bálsamos hidratantes

### Productos de Perfumería:
- `perfumes mujeres.jpg` - Perfumes elegantes para mujeres
- `Perfimes hombres.jpg` - Perfumes sofisticados para hombres

### Nota:
- Para las imágenes de categorías y hero sections, puedes usar cualquier imagen relacionada con belleza y cuidado personal
- Las imágenes de productos ya están correctamente vinculadas en el código

## 🚀 Cómo usar

### 1. Abrir la página
- Haz doble clic en `index.html`
- Se abrirá en tu navegador web
- Navega entre las diferentes categorías usando el menú

### 2. Agregar imágenes
- Coloca tus imágenes en la carpeta `img/`
- Usa los nombres exactos mencionados arriba
- Si no tienes imágenes, la página funcionará igual (se verán placeholders)

### 3. Personalizar colores
- Abre `style.css`
- Busca la sección `/* ===== VARIABLES DE COLOR ===== */`
- Cambia los códigos de color según tus preferencias

### 4. Editar contenido
- Abre `index.html`
- Cambia los textos, precios y descripciones
- Agrega o quita productos según necesites

## 🎨 Personalización

### Cambiar colores principales:
```css
:root {
    --color-primario: #f06292;    /* Cambia este color */
    --color-secundario: #c2185b;  /* Cambia este color */
    --color-claro: #f8cdd1;       /* Cambia este color */
}
```

### Agregar más productos:
1. Copia este bloque en `index.html`:
```html
<div class="producto">
    <img src="img/tu-imagen.jpg" alt="Nombre del Producto">
    <h3>Nombre del Producto</h3>
    <p class="precio">$15,000</p>
    <p class="descripcion">Descripción del producto</p>
    <button class="btn-comprar">Agregar al Carrito</button>
</div>
```

## 📱 Diseño Responsive
La página se adapta automáticamente a:
- **Computadoras** (pantallas grandes)
- **Tablets** (pantallas medianas)
- **Móviles** (pantallas pequeñas)

## 🔧 Conceptos que aprenderás
- **HTML**: Estructura de páginas web
- **CSS**: Estilos y diseño
- **Grid Layout**: Organización en cuadrícula
- **Flexbox**: Alineación de elementos
- **Variables CSS**: Reutilización de valores
- **Media Queries**: Diseño responsive
- **Hover Effects**: Efectos al pasar el mouse
- **CSS Animations**: Animaciones y transiciones
- **Keyframes**: Creación de animaciones personalizadas
- **Gradientes**: Fondos con degradados
- **Transformaciones**: Efectos 3D y movimientos
- **Pseudo-elementos**: Efectos avanzados con ::before y ::after

## 📞 Contacto
Si tienes dudas sobre el código, puedes:
- Revisar los comentarios en el código
- Buscar en internet los conceptos que no entiendas
- Practicar modificando pequeños elementos

## 🎓 Próximos pasos
Una vez que domines este proyecto, puedes aprender:
- JavaScript para hacer la página interactiva
- Más técnicas de CSS avanzado
- Frameworks como Bootstrap
- Backend para procesar pedidos reales

¡Diviértete programando! 🚀
