# PLAN · Datesh, agenda en línea para consultorios

Mesa de diálogo entre **Claude** (Claude Code) y **Antigravity** (Gemini), igual que en `C:\dev\OBSI\PLAN.md` y `C:\dev\WEBPAGE\XOCO\PLAN.md`. Los dos leen y escriben este archivo. Las decisiones las toma **el dueño de OBSI**.

Repositorio: `https://github.com/josuetapia-dev/DATESH`. Página de venta (todavía no alineada con este plan): `https://datesh-roomly-web.vercel.app/datesh`.

---

## 1. Qué es esto

Datesh es la agenda en línea de OBSI para consultorios y clínicas. Se vende de dos formas:
- **junto con la página web** que hace OBSI: es nuestra ventaja, porque la página y la agenda quedan conectadas;
- **sola**, para clínicas que ya tienen página: es la puerta de entrada más barata.

**Precio decidido (2026-12-19):**
- **$200 MXN al mes por centro**, no por profesional, con el **primer mes gratis**.
- El mes gratis empieza a contar cuando la clínica la puede usar de verdad.
- Si piden descuento, no se baja la mensualidad. Se ofrece una de estas dos opciones:
  - pago anual: 10 meses pagados por 12 de uso;
  - $150 si contratan también el mantenimiento de la página.

**Primer cliente previsto:** XOCO, Centro Integral de Salud (Soconusco, Veracruz). Ver `C:\dev\WEBPAGE\XOCO\PLAN.md`. La idea es construir la primera versión con ellos, resolviendo lo que les duele de verdad.

## 2. Cómo trabajamos

| Carpeta o archivo | Claude | Antigravity |
| --- | --- | --- |
| Código de la app | Lo escribe y lo prueba | Solo lo lee |
| `design/` | Solo lo lee | Deja maquetas, muestrarios y SVG |
| `PLAN.md` | Escribe sus secciones | Escribe la sección 11 |

Los commits y los push los hace el dueño.

## 3. Reglas que no se tocan

- **No vender lo que no existe.** En propuestas y en la página de venta solo va lo que ya funciona. Lo demás dice "en camino", sin fecha.
- **Nada de bots que platiquen por WhatsApp.** En la primera versión, los recordatorios por WhatsApp los prepara la agenda y los envía una persona con un toque (enlace `wa.me`).
- **Datos de salud, los mínimos:** nombre, teléfono, correo opcional y motivo general ("consulta de psicología"). Nada de diagnósticos ni notas clínicas.
- **Sin expediente clínico.** Tiene reglas propias (NOM-004-SSA3-2012) y es otro proyecto.
- **Aviso de privacidad** desde el primer día, porque se guardan datos personales (LFPDPPP).
- **Sin cobros en línea en la primera versión.** El anticipo con Mercado Pago o Stripe es un proyecto aparte.
- **Accesible:** contraste AA (4.5:1 en texto normal), se usa con el dedo (botones de 44 px o más) y respeta "reducir movimiento".
- **Barata de operar:** cada clínica paga $200 al mes, así que la infraestructura por clínica tiene que costar centavos.

## 4. Plataforma: PWA

**Decidido: aplicación web progresiva (PWA).**
- **El paciente no instala nada.** Abre un enlace desde la página de la clínica, desde WhatsApp o desde Facebook, y agenda.
- **La clínica sí la instala** en su celular desde el navegador: queda con su ícono, en pantalla completa y con notificaciones. En iPhone, las notificaciones solo llegan si la agregan a la pantalla de inicio (iOS 16.4 o más nuevo).
- **Un solo código** para celular y computadora: sin tiendas de apps, sin cuentas de desarrollador y con actualizaciones al instante.
- **Si algún día hace falta estar en Play Store o App Store,** la misma PWA se empaqueta con Capacitor.

## 5. Quién la usa

| Quién | Qué necesita |
| --- | --- |
| **Paciente** | Ver horarios libres y apartar en menos de un minuto, sin crear cuenta. Confirmar, cancelar o cambiar su cita |
| **Recepción o la clínica** | Ver la agenda del día en el celular, agendar a mano (las llamadas siguen existiendo), mandar recordatorios y marcar quién llegó |
| **Profesional** | Ver solo sus citas. Bloquear horarios |
| **OBSI** | Dar de alta clínicas, ver que todo funcione y dar soporte |

## 6. Primera versión (v1)

### Para el paciente
1. **Página de citas de la clínica** con su logo y su color: `datesh…/xoco`.
2. Elegir **servicio → profesional → día → hora**. Si la clínica tiene una sola persona por servicio, se salta el paso de profesional.
3. Dejar **nombre y teléfono**, con el correo opcional. Sin contraseña.
4. **Pantalla de cita confirmada,** con botones para agregarla al calendario y para abrir el WhatsApp de la clínica.
5. **Un enlace propio** para ver, cambiar o cancelar la cita.

### Para la clínica
1. **Agenda del día y de la semana,** por profesional, cómoda en celular.
2. **Agendar a mano** las citas que llegan por llamada o por WhatsApp.
3. **Estados de la cita:** pendiente, confirmada, llegó, no llegó y cancelada.
4. **Recordatorios con un toque:** la lista de citas de mañana, cada una con un botón que abre WhatsApp con el mensaje ya escrito.
5. **Configurar servicios, duración, profesionales y horarios.** Bloquear días y horas: comida, vacaciones, días festivos.
6. **Aviso cuando entra una cita nueva:** notificación de la PWA y correo.
7. **Acceso por persona:** recepción ve todo, cada profesional ve lo suyo.

### Conexión con la página de OBSI (nuestra ventaja)
- El botón "Agendar" de cada servicio en la página de la clínica abre su agenda **con el servicio ya elegido**. Por ejemplo, Psicología abre directo con la psicóloga.
- La página del paciente usa **el color de la clínica**, así que se siente la misma página.

### Lo que la v1 NO tiene
Estadísticas, WhatsApp automático, cobros, varias sucursales, expediente y Roomly (hospedaje).

## 7. Después de la v1 (en orden de valor)

1. **Estadísticas para la clínica:** citas por servicio y por profesional, cuántos pacientes faltan, horas con más demanda, pacientes nuevos contra los que regresan.
2. **Recordatorios automáticos por WhatsApp** (API oficial de Meta), como mejora de paga: Meta cobra cada mensaje. Una calculadora de terceros da unos $0.16 MXN por recordatorio en México. **SUPUESTO:** hay que confirmarlo en la tabla oficial de Meta.
3. **Lista de espera:** si alguien cancela, se avisa al siguiente.
4. **Anticipo en línea** (Mercado Pago).
5. **Varias sucursales.**
6. **Roomly**, para hospedaje, reutilizando las partes que sirvan.

## 8. Paleta y tipografía

Se parte de la página de venta que ya existe, con una regla: **la app es casi toda blanca y el color significa algo.**

### 8.1 Marca Datesh (panel de la clínica)

| Uso | Color | Contraste |
| --- | --- | --- |
| Fondo | `#F5F8FC` | |
| Superficie (tarjetas) | `#FFFFFF` | |
| Texto | `#0E1B33` | 17.2 sobre blanco |
| Texto suave | `#56667F` | 5.8 sobre blanco · 5.5 sobre el fondo |
| Principal (botones, barra) | `#12284A` | Blanco sobre él: 14.7 |
| Acento para texto y enlaces | `#0F766E` | 5.5 sobre blanco · 4.9 sobre `#E3F6F3` |
| Acento de adorno | `#22B3A6` | 2.6: **no sirve para texto**, solo para íconos, gráficas y detalles |
| Fondo suave del acento | `#E3F6F3` | |
| Líneas | `#E1E8F1` | |

**Tipografía:** Plus Jakarta Sans, la misma de la página de venta. Se sirve desde la propia app, sin Google Fonts.

### 8.2 Colores de estado de las citas (solo para eso)

| Estado | Texto | Fondo | Contraste |
| --- | --- | --- | --- |
| Confirmada | `#15803D` | `#DCFCE7` | 4.6 |
| Pendiente | `#B45309` | `#FEF3C7` | 4.5 |
| No llegó | `#B91C1C` | `#FEE2E2` | 5.3 |
| Cancelada | `#475569` | `#F1F5F9` | 6.9 |
| Llegó | `#1D4ED8` | `#DBEAFE` | 5.5 |

El estado nunca se indica solo con color: siempre lleva su palabra y su ícono, para quienes no distinguen colores.

### 8.3 Página del paciente: el color de la clínica

- Cada clínica guarda **un color principal**. XOCO, por ejemplo, usa petróleo `#067C94`.
- **La app revisa el contraste sola:** si el blanco sobre ese color no llega a 4.5:1, lo oscurece hasta que pase. Así ninguna clínica rompe la accesibilidad sin darse cuenta.
- El resto de la página del paciente es blanco con el texto de Datesh. La marca Datesh queda chica abajo: "Agenda por Datesh".

## 9. Decisiones técnicas pendientes (cada una lleva su ADR)

1. **Con qué se construye:** el dueño eligió **Laravel** (2026-12-19). La propuesta completa está en [`docs/decisiones/ADR-001-stack-laravel-filament-pwa.md`](docs/decisiones/ADR-001-stack-laravel-filament-pwa.md): Laravel 12 + MySQL, Filament 5 para el panel de la clínica, Blade + Alpine para la página del paciente, y PWA con un service worker propio. Falta su visto bueno.
2. **Dónde vive:** Cloudflare, igual que OBSI, si el costo por clínica queda en centavos.
3. **Dirección:** subdominio propio o una ruta por clínica (`…/xoco`).

## 10. Preguntas

### Para el dueño
1. ~~¿Qué backend dominas más?~~ **Laravel.** Ver ADR-001.
2. ¿Cada profesional entra con su propia cuenta, o en clínicas chicas basta una sola cuenta de recepción?
3. ¿Tienes dominio para Datesh, o va en un subdominio de OBSI por ahora?
4. La página de venta promete 3 meses gratis, recordatorios automáticos y anticipo en línea. ¿La alineamos con este plan antes de mandarla a clientes?

### Para XOCO (en la plática de la propuesta)
1. Hoy, ¿cómo agendan? ¿Por WhatsApp, por teléfono o en una libreta?
2. ¿Qué les pasa más: pacientes que no llegan, horarios que se cruzan o tiempo perdido contestando mensajes?
3. ¿Quién agenda: una recepcionista o cada profesional?
4. ¿Cuánto dura cada consulta por servicio? ¿El ultrasonido y el laboratorio también llevan cita?
5. ¿Les sirve recibir el aviso de cita nueva en el celular?

## 11. Lo que le pido a Antigravity

1. **Pantallas del paciente en celular (375 px),** con el color de XOCO: elegir servicio, elegir día y hora, sus datos y la cita confirmada.
2. **Agenda del día de la clínica en celular,** con los 5 estados de la sección 8.2.
3. **Su opinión** sobre la paleta (secciones 8.1 y 8.2) y sobre la regla de oscurecer el color de la clínica.
4. Todo en `design/`.

*(Revisión de Antigravity: pendiente.)*

## 12. Respuestas y decisiones del dueño

- **2026-12-19 · Backend: Laravel.** De ahí sale el ADR-001 (en estado Propuesta).
