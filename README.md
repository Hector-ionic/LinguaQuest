# LinguaQuest

Plataforma web de práctica de inglés hecha con React y Vite. No exige cuenta. Guarda el avance en el navegador mediante `localStorage`; se puede descargar como JSON e importar en otro navegador/dispositivo desde Ajustes.

## Ejecutar y publicar

```bash
npm install
npm run dev
```

Para producción: `npm run build`. El directorio resultante es `dist/`. Importa este proyecto en Vercel como aplicación Vite; el archivo `vercel.json` configura la ruta de la SPA.

## Personalización actual

- La prueba de nivel rápida sirve como orientación para elegir un punto de inicio.
- El progreso y el nombre se guardan localmente y no requieren correo ni perfil remoto.
- La meta diaria, el repaso y los ejercicios ofrecen rutas de práctica diferentes según avance.
- Exportar/importar mueve manualmente el progreso. La sincronización automática requiere un backend y autenticación opcional.

## Ampliaciones de esta versión

- El Laboratorio de palabras usa `public/vocabulary-flashcards.json`, con 3.357 términos A1–C1, traducciones en español, definiciones y referencias a ilustraciones.
- El mazo filtra por CEFR y tipo de palabra, permite tarjetas, retos de opción múltiple, grabaciones por palabra consultadas en Wiktionary/Wikimedia Commons con atribución y licencia por archivo, TTS como respaldo y repaso espaciado (Otra vez: 1 min; Difícil: 1 día; Bien: 3 días; Fácil: 7 días). Los intervalos se guardan en el perfil local.
- Se añadieron unidades de demostración para cada nivel CEFR, más temas A0–A2: demostrativos, plurales, posesivos, rutinas, preguntas, pasado y futuro. La cobertura todavía no equivale a un curso editorial completo.
- Google OAuth opcional mediante Supabase Auth. Al iniciar sesión carga/combina el avance anterior y luego sincroniza automáticamente cada cambio; queda un botón de sincronización manual. También hay entrada por enlace de correo.

### Fuente de vocabulario

Dataset: [Vocabulary Flashcard Dataset](https://github.com/dnizfor/vocabulary-flashcard-dataset), creado por Dnizfor, licencia MIT. La licencia está copiada en `THIRD_PARTY_LICENSES.md`. Sus traducciones, definiciones e ilustraciones incluyen material generado con IA y pueden contener errores; revisar antes de tratarlo como contenido editorial definitivo. Las imágenes se cargan desde GitHub y requieren conexión.

### Activar Google y Supabase

1. Crea un proyecto Supabase y ejecuta `supabase/schema.sql` en su SQL Editor.
2. En Google Cloud, crea credenciales OAuth de tipo **Web application**. Añade como orígenes autorizados tu URL local (`http://localhost:5173`) y el dominio publicado.
3. En Google Cloud, agrega como URI de redirección la URL callback que muestra Supabase en **Authentication → Sign In / Providers → Google** (formato `https://<project-ref>.supabase.co/auth/v1/callback`).
4. Activa Google en Supabase y pega ahí el **Client ID** y **Client Secret** creados en Google Cloud. Esos secretos se quedan en el panel de Supabase; nunca los pongas en el frontend.
5. En Supabase **URL Configuration**, establece el Site URL de producción y permite el Redirect URL local y el publicado.
6. Copia `.env.example` a `.env.local` y pega **Project URL** y **publishable/anon key**. Nunca uses `service_role` en el navegador. Configura las mismas dos variables en Vercel y redepliega.
7. Abre Ajustes y elige **Continuar con Google**. La sincronización se ejecuta automáticamente después de iniciar sesión. Puedes usar la app sin conectar una cuenta.

Pasos verificados con la [guía oficial de Google para Supabase Auth](https://supabase.com/docs/guides/auth/social-sign-in/auth-google) y la [guía de redirecciones](https://supabase.com/docs/guides/auth/redirect-urls).

Las políticas RLS limitan cada registro al usuario autenticado. Cada usuario guarda un único documento JSON de avance y tarjetas.

## Monetización con AdSense

La app no carga anuncios por defecto. Para monetizar una publicación real:

1. Publica el sitio en un dominio propio y prepara contenido original suficiente, páginas **Acerca de**, **Contacto** y **Privacidad**.
2. Solicita revisión del sitio en Google AdSense. La aprobación la decide Google; agregar código por sí solo no activa ingresos.
3. Una vez aprobado, conecta el sitio y agrega el script que entrega AdSense en `<head>` de `index.html`; usa el `client` y unidades `slot` emitidas para tu cuenta en espacios discretos fuera de los ejercicios.
4. Configura en AdSense el mensaje de privacidad/consentimiento. Google exige una CMP certificada que integre TCF para anuncios personalizados en EEE, Reino Unido y Suiza. Revisa la política aplicable para los países donde habrá visitantes.
5. No envíes nombres, respuestas, progreso ni otra información del estudiante a los anunciantes. Mantén la experiencia utilizable aunque la persona rechace personalización.

Referencias oficiales: [conectar un sitio a AdSense](https://support.google.com/adsense/answer/7584263), [dónde añadir el código](https://support.google.com/adsense/answer/9274516) y [CMP y consentimiento](https://support.google.com/adsense/answer/7670013?hl=es).

## Alcance educativo

La unidad A0 “El verbo to be” es una lección extensa con explicación, escucha TTS del dispositivo, práctica, producción y evaluación. Los otros niveles tienen lecciones breves de demostración, no un currículo terminado. El audio actual usa las voces disponibles en el navegador; no son grabaciones de estudio. No anunciar el producto como curso completo A0–C2 hasta escribir y revisar todo ese currículo.

### Audio de pronunciación

Al pulsar el altavoz, LinguaQuest consulta la lista de medios de Wiktionary y busca una grabación regional en Wikimedia Commons; solicita el archivo solo cuando se necesita y guarda su URL y atribución en caché local. Se da preferencia al acento elegido (US/UK) y se muestra autor/licencia con enlace a la ficha de cada archivo. La colección es comunitaria y no todas las palabras tienen grabación. Si no hay audio o Wikimedia no responde, se usa la voz disponible en el dispositivo y se avisa al estudiante. Las frases completas de las lecciones todavía usan Speech Synthesis del navegador.

Los endpoints públicos consultados son Wiktionary REST MediaList y Wikimedia Commons API ImageInfo; no se redistribuyen los binarios en el proyecto. 