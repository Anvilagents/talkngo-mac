# TalknGo

**Dictado por voz y reescritura de texto en tu computadora. Funciona sin internet; conectar tu IA es opcional.**
_Voice dictation and text rewriting on your computer. Works offline; connecting your own AI is optional._

[Español](#español) · [English](#english) · [Based on Handy](#basado-en-handy--based-on-handy)

---

## Español

### Qué hace

- **Dictado local.** Mantén o toca una tecla, habla, y el texto aparece donde está tu cursor, en cualquier app. La transcripción corre en tu computadora con un modelo local (recomendado: **Parakeet V3**); tu voz nunca sale de ella.
- **Reescribir texto seleccionado (solo Mac).** Selecciona texto en cualquier app y toca **Shift derecho**. TalknGo lo reescribe en el mismo lugar con un modelo local vía Ollama, en 6 estilos: _Corregir gramática_, _Formal_, _Más amable_, _Más claro_, _Más corto_ y **Mi voz** (como lo escribirías tú, siguiendo tu propia guía de voz).
- **Conecta lo tuyo (opcional).** La app viene sin cuentas, claves ni servidores. Puedes agregar tu propia clave de Claude para limpiar dictados o reescribir, y tu propio servidor MCP para tu guía de voz y tus palabras.

### Privacidad

Sin conectar nada, tu texto se queda en tu computadora. Si agregas tu clave de Claude y usas **Limpiar con Claude**, el atajo **Dictar y limpiar con Claude** o el motor **Claude (internet)**, ese texto se envía a Claude con tu cuenta. El audio no se envía.

### Requisitos

- Mac con Apple Silicon (M1 o posterior), o Windows de 64 bits (solo dictado).
- Para reescribir sin internet: [Ollama](https://ollama.com) instalado.

### Instalación (para un amigo)

1. Descarga desde la sección **Releases** de este repositorio: el `.dmg` para Mac o el `-setup.exe` para Windows.
2. **Mac:** abre el `.dmg` y mueve **TalknGo** a **Aplicaciones**. **Windows:** ejecuta el instalador.
3. La app no está firmada. **Mac:** si no abre, ve a Ajustes del Sistema → Privacidad y seguridad → **Abrir de todos modos**. **Windows:** pulsa **Más información → Ejecutar de todas formas**.
4. En Mac, da permiso de **Micrófono** y de **Accesibilidad** cuando macOS lo pida (Ajustes del Sistema → Privacidad y seguridad). Sin Accesibilidad no puede escribir el texto ni escuchar las teclas.
5. En **Ajustes → Modelos**, descarga un modelo de voz. Recomendado: **Parakeet V3**.
6. Para reescribir en Mac, instala Ollama desde [ollama.com](https://ollama.com) y en Terminal ejecuta:
   ```
   ollama pull qwen2.5:7b
   ```
   TalknGo abre Ollama solo cuando hace falta. El modelo se puede cambiar en **Ajustes → Transform**.
7. Opcional, para el estilo **Mi voz**: en **Ajustes → Transform → Guía de mi voz — fuente** elige de dónde sale tu guía (cómo escribes, tono, muletillas, ejemplos) y tu lista de palabras especiales:
   - **Servidor MCP**: pega la dirección de tu servidor MCP, pulsa **Conectar** e inicia sesión una vez en el navegador. TalknGo guarda el acceso en el llavero de tu Mac y actualiza la guía y las palabras cada hora.
   - **Archivo**: un `.md` o `.txt` en tu computadora (puede estar en una carpeta de Google Drive o Dropbox; los `.gdoc` no sirven, guárdalo como texto). Opcional: un segundo archivo con palabras, una por línea.
   - **Escríbela aquí**: la guía integrada; **Abrir guía de voz** la edita.

   Las palabras de la fuente se suman a las que escribes en la app.

### Teclas

- **Dictar:** por defecto **Option + Espacio** en Mac y **Ctrl + Espacio** en Windows (mantén para hablar mientras la tienes pulsada, o toca para activar/desactivar). Para cambiarla: **Ajustes → General → Atajo de transcripción**, pulsa el atajo y presiona la tecla que quieras. Si eliges **solo Option derecho**: mantenlo para dictar (soltar detiene), o dale doble toque para dictar sin tocar nada y un toque más para detener.
- **Dictar y limpiar con Claude:** **Option derecho** en Mac, **Ctrl + Alt + Espacio** en Windows. Necesita tu clave de Claude; sin ella, pega el dictado normal.
- **Reescribir:** toca **Shift derecho** (un toque rápido, sin otra tecla). Elige el estilo en **Ajustes → Transform** o en el menú de la barra superior.

---

## English

### What it does

- **Local dictation.** Hold or tap a key, speak, and the text appears at your cursor in any app. Transcription runs on your computer with a local model (recommended: **Parakeet V3**); your voice never leaves it.
- **Rewrite selected text (Mac only).** Select text in any app and tap **Right Shift**. TalknGo rewrites it in place with a local model through Ollama, in 6 styles: _Correct grammar_, _Formal_, _Friendlier_, _Clearer_, _Shorter_, and **My voice** (the way you write, following your own voice guide).
- **Connect your own (optional).** The app ships with no accounts, keys or servers. You can add your own Claude key to clean up dictation or rewrite text, and your own MCP server for your voice guide and words.

### Privacy

With nothing connected, your text stays on your computer. If you add your Claude key and use **Clean up with Claude**, the **Dictate and clean up with Claude** shortcut or the **Claude (internet)** engine, that text is sent to Claude under your account. Audio is not sent.

### Requirements

- Apple Silicon Mac (M1 or later), or 64-bit Windows (dictation only).
- To rewrite text offline: [Ollama](https://ollama.com) installed.

### Install (for a friend)

1. Download from this repository's **Releases** page: the `.dmg` for Mac or the `-setup.exe` for Windows.
2. **Mac:** open the `.dmg` and move **TalknGo** to **Applications**. **Windows:** run the installer.
3. The app is unsigned. **Mac:** if it does not open, go to System Settings → Privacy & Security → **Open Anyway**. **Windows:** click **More info → Run anyway**.
4. On Mac, grant **Microphone** and **Accessibility** when macOS asks (System Settings → Privacy & Security). Without Accessibility it cannot type the text or hear the keys.
5. In **Settings → Models**, download a speech model. Recommended: **Parakeet V3**.
6. To rewrite text on Mac, install Ollama from [ollama.com](https://ollama.com) and run in Terminal:
   ```
   ollama pull qwen2.5:7b
   ```
   TalknGo starts Ollama by itself when needed. You can change the model in **Settings → Transform**.
7. Optional, for the **My voice** style: in **Settings → Transform → My voice guide — source**, pick where your guide (how you write, tone, habits, examples) and your special-words list come from:
   - **MCP server**: paste your MCP server address, click **Connect** and sign in once in your browser. TalknGo keeps the access in your Mac's keychain and refreshes the guide and words every hour.
   - **File**: a `.md` or `.txt` on your computer (it can live in a Google Drive or Dropbox folder; `.gdoc` files do not work, save it as plain text). Optional: a second file with words, one per line.
   - **Write it here**: the built-in guide; **Open voice guide** edits it.

   Words from the source are added to the ones you type in the app.

### Make your MCP server work with TalknGo

- Expose a tool named `get_voice_guide` (no required arguments) that returns the guide as text, or as JSON text `{"version": 4, "guide": "…"}`.
- Expose a tool named `get_vocabulary` (no required arguments) that returns `{"words": ["…"]}`, a JSON array, or one word per line. An entry like `Zephyr = zefir, sephyr` keeps only the word before `=`.
- If your tools have other names, TalknGo lets you pick them from a menu after connecting.
- Sign-in: Streamable HTTP MCP with OAuth 2.1 (PKCE), dynamic client registration, and loopback redirects `http://127.0.0.1:<port>/callback`. The server address must use `https://`. If your server advertises a `voice` scope, TalknGo asks only for it — use it to give TalknGo read-only access.

### Keys

- **Dictate:** the default is **Option + Space** on Mac and **Ctrl + Space** on Windows (hold to talk while pressed, or tap to toggle). To change it: **Settings → General → Transcribe Shortcut**, click it and press the key you want. If you pick **Right Option alone**: hold it to dictate (release stops), or double-tap for hands-free dictation and tap once more to stop.
- **Dictate and clean up with Claude:** **Right Option** on Mac, **Ctrl + Alt + Space** on Windows. Needs your Claude key; without it, the normal dictation is pasted.
- **Rewrite:** tap **Right Shift** (a quick tap, no other key). Pick the style in **Settings → Transform** or from the menu bar icon.

---

## Basado en Handy / Based on Handy

TalknGo es un derivado de **Handy**, de **CJ Pais**, publicado bajo licencia MIT. / TalknGo is a derivative of **Handy** by **CJ Pais**, released under the MIT license.

- Proyecto original / Original project: <https://github.com/cjpais/handy>
- Licencia / License: see [LICENSE](LICENSE).

Gracias a CJ Pais y a los colaboradores de Handy por el trabajo que hace esto posible. / Thanks to CJ Pais and the Handy contributors for the work that makes this possible.
