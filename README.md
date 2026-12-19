# Lía · LINO — Chatbot de atención al cliente 2

Chatbot académico de la tienda ficticia LINO. La asistente **Lía** responde con IA (Google Gemini) siguiendo el prompt del proyecto: catálogo, tallas y colores, carrito simulado, descuentos, envíos y preguntas frecuentes.

> Simulación académica: no hay tienda real, cobros ni envíos.

## Estructura

```
public/index.html            Interfaz del chat
netlify/functions/chat.mjs   Función que llama a Gemini (aquí está el prompt de Lía)
netlify.toml                 Configuración de Netlify
```

La API key **no** está en el código: se configura como variable de entorno en Netlify.

## Despliegue en Netlify

1. Obtén una API key gratis en https://aistudio.google.com (Get API key).
2. Sube esta carpeta a un repositorio de GitHub.
3. En https://app.netlify.com → **Add new project → Import an existing project → GitHub** y elige el repositorio. Deja la configuración por defecto.
4. En **Project configuration → Environment variables** agrega:
   - `GEMINI_API_KEY` = tu API key
   - (opcional) `GEMINI_MODEL` = modelo de Gemini a usar (por defecto `gemini-2.5-flash`)
5. Ve a **Deploys → Trigger deploy → Deploy project** para que tome la variable.
6. Abre el link `https://<tu-proyecto>.netlify.app` y prueba el chat.
