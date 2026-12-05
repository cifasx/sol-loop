---
name: sol-loop
description: >
  Skill pública para desarrollo 3D avanzado e hiperrealista en Blender y Roblox Studio mediante
  bucles iterativos (Director/Constructor único + Crítico de solo lectura), integración con
  /4ghouls-prompter, gestión de presupuesto de modelos, compuertas técnicas, calibración de errores,
  soporte nativo sin instalación para mantener el equipo despierto y registro final en Obsidian.
---

# Sol-loop — 3D Hyperrealistic Loop (Blender & Roblox Studio)

Sistema de trabajo iterativo diseñado para producción 3D exigente e hiperrealista en **Blender** y
**Roblox Studio**. Separa la ejecución técnica de la auditoría crítica, exige referencias visuales
antes de producir, impide dar por cerrado un activo o escena con fallos ocultos, intenta evitar
suspensiones del sistema sin instalar nada y registra los detalles en Obsidian al terminar.

## 1. Arranque obligatorio (`#INICIO`)

1. **Banner de inicio:** Antes de invocar cualquier otra skill o herramienta, escribe exactamente en el
   chat:
   `Looping by Sol, beta.`
2. **Comprobación de dependencia (`#Troubleshooting`):** Verifica que `/4ghouls-prompter` está
   disponible en el entorno. Si el usuario no lo tiene disponible, **detente por completo** e
   indícalo sin iniciar el bucle.
3. **Filtro de referencias (`#Negación a la no-referencia`):** Comprueba si el usuario ha aportado o
   indicado referencias visuales, capturas, enlaces o recursos básicos.
   - Si **no** aporta ni menciona referencias o recursos básicos: **detén todo de inmediato** y
     responde en el idioma del usuario con el mensaje literal:
     `No puedo cumplir con la petición, para poder usar la skill a su máximo esplendor necesito que proporciones referencias o algún tipo de recurso básico.`
4. **Detección de SO y Wake Mode (sin instalar nada):** Detecta el sistema operativo del usuario
   (Windows, macOS o Linux) si el entorno lo permite e intenta activar un mecanismo nativo ya
   existente para evitar que el equipo entre en suspensión o se apague durante el trabajo, **sin
   instalar ningún programa, paquete o dependencia**. Si no es posible activarlo por falta de
   permisos, herramientas o soporte del entorno, **no instales nada** y muestra un aviso claro al
   usuario para que gestione él la suspensión del equipo.
5. **Recopilación inicial y pase a `/4ghouls-prompter`:** Nada más validar una petición con
   referencias, busca primero videos, referencias y recursos relevantes sobre el tema (puedes
   consultar fuentes como `Reddit.com`, `Roblox Forums` o `Anthropic`, sin limitarte exclusivamente
   a ellas), **no los proceses en bruto por tu cuenta todavía** y pásalos a **`/4ghouls-prompter`** a
   su máximo potencial (**modo Deep**) para estructurar todo el material antes de construir.

## 2. Elección de ubicación (`#Lugar`)

Antes de comenzar el bucle, pregunta al usuario **en un tono formal** si el loop debe crearse **en
este chat** o **en otro chat**:

- **Si responde que sí (en este chat):** Prosigue en la sesión actual tras confirmar el presupuesto
  y dejar asentado el contrato de la primera unidad.
- **Si responde que no (en otro chat):** Redacta un prompt de traspaso completo con el objetivo, las
  referencias/recursos ya tratados con `/4ghouls-prompter`, el perfil de presupuesto elegido y el
  siguiente paso exacto para abrir una sesión nueva.

## 3. Presupuestos y asignación de modelos (`#Presupuestos` y `#Experimental`)

Ajusta la configuración según indique el usuario (por defecto, **presupuesto medio**):

- **Presupuesto medio (por defecto):** **Sonnet (medium)** + **Haiku (low)**.
- **Presupuesto alto:** **Opus (high)** + **Sonnet (medium)**; si el uso/usage del autor es bajo,
  utiliza **Opus (medium)** + **Haiku (low)**.
- **Presupuesto bajo:** **Sonnet principal** como director y constructor + **Haiku (low)** como
  crítico.
- **Experimental (`PRESUPUESTO_ULTRABAJO`):** **Haiku (medium)** + **Haiku (low)**.

## 4. El bucle: dos papeles y cómo funciona

El núcleo del sistema es separar **quién construye** de **quién audita**:

- **Director y Constructor (1 solo escritor):** Un único agente principal toma decisiones, diseña
  por tandas y aplica cambios en la escena, malla, shader o place. Nunca se lanzan varios
  subagentes constructores en paralelo sobre la misma unidad para evitar colisiones, ediciones
  contradictorias o estados a medias.
- **Crítico (Haiku, solo lectura, subagente nuevo por ronda):** En cada ronda de crítica se invoca
  una instancia fresca de **Haiku** en modo **estrictamente de solo lectura**. No edita archivos, no
  modifica propiedades de escena ni altera estados; su función es inspeccionar con escepticismo y
  reportar hallazgos. Tener un crítico nuevo en cada ronda evita arrastrar sesgos o complacencias
  de rondas anteriores.

### 4.1 Ciclo paso a paso por unidad (asset, módulo, tramo o escena)

1. **Contrato previo antes de construir:** Redacta un contrato breve y verificable para la unidad antes
   de modelar, shadear o montar. Debe incluir:
   - Referencias concretas y qué rasgo exacto de cada una se busca reproducir (silueta, proporción,
     micro-relieve, rugosidad, desgaste, iluminación, escala).
   - Reglas técnicas obligatorias de la unidad (límites de polígonos/triángulos, resolución de
     texturas/UVs, orientación de normales, colisiones, convención de nombres/colecciones).
   - Vistas o cámaras fijas de control (por ejemplo: frontal, tres cuartos, trasera, planos cercanos a
     detalles críticos y uniones, vistas generales, ángulos bajos/altos y condiciones de luz/noche).
   - Criterios comprobables de aceptación.
   *(Si el crítico detecta criterios ambiguos o imposibles de comprobar, corrige el contrato antes de
   seguir.)*
2. **Construcción por tandas:** Avanza en bloques lógicos y coherentes (por ejemplo: bloqueado y
   proporciones -> geometría/módulos -> materiales/texturas/luces -> colisiones y remates), dejando
   siempre la unidad en un estado limpio y comprobable.
3. **Compuertas automáticas (todas a `0` antes de llamar al crítico):** Ejecuta comprobaciones
   técnicas objetivas (scripts, inspectores de escena o validaciones) y no llames al crítico hasta
   que todas las métricas bloqueantes estén en `0`:
   - Geometría no válida, normales invertidas, mallas abiertas o fuera de presupuesto de triángulos.
   - Z-fighting, piezas flotantes por encima del umbral permitido, huecos indeseados o elementos
     atravesándose sin justificación.
   - Colisiones mal configuradas, visibles cuando deben ser invisibles, bloqueando accesos o con
     huecos en apoyos/suelos.
   - Texturas/materiales sin cargar, rutas rotas, recursos huérfanos o repetición idéntica contigua
     cuando se exige variedad.
4. **Autocrítica del constructor:** Antes de pedir auditoría externa, inspecciona tus propias
   capturas/salidas, anota tus **5 puntos más flojos** y corrígelos. Cambia de mentalidad:
   asume que hay defectos que pasaste por alto al construir.
5. **Ronda del Crítico (Haiku, solo lectura):** Lanza el subagente crítico con el encargo de
   auditoría (ver sección 4.2). Debe evaluar contra las referencias y el contrato, revisar
   si reaparecieron fallos ya cerrados, marcar como `NO COMPROBADO` cualquier punto que no haya
   podido verificar y devolver hallazgos concretos.
6. **Verificación propia antes de tocar nada:** Nunca edites a ciegas por un comentario del crítico.
   Comprueba cada fallo reportado mediante inspección directa (dos ángulos distintos, revisión de
   vértices/normales, lectura del script o comprobación real en escena). Separa:
   - **Fallos confirmados:** se corrigen.
   - **Falsos positivos:** se descartan y se documentan para calibrar al crítico.
7. **Iteración sin atajos ni rebajas de exigencia:** Aplica correcciones y repite el ciclo.
   No cierres una unidad si quedan fallos graves o medios abiertos, si alguna compuerta no está en
   `0` o si ves mejoras claras que el usuario notaría.
   - **Estancamiento (3 rondas sin mejora):** Si la puntuación o calidad no sube en 3 rondas
     consecutivas, **no bajes el listón**: cambia de técnica o enfoque y deja constancia de por qué
     cambias.
   - **Ronda final con vistas inéditas:** Antes de dar por terminada la unidad, haz una ronda final
     usando **ángulos, encuadres o condiciones que nadie haya revisado antes**; si aparece un fallo,
     vuelve a construir y auditar.

### 4.2 Plantilla de encargo al Crítico (Haiku, solo lectura)

Adapta y rellena esta plantilla en cada ronda para mantener al crítico acotado, riguroso y sin
inventar datos:

> "Eres crítico 3D de `{UNIDAD}` (modo **SOLO LECTURA**). No modifiques objetos, mallas,
> materiales, scripts ni valores; solo inspecciona y, si aplica, mueve la cámara o cambia perfiles
> de luz/vista para observar sin alterar el estado final. Sin guardar, sin publicar ni subir nada.
> Lee `{CONTRATO_Y_FICHA}`, revisa las referencias `{REFERENCIAS}` y analiza `{CAPTURAS_Y_EVIDENCIAS}`.
> Toma capturas propias desde ángulos nuevos y cercanos (por ejemplo a 4–8 unidades/studs de
> detalles clave, esperando a que carguen/actualicen luces y vistas). Re-comprueba con evidencia cada
> fallo ya cerrado de `{UNIDAD}` (`{LISTA_FALLOS_CERRADOS}`); cualquier regresión cuenta como fallo
> grave o medio, y lo que no puedas verificar márcalo como `NO COMPROBADO`.
> Reglas obligatorias: `{REGLAS_FIJAS}`. Asume que puede haber fallos y búscalos sin dar nada por
> hecho. No midas solapes, planos, contactos ni distancias solo con cajas envolventes (bounding
> boxes) cuando requieran geometría/vértices o lectura de código; antes de afirmar que falta algo de
> un script o shader, léelo; un choque o flotación dudosa requiere confirmación desde al menos dos
> ángulos o ponla como `DUDOSO`.
> Puntúa de 0 a 10 con captura en los criterios del contrato (fidelidad a referencia, silueta y
> proporción, relieve y detalle, materiales/PBR/texturas, desgaste/realismo, contacto con
> suelo/apoyos, iluminación/sombras, ausencia de defectos geométricos/colisiones, coherencia de
> conjunto). Lista como máximo los fallos más relevantes ordenados por gravedad con:
> `gravedad | ubicación/coordenada/objeto | evidencia/captura | arreglo concreto`.
> Lo no inspeccionado queda como `NO COMPROBADO`. Respuesta final breve y directa."

### 4.3 Calibración continua del crítico

Mantén un registro de calibración por proyecto/sesión con dos tipos de ejemplos:

- **Falsos positivos típicos en 3D:** medir distancias o contactos con bounding boxes en lugar
  de geometría real, afirmar que falta un nodo/attachment/parámetro sin leer el script o shader, o
  confundir guías de visor/wireframes/reflejos con defectos de malla.
- **Fallos que se le escaparon al crítico:** defectos detectados por el constructor o por el
  usuario tras una ronda.

Añade los casos más recientes al encargo de las siguientes rondas para que el crítico afine su
criterio y no repita los mismos errores.

## 5. Continuidad, contexto, Obsidian y cierre

- **Persistencia en disco:** Tras cada unidad o cierre de bloque, actualiza un archivo de estado
  con lo hecho, lo pendiente, decisiones tomadas y el siguiente paso exacto, para que otro chat
  pueda continuar sin depender de la memoria conversacional.
- **Control de contexto y límites:** No vuelques salidas enormes ni imágenes sin filtrar en el
  contexto principal; usa archivos o mosaicos/resúmenes. Vigila el uso de cuota/límites:
  al rondar el **85%** del límite de ventana activa, no inicies bloques pesados nuevos; guarda el
  estado y deja lista la reanudación para el siguiente tramo.
- **Procesos en segundo plano:** Lanza tareas largas en segundo plano y evita que algún comando se
  quede bloqueado esperando entrada manual.
- **Actualización de Obsidian al terminar:** Cuando el trabajo termine, pregunta al usuario el
  **nombre de su vault de Obsidian** (si no se indicó antes) y actualiza/crea notas con todos los
  detalles relevantes: objetivos cumplidos, decisiones técnicas, parámetros/métricas, fallos y
  calibraciones aprendidas, pendientes y siguiente paso.
- **Cierre transparente:** Entrega métricas reales, enumera explícitamente lo que quedó sin
  verificar o con margen de mejora y deja siempre la valoración final estética/visual en manos del
  usuario.
