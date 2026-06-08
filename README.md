# biblioley - v0 Prompt Library

Biblioteca completa y mejorada de prompts para v0. Colección de prompts, patrones y mejores prácticas para maximizar la productividad con v0.

## 🎯 Características

- **Prompts Optimizados**: Colección curada de prompts efectivos para diferentes casos de uso
- **Estructurado**: Organizado por categorías y temas
- **Documentado**: Cada prompt incluye ejemplos y casos de uso
- **Actualizado**: Nuevos prompts agregados regularmente
- **TypeScript**: Proyecto moderno con TypeScript y Next.js
- **Componentes UI**: Integración con shadcn/ui y Radix UI

## 📋 Contenido

### Categorías de Prompts
- **Desarrollo Web**: Prompts para crear interfaces y componentes
- **Análisis y Procesamiento**: Prompts para análisis de datos
- **Escritura y Contenido**: Prompts creativos para contenido
- **Programación**: Prompts para debugging y refactoring
- **Diseño**: Prompts para UX/UI y diseño visual

## 🚀 Comenzar

### Requisitos
- Node.js 18+
- npm o pnpm

### Instalación

```bash
# Clonar el repositorio
git clone https://github.com/leyrecilla/biblioley.git
cd biblioley

# Instalar dependencias
npm install
# o
pnpm install
```

### Desarrollo

```bash
# Iniciar servidor de desarrollo
npm run dev
# o
pnpm dev
```

Abre [http://localhost:3000](http://localhost:3000) en tu navegador.

## 📁 Estructura del Proyecto

```
biblioley/
├── app/              # Aplicación Next.js
├── components/       # Componentes React reutilizables
├── hooks/           # Custom hooks
├── lib/             # Utilidades y funciones
├── styles/          # Estilos globales
├── public/          # Activos públicos
└── prompts/         # Biblioteca de prompts (próximamente)
```

## 🛠️ Stack Tecnológico

- **Framework**: [Next.js 16.2.0](https://nextjs.org) - React framework moderno
- **Lenguaje**: [TypeScript 5.7.3](https://www.typescriptlang.org)
- **Estilos**: [Tailwind CSS 4.2.0](https://tailwindcss.com)
- **UI Components**: [shadcn/ui](https://ui.shadcn.com) + [Radix UI](https://radix-ui.com)
- **Formularios**: [React Hook Form](https://react-hook-form.com) + [Zod](https://zod.dev)
- **Estado**: [Zustand](https://github.com/pmndrs/zustand)
- **Gráficos**: [Recharts](https://recharts.org)
- **Iconos**: [Lucide React](https://lucide.dev)
- **Notificaciones**: [Sonner](https://sonner.emilkowal.ski)
- **OCR**: [Tesseract.js](https://tesseract.projectnaptha.com)

## 📚 Cómo Usar

### Agregar un Nuevo Prompt

1. Crea un archivo en `lib/prompts/` con la categoría correspondiente
2. Estructura recomendada:
   ```typescript
   export const miPrompt = {
     titulo: "Título del prompt",
     categoria: "Categoría",
     descripcion: "Descripción breve",
     contenido: "El contenido del prompt...",
     casos_uso: ["Caso 1", "Caso 2"],
     etiquetas: ["tag1", "tag2"]
   }
   ```

### Editar Componentes

Los componentes están en `components/`. Puedes:
- Crear nuevos componentes
- Editar existentes
- Reutilizar componentes de shadcn/ui

## 🔄 Contribuir

Siempre estamos buscando mejorar la biblioteca. Puedes:

1. **Sugerir nuevos prompts** - Abre un issue con tus ideas
2. **Mejorar existentes** - Envía un PR con mejoras
3. **Reportar problemas** - Ayuda a identificar bugs
4. **Compartir casos de uso** - Documenta tus experiencias

## 📖 Aprende Más

- [Documentación de Next.js](https://nextjs.org/docs)
- [Documentación de v0](https://v0.app/docs)
- [Documentación de shadcn/ui](https://ui.shadcn.com/docs)
- [Tailwind CSS Docs](https://tailwindcss.com/docs)

## 📝 Licencia

MIT - Siente libre de usar, modificar y distribuir

## 🤝 Soporte

¿Preguntas o sugerencias? Abre un [issue](https://github.com/leyrecilla/biblioley/issues) o contacta directamente.

---

**biblioley** - Potenciando tu creatividad con prompts inteligentes 🚀
