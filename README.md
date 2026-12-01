# LumMus

**Asistencia visual y conversación por voz para Android.**

LumMus facilita el acceso a información visual para personas ciegas o con baja visión. Combina la cámara del teléfono, el reconocimiento de objetos y la interacción en español para ayudar a comprender elementos del entorno.

Este repositorio es una presentación pública del proyecto. Contiene únicamente documentación: no incluye código fuente, instaladores, modelos, credenciales ni datos de usuarios.

## El problema que aborda

Identificar objetos, conocer sus características o comprender una escena puede requerir información que no está disponible mediante señales auditivas o táctiles. A esto se suman interfaces móviles con controles difíciles de localizar o que dependen demasiado de la vista.

LumMus transforma parte de esa información visual en descripciones comprensibles y ofrece una navegación sencilla mediante botones, voz y compatibilidad con el lector de pantalla de Android.

## Qué permite hacer

- **Identificar objetos:** orientar la cámara y obtener una descripción breve de los elementos detectados.
- **Conversar sobre una escena:** realizar preguntas y solicitar detalles adicionales en la modalidad de visión avanzada.
- **Hablar con el asistente:** formular preguntas generales en español y solicitar acciones dentro de LumMus.
- **Navegar mediante voz:** abrir Cámara, ir a Ajustes, consultar ayuda o modificar opciones compatibles.
- **Controlar la reproducción:** escuchar, repetir, interrumpir o detener las respuestas.
- **Personalizar la experiencia:** configurar respuestas habladas, vibración y opciones de voz.
- **Mantener preferencias de cuenta:** sincronizar perfil y ajustes al utilizar el acceso con Google, conservando una copia local para usar los ajustes sin conexión.

## Dos modalidades de uso

| Modalidad | Acceso | Función principal |
|---|---|---|
| **LumMus Básico** | Continuar sin cuenta | Reconocimiento de categorías de objetos mediante YOLO11s y descripciones breves. |
| **LumMus Visión Avanzada** | Iniciar sesión con Google | Conversación visual con un modelo multimodal: preguntas y respuestas contextualizadas sobre la escena. |

La sección **Ajustes → Cuenta** muestra una etiqueta con la modalidad activa. Esta división depende del tipo de acceso; no representa una suscripción ni un plan de pago.

El asistente general utiliza **Qwen3 4B Instruct**, ejecutado mediante Ollama. Atiende preguntas y órdenes de navegación para ambas modalidades y trabaja con texto; no analiza los fotogramas de la cámara.

## Cómo se utiliza

1. Abrir LumMus y elegir entre continuar sin cuenta o acceder con Google.
2. Desde **Inicio**, pulsar **Hablar con LumMus** para activar el asistente general, o **Abrir cámara** para explorar el entorno.
3. Conceder los permisos correspondientes después de consultar su explicación.
4. Iniciar la descripción básica o la conversación visual, según la modalidad de acceso.
5. Escuchar o consultar la respuesta en pantalla. En el modo avanzado, formular preguntas de seguimiento sobre lo que muestra la cámara.
6. Detener la interacción o cerrar Cámara cuando se desee.

Los permisos, la configuración y las opciones de cuenta se encuentran en **Ajustes**. Las funciones de reconocimiento y conversación requieren conexión a internet y disponibilidad del backend; los ajustes locales siguen accesibles sin conexión.

## Organización de la aplicación

| Sección | Propósito |
|---|---|
| **Inicio** | Acceso al asistente por voz y a la cámara. |
| **Cámara** | Vista del entorno y controles de descripción o conversación visual. |
| **Ajustes** | Voz, sonido, vibración, permisos, conexión y cuenta. |
| **Acceso y Perfil** | Entrada con Google o como invitado, información de la cuenta y cierre de sesión. |

## Funcionamiento general

```mermaid
flowchart TD
    A[Aplicación Android] -->|Conexión segura| B[Backend de LumMus]
    B --> C[Reconocimiento básico con YOLO11s]
    B --> D[Conversación visual multimodal]
    B --> E[Asistente general con Qwen y Ollama]
    B --> F[Datos de cuenta en PostgreSQL]
    G[Firebase Authentication] -->|Identidad verificada| B
```

Android gestiona la interfaz, los permisos, la cámara y la coordinación de audio. El backend verifica el acceso y dirige cada solicitud al componente correspondiente. Las funciones avanzadas y los datos personales requieren una identidad autenticada; el código de conexión por sí solo no sustituye esa verificación.

Firebase Authentication gestiona la identidad. PostgreSQL organiza el perfil, las preferencias y los datos propios de LumMus. El teléfono se comunica con el backend para sincronizarlos, sin conectarse directamente a la base de datos.

## Tecnologías principales

| Área | Tecnologías |
|---|---|
| Aplicación Android | Kotlin, Android Studio y Jetpack Compose con componentes Material Design. |
| Cámara | CameraX. |
| Voz y audio | SpeechRecognizer, TextToSpeech, AudioRecord y AudioTrack. |
| Estado y preferencias locales | Coroutines, StateFlow y Jetpack DataStore. |
| Procesamiento | YOLO11s, Qwen3 4B Instruct, Ollama y un modelo multimodal para visión avanzada. |
| Backend y comunicación | Python, FastAPI, HTTPS y WebSocket seguro. |
| Identidad y datos | Firebase Authentication y PostgreSQL. |

## Accesibilidad

La interfaz se organiza alrededor de acciones identificables y controles con texto. Se adapta a los temas claro y oscuro del sistema y contempla tamaños de fuente ampliados.

Con TalkBack, la interacción visual avanzada ofrece turnos por botón y respuestas textuales accesibles. La coordinación entre escucha y reproducción busca evitar que el micrófono vuelva a captar la voz del propio asistente. Al salir de primer plano se detiene la conversación visual.

## Privacidad

- LumMus no almacena fotografías ni audio durante el análisis del entorno.
- Iniciar sesión no activa automáticamente el historial de conversaciones.
- La conservación de mensajes requiere un consentimiento independiente.
- Las preferencias del invitado y de cada cuenta se mantienen separadas en el dispositivo.
- Las claves, los tokens, las configuraciones privadas y los datos personales no forman parte de este repositorio.

## Alcance

LumMus es una herramienta de apoyo complementaria. Sus descripciones pueden contener errores o depender de la iluminación, el encuadre y la conexión. No sustituye un bastón, un perro guía, un acompañante ni un sistema certificado de orientación o seguridad.

---

**LumMus App** — Proyecto de desarrollo de aplicaciones móviles con enfoque en accesibilidad.
