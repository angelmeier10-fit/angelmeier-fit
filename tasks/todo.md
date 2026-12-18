# Plan: Modo entrenamiento a pantalla completa + letra grande (2026-10-27)

Objetivo: que el alumno (sobre todo +60) vea un ejercicio por vez, en grande, sin marearse con la lista completa.
Alcance: vista del alumno (`renderAlumnoDay`) y grupos (`renderGroupDay`). Sin cambios en el modelo de datos ni en los planes cargados.

## Decisiones tomadas
- Después de "Hecho" + descanso, **avanza solo** al siguiente paso.
- Se suma un ajuste de **letra grande** para la vista normal.

## A. Armado de pasos (función pura `buildWorkoutSteps(day)`)
- [x] gym simple: 1 paso por serie (`scheme[i]`), descanso del bloque entre series
- [x] súper/tri/giant: alterna por serie (A1 s1 → pausa → A2 s1 → descanso → A1 s2...)
- [x] warmup y func: 1 paso por vuelta con todos los ejercicios de la vuelta
- [x] cf circuit/intervals con rondas por reps: 1 paso por ronda
- [x] cf resto (AMRAP, EMOM, For Time, Tabata...): 1 paso "WOD" con todo en grande + botón del timer existente + campo resultado
- [x] note: paso informativo
- [x] Test en node de `buildWorkoutSteps` con días de ejemplo (gym, súper, func, cf)

## B. Pantalla completa (overlay)
- [x] Botón "▶ Empezar entrenamiento" arriba del día
- [x] Overlay: bloque + "Serie X de N", nombre grande, reps · carga, obs, video, input peso usado
- [x] Botones: Hecho ✓ (usa `toggleSerie` → misma key de progreso), Anterior, Siguiente, Minimizar
- [x] Hecho con descanso/pausa → timer grande con "Próximo: ejercicio · reps" → al terminar avanza solo
- [x] Minimizar → vista normal + botón flotante "Continuar entrenamiento" en el mismo paso
- [x] Arranca en el primer paso sin tildar
- [x] Wake Lock (pantalla no se apaga), vibración al terminar descanso, voz "Próximo: ..." con `speakText`
- [x] En el timer de CF (EMOM/Tabata/intervalos): ejercicio actual y próximo en grande

## C. Letra grande
- [x] Toggle "Aa" en la vista del alumno → clase en body que agranda nombres, reps, tablas y botones; se guarda en localStorage

## D. Verificación
- [x] Probado en navegador con página de prueba (CSS y código reales, día de ejemplo): súper serie, pausa con "Próximo", avance solo, ronda, WOD, minimizar/continuar, pantalla final
- [x] Angel probó en la app real: andaba tapado por #view-alumno (z-index), video cortaba la barra superior, voz de "Próximo" sacada a pedido. Todo corregido y desplegado.
- [x] Revisado a 390px, tema claro y oscuro
- [x] Commit, push y `firebase deploy --only hosting`

## Revisión
- Los tildes del modo entrenamiento usan toggleSerie con las mismas keys que la vista normal (test en node lo verifica).
- La app real sin login entra en bucle de recarga por permission-denied, por eso la prueba visual se hizo con una página de prueba local.

# Plan: Grupos +60 en el patio (Don Torcuato) — landing online con noindex (2026-10-26)

Público del patio: +60 (horarios diurnos, grupos parejos). El +50 queda para el online (`landing.html`).

Modelo tomado de RA Gimnasio: funcional grupal +50, máx. 5 por grupo, evaluación inicial gratis, sin matrícula ni permanencia.
Lugar: patio techado 5x6 m, Arata 1967, Don Torcuato.

## Grupos y planes
- Plan 2x semana — martes y jueves a la mañana — $85.000/mes
- Plan 3x semana — lunes, miércoles y viernes a la tarde — $100.000/mes
- Horario exacto de cada turno: a definir (ej. 9 y 10 h / 17 y 18 h).
- Cupo fijo por horario (no se cambian de día libremente).

## A. Armado del patio (Angel) — precios orientativos MercadoLibre, oct 2026, verificar antes de comprar
Etapa 1 (para arrancar, ~$615.000):
- [ ] 5 sillas plásticas reforzadas sin apoyabrazos — ~$100.000 (estimado)
- [ ] 5 colchonetas 100x50x3-5 cm — ~$100.000
- [ ] 5 pares de mancuernas 2 kg + 3 pares 1 kg + 3 pares 3 kg (PVC) — ~$85.000
- [ ] 5 sets de bandas con manija + 5 mini bandas — ~$75.000
- [ ] Pesas rusas PVC: 4, 6, 8, 8 y 12 kg — ~$50.000
- [ ] Botiquín + tensiómetro digital + oxímetro — ~$85.000
- [ ] Pelotas (2 de pilates, 2 medicinales 1-2 kg) + conos — ~$70.000
- [ ] Organizador/estante para guardar — ~$50.000
Etapa 2 (cuando haya alumnos, ~$260.000):
- [ ] 5 steps — ~$150.000 (estimado)
- [ ] 3 discos de equilibrio — ~$50.000
- [ ] 2 bandas de suspensión tipo TRX + anclaje a viga/pared — ~$60.000
Piso (opcional según el piso actual):
- [ ] Goma EVA 10 mm en encastre, zona de 10 a 20 m² — $350.000 a $700.000 (~$35.000/m²)
Otros:
- [ ] Ventilador de pie / estufa — ~$70.000
- [ ] Baño accesible y agua.
- [ ] Seguro de responsabilidad civil.
- [ ] Averiguar habilitación en el municipio de Tigre.
- [ ] Ficha de evaluación + apto médico obligatorio (reusar `anamnesis_digital.html`).

## B. Landing `patio.html` (Claude, borrador sin linkear) — HECHO, sin deploy
- [x] Mismo diseño que `landing.html` (paleta, tipografías, FAQ, botón de WhatsApp).
- [x] Hero: "Entrenamiento funcional para +50 en Don Torcuato" · grupos de hasta 5 · evaluación gratis.
- [x] Momentos cotidianos (escaleras, levantarse de la silla, cargar las compras, nietos).
- [x] Cómo entrenamos + equipamiento.
- [x] Tres pasos: agendá la evaluación → evaluamos → entrenás en tu grupo.
- [x] Horarios y planes (2 tarjetas).
- [x] "Para familias" (hijos que buscan algo para sus padres).
- [x] Ubicación: barrio + mapa; dirección exacta por WhatsApp.
- [x] FAQ: seguridad, apto médico, faltas/recuperos, acompañantes, pago.
- [x] Botón principal único: "Agendá tu evaluación gratis" → WhatsApp con mensaje armado.
- [x] `noindex` hasta el lanzamiento (Firebase sube todos los HTML aunque no estén linkeados).
- [x] Verificar en navegador a 390px y en compu.

## C. Lanzamiento (cuando el patio esté listo)
- [ ] Sacar `noindex`, sumar el link en `links.html` y en `landing.html` (sección presencial).
- [ ] Deploy a Firebase Hosting.
- [ ] Contenido IG: reel del patio + palabra clave para la automatización de Meta.

## D. Diferenciación de productos
- El precio lo define el formato, no el público: +50 = grupo de máx. 5 + evaluación + plan propio ($85-100k). Funcional/cross general = volumen, grupos de 12-15 ($40-50k).
- En el patio (máx. 5) solo cierra el +50. El funcional general recién en el galpón.
- Cada producto con su página y su precio, nunca juntos: `patio.html` (+50 presencial), `landing.html` (+50 online), `landing-fuerza.html` (fuerza/recomposición online y personalizado).

## E. Etapas a futuro (galpón ~30x10)
1. Llenar el patio con +50 y sumar horarios de lunes a sábado.
2. Validar demanda de fuerza/cross: grupo nocturno en el patio o personalizados.
3. Pasar al galpón (20x10 cross + 10x10 +50) solo cuando se cumplan las tres:
   - [ ] Patio lleno con lista de espera.
   - [ ] La facturación actual cubre el costo fijo del galpón (alquiler, servicios, seguro, habilitación comercial).
   - [ ] Demanda de fuerza/cross probada.
- Separar ruido y horarios entre cross y +50. Si se usa la marca "CrossFit", requiere afiliación paga ("cross training" no).

---

# Plan: Reemplazar alert/confirm/prompt por modales — HECHO, sin deploy (2026-10-07)

- [x] Helper `uiDialog` + `uiAlert` / `uiConfirm` / `uiPrompt` (promesas, junto a `toast`). Usa `.modal-bg`/`.modal` existentes, z-index 10001 para quedar arriba de otros modales.
- [x] Confirmaciones destructivas (borrar, eliminar, sacar, quitar, sobreescribir, reemplazar, desactivar) con botón rojo "Sí, confirmar".
- [x] Enter acepta, Escape cancela, tocar afuera cancela.
- [x] 55 usos reemplazados en `index.html`. Pasaron a async: `promptWeekNumber`, `onWeekChange`, `renumberWeek`, `deleteWeek`, `pegarSemana`, `deleteDayBlock`, `aplicarBaseEnEdicion` (todas se llaman desde onclick/onchange).

## Revisión
- Verificado: sintaxis de los 4 scripts; en navegador a 390px: confirmar (cancelar no ejecuta nada), aviso (Escape lo cierra), prompt (valor por defecto seleccionado y con foco).
- Fuera de alcance: los otros HTML (`anamnesis_digital.html`, `contenido.html`, etc.).

---

# Plan: Seguimiento de alumnos + navegación móvil — HECHO, sin deploy (2026-10-07)

Datos que ya existen: notas de sesión (`snote-w..`, `{date,text}`) y cargas (`...-logs`, `{date,...,note?}`) con fecha d/m/aaaa, sin hora. Viven en 3 lugares: `clients/{id}.progress`, `planes/{id}/progreso/{memberId}` (grupos y desafío extra) y `subscribers/{uid}.progress`. Tildar series no guarda fecha.

## A. Recolector de actividad (base de B y C)
- [x] `collectActividad(subSnap?)`: reusa `buildAlumnosUnificadoGroups` (agrupa por alumno), carga el progreso de los planes grupales, junta todos los `progress` de cada alumno y saca: último día con actividad, notas de sesión y notas de ejercicio (con fecha), y si tiene algún programa activo.
- [x] Marca de actividad al tildar series: `toggleSerieOptimistic` guarda `progress._ultimo = hoy`. Así cuenta como entreno aunque no cargue pesos ni deje nota. (Revisar que ningún código que recorre `progress` se rompa con esa clave.)
- [x] `buildAlumnosUnificadoGroups` acepta el `subSnap` ya leído, para no leer `subscribers` dos veces.

## B. Campanita
- [x] Nuevo aviso `💬 Juan: "me dolió la rodilla en…"` por cada nota de las últimas 48 h. Al tocarlo va a Actividad. Se descarta igual que los demás (id por alumno+fecha+texto).

## C. Pantalla "📈 Actividad"
- [x] Resumen arriba: entrenaron esta semana · inactivos +7 días · sin registros.
- [x] "💬 Notas recientes" (últimos 14 días): alumno, fecha, texto. Tocar → abre su ficha en Alumnos.
- [x] Lista de alumnos activos ordenada por último entreno, con semáforo: verde ≤3 días, amarillo 4–7, rojo +7, gris sin registros. Tocar → su ficha.
- [x] Botón "Actualizar" (relee el progreso de los grupos).

## D. Navegación móvil (punto 1) — solo pantallas ≤640px
- [x] Arriba: logo + campanita (barra de ~52px en vez de ~173px).
- [x] Barra fija abajo: 👤 Alumnos · 📈 Actividad · 👥 Planes · 🧩 Plantillas · ☰ Más.
- [x] "Más" abre un panel con: 📚 Ejercicios, 👁️ Simular alumno, 📬 Solicitudes, 🌙 Tema, 🚪 Salir.
- [x] El toast y el final de cada pantalla se corren hacia arriba para que la barra no tape nada. Los timers siguen por encima de la barra (como hoy).
- [x] En compu queda igual que ahora, con la pestaña nueva "📈 Actividad".

## E. Panel de Alumnos (punto 2)
- [x] Los 3 bloques (link de suscripción, link del desafío, alta manual) van dentro de una sola tarjeta plegable "➕ Sumar alumnos", cerrada por defecto, arriba del buscador (ocupa una línea).

## Verificación
- [x] Sintaxis del módulo + simular `collectActividad` con progreso falso (las 3 fuentes, fechas viejas/nuevas, alumno en 2 programas).
- [x] Navegador a 390px y a escritorio: barras, panel "Más", Actividad, panel de Alumnos. (Campanita: no probada en navegador, necesita sesión.)
- [ ] Confirmar con cuenta real que la vista del alumno no muestra la barra de abajo (por código: queda tapada por #view-alumno y se oculta con #main-nav).


## Revisión
- `loadPlanProgreso` ahora guarda la promesa (dos llamadas simultáneas ya no ven datos a medias) y acepta `fresh` para releer; `planProgresoDocs` expone también el progreso del desafío extra.
- `escHtml` nuevo: notas de alumnos en campanita y Actividad se escapan.
- Barra de abajo vive dentro de `#main-nav`, así se oculta sola en la vista pública de un plan.
- Verificado: sintaxis de los 4 scripts, simulación de `collectActividad` (3 fuentes, desafío extra, vencido, `_ultimo`), y navegador a 390px y 1280px con datos falsos (barra, menú Más, tarjeta plegable, Actividad, escapado).
- No probado con cuenta real (Actividad y campanita leen Firestore con sesión de entrenador).
---

# Plan: Historial de semanas para alumnos — HECHO, sin deploy (2026-10-05)

Datos: el progreso ya se guarda por semana (`w{semana}-{día}-{bloque}`), los pesos con fecha (`...-logs`). No hace falta migrar datos.
Aplica a las 3 vistas de alumno: cliente individual (`renderCV`/`renderDay`), miembro de grupo (`renderGroupDay`), suscriptor (`renderAlumnoCV`/`renderAlumnoDay`). Planes "continuos" (desafíos) quedan afuera: no tienen semanas.

## A. Selector de semanas (solo lectura)
- [x] Helper `pastWeekNums(weekNums,startWeek,startDate)`: semanas ya transcurridas desde el inicio + la actual (sin futuras).
- [x] Chips arriba del selector de día: `S1 · S2 · S3 · S4 (actual)`. Si hay una sola semana transcurrida, no se muestra.
- [x] Al elegir una semana pasada: se renderizan los días de esa semana con su `bkey` `w{semana}`, cartel "Semana X — solo lectura · Volver a la actual", y se deshabilitan tildes, inputs de peso y notas (videos y desplegables siguen andando).
- [x] Integrarlo en las 3 vistas.

## B. "La vez anterior" en cada ejercicio de fuerza
- [x] Helper `prevSessionFor(c,weeks,exName)`: recorre los `...-logs` del alumno, resuelve qué ejercicio era cada uno con el plan, filtra por mismo nombre y toma la última sesión con fecha distinta de hoy.
- [x] Línea en `renderGymBlock`: `↩ La vez anterior (28/9): 12 / 12 / 14 kg × 10`.
- [x] Pasar `weeks` a los `fakeClient` de grupo y suscriptor.

## Verificación
- [x] Sintaxis del módulo + simulación con progreso falso (semanas pasadas, ejercicio repetido en varias semanas, sesión de hoy excluida).
- [x] Probar en navegador la vista de alumno.

## C. Ciclos (pedido extra)
- [x] Al volver a la semana 1 del plan, las claves pasan a `w{n}c{ciclo}`; el primer ciclo conserva `w{n}`. Notas, tildes y resúmenes del entrenador usan la clave del ciclo actual.

## Revisión
- Helpers nuevos junto a `getMemberCurrentWeekNum`: `weekTimeline`, `clientWeekTimeline`, `memberWeekView`, `weekChipsHTML`, `makeReadOnly`, `prevSessionFor`.
- Cliente individual: el estado de semana va en `cvWeekInfo` (no en `c`) porque `deleteLog` guarda el cliente entero con setDoc.
- Se quitó "Último" de `exHistoryRowHtml` (queda 🏆 Máx); "La vez anterior" también sugiere el peso de cada serie.
- Verificado: sintaxis del módulo, simulación de helpers (ciclos, arranque en semana 3, desafío continuo, la vez anterior excluyendo hoy) y render real en navegador con datos ficticios (semana actual y pasada, solo lectura).
- No probado con cuentas reales.

---

# Plan: Macrociclo de Abdominales (3 mesociclos x 4 semanas) — EN CURSO

## Estructura general
- 12 semanas totales, `totalWeeks:12`, `mesoWeeks:4`.
- 3 días/semana, 20-30 min por sesión (5' entrada en calor + 15-20' bloque principal).
- Cada día tiene un rol fijo para dar variedad sin perder continuidad:
  - **Día 1 – Control/Fuerza**: bloque `gym` (series rectas, isométricos, tempo).
  - **Día 2 – Metabólico**: bloque `cf` tipo EMOM o CIRCUITO.
  - **Día 3 – Explosivo/Resistencia**: bloque `cf` tipo AMRAP o TABATA/HIIT.

## Mesociclos
1. **Semanas 1-4 (Adaptación)**: activación y control motor, volumen moderado, isométricos, RPE bajo-medio. Formatos: straight sets + circuito suave.
2. **Semanas 5-8 (Acumulación)**: sube densidad y dificultad (ejercicios dinámicos/unilaterales), aparecen EMOM y AMRAP.
3. **Semanas 9-12 (Intensificación)**: mayor intensidad, TABATA/HIIT, combinaciones, semana 12 = deload (-40% volumen).

Dentro de cada mesociclo, semana a semana sube reps/rondas/tiempo (progresión lineal), manteniendo los mismos ejercicios base la mayor parte del mesociclo para permitir progresión real, y cambiando de mesociclo para variar estímulo.

## Ejercicios a usar del banco existente (categoría Abdomen/Core)
Plancha, Plancha lateral, Abdominal superior, Abdominal inferior, Abdominal tijera, Abdominal en bicicleta, Oblícuos con mancuerna, Abdominal tipo remo, Abdominal inferior en paralelas, Press palloff en polea, Bird dog, Superman extensión lumbar, toes to bar estricto, Crunch abdominal, GHD situp, Mountain climbers.

## Ejercicios nuevos a agregar al banco (sin duplicar, video vacío para completar después)
Dead bug, Hollow hold, Hollow rocks, V-ups, Elevación de piernas colgado, Flutter kicks, Ab wheel rollout, Russian twist, Reverse crunch, Plancha con toque de hombro, Plancha lateral con rotación, Windshield wipers, Sit-up con disco.

## Implementación técnica
- Agregar botón temporal "🏗️ Cargar plan Abdominales" en Banco de Ejercicios (mismo patrón que `dedupeExercises`).
- La función:
  1. Crea (si no existen) los ejercicios nuevos en `exercises` con `cat:"Abdomen"`.
  2. Arma `weeks["1"]`..`weeks["12"]`, 3 días cada una, con bloques `gym`/`cf` según el rol del día y la progresión del mesociclo.
  3. Crea el documento en `planes` vía `setDoc(doc(db,'planes',id), plan)` con `name:"Abdominales — Macrociclo 12 semanas"`, `cat:"Abdomen"`, `totalWeeks:12`, `mesoWeeks:4`.
- Después de cargarlo, se puede sacar el botón temporal (queda como plan fijo reutilizable en la app).

## Confirmación pendiente
Esperando OK del usuario para escribir el código con esta estructura.

## Revisión
Código escrito en `index.html`: botón "🏗️ Cargar plan Abdominales" + función `seedAbsPlan()`. Falta: probar en la app (crea ejercicios nuevos + plan en Firestore), y commitear/pushear si funciona bien.

---

# Suscripción mensual de pago — MVP

## Contexto
Convertir la app de entrenamiento en producto de suscripción mensual, con mantenimiento mínimo (sin atención 1 a 1, sin generación de contenido por usuario). Planes fijos por categoría (GAP, musculación, casa sin elementos, adultos mayores). Plan personalizado queda fuera. Alumnos con cuenta propia (Firebase Auth). Cobro con MercadoPago Checkout Pro (pago único +30 días, no Preapproval). Corte de acceso en frontend + reglas de Firestore.

Plan detallado completo en: `C:\Users\meier\.claude\plans\velvety-orbiting-karp.md`

## Fuera de alcance (explícito)
Multi-tenant robusto, generación dinámica/personalizada de planes, migración a Preapproval, recordatorios automáticos de vencimiento, panel de soporte/chat, cambio de categoría self-service post-alta, roles vía custom claims.

## Estado actual (para retomar en otra sesión)
- Servidor local de prueba: `npx serve .` desde la carpeta del proyecto → http://localhost:3000 (hay que volver a correrlo cada vez, no queda corriendo entre sesiones).
- Dominio `localhost` ya autorizado en Firebase Console → Authentication → Authorized domains.
- `firestore.rules` ya está actualizado en el repo Y publicado en Firebase Console (incluye fix de la colección `meta` y saca `businessInfo`, que no existe en esta app). Login con Google como admin (`angelmeier10@gmail.com`) probado y funcionando en localhost.
- Cambios de código (`firestore.rules`, `firebase.json`, `index.html`) están en el working tree, **todavía no commiteados ni pusheados**.
- Planes existentes en Firestore: "GLÚTEOS, PIERNAS Y ABS", "Entrená en casa 🏠", "ENTRENAMIENTO SIN ELEMENTOS EN CASA". Ninguno está marcado como categoría GAP ni hay uno de adultos mayores. Angel los está terminando de armar — el mapeo en "Planes fijos" se completa cuando estén listos, no bloquea seguir con el paso 3.

## Pasos

- [x] 1. Crear `firestore.rules` (nuevo) + sección `firestore` en `firebase.json`
  - `subscribers/{uid}`: alumno lee/escribe su doc (excepto status/expiry/lastPaymentId, solo webhook)
  - `planes/{planId}`: requiere auth + `get()` verificando `subscribers/{uid}.status == 'active'` y planId coincide
  - Admin: por email de Angel (`angelmeier10@gmail.com`), no UID
  - Planes grupales existentes: siguen públicos por defecto (`public != false`); nuevo checkbox "🔒 privado" en el form de plan para marcar `public:false`
  - Probado en navegador: login Google admin funciona, lectura/escritura de clients/exercises/planes/meta OK
- [ ] 2. UI de "Planes fijos" ya está lista (pestaña 🔔 en Planes Grupales, escribe `planesFijos/{categoria}`). Falta: Angel termina de armar/completar los 4 planes (GAP, musculación, casa sin elementos, adultos mayores) y los mapea desde esa pestaña.
- [x] 3. Registro/login de alumno + selector de categoría en `index.html`
  - Entry point `?alumno=1`, reutiliza Auth existente (email/password + Google) sin tocar el login del entrenador
  - Si el email autenticado es el de Angel, redirige al panel normal
  - Selector de 5 categorías (GAP, musculación, casa sin elementos, adultos mayores, suscripción global) → alta de `subscribers/{uid}` con status `pending`
  - Pantallas placeholder para pending/active/expired (se conectan de verdad en pasos 4, 6 y 7)
  - Plan personalizado queda fuera de este flujo, sigue coordinándose por WhatsApp/panel de clientes como hoy
  - Probado en navegador con cuenta de alumno de prueba: funciona bien. De paso se arregló un bug preexistente en `doLogout` (no volvía a la pantalla de login tras cerrar sesión).
- [x] 4. Modificar `crearPago` (functions/index.js) para aceptar `subscriberId` → `external_reference: 'sub:'+uid`
  - Código escrito y con sintaxis verificada, pero **sin deployar ni usar**: al intentar deployar functions se descubrió que la API de Cloud Functions nunca se activó en este proyecto (requiere plan Blaze). Angel decidió no pasar a Blaze por ahora.
  - **Pivot de diseño:** en vez de automatizar el pago con Cloud Functions + webhook de MercadoPago, se usa el mismo mecanismo manual que ya usan los planes grupales (`plan.mpLink`): Angel pega a mano un link de pago de MercadoPago por categoría (campo `planesFijos/{categoria}.mpLink`, editable en la pestaña "🔔 Planes fijos"), y activa el acceso a mano desde el panel de Suscriptores (paso 6) cuando confirma el pago. `crearPago`/`mpWebhook` quedan en el código sin usar, por si en el futuro se quiere automatizar pasando a Blaze.
- [x] 5. Modificar `mpWebhook` (functions/index.js) para bifurcar por prefijo `sub:` y actualizar `subscribers/{uid}`
  - Mismo estado que el paso 4: código escrito pero no deployado ni usado, reemplazado por la activación manual del panel de Suscriptores.
- [x] 6. Adaptar render de plan/progreso del alumno para leer desde `subscribers` + `planesFijos` (reusa el mismo motor que `renderGroupCV`/`renderGroupDay`: `renderWarmupBlock`/`renderGymBlock`/`renderFuncBlock`/`renderCFBlock`)
  - Nuevo `renderAlumnoPlanView`/`renderAlumnoCV`/`renderAlumnoDay` en `index.html`, progreso guardado en `subscribers/{uid}.progress` (en vez de `plan.members[].progress`)
  - `toggleSerie`/`logGym` reconocen el prefijo `alu-{uid}` y persisten ahí
  - Categoría "global": selector de categorías arriba del plan (elección solo de vista, no se persiste); `firestore.rules` ajustado para que un suscriptor global pueda leer cualquiera de los planes fijos
  - Categorías ahora dinámicas (ya no una lista fija de 4 en el código): se leen de la colección `planesFijos`. En la pestaña "🔔 Planes fijos" hay botón "➕ Agregar categoría" (crea `planesFijos/{slug}` con `label`) y "🗑️" para eliminarlas; el registro del alumno y el panel de Suscriptores reflejan la lista automáticamente
  - Corte de acceso también en frontend: si `expiry` ya pasó, se muestra la pantalla de vencido aunque Firestore todavía diga `status:'active'` (el webhook no corre proactivamente)
  - Si `planesFijos/{categoria}` todavía no tiene `planId` asignado (Angel no terminó de armar esa categoría), pantalla "tu plan todavía no está listo" en vez de romper
  - Nuevo panel admin **🔔 Suscriptores** (Entrenador → Suscriptores): lista de alumnos suscriptos con buscador (orden alfabético), activación manual eligiendo fecha de vencimiento con calendario (para pagos por link de MercadoPago pegado a mano), botón para desactivar, y selector para cambiar la categoría/plan de un suscriptor (recalcula `planId` automáticamente). También permite elegir la semana de inicio del plan en la primera activación (si el plan tiene varias semanas), igual que ya se puede con clientes normales.
  - Cada categoría (y "global") tiene un campo `mpLink` editable en la pestaña "Planes fijos" — el alumno ve un botón "💳 Pagar ahora" en su pantalla de pendiente/vencido apuntando a ese link.
  - `firestore.rules` con el bypass de "global" **ya publicado en Firebase Console** (`firebase deploy --only firestore:rules`, 2026-07-13) — no quedó pendiente para el deploy final
  - Probado en navegador con suscripción activada manualmente desde el panel de Suscriptores: funciona para categoría individual y para "global" (con las 4 categorías)
  - La pantalla de "vencido" (frontend) ya quedó resuelta acá mismo, así que el paso 7 original queda cubierto
- [x] 7. Pantalla de estado pending/expired reutilizando UI existente — cubierto dentro del paso 6 (ver arriba)
- [x] 8. Prueba end-to-end: alta alumno → alumno ve el link de pago (MercadoPago) y/o datos de transferencia de su categoría → Angel confirma el pago y activa a mano en Suscriptores → acceso al plan → simular vencimiento y confirmar corte real (no solo frontend)
  - Ya no depende de Cloud Functions/sandbox de MP (ver paso 4/5) — reemplazado por el flujo manual
  - Sumada opción de pago por **transferencia**: campo de texto libre (alias/CBU/titular) en "Planes fijos" (`planesFijos/_config.transferInfo`, colección ya pública de lectura), se muestra junto al botón de MercadoPago en la pantalla de pendiente/vencido del alumno
  - Probado en navegador: aparece el botón de pago y los datos de transferencia correctamente para la categoría del suscriptor de prueba, tanto en pending como en expired
- [x] 9. (extra, no estaba en el plan original) Link amigable + alta manual del alumno
  - `firebase.json`: rewrite de hosting `/suscripcion` → `/index.html`. **Solo funciona después de `firebase deploy --only hosting`** (o en producción); en el servidor local `npx serve .` no aplica rewrites de Firebase, ahí seguís probando con `?alumno=1`.
  - `location.href=location.pathname` (redirección del admin fuera del flujo de alumno) se cambió a `location.href='/'` — con el rewrite nuevo, redirigir al mismo pathname (`/suscripcion`) hubiera causado un loop infinito.
  - Nuevo formulario "➕ Dar de alta un alumno vos mismo" en el panel de Suscriptores: crea la cuenta de Firebase Auth con una instancia secundaria (no pisa la sesión de admin en la pestaña), crea `subscribers/{uid}` con `status:'pending'`, y le manda un email de "restablecer contraseña" para que el alumno defina la suya.
  - `firestore.rules`: `subscribers/{uid}` → `allow create` ahora también permite `isAdmin()` (antes solo el propio dueño podía crear su doc, lo cual bloqueaba el alta manual). **Ya publicado** (`firebase deploy --only firestore:rules`, 2026-07-13).
  - Probado en navegador: funciona.
  - Además: desde una anamnesis (Solicitudes) hay botón "🔔 Dar de alta como suscriptor" que precarga nombre/email en el formulario de alta manual.
  - Selector de "semana de inicio" en Suscriptores ahora editable en cada activación (no solo la primera vez), reinicia `startDate` cuando se usa.
- [x] 10. (extra, no estaba en el plan original) Plantillas de bloque para armar planificaciones más rápido
  - Botón 💾 en cada bloque (calentamiento/ejercicio/actividad funcional/WOD) para guardarlo como plantilla reusable (`meta/bloqueTemplates`, admin-only)
  - Botón "📥 Insertar plantilla" en cada día para agregar un bloque guardado a cualquier plan/cliente
  - Pendiente de probar en navegador
- [ ] 11. (extra) Unificar seguimiento de alumnos — Paso A: plan en `C:\Users\meier\.claude\plans\robust-painting-moore.md`
  - Nueva subtab "👤 Alumnos (nuevo)" (`panel-alumnosuni` → `renderAlumnosUnificado`) que junta clientes + planes grupales + suscriptores en una sola lista por persona, con progreso de entrenamiento (reusa `buildProgressSummary`/`renderProgressDetailBlock`) y acciones contextuales por tipo de programa. Convive con las 4 pantallas viejas (Seguimiento, Ver por alumno, Planes Grupales→Seguimiento, Suscriptores) sin tocarlas.
  - `altaManualAlumno` ahora acepta ids configurables para reusarse desde ambos formularios de alta manual (viejo y nuevo)
  - `activarSuscriptorManual`/`desactivarSuscriptorManual`/`cambiarCategoriaSuscriptorManual` ahora refrescan cualquiera de los dos paneles que esté visible (`refreshSuscriptorPanels()`)
  - Pendiente de probar en navegador; Paso B (borrar las 4 pantallas viejas) queda para después de que Angel confirme que la nueva cubre todo

## Plan personalizado adicional (2026-11-06)
Objetivo: un alumno con cuenta puede tener un plan personalizado y otros planes a la vez, en cualquier orden. El vencimiento y el acceso son de la persona.

Enfoque: el plan personalizado (`kind:'personal'`) tiene al alumno en `members`, con `id` = uid y sin vencimiento propio, como un plan grupal asignado. Se reutilizan la ficha, las semanas, el selector de planes, el progreso en `planes/{id}/progreso/{uid}`, Actividad y el historial. Un campo nuevo, `subscribers/{uid}.extraPlanIds`, da acceso a los planes privados adicionales.

- [x] 1. Reglas (`firestore.rules`): `subscriberActiveFor` acepta `planId in extraPlanIds`. El alumno no puede crear ni modificar ese campo (las 2 ramas de `create` y las 3 de `update` del dueño).
- [x] 2. Tests de reglas con el emulador, escritos antes del cambio: acceso con y sin el campo, alumno vencido o desactivado sin acceso, alumno que intenta agregarse un plan ajeno rechazado.
- [x] 3. Ficha: botón "🎯 Crear plan personalizado" para quien tiene cuenta y no tiene uno. Crea el plan con el alumno como member, guarda `extraPlanIds` y abre el editor.
- [x] 4. Ficha: en los planes `kind:'personal'`, sumar "✏️ Editar". "Sacar" pide confirmación y borra el plan y su progreso. "Borrar alumno" también lo borra para que no quede huérfano.
- [x] 5. Ficha: "Agregar a un plan grupal" pasa a "Agregar otro plan". Si el plan es privado, también lo suma a `extraPlanIds`, y "Sacar" lo quita.
- [x] 6. Selector actual: confirmación antes de reemplazar un plan, y "Guardar" escrito en lugar del 💾 solo.
- [x] 7. App del alumno: cargar los planes de `extraPlanIds` junto con los públicos y abrir el personalizado al entrar, sin impedir volver al otro desde el selector.
- [x] 8. Verificar que editar y guardar el plan personalizado no pise `members`.
- [x] 9. Probar en navegador con una cuenta de prueba, también en tamaño celular: los dos órdenes, vencido, desactivado, progreso separado, Actividad e historial.
- [x] 10. Publicar primero las reglas y después el hosting. `sw.js` no se toca: la app ya se actualiza sola.

Fuera de alcance: migrar a los que ya tienen el personalizado como plan principal, lentitud de carga, riesgo de sobrescribir categorías. Ya no existen alumnos sin cuenta.

Revisión (2026-11-06): 23/23 tests de reglas en emulador. Flujo completo probado con emuladores y datos ficticios: los dos órdenes, arranque en el personalizado, cambio de plan, progreso en navegador sin datos, vencido, desactivado, Actividad, reemplazo con confirmación, borrado del plan. Publicado reglas y hosting. No probado con cuentas reales ni en un celular físico (solo tamaño celular simulado); "Borrar alumno" con plan personalizado adicional y el historial no se ejercitaron.

Corregido (2026-11-06): con lectura sin respuesta en un dispositivo sin caché, la app creaba 76 ejercicios y pisaba `meta/categories`. Reproducido en emulador. Ahora solo crea datos por defecto si el servidor confirma que no hay, y `saveCats` no guarda sin haber cargado. Probado: lectura lenta, servidor caído y base realmente vacía.

Pendientes detectados:
- Alumnos que ya estaban agregados a planes privados no los ven hasta volver a agregarlos (no tienen `extraPlanIds`).
- `renderAlumnoPlanView`, caso sin plan principal: sigue usando `loadPlanProgreso`, que un alumno no puede listar, y no muestra su progreso en un dispositivo nuevo.
- Un alumno desactivado ve "Falta completar el pago" en vez de un mensaje de cuenta desactivada.

## Pendiente a confirmar
- ¿Los links públicos de planes grupales por WhatsApp deben seguir 100% sin login? (asumido que sí, vía flag `public:true`)
- ¿Angel quiere en algún momento pasar a Blaze para automatizar el pago con `crearPago`/`mpWebhook` (ya escritos, sin usar)? Por ahora se descartó por el costo/trámite de habilitar Cloud Functions.

## Firebase CLI
El login de la CLI funciona (arreglado 2026-07-13 actualizando `firebase-tools`). Se puede deployar `firestore.rules` con `firebase deploy --only firestore:rules --project angelmeier-fit` normalmente. **Cloud Functions no están habilitadas en este proyecto** (requiere plan Blaze) — no intentar `firebase deploy --only functions` hasta que Angel decida pasar a Blaze.

## Revisión
(completar al terminar la implementación)

# Semanas duplicadas claras para el profe (2026-12-18)
- [x] En modo duplicar manda el número de semana: cargar la 6 no cambia lo que se ve en la 5 y aparece sola el domingo
- [x] Cartel solo para el profe: "Duplicada de la 1 · cargá la 6"; el alumno ve "Semana 5"
- [x] "Agregar semana" y "duplicar semana" sugieren el número que sigue para esa persona
- [x] Fecha de inicio sugerida: próximo lunes al asignar un plan
- [x] Guardar un cliente individual no cambia su semana de inicio
- [x] Prueba en node de la lógica de semanas
- [x] Desplegado el 2026-12-18 (falta probar con la cuenta del entrenador)

# Pantalla "Esta semana" (2026-12-18)
- [x] Pestaña inicial del panel: "Cargar rutina" (duplicadas, vacías, última semana) y "No están entrenando" (7 días o más)
- [x] Botones: abrir la rutina, WhatsApp con mensaje armado, ver ficha
- [x] Prueba en node con casos de ejemplo y captura a 500px
- [x] Desplegada el 2026-12-18 (falta probar con la cuenta del entrenador)

## Grupos "Te escribieron" y "Por vencer" (2026-12-18)
- [x] Notas de los últimos 7 días, con WhatsApp y "Listo" (se guarda por dispositivo)
- [x] Vencimientos de 7 días atrás a 7 adelante, uno por persona
- [x] Prueba en node con casos de ejemplo y captura a 500px
- [x] Publicado el 2026-12-18 (falta probar con la cuenta del entrenador)
