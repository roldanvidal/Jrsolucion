NEXUS AI — PROTOTIPO ANDROID CON MOTOR LOCAL + OPENAI
=====================================================

Incluye
- PWA adaptable a tablets Android.
- Modo local: conteos, estadística descriptiva, detección orientativa de valores atípicos y términos frecuentes.
- Modo OpenAI avanzado: análisis estratégico mediante la API Responses.
- Consentimiento explícito en cada análisis online.
- Clave API guardada solo en el backend, nunca en la aplicación del navegador.
- Exportación del informe a TXT.

Personalidad configurada
Estratega empresarial: resumen ejecutivo, hallazgos, alternativas, evaluación de impacto/coste/tiempo/riesgo, recomendación, plan y métricas.
Autonomía: analiza y propone; no ejecuta acciones externas y espera autorización humana.

IMPORTANTE: la app de navegador NO debe alojar la clave API. El backend debe ejecutarse en un servidor HTTPS seguro y la app debe servirse desde ese mismo origen para que /api/analyze funcione.

Preparar backend (servidor con Node.js 20+)
1. Entra en la carpeta backend.
2. Copia .env.example como .env.
3. En .env configura OPENAI_API_KEY con tu clave secreta y revisa OPENAI_MODEL según los modelos habilitados en tu proyecto.
4. Ejecuta: npm start
5. Publica el sitio detrás de HTTPS y configura proxy /api al backend. Para producción, añade autenticación de usuarios, límites por usuario, rate limiting, registro sin datos sensibles y política de privacidad.

No pongas la clave en index.html, app.js, APK, repositorio ni en el chat.
La API se factura separadamente del plan ChatGPT; revisa uso y límites de gasto en la plataforma de API.

Instalación Android
La PWA necesita HTTPS. Publica los archivos del proyecto en hosting HTTPS; para el modo avanzado, el endpoint /api/analyze debe llegar al backend protegido.
Abre la URL en Chrome Android > menú ⋮ > Instalar aplicación / Añadir a pantalla de inicio.

Limitaciones actuales
- Esto es una versión MVP PWA, no una APK nativa.
- El modo local analiza texto y números; aún no extrae directamente contenido de PDF, XLSX, imágenes, audio o vídeo.
- El modo OpenAI actual envía el texto introducido y el objetivo tras consentimiento; no adjunta ficheros ni navega por Internet por sí solo.
- No se ejecutan acciones externas: el sistema solo recomienda.
- Revisa las respuestas antes de tomar decisiones, especialmente en ámbitos de alto impacto.

Siguientes hitos
1. Extracción de PDF/Excel e imágenes (OCR).
2. Historial de proyectos cifrado y gráficos.
3. Comparador cuantitativo de escenarios y panel de KPI.
4. Empaquetado APK con Capacitor o desarrollo Android nativo.
