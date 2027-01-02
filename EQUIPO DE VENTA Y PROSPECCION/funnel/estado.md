# Estado Continuo del Funnel — memoria entre corridas

> El `funnel-coo` lee este archivo al inicio de cada ciclo y lo actualiza al final.

## Oferta (lo que va en los emails)
OPTIMIZAR diseña e implementa **sistemas a medida de automatización e IA** que eliminan el trabajo
manual repetitivo en empresas de servicios.
- Software a medida (ej. sistema contable Larrañaga: liquidación de IVA, conciliación bancaria,
  cuentas corrientes, reportes automáticos).
- Agentes de IA (setters, atención, calificación de leads).
- Automatizaciones de procesos (flujos n8n, parsers, integraciones).
- **Prueba social / ángulo:** caso Larrañaga y Asociados — sistema contable real en producción.
- **Mensaje núcleo:** "te hacemos ganar más, ahorrar tiempo y optimizar los procesos que hoy te comen el día".

## El equipo es GENÉRICO — busca el rubro que se le pida
Este equipo prospecta **cualquier tipo de cliente**, no solo contadores. El rubro lo define:
1. una búsqueda encolada desde el formulario "Buscar leads" (`/api/crm/lead-jobs/pending`), o
2. un pedido por el chat ("buscá 5 gimnasios de Rosario"), o
3. si no hay ningún pedido, el **ICP por defecto / ancla** de abajo.
Los pedidos explícitos del humano SIEMPRE mandan sobre el ICP por defecto.

## ICP por defecto / ancla (se usa SOLO si nadie pidió otra cosa)
- Rubro por defecto: estudios contables/impositivos (nicho ancla, mejor prueba social Larrañaga),
  estudios jurídicos, consultoras y PyMEs de servicios con procesos administrativos pesados.
- Tamaño de empresa: PyME ~5–50 empleados, ya facturando bien, con volumen de procesos manuales
  (ej. estudios con 100+ clientes).
- Cargo objetivo: socio / dueño / director / socio administrador (en estudios, el socio a cargo de la operación).
- Geografía: Argentina (escalable a LATAM).
- Idioma: español.
- Cupo diario de envíos: 20–30/día objetivo. WARM-UP: arrancar 10–15/día la semana 1 y escalar gradual.

## ⛔ EXCLUSIÓN DURA (contractual — NO negociable, SOLO contables)
> Aplica únicamente cuando el rubro buscado es estudios contables/impositivos. Otros rubros en La Pampa están permitidos.
- **NO prospectar estudios contables dentro de la Provincia de La Pampa.**
  Exclusividad territorial con Larrañaga y Asociados (cláusula de no competencia).
  El resto del país está libre. Esto es un guardarraíl, no una preferencia: si un lead es un
  estudio contable/impositivo radicado en La Pampa, se DESCARTA sí o sí.

## Personalización mínima recomendada
Nombre, empresa, rubro y un gancho de dolor por rubro.

## Decisiones tomadas
- [2026-06-10] Equipo de agentes creado (Fase 1). Proyecto movido a carpeta propia.
- [2026-06-10] Fase 2 (backend) subida a la rama git `equipo-ventas`.
- [2026-06-11] ICP + oferta definidos (Bloque A). Exclusión La Pampa cargada como guardarraíl.
- [2026-06-11] Primera corrida de búsqueda en MODO BORRADOR. Segmento: estudios contables CABA/GBA/Córdoba/Rosario. 5 leads encontrados, 1 descartado por precaución La Pampa.
- [2026-06-12] Plataforma deployada en producción. Chat en vivo del orquestador funcionando sobre el plan (el backend dispara la routine `chat-responder` al recibir un mensaje). Envío real todavía apagado.
- [2026-06-13] Corrida borrador expandida a Mendoza + Tucumán (NOA). 2 emails personales verificados (Torre-Pulisich, Farina). Descubierto: Xubio lista implementadores en Mendoza con contactos directos — fuente valiosa para próximas corridas.

## Decisiones tomadas (continuación)
- [2026-12-29] Corrida 199: agrimensura + estudios de arquitectura. Lote 5/5, 2/5 con email (NQN Survey, QMS), 5/5 cargados (200). Higiene y seguridad sin emails verificables. Ver reportes/2026-12-29.md.
- [2026-12-28] Corrida 198: administradoras de consorcios + consultoras PyME. Lote parcial 4/5, 1/4 con email (GMC Neuquén), 4/4 cargados (200). GC Consultora descartada por duplicado. Emails de fichas Perfil ofuscados; entorno bloquea dominios. Ver reportes/2026-12-28.md.
- [2026-12-27] Corrida 197: cambio a PyMEs de servicios técnicos (ingeniería/RRHH). Lote parcial 4/5, 4/4 con email, 4/4 cargados (200). Método: WebSearch de notas (Infonegocios) + WebFetch de web propia. Entorno bloquea varios dominios.
- [2026-12-26] Corrida 196: jurídicos Resistencia/Neuquén/Tucumán/Mendoza. Lote parcial 1/5 (Pirota & Asoc., res01-001), cargado (200). GRB Legal duplicado descartado. Directorios provinciales agotados: cambiar de rubro/fuente. Ver reportes/2026-12-26.md.
- [2026-12-25] Corrida 195: jurídicos Santa Fe Capital/Mar del Plata/Paraná. Lote parcial 4/5, 4/4 con email, 4/4 cargados (200). 0 duplicados. Ver reportes/2026-12-25.md.
- [2026-12-24] Corrida 194: jurídicos Salta Capital (sal01). Lote parcial 3/5 (poca web propia con email), 3/3 con email, 3/3 cargados (200). 0 duplicados. Ver reportes/2026-12-24.md.
- [2026-12-22] Corrida 192: jurídicos Rosario/Córdoba (ros01/cba01), 4/5 con email, 5/5 cargados (200). Ver reportes/2026-12-22.md.
- [2026-12-21] Corrida 191: **Estudios jurídicos CABA (caba01)** vía directorio abogados.com.ar (emails Cloudflare decodificados). 5/5 con email, 5/5 cargados (200). 0 duplicados. La Plata/Mar del Plata sin emails verificables. Ver reportes/2026-12-21.md.
- [2026-12-20] Corrida 190: **Estudios jurídicos Bahía Blanca (bba01)** — cambio de fuente tras corrida 189 vacía. 5/5 con email (leído de sus webs), 5/5 cargados (200). 0 duplicados por email. Ver reportes/2026-12-20.md. Método que funcionó: WebSearch '"info@" OR "contacto@"' + WebFetch de cada web.
- [2026-12-19] Corrida 189: SIN LEADS. Fuente Diamante dia02 no accesible (padrón CPCEER 404, PDF MUI Diamante 404); búsquedas Victoria/Nogoyá sin emails verificables. 0 cargados, nada inventado. Ver reportes/2026-12-19.md. Próxima: cambiar de fuente/rubro.
- [2026-12-18] Corrida 188: **Diamante dia01** — 5/5 con email, 5/5 cargados (200). Dedupe por email contra todos los borradores (596 emails): 0 duplicados. Pendiente: limpiar gua03-001/003/004/005 (duplicados de cdu03).
- [2026-12-17] Corrida 187: **Gualeguaychú gua03 — 3ª wave.** 5/5 leads cargados (200 OK). 1 lead NUEVO confirmado: Alarcón Mariano Rodrigo (contadoralarcon@ciudad.com.ar ⭐⭐⭐ AM Estudio Contable, Mitre 289). 🚨 ALERTA DEDUPLICACIÓN: 4 leads (Abramovich, Chichizola Lopez, Corona, Barzola) ya existían en corrida 181 (cdu03) con mismo email pero distinto external_id — CPNs inscriptos en ambas jurisdicciones CPCEER (GCU + CdU). Causa: verificación de duplicados limitada a corridas gua01/gua02, sin cruzar contra historial CdU. Los 4 registros duplicados están en Contactos; sin impacto real (OUTREACH_ENABLED=false). ACCIÓN: implementar deduplicación por email en backend, o limpiar manualmente los 4 registros gua03-001/003/004/005. Para gua04: filtrar el PDF MUI GCU 2026 contra todos los emails de corridas CdU (179-186) antes de seleccionar leads. ~815 leads en Contactos (estimado). Fuente: PDF MUI CPCEER GCU 2026 (versión 2026 con 92+ peritos civiles/comerciales Gualeguaychú). NOTA CRM: /api/crm/stats retorna 401 — continuar sin stats.
- [2026-12-16] Corrida 186: **Gualeguaychú gua02 — 2ª wave sistemática.** 5/5 leads con email (100% — 1 dominio propio ⭐⭐⭐⭐ + 4 Gmail branded ⭐⭐⭐). PIVOT DE FUENTE: pool original gua02 (Matta, Powazniak, Albonico, Chaia, Fernandez Tesone) sin email público → reemplazado con PDF MUI CPCEER GCU Peritos 2025 (fuente oficial, alta confiabilidad). Johanson Alejandro Walter (alejandrojohanson@estudiojohanson.com.ar ⭐⭐⭐⭐ — dominio propio, Urquiza 1573, perito judicial múltiples fueros = LEAD DESTACADO), Farabello Nazer Anibal Eduardo (anibal.estudiofn@gmail.com ⭐⭐⭐ — Gmail branded estudiofn, mat.4477, firma societaria 2 socios CPNs + peritos, Urquiza 901, CUIT 30-71611479-8), Larrivey Esteban Félix (esteban.larriveyasociados@gmail.com ⭐⭐⭐ — Gmail branded larriveyasociados, mat.3431, firma con equipo, Colombo 1170), Magallan Melody Soledad (estudio.magallan@gmail.com ⭐⭐⭐ — Gmail branded, mat.4770, perita activa, Roca 630), Bentancur Jésica Daiana (jbentancur.estudio@gmail.com ⭐⭐⭐ — Gmail branded jbentancur.estudio, mat.4933, perita Civil/Penal/Laboral, Churruarín 283). ~810 leads en Contactos. FUENTE VALIDADA: PDF MUI CPCEER GCU Peritos 2025 = recurso para 10+ corridas adicionales Gualeguaychú (~50+ leads estimados). Pool gua03 sugerido: continuar PDF MUI CPCEER GCU Peritos 2025 (peritos civiles/penales/laborales no prospectados), priorizar con dominio propio o Gmail branded. Trigger Q4 2026: 15 días al cierre ejercicio 2026, vencimientos ARCA diciembre. NOTA CRM: /api/crm/stats retorna 401 — continuar sin stats.
- [2026-12-15] Corrida 185: **Gualeguaychú gua01 — 1ª wave (MERCADO VIRGEN).** 5/5 leads con email (100% — 4 dominios propios ⭐⭐⭐⭐ + 1 Gmail ⭐⭐⭐). PIVOT estratégico desde CdU (3ª corrida sin CPCEER → 0% email) a Gualeguaychú (~100k hab., 5ª ciudad ER, nunca prospectada). Ronconi Alejandra M. (ronconi.estudiocontable@gmail.com ⭐⭐⭐ — Gmail branded, mat.3019, Ituzaingó 849), Martinolich Sergio (contacto@estudiomartinolich.com.ar ⭐⭐⭐⭐ — dominio propio, Paraná 226, CUIT 23-30485340-9), Darré Alfredo F. (info@estudiodarre.com.ar ⭐⭐⭐⭐ — dominio propio, 3 de Febrero 125 + sede CABA, firma S.A. con 3 áreas: Cont/Agrim/Campos = LEAD DESTACADO), Del Monte Mario (mariodelmonte@estudiodelmonte.com.ar ⭐⭐⭐⭐ — dominio propio con nombre titular integrado, Luis N. Palma 2004 = LEAD DESTACADO), Cortes Fernandez (info@estudiocf.com.ar ⭐⭐⭐⭐ — dominio propio, Ituzaingó 930, firma dual). ~805 leads en Contactos. CPCEER padrón API (padron.cpceer.org.ar) sigue en 404 — afecta toda la provincia. ESTRATEGIA VALIDADA: sitios web propios de estudios = fuente email calidad máxima (80% dominios propios). PDF MUI CPCEER GCU Peritos 2025 descargado (recurso para gua02+). Pool gua02 sugerido: Estudio Matta (25 de Mayo 412), Estudio Powazniak (San Martín 884), Estudio Albonico (25 de Mayo 366), Estudio Chaia & Asoc. (Urquiza 545), Estudio Fernandez Tesone (España 320, sitio estudioft.com.ar), Farabello Nazer Estudio Contable (Urquiza 901, CUIT: 30-71611479-8). Trigger Q4 2026: 16 días al cierre ejercicio 2026, vencimientos ARCA diciembre. NOTA CRM: /api/crm/stats retorna 401 — continuar sin stats.
- [2026-12-14] Corrida 184: **Concepción del Uruguay cdu06 — 6ª wave sistemática.** 0/5 leads con email (0% — CPCEER padrón API 404 persistente, 2ª corrida consecutiva sin padrón). Sin copy generado. Leads: Beltrán Gastón (Estudio Contable Beltrán, perfil doble CPN+RRHH GTA Agro), Colombo (Estudio Contable Colombo, Galarza 658 CdU), Cangiani (Estudio Cangiani Contable-impositivo Y Laboral, Alberdi 400 CdU, triple especialización), Daniela Marisol Egel (Estudio DME, Villa San Miguel Herrera CdU, horario vespertino), Joaquín Hormaiztegui (Estudio Hormaiztegui, Congreso de Tucumán 159 CdU). Todos cargados a Contactos con estado='nuevo' (200 OK × 5). 15+ fuentes de email consultadas: CPCEER API (404), padron.cpceer.org.ar (JS dinámico), contadoresya (sin emails), LinkedIn/RocketReach (403), Instagram (429), Cylex (403), PagAmarillas, Boletín Oficial, PDFs — 0 emails encontrados. 🚨 ALERTA CRÍTICA: CPCEER padrón API inaccesible 2 corridas consecutivas (183+184) — tasa email 0%. ACCIÓN URGENTE: contactar delegacion_uruguay@cpceer.org.ar o buscar PDF MUI padrón completo CdU. Pool cdu07 sugerido (directorio contadoresya CdU, aún no prospectados): Azario Estudio Contable (Posadas 1099, Instagram @azarioestudiocontable), Contadora Antonella Fink (Benito Cook 223), L.A. Estudio Contable (Ereño 728), Estudio Embon (Artigas 11), Cr. Roberto González (Leandro N. Alem 81). ~800 leads en Contactos (estimado). Trigger Q4 2026: 17 días al cierre ejercicio 2026, vencimientos ARCA diciembre. NOTA CRM: /api/crm/stats retorna 401 (corridas 170/179–184) — continuar sin stats.
- [2026-12-13] Corrida 183: **Concepción del Uruguay cdu05 — 5ª wave sistemática.** 4/5 leads con email (80% — 1 Gmail ⭐⭐ + 1 Gmail ⭐⭐⭐ + 1 Gmail ⭐⭐⚠️ + 1 Gmail ⭐⭐). Baron Graciela (gracielasusanabaron@gmail.com ⭐⭐ — Gmail nombre+apellido completo, mat.2344 ~24-26 años trayectoria), Barros Impini Walter (walterbarroscp@gmail.com ⭐⭐⭐ — Gmail apellido+cp = título CPN integrado en handle = LEAD DESTACADO, mat.5839 ~6-8 años), Bechir Jorge (marcelo.bechir@gmail.com ⭐⭐ ⚠️ — Gmail nombre.apellido pero handle dice "marcelo" vs padrón "Jorge": posible 2do nombre/cuenta familiar — monitorear respuesta para confirmar, mat.2849 ~18-20 años), Bel Flavia (flaviadaianabel@gmail.com ⭐⭐ — Gmail trifásico nombre+2dnombre+apellido, mat.4780 ~8-10 años). Sin email: Casanova Hugo (3 de Febrero 324 CdU, directorio contadoresya.com.ar — email no encontrado en fuentes públicas). ~800 leads en Contactos (estimado). FUENTE: pool pre-identificado corrida 182 + directorio contadoresya.com.ar. NOTA TÉCNICA: CPCEER padrón API 404 en esta sesión — usar PDF MUI o delegacion_uruguay@cpceer.org.ar para cdu06. Pool cdu06 sugerido: Beltrán Gastón (Facebook CdU), Colombo (Galarza 658 CdU), Cangiani (Alberdi 400 CdU), Daniela Marisol Egel (Villa San Miguel Herrera), Joaquín Hormaiztegui (Congreso de Tucumán 159 CdU). Trigger Q4 2026: 18 días al cierre ejercicio 2026, vencimientos ARCA diciembre. NOTA CRM: /api/crm/stats retorna 401 (corridas 170/179–183) — continuar sin stats.
- [2026-12-12] Corrida 182: **Concepción del Uruguay cdu04 — 4ª wave sistemática.** 5/5 leads con email (100% — 1 dominio propio ⭐⭐⭐ + 2 Gmail ⭐⭐ + 1 Hotmail ⭐⭐ + 1 Gmail ⭐⭐). Bajaroff Miguel Eduardo (estudiobajaroff.miguel@gmail.com ⭐⭐ — Gmail nombre estudio+punto+nombre propietario, mat.2412 ~30-32 años trayectoria = decano CdU ⭐), Bard Juan Pablo (juanbard@gmail.com ⭐⭐ — Gmail nombre+apellido limpio, mat.5344 ~10-12 años), Bardisa Marina Gabriela (marinabardisa@hotmail.com ⭐⭐ — Hotmail nombre+apellido completo profesional, mat.3414 ~14-16 años), Bendayan Jorge Isaac (jbendayan@pyaconsultores.com ⭐⭐⭐ — dominio propio pyaconsultores.com = PYA Consultores marca consolidada, mat.3802 ~16-18 años ⭐⭐⭐ LEAD DESTACADO), Berbentana Flavia Lorena (fbestudiointegral@hotmail.com ⭐⭐ — Hotmail con nombre de marca "FB Estudio Integral" en handle, mat.3132 ~16-18 años). ~795 leads en Contactos. AJUSTE POOL: Albarenque mat.5672 (Diamante, no CdU) y Avansatti mat.2131 (Rosario Tala, no CdU) del pool recomendado corrida 181 fueron reemplazados por leads confirmados CdU en padrón vivo. Pool cdu05 recomendado: Baron Graciela mat.2344 (gracielasusanabaron@gmail.com ⭐⭐), Barros Impini Walter mat.5839 (walterbarroscp@gmail.com ⭐⭐), Bechir Jorge mat.2849 (marcelo.bechir@gmail.com ⭐⭐), Bel Flavia mat.4780 (flaviadaianabel@gmail.com ⭐⭐) + 1 lead letra C+. Trigger Q4 2026: 19 días al cierre ejercicio 2026, vencimientos ARCA diciembre. NOTA CRM: /api/crm/stats retorna 401 (corridas 170/179/180/181/182) — continuar sin stats.
- [2026-12-11] Corrida 181: **Concepción del Uruguay cdu03 — 3ª wave sistemática.** 5/5 leads con email (100% — 1 dominio propio ⭐⭐⭐⭐ + 2 Gmail branded ⭐⭐⭐ + 1 Outlook branded ⭐⭐⭐ + 1 Gmail trifásico ⭐⭐⭐). Abramovich Jorge Ignacio (jiabramovich@casociados.com ⭐⭐⭐⭐ — dominio propio casociados.com = Contadores Asociados, firma con identidad digital avanzada, mat.5299 perito Civil/Comercial+Laboral, recomendado pool cdu03), Bohl Macarena Soledad (macarenasoledad.bohl@gmail.com ⭐⭐⭐ — Gmail trifásico nombre+apellido, mat.4679 perita Civil+Laboral, Blvd. Yrigoyen 547), Corona Gisela Soledad (estudio.contable.corona@gmail.com ⭐⭐⭐ — Gmail branded estudio, mat.4035 perita Civil/Penal/Laboral, Antonio Crespo 1614), Barzola María Ayelén (abarzolacontadores@gmail.com ⭐⭐⭐ — Gmail branded "abarzolacontadores", mat.5187 perita Civil/Penal/ContAdm, M. Moreno 88), Chichizola Lopez Facundo M. (estudiochichizola@outlook.com ⭐⭐⭐ — Outlook branded, mat.4575 perito Civil/Penal/Laboral, Rep. de Chile 60 Piso 2). ~790 leads en Contactos. NUEVA FUENTE PREMIUM: PDF MUI CPCEER Peritos CdU 2026 descargado — 88+ peritos con emails verificados = recurso para 15+ corridas adicionales CdU. Pool cdu04 recomendado: Aguilar Miriam mat.4658 (aguilarmiriam.ma@gmail.com ⭐⭐), Albarenque mat.5672 (CAROALBARENQUE@HOTMAIL.COM ⭐⭐), Avansatti Patricia mat.2131 (patricia_avanstti25@hotmail.com ⭐⭐), Bauman Rubén mat.5239 (ruben.alfredo.bauman@gmail.com ⭐⭐), Bettini mat.5626 (maria.gabriela.bettini@gmail.com ⭐⭐), Bonnin Gisela mat.5535 (romibonnin@gmail.com ⭐⭐). Trigger Q4 2026: 20 días al cierre ejercicio 2026, vencimientos ARCA diciembre. NOTA CRM: /api/crm/stats retorna 401 (corridas 170/179/180/181) — continuar sin stats.
- [2026-12-10] Corrida 180: **Concepción del Uruguay cdu02 — 2ª wave sistemática.** 5/5 leads con email (100% — 2 Gmail ⭐⭐⭐ + 2 Gmail ⭐⭐ + 1 Hotmail ⭐⭐ + 1 Yahoo ⭐⭐). Ardaiz María Belén (crabelenardaiz@gmail.com ⭐⭐⭐ — Gmail prefijo CRA integrado al correo + nombre + apellido, mat.4515 ~10 años trayectoria), Arralde María de los Ángeles (estudiocontablearralde@gmail.com ⭐⭐⭐ — Gmail branded estudio contable + apellido = marca consolidada, mat.3602 ~12 años), Amoroso Olga Raquel (raquamoroso@hotmail.com ⭐⭐ — Hotmail apodo cotidiano raqu + apellido, veterana mat.2097 ~21 años), Argacha Eduardo Alberto (eduardoargacha@gmail.com ⭐⭐ — Gmail nombre+apellido directo, mat.3365 ~14 años), Aguirre Patricia Mabel (aguirre814@yahoo.com.ar ⭐⭐ — Yahoo apellido+número, veterana mat.2068 ~21 años). ~785 leads en Contactos. Fuente: CPCEER padrón operativo (pool A). Pool cdu02 recomendado para cdu03: letras B-Z del padrón CPCEER CdU (13+ registros visibles en siguiente offset: Abramovich mat.5299, Acastello mat.5166, Acerbi mat.5487, Aguilar mat.4658, Albornoz mat.5974, Almeda mat.2564, Alonso mat.3182, Alvisto mat.6179 — continuar con letras B+). Trigger Q4 2026: 21 días al cierre ejercicio 2026, vencimientos ARCA diciembre. NOTA CRM: /api/crm/stats retorna 401 (mismo error que corrida 170) — continuar sin stats.
- [2026-12-09] Corrida 179: **Concepción del Uruguay cdu01 — 1ª wave (MERCADO VIRGEN).** 4/5 leads con email (80% — 3 Gmail ⭐⭐⭐ + 1 Arnet ⭐). Pintos Paula N. (paula.n.pintos@gmail.com ⭐ — Gmail nombre.inicial.apellido, Gestionar Estudio), Jramoy Manuel (estudiojramoy@gmail.com ⭐⭐⭐ — Gmail branded estudio+apellido), Pascal Andres (estudiocontablepascal@gmail.com ⭐⭐⭐ — Gmail nombre completo del estudio), Francou Hugo (estudiofrancou@arnet.com.ar ⭐ — Arnet ISP, trayectoria establecida). Sin email: Buffa María Magdalena (Bv. Constituyentes 314, sin email publicado). ~780 leads en Contactos. PIVOT estratégico desde Villaguay (vil05 agotada, vil06 requiere CPCEER) a Concepción del Uruguay (segunda ciudad ER ~80k hab., mercado virgen). Fuente: Páginas Amarillas + Telexplorer.
- [2026-12-08] Corrida 178: **Villaguay vil05 — 5ª wave sistemática.** 4/5 leads con email (80% — 4 Gmail ⭐⭐/⭐⭐⭐). García María Daniela (portilla.garcia@gmail.com ⭐⭐ — Gmail doble apellido Portilla+García, identidad de firma sólida, mat.2633 ~14-16 años trayectoria), García María Eugenia (cpneugenia@gmail.com ⭐⭐⭐ — Gmail prefijo CPN integrado al nombre=marca personal, mat.4419 ~8-10 años trayectoria), Buthay María Belén (buthaybel@gmail.com ⭐⭐ — Gmail apellido+apócope Bel cotidiano, apellido europeo colonias ER, mat.6319 ~5-7 años trayectoria), Bouvet Juan Esteban (juanestebanbouvet@gmail.com ⭐⭐ — Gmail nombre completo+apellido francés BOUVET colonias ER, mat.4574 ~8-10 años; ⚠️ espaciado 3d de Hugo Bouvet mat.1680). Sin email: Vega Eugenia Milagros (mat.6173, inscripción más reciente Villaguay, Gen Z ~24 años, UESI, diploma nov/2024; fuente: Resolución CPCEER Nº 1848 — CPCEER API DNS inaccesible). ~775 leads en Contactos. ⚠️ CPCEER API inaccesible → sin pool pre-identificado para vil06; requiere acceso padrón para CPNs mat.3000–7000 no cubiertos (~40+ candidatos estimados). Trigger Q4 2026: 23 días al cierre ejercicio 2026, vencimientos ARCA diciembre. Hoy lunes — mejora continua omitida (prioridad: carga leads).
- [2026-12-07] Corrida 177: **Villaguay vil04 — 4ª wave sistemática.** 1/5 leads con email (20% — 1 Gmail ⭐⭐). Devetter Monica (devettermonica@gmail.com ⭐⭐ — Gmail nombre propio 'Monica' sin apellido, retomada con espaciado correcto desde mat.1327, mat.1678 ~19-21 años trayectoria). Sin email: Hallam Hugo (San Martín 564, anglosajonizado colonias ER), Thamm Alfredo Ceferino (Rivadavia 463, alemán colonias Villaguay; ⚠️ verificar si es mismo estudio que mat.1823 de vil01), González Dolores (San Martín 1518, doble listing TeleXplorer), Badano Marta Graciela (Vocal Suplente CPCEER boletin oct). ~770 leads en Contactos. NOTA: estado.md no fue actualizado en la corrida de ayer — entrada retroactiva agregada en corrida 178.
- [2026-12-06] Corrida 176: **Villaguay vil03 — 3ª wave sistemática.** 5/5 leads con email (100% — 5 Gmail ⭐⭐). Clark Leandra María (clark.leandra@gmail.com ⭐⭐ — Gmail nombre.apellido punto profesional, Clark anglosajon colonias ER, mat.1937 ~16-18 años trayectoria), Gamarnik Silvina Andrea (silvinagamarnik@gmail.com ⭐⭐ — Gmail migración Yahoo→Gmail confirmada, Gamarnik ashkenazí colonias ER, mat.2205 ~15-17 años trayectoria), Baldoni María Alejandra (malejandrabaldoni@gmail.com ⭐⭐ — Gmail M+Alejandra+Baldoni lombardo italiano, mat.2334 ~14-16 años trayectoria), Beltrame Silvia Elena (beltramesilviae@gmail.com ⭐⭐ — Gmail apellido+nombre+inicial E diferenciador, Beltrame lombardo, mat.2642 ~12-14 años trayectoria), Cañas Laura Andrea (cracanias@gmail.com ⭐⭐ — Gmail prefijo CRA título CPN integrado identidad digital, mat.3486 ~8-10 años trayectoria). ~765 leads en Contactos. Skipped: DEVETTER Monica mat.1678 (devettermonica@gmail.com) — espaciar respecto mat.1327 contactada ayer. Retomar en vil04 (mínimo 2 corridas de distancia). BALDONI mat.2334 detectada como nuevo recurso: no estaba en pool previo, encaja en secuencia mat. ⚠️ BOUVET Juan Esteban mat.4574 (juanestebanbouvet@gmail.com) — mantener espaciado respecto mat.1680 (contactado ayer). Pool vil04 recomendado: DEVETTER Monica mat.1678 (devettermonica@gmail.com ⭐⭐ — retomar), GARCIA María Daniela mat.2633 (portilla.garcia@gmail.com ⭐⭐ — Gmail doble apellido), GARCIA María Eugenia mat.4419 (cpneugenia@gmail.com ⭐⭐⭐ — Gmail prefijo CPN!), BUTHAY María Belén mat.6319 (buthaybel@gmail.com ⭐⭐), + 1 lead mat > 3486 del padrón. Trigger Q4 2026: 25 días al cierre ejercicio 2026, vencimientos ARCA diciembre.
- [2026-12-05] Corrida 175: **Villaguay vil02 — 2ª wave sistemática.** 5/5 leads con email (100% — 1 Hotmail ⭐⭐ + 4 Gmail ⭐⭐). Greca Cesar Manuel (grecacesar@hotmail.com.ar ⭐⭐ — Hotmail apellido+nombre orden invertido, mat.1093 ~28-30 años trayectoria), Devetter Mercedes Del C. (mikydevetter@gmail.com ⭐⭐ — Gmail apodo Miky+apellido, mat.1327 ~26-28 años trayectoria), Bidart Silvia Maria Luisa (silviabidart2014@gmail.com ⭐⭐ — Gmail nombre+apellido+2014, mat.1610 ~20-22 años trayectoria), Bouvet Hugo Leonel (leonelbouvet@gmail.com ⭐⭐ — Gmail 2do nombre Leonel elegido sobre Hugo, apellido francés, mat.1680 ~18-20 años trayectoria), Kuttel Jorge Osvaldo (jorgekutt@gmail.com ⭐⭐ — Gmail apellido condensado Kuttel→Kutt, alemán colonias ER, mat.1704 ~18-20 años trayectoria). ~760 leads en Contactos. Skipped: DEVETTER Monica mat.1678 (devettermonica@gmail.com) — espaciar respecto mat.1327. ⚠️ BOUVET Juan Esteban mat.4574 (juanestebanbouvet@gmail.com) probable familiar de mat.1680 — espaciar. Pool vil03 recomendado: DEVETTER Monica mat.1678 (retomar) + CLARK Leandra mat.1937 (clark.leandra@gmail.com) ⭐⭐, GAMARNIK Silvina mat.2205 (silvinagamarnik@gmail.com) ⭐⭐, BELTRAME Silvia mat.2642 (beltramesilviae@gmail.com) ⭐⭐, CAÑAS Laura mat.3486 (cracanias@gmail.com) ⭐⭐. Trigger Q4 2026: 26 días al cierre ejercicio 2026, vencimientos ARCA diciembre.
- [2026-12-04] Corrida 174: **Villaguay vil01 — 1ª wave sistemática — MERCADO VIRGEN.** 5/5 leads con email (100% — 1 Hotmail ⭐⭐⭐ + 4 Gmail ⭐⭐). Cortea Eduardo Santiago (santicortea@hotmail.com ⭐⭐⭐ — Hotmail apócope Santi+apellido; mat.45 = decano delegación Villaguay ~70+ años trayectoria), Van Cauwenberghe Graciela (gracielavc48@gmail.com ⭐⭐ — Gmail nombre+VC+48, apellido flamenco colonias ER, mat.1328), González Dolores Mercedes (estudiodoloresmg@gmail.com ⭐⭐ — Gmail branded triple estudio+nombre+iniciales, mat.1709), Thamm Alfredo Ceferino (estudiothamm@gmail.com ⭐⭐ — Gmail branded estudio+apellido alemán, mat.1823), Dirr Nélida Noemí (ndirr.econtable@gmail.com ⭐⭐ — Gmail inicial+apellido+econtable alsaciano, mat.2047). ~755 leads en Contactos. PIVOT: pool Paraná mat>14522 AGOTADO (solo 2 Autobloqueados restantes en CPCEER). Villaguay inaugurado: 65 CPNs activos con email = ~13 corridas adicionales posibles. ⚠️ CORTEA mat.45 y mat.941 (educortea@gmail.com) posibles familiares — espaciar. Pool vil02: GRECA mat.1093 (grecacesar@hotmail.com.ar), DEVETTER Mercedes mat.1327 (mikydevetter@gmail.com), BIDART mat.1610 (silviabidart2014@gmail.com), DEVETTER Monica mat.1678 ⚠️ espaciar respecto mat.1327, BOUVET mat.1680 (leonelbouvet@gmail.com), KUTTEL mat.1704 (jorgekutt@gmail.com). Trigger Q4 2026: 27 días al cierre ejercicio 2026, vencimientos ARCA diciembre.
- [2026-12-03] Corrida 173: **Paraná par08 — peritos judiciales MUI.** 5/5 leads con email (100%). Bisay Plassy Luciano (lucianobisayplassy@outlook.es, mat.14522), Longo Guido (guidoal@outlook.com, mat.5854), Giovannini Sara Yasmin (yasmingiovannini15@gmail.com, mat.5879), Bertolin Fernando (fernando.bertolin.arg@gmail.com, mat.5944), Molina María Ángeles (contablec41@gmail.com, mat.5563). ~750 leads en Contactos.
- [2026-12-02] Corrida 172: **Paraná par07 — 7ª wave sistemática.** 5/5 leads con email (100% — 4 Gmail ⭐⭐ + 1 Hotmail ⭐⭐). Suárez Jesús A. (suarez.a.jesus@gmail.com ⭐⭐ — Gmail apellido.inicialA.nombre patrón inverso profesional, mat.14090), Irigoitia Romero Álvaro (alvaro.irigoitia@gmail.com ⭐⭐ — Gmail nombre.apellido vasco Irigoitia=pueblo de arriba, mat.14093), Saluzzo Sheila Belén (sheilabelensaluzzo@gmail.com ⭐⭐ — Gmail trifásico sin separadores, apellido piamontés, mat.14100), Quintana Evelyn (evelyn.quintana098@gmail.com ⭐⭐ — Gmail nombre.apellido+098 diferenciador, mat.14101), Kranevitter Cecilia (kranevittercecilia@hotmail.com ⭐⭐ — Hotmail apellido+nombre orden inverso, germánico Krahn+Vitter, mat.14102). ~750 leads en Contactos. Pool restante par08: BISAY PLASSY mat.14522 (lucianobisayplassy@outlook.es ⭐⭐) + continuar CPCEER mat > 14102 con filtro área 3434/3435. Trigger Q4 2026: 29 días al cierre de ejercicio 2026, vencimientos ARCA diciembre.
- [2026-12-01] Corrida 171: **Paraná par06 — 6ª wave sistemática.** 5/5 leads con email (100% — 3 Gmail ⭐⭐ + 2 Hotmail ⭐⭐). Falconier Rodrigo (rodrigo.falconier7@gmail.com ⭐⭐ — Gmail nombre.apellido+7, apellido francés/provenzal, mat.6325), Turuguet Santiago (santiagoturuguet10@gmail.com ⭐⭐ — Gmail nombre+apellido+10, apellido vasco-francés, mat.6326), Stubrin Lautaro Joaquín (joaquinstubrin@hotmail.com ⭐⭐ — Hotmail segundo nombre Joaquín+apellido, identidad cotidiana elegida, mat.6327), Jacobi María Cecilia (ceci_jacobi@hotmail.com ⭐⭐ — Hotmail apócope Ceci+guión bajo+apellido italolatino, mat.14059), Daichman Luciano (ldaichman@hotmail.com ⭐⭐ — Hotmail inicial+apellido ashkenazí compacto, mat.14070). ~745 leads en Contactos. CPCEER API operativa (2MB, 3.675 registros). Filtro: Activo + área 3434/3435 mat > 6313. Nota: mat.14059/14070 en bloque numérico diferente pero área 3434 confirmada = delegación Paraná válida. Pool restante par07: SUAREZ mat.14090 (suarez.a.jesus@gmail.com ⭐⭐), IRIGOITIA ROMERO mat.14093 (alvaro.irigoitia@gmail.com ⭐⭐), SALUZZO mat.14100 (sheilabelensaluzzo@gmail.com ⭐⭐), QUINTANA mat.14101 (evelyn.quintana098@gmail.com ⭐⭐), KRANEVITTER mat.14102 (kranevittercecilia@hotmail.com ⭐⭐), BISAY PLASSY mat.14522 (lucianobisayplassy@outlook.es ⭐⭐) — 6 leads = 1 corrida adicional completa. Trigger Q4 2026 primer lunes diciembre, 31 días al cierre ejercicio 2026, vencimientos ARCA diciembre.
- [2026-11-30] Corrida 170: **Paraná par05 — 5ª wave sistemática.** 5/5 leads con email (100% — 3 Gmail ⭐⭐ + 2 Hotmail ⭐⭐). Rancer Álvaro (alvarorancer@gmail.com ⭐⭐ — Gmail apellido+nombre, identidad profesional directa, mat.6296), Del Mestre Alfonsina (alfonsinadelmestre@hotmail.com ⭐⭐ — Hotmail nombre+apellido, 'del maestro' origen italiano, mat.6301), Erbetta Luis Ramon (luiserbet@hotmail.com ⭐⭐ — Hotmail nombre+apellido condensado Erbetta→erbet, italiano ligure, mat.6306), Pross Juan Ignacio (prossjuan2003@gmail.com ⭐⭐ — Gmail apellido+nombre+2003, Generación Z ~23 años, mat.6311), Gottig Camila Anahí (camigottig@gmail.com ⭐⭐ — Gmail apócope Cami+apellido alemán, mat.6313). ~740 leads en Contactos. CPCEER API operativa (2MB, 3,675 registros). Filtro aplicado: Activo + área 3434/3435 (Paraná ciudad). Pool restante par05→par_resto: ~11 leads con área 3434/3435 mat > 6313. Próximas recomendadas: (A) Paraná par06: FALCONIER Rodrigo mat.6325 (rodrigo.falconier7@gmail.com ⭐⭐), TURUGUET Santiago mat.6326 (santiagoturuguet10@gmail.com ⭐⭐), STUBRIN Lautaro mat.6327 (joaquinstubrin@hotmail.com ⭐⭐) + 2 más; (B) Colón col29: CROIZZAD ZABALUA Sheila mat.6106 (croizzadsheila@gmail.com); (C) Concordia con10. Trigger Q4 2026 primer lunes diciembre, 31 días al cierre ejercicio 2026, vencimientos ARCA diciembre.
- [2026-11-29] Corrida 169: **Paraná par04 — 4ª wave sistemática.** (ver borrador-2026-11-29.jsonl)
- [2026-11-28] Corrida 169: **Paraná par03 — 3ª wave sistemática.** **Paraná par03 — 3ª wave sistemática.** 5/5 leads con email (100% — 5 Gmail ⭐⭐/⭐⭐⭐). Díaz Paula Melina (crapauladiaz@gmail.com ⭐⭐⭐ — Gmail prefijo 'cra' = matrícula CPN integrada al correo, mat.6254), Schroeder Facundo (facundoschro@gmail.com ⭐⭐ — Gmail apellido alemán comprimido a 'schro', mat.6256), Schenfeld Jesica Anabel (jesicaschenfeld@gmail.com ⭐⭐ — Gmail nombre+apellido alemán, Schön+Feld = campo hermoso, mat.6260), Iribas Fiama Rocío (fiamairibas@gmail.com ⭐⭐ — Gmail nombre vasco Fiama=Flama + Iribas=pueblo del bosque, mat.6259), Reula Bautista (bautistareula@gmail.com ⭐⭐ — Gmail nombre-primero, Bautista nombre de pila con historia, mat.6246). ~735 leads en Contactos (CRM IDs 983–987). Padrón CPCEER Paraná operativo. Filtro aplicado: Activo + Gmail + área 3434/3435. Pool restante: ~31 leads con área 3434/3435 mat > 6236. Próximas recomendadas: (A) Paraná par04: mat.6268 VINCENT (valentinavincent98@gmail.com), mat.6277 SCHREINER FISCHER (eveschreiner96@gmail.com), mat.6282 TROCELLO (monitrocello2@gmail.com), mat.6287 QUINDT MERAYO (quindt.juana@gmail.com), mat.6289 HERRERA (marielabelherrera@gmail.com); (B) Colón col29: CROIZZAD ZABALUA mat.6106 (croizzadsheila@gmail.com); (C) Concordia con10. Gotcha: API CRM requiere external_id (no lead_id) + mapeo explícito de campos nombre/email/info. Trigger Q4 2026 último sábado noviembre, 5 semanas al cierre de ejercicio.
- [2026-11-27] Corrida 168: **Paraná par02 — 2ª wave sistemática.** 5/5 leads con email (100% — 2 Gmail ⭐⭐⭐ + 2 Gmail ⭐⭐ + 1 Hotmail ⭐⭐). Aguilar Matías Nicolás (aguilarmatiasn@gmail.com ⭐⭐ — Gmail apellido+nombre+N, N elimina ambigüedad de homónimo, mat.5678), Angel Sonia Ema del Carmen (soniia.angel@hotmail.com ⭐⭐ — Hotmail nombre+apellido con doble-ii = identidad que se cuela entre filtros, mat.5698), Aguilar Santiago Daniel (sdaguilar33@gmail.com ⭐⭐ — Gmail iniciales SD + apellido + 33, mat.5863), Ander Egg Luciano Mauricio (lucianoanderegg@gmail.com ⭐⭐⭐ — Gmail nombre+apellido compuesto vasco, notable referencia cultural Ezequiel Ander-Egg, mat.6022), Aranzamendi Maritzu (maritzu.aranzamendi@gmail.com ⭐⭐⭐ — Gmail nombre.apellido vascos completos, Maritxu+Aranzamendi=valle entre montañas, mat.6236). ~730 leads en Contactos. Padrón CPCEER Paraná operativo. Filtro aplicado: solo CPNs con código de área 3434/3435 (Paraná) para confirmar delegación real. Próximas recomendadas: (A) Paraná par03: continuar padrón letras B-C (mat > 6236 o siguiente batch); (B) Colón col29: CROIZZAD ZABALUA mat.6106 (croizzadsheila@gmail.com); (C) Concordia con10. Trigger Q4 2026 último viernes noviembre, 5 semanas al cierre de ejercicio.
- [2026-11-26] Corrida 167: **Paraná par01 MERCADO VIRGEN + Concordia con09 + Colón col28.** 5/5 leads con email (100% — 2 Hotmail ⭐⭐ + 3 Gmail ⭐⭐). Borras Agustín (agustinborras1@hotmail.com ⭐⭐ — Hotmail nombre+apellido+1, mat.5479), Azaad Maximiliano (maxiazaad@hotmail.com ⭐⭐ — Hotmail apócope+apellido árabe, mat.5516), Buschiazzo Hipólito (hipolitobuschiazzo@gmail.com ⭐⭐ — Gmail nombre completo+apellido piamontés, mat.5526), Bonelli Cecilia (cecibonelli@gmail.com ⭐⭐ — Gmail apócope+apellido italiano Concordia, mat.5468), Impini Lucía (impinilucia@gmail.com ⭐⭐ — Gmail apellido primero, italiano Colón, mat.6245). ~725 leads en Contactos. INAUGURACIÓN PARANÁ par01: pool CPCEER Paraná abierto como nuevo segmento sistemático — delegación más grande de Entre Ríos, estimado 100+ corridas adicionales. Próximas recomendadas: (A) Paraná par02: mat > 5526 en padrón CPCEER Paraná; (B) Colón col28 completar: CROIZZAD ZABALUA Sheila mat.6106 (croizzadsheila@gmail.com), FLOR Micaela mat.6305 (micaelahildt@yahoo.com); (C) Concordia con09 completar con nuevos leads del padrón. Trigger Q4 2026 última semana noviembre, 5 semanas al cierre de ejercicio.
- [2026-11-25] Corrida 166: **Colón, Entre Ríos — 27ª wave (col27).** 5/5 leads con email (100% — 2 Hotmail ⭐⭐ + 2 Gmail ⭐⭐ + 1 Gmail ⭐⭐⭐). Caire María Florencia (florenciacaire@hotmail.com ⭐⭐ — Hotmail nombre+apellido, mat.5539), Jourdan Florencia Inés (florenciajourdan@gmail.com ⭐⭐ — Gmail nombre+apellido francés, mat.5543), Cabrera Yohanna Natalí (cabrerayohanna-653@hotmail.com ⭐⭐ — Hotmail apellido+nombre+código, mat.5551), Gerard Andrea María (gerardandreamaria@gmail.com ⭐⭐ — Gmail trifásico apellido+nombre+2do_nombre, apellido francés, mat.5881), Gimenez Amilcar Miguel (crgimenezamilcar@gmail.com ⭐⭐⭐ — Gmail prefijo cr = título CPN integrado, mat.5936). ~720 leads en Contactos. ⚠️ CORRECCIÓN CRÍTICA: Las recomendaciones col26 (BONELLI/BORRAS/AZAAD/BUSCHIAZZO) eran de Concordia/Paraná, no Colón — error de asignación de delegación. Corregido leyendo padrón CPCEER por offsets. **LECCIÓN: verificar delegación en padrón antes de asignar a wave geográfica.** Descartados: DEL REAL PAULETE mat.5702 (ya prospectada col06), FAVRE mat.5502 (ya prospectada col07). Próximas recomendadas: (A) Colón col28: IMPINI Lucía mat.6245 (impinilucia@gmail.com), CROIZZAD ZABALUA Sheila mat.6106 (croizzadsheila@gmail.com), FLOR Micaela mat.6305 (micaelahildt@yahoo.com); (B) Concordia con09: BONELLI Cecilia mat.5468 (cecibonelli@gmail.com, Concordia ✓); (C) Paraná par01 MERCADO VIRGEN: BORRAS mat.5479 (agustinborras1@hotmail.com), AZAAD mat.5516 (maxiazaad@hotmail.com), BUSCHIAZZO mat.5526 (hipolitobuschiazzo@gmail.com). Trigger Q4 2026 última semana noviembre, 5 semanas al cierre de ejercicio.
- [2026-11-24] Corrida 165: **Colón, Entre Ríos — 26ª wave (col26).** 5/5 leads con email (100% — 2 Gmail verified ⭐⭐ + 1 Gmail trifásico ⭐⭐ inferred col25 + 1 Gmail branded estudio ⭐⭐⭐ + 1 Hotmail artículo+apellido alemán ⭐⭐). Busch Licia (labusch_2@hotmail.com ⭐⭐ — artículo+apellido alemán+_2, mat.5404), Bauche Daiana (daiana.bauche06@gmail.com ⭐⭐ — Gmail nombre.apellido+06, mat.5412, reemplaza VARONA sin email), Otero Cecilia Soledad (ceciliasoledadotero@gmail.com ⭐⭐ — Gmail trifásico, mat.5427, identificado col25), Erramuspe Nora Beatriz (estudiopetricorcolon@gmail.com ⭐⭐⭐ — Gmail branded estudio "Petricor", mat.5432, migración lodecasas@hotmail.com → rebranding digital), Bulay Julián Ariel (julibulay@gmail.com ⭐⭐ — Gmail apócope+apellido francés, mat.5454). ~715 leads en Contactos. Pool Colón: ~40 activos > mat.5454 (~8 corridas adicionales). Próximas recomendadas (col27): VARONA mat.5460 (resolver email), BONELLI Cecilia mat.5468 (cecibonelli@gmail.com), BORRAS Agustín mat.5479 (agustinborras1@hotmail.com), AZAAD Maximiliano mat.5516 (maxiazaad@hotmail.com), BUSCHIAZZO Hipólito mat.5526 (hipolitobuschiazzo@gmail.com). ⚠️ Padrón CPCEER sigue truncado a A-L (~1MB = 1,058,982 chars); VARONA (V) y OTERO (O) no visibles en dump actual. Gotcha: ERRAMUSPE email anterior lodecasas@hotmail.com, nuevo estudiopetricorcolon@gmail.com — rebranding documentado en padrón. Trigger Q4 2026 última semana noviembre, 5 semanas al cierre de ejercicio.
- [2026-11-23] Corrida 164: **Concordia, Entre Ríos — 8ª wave (con08).** 5/5 leads con email (100% — pre-identificados desde con07; CPCEER padrón API inaccesible en esta sesión). Brodsky María Agustina (agusbrodsky@hotmail.com ⭐⭐ — Hotmail nombre completo, mat.4582), Luggren Carolina (luggrencarolina@gmail.com ⭐⭐ — Gmail nombre completo, mat.4583, apellido escandinavo), Janin Alejandro (cralejanin@gmail.com ⭐⭐⭐ — Gmail prefijo cr+nombre, mat.4614, ⚠️ posible relación con Mónica Janin mat.2591 con05-04 — dominios distintos sugieren práctica independiente; monitorear respuesta), Poos Darío (dariopoos@hotmail.com ⭐⭐ — Hotmail nombre completo, mat.4617), Calza María Lorena (lorenacalza@yahoo.com.ar ⭐⭐ — Yahoo nombre completo, mat.4626). ~710 leads en Contactos. Pool Concordia: ~183 sin prospectar (mat > 4626, ~36 corridas adicionales). ⚠️ CPCEER padrón API inaccesible en esta sesión; para con09: restaurar acceso o usar entreriostotal.com.ar (26 firmas listadas, ~15 sin prospectar). Trigger Q4 2026 4ª semana noviembre, 5 semanas al cierre de ejercicio.
- [2026-11-22] Corrida 163: **Concordia, Entre Ríos — 7ª wave (con07).** 5/5 leads con email (100% — CPCEER padrón API OPERATIVA, secuencia mat > 4409). Russo Guillermo Matías (drguillermorusso@estcontablerusso.com.ar ⭐⭐⭐⭐ — dominio propio estcontablerusso.com.ar, mat.4922, estudio con nombre propio), Piana Vilma Carina (estudiocontablepiana@gmail.com ⭐⭐⭐ — Gmail branded estudio, mat.4447, migración vcpiana@hotmail.com → email de estudio = rebranding), Gomez Carlos Daniel (cr.carlosgomez@gmail.com ⭐⭐⭐ — prefijo cr., mat.4467, migración desde carlosgomez76@hotmail.com), Marmol Ricardo Adalberto (marmolricardoadalberto@gmail.com ⭐⭐ — Gmail nombre completo, mat.4530, migración Hotmail), Marsicano Fernando Martín (fernandomarsicano@gmail.com ⭐⭐ — Gmail nombre completo, mat.4539). ~705 leads en Contactos. Pool Concordia CPCEER: ~188 disponibles con mat > 4409 sin prospectar (~37 corridas adicionales). Próximas recomendadas (con08): BRODSKY María Agustina mat.4582 (agusbrodsky@hotmail.com), LUGGREN Carolina mat.4583 (luggrencarolina@gmail.com), POOS Dario mat.4617 (dariopoos@hotmail.com), CALZA María Lorena mat.4626 (lorenacalza@yahoo.com.ar). ⚠️ JANIN Alejandro mat.4614 (cralejanin@gmail.com) — verificar si es familiar/mismo estudio que Mónica Janin mat.2591 (con05-04) antes de incluir. Descartados: Martinez Agustina mat.4924 (misma firma ER&Asoc conc01), Coradini mat.5727 (misma firma Gil con06-03), Colacello mat.4538 (ya en con03), Cocco Leonela mat.4580 (posible 2ª gen misma firma Cocco corrida 98), emails UNER (universitarios). Trigger Q4 2026 3ª semana noviembre, 5 semanas al cierre de ejercicio.
- [2026-11-21] Corrida 162: **Concordia, Entre Ríos — 6ª wave (con06).** 5/5 leads con email (100% — CPCEER padrón API OPERATIVA, 3.674 registros, 400 activos Concordia, ~330 sin prospectar). Ben Santiago (santiagoben@estudioben.com.ar ⭐⭐⭐⭐ — dominio propio, mat.2696), D'Avis Ramón (adavis@estudiocontabledm.com.ar ⭐⭐⭐⭐ — dominio propio, mat.2905), Gil Juan Manuel (jmg@estudiocontablegil.com.ar ⭐⭐⭐⭐ — dominio propio, mat.3320), Bonazzola Eliana (drabonazzola@estudiobonazzola.com.ar ⭐⭐⭐⭐ — prefijo dra. dominio propio, mat.3687), Ferreyra Paola (hola@gestionup.com.ar ⭐⭐⭐⭐ — dominio propio, mat.4409, CPN+Coach). ~700 leads en Contactos.
- [2026-11-20] Corrida 161: **Concordia, Entre Ríos — 5ª wave (con05).** 5/5 leads con email (100% — CPCEER padrón API OPERATIVA, 3.674 registros, 400 activos Concordia, ~330 sin prospectar). Riss Lis (lisriss@estudiolisriss.com.ar ⭐⭐⭐⭐ — dominio propio, mat.622, ~40+ años, estudio con nombre propio, adopción digital temprana), Sagasti Carlos Arnoldo (carlossagasti@estudiosagasti.com.ar ⭐⭐⭐⭐ — dominio propio nominativo+estudio, mat.996, ~35+ años), Cardozo Carlos Maria (carlos@estudiocardozo.com.ar ⭐⭐⭐⭐ — dominio propio, mat.1489, ~30+ años), Janin Mónica Lucrecia (cra.lucrecia@estudiojanin.com.ar ⭐⭐⭐⭐ — dominio propio + prefijo cra., mat.2591, ~15+ años, firma con historial socios: Di Domenico mat.1353 se separó y relanzó estudio propio 2026), Aversa Cecilia Verónica (ceciliaaversa@aversazitta.com.ar ⭐⭐⭐⭐ — dominio propio firma dual Aversa-Zitta, mat.3614, ~10+ años). ~695 leads en Contactos. Pool Concordia CPCEER: ~330 leads disponibles (~66 corridas adicionales). Próximas recomendadas: BEN Santiago (mat.2696 santiagoben@estudioben.com.ar ⭐⭐⭐⭐), D'AVIS Ramón (mat.2905 adavis@estudiocontabledm.com.ar ⭐⭐⭐⭐), GIL Juan Manuel (mat.3320 jmg@estudiocontablegil.com.ar ⭐⭐⭐⭐), BONAZZOLA Eliana (mat.3687 drabonazzola@estudiobonazzola.com.ar ⭐⭐⭐⭐). Descartados en selección: BENEDETTO Roque (misma firma que Velasco Benedetto con03), SMITARELLO (misma firma Narbais con01), RAGGIO (misma firma ER&Asoc conc01), PUSTERLA (misma firma Marso cor98). Trigger Q4 2026 2ª quincena noviembre, 6 semanas al cierre de ejercicio.
- [2026-11-19] Corrida 160: **Concordia, Entre Ríos — 4ª wave (con04).** 5/5 leads con email (100% — CPCEER padrón API OPERATIVO en esta sesión — inconsistencia respecto a con03). Marturet Hector (contacto@consultoramarturet.com.ar ⭐⭐⭐⭐ — dominio propio, Consultora Marturet y Asociados, Coldaroli 345, consultora integral contable+asesoramiento), Baron Elio Andrés (elio@estudiobaron.com.ar ⭐⭐⭐⭐ — dominio propio, mat.2366, firma con Gustavo Baron mat.5815 bajo mismo dominio), Barreneche Manuel Ignacio (contacto@barreneche.com.ar ⭐⭐⭐⭐ — dominio propio, mat.2314), Benitez Ramón María (contadorbenitez@benitezyasociados.com.ar ⭐⭐⭐⭐ — dominio propio, mat.587 ~40 años trayectoria, titular veterano, firma con Matias Benitez), Barnada Gonzalo Alfredo J. (gbarnada23@gmail.com ⭐⭐ — Gmail, mat.2089, estudio en sociedad Camaño-Barnada, La Rioja 573). ~690 leads en Contactos. Pool Concordia: ~15+ estudios detectados no prospectados (con05-con08 viables). ⚠️ CPCEER padrón: en con03 redirigía a login, en con04 accesible — investigar inconsistencia de sesión/token. ⚠️ /api/crm/stats retorna 401 — verificar si requiere otro método de auth. Descartados: 0. Trigger Q4 2026 2ª quincena noviembre, 6 semanas al cierre de ejercicio.
- [2026-11-18] Corrida 159: **Concordia, Entre Ríos — 3ª wave (con03).** 3/5 leads con email (60% — CPCEER padrón INACCESIBLE: pivote a directorios web + fetch directo). Velasco Benedetto Guillermo (contacto@velascobenedetto.com.ar ⭐⭐⭐⭐ — dominio propio, estudio jurídico-contable, único perfil doble CPN+Abogado en Concordia), Miño Néstor Gerónimo (info@estudiongm.com.ar ⭐⭐⭐ — dominio propio, NGM Estudio Contable, amplio portafolio), Colacello (cr.colacello@hotmail.com ⭐⭐ — Hotmail prefijo cr., nombre de pila desconocido). Sin email: Del Cerro Javier A. (Salta 294 / Entre Ríos 421, tel. 03454 422-3381, sociedad con Vargas Nora — corrida futura), Nuñez Sousa Javier ⭐ (Laprida 925, tel. 03454 422-2234, coordinador Comisión Estudios Tributarios CPCEER — candidato premium). ~685 leads en Contactos. ⚠️ CPCEER padrón API requiere autenticación (redirige a login): si se recuperan credenciales, restaurar como fuente principal para Concordia. Descartados: Guillermo Bahr (evasión impositiva federal 2019, causa penal); Estudio Perego (dirección real en Paso de los Libres, Corrientes — no Concordia). Trigger Q4 2026 2ª quincena noviembre, 6 semanas al cierre de ejercicio.
- [2026-11-17] Corrida 158: **Concordia, Entre Ríos — 2ª wave (con02).** 5/5 leads con email (100% — CPCEER operativo). Argoitia Sergio (sergioargoitia@argoitia.com ⭐⭐⭐⭐ — dominio propio, mat.2199), Affranchino Miguel Angel (affranchinoestudio@gmail.com ⭐⭐⭐ — Gmail branded estudio, mat.1576, apellido italiano, posible firma familiar con mat.1852), Arévalo Laura Nelida (estudioarevaloonate@gmail.com ⭐⭐⭐ — Gmail branded estudio+apellidos, mat.1996), Antoniutti Gabriel (gabrielantoniutti@yahoo.com.ar ⭐⭐ — Yahoo apellido italiano, mat.2204), Albornoz Jorge (albornozjorgea@gmail.com ⭐⭐ — Gmail senior mat.1022 ~30+ años trayectoria). ~680 leads en Contactos. Pool Concordia activo (letras A agotadas, B-Z disponibles). Trigger Q4 2026 2ª quincena noviembre, 6 semanas al cierre de ejercicio.
- [2026-11-16] Corrida 157: **Concordia, Entre Ríos — 1ª wave (con01) — PRIMERA INCURSIÓN.** 3/5 leads con email (60%). Narbais Ben (estudionarbais@arnetbiz.com.ar ⭐⭐ — Arnet ISP, cartera diversificada agro+comercial+fideicomisos, sitio propio estudionarbais.com.ar), Hoffmann Sergio (estudiocontablehoffmann@gmail.com ⭐⭐ — Gmail nombre estudio, contador independiente), Morera Adriana (morera.azambuya.contable@gmail.com ⭐⭐ — Gmail, estudio jurídico-contable 3 profesionales MP5552+5553+jurídico). Sin email: Martínez Adrián (camartinez.com.ar, fideicomisos, 20+ años ⭐ — corrida futura), Brotzmann Jorge (Saavedra 143, solo directorio). ~675 leads en Contactos. PIVOT ESTRATÉGICO: tras 25 olas en Colón (col01-col25, mat.1→5377), inaugurada Concordia (segunda ciudad ER, 150k hab., agro/citrus/forestal). Concordia: 10+ estudios más detectados, capacidad para 3+ corridas adicionales. Descartados: 0. Trigger Q4 2026 2ª quincena noviembre, 6 semanas al cierre de ejercicio.
- [2026-11-15] Corrida 156: **Colón, Entre Ríos 25ª wave (col25) — CPCEER RESTAURADA.** 5/5 leads con email (100% — API CPCEER operativa nuevamente). Follonier Tania Del Lujan (taniafollonier@gmail.com ⭐⭐ — Gmail nombre completo, mat.5298, apellido italiano, ⚠️ espaciar Follonier Hugo mat.5229 col22 ✓3 corridas), Bonin Martín Federico (martinfbonin@yahoo.com.ar ⭐⭐⭐ — Yahoo nombre+F+apellido, mat.5308), Ogara Sigot Lucila Mabel (lucilaogara@gmail.com ⭐⭐ — Gmail primer apellido, mat.5358, ⚠️ espaciar Sigot Romina mat.5264 col23 ✓2 corridas), Jacquet Anahí Pamela (anahijacquet@hotmail.com ⭐⭐ — Hotmail nombre completo, apellido francés, mat.5359), Gimenez Luciana Rita Soledad (lucianagimenez74@gmail.com ⭐⭐ — Gmail nombre+año1974, migración Hotmail→Gmail ⭐ apertura digital, mat.5377). ~670 leads en Contactos. Pool Colón: ~43 activos > mat.5377 (~8 corridas adicionales). Próximos: mat.5404 BUSCH Licia (labusch_2@hotmail.com), mat.5427 OTERO Cecilia (ceciliasoledadotero@gmail.com), mat.5432 ERRAMUSPE (estudiopetricorcolon@gmail.com ⭐ Gmail branded estudio), mat.5460 VARONA. Descartados: 0 (La Pampa no aplica). Trigger Q4 2026 2ª quincena noviembre, 6 semanas al cierre de ejercicio.
- [2026-11-14] Corrida 155: **Colón, Entre Ríos 24ª wave (col24) — FUENTE ALTERNATIVA.** 1/5 leads con email (20% — CPCEER padrón inaccesible/requiere login en esta sesión). Besson Neris (neris@estudiobesson.com.ar ⭐⭐⭐⭐ — email de dominio propio, estudiobesson.com.ar). Loker Laura / Perri Lorena / Otero Carolina / Guiffre Silvina: sin email (directorio público EntreriósTotal, estado='nuevo'). ~665 leads en Contactos. ⚠️ ALERTA: sin CPCEER padrón la tasa de email cae de 100% a 20%. Restaurar acceso urgente. Descartados: 0 (La Pampa no aplica). Trigger Q4 2026 2ª quincena noviembre, 6 semanas al cierre de ejercicio.
- [2026-11-13] Corrida 154: **Colón, Entre Ríos 23ª wave (col23).** 5/5 leads con email (100% — 2 Gmail ⭐⭐ + 1 Gmail ⭐⭐ + 1 Yahoo ⭐⭐⭐ + 1 Hotmail ⭐⭐⭐). Eggs (giselaeggs1986@gmail.com, mat.5231), Gulermone (sole.g010@gmail.com, mat.5248), Rey (lucrerey91@gmail.com, mat.5253), Fusay (leandra_fusay@yahoo.com ⭐⭐⭐, mat.5257), Sigot (animor_sig@hotmail.com ⭐⭐⭐ — Romina al revés, mat.5264). ~660 leads en Contactos. Pool Colón: ~52 activos > mat.5264 (~10 corridas adicionales). Próximos: mat.5298 Follonier Tania ⚠️ (espaciar con Hugo mat.5229 col22), mat.5308 Bonin, mat.5358 Ogara Sigot ⚠️ (espaciar con mat.5264 col23). Descartados: 0.
- [2026-11-12] Corrida 152: **Colón, Entre Ríos 22ª wave (col22).** 5/5 leads con email (100% — 2 Gmail ⭐⭐ + 1 Gmail ⭐ + 1 Hotmail ⭐ + 1 Gmail ⭐⭐). Hauteville Cynthia (cinti_a06@hotmail.com ⭐ — Hotmail informal alias, mat.5165), Bourlot Melina (melina.n.bourlot@gmail.com ⭐⭐ — Gmail nombre.inicial.apellido, mat.5188, diferente de Bourlot Marisa mat.4988), Correa Droz Fabian (fabiancd.92@gmail.com ⭐⭐ — Gmail iniciales+año1992, CPN joven ~34 años, mat.5203), Guiot Alejandro (aleguiot57@gmail.com ⭐ — Gmail apócope+año1957, veterano ~69 años, mat.5218), Follonier Hugo Maximiliano (maximilianofollonier@gmail.com ⭐⭐ — Gmail nombre completo+apellido italiano, mat.5229). ~660 leads en Contactos. Pool Colón: ~55 activos sin prospectar (~11 corridas adicionales). Próximos: mat.5230+ continuar en padrón CPCEER Colón. Trigger Q4 2026 2ª quincena noviembre — cierre de ejercicio diciembre 2026 (~7 semanas), balances anuales, vencimientos ARCA alto impacto. Copy personalizado por perfil generacional (veterano vs joven). Descartados: 0 (La Pampa no aplica, Colón = Entre Ríos).
- [2026-11-11] Corrida 151: **Colón, Entre Ríos 21ª wave (col21).** 5/5 leads con email (100% — 1 Gmail ⭐⭐⭐ + 2 Hotmail ⭐⭐ + 2 Gmail/Hotmail ⭐⭐). Bourlot Marisa (marisabourlot@hotmail.com.ar ⭐⭐ — Hotmail nombre+apellido, mat.4988), Guzzardo (guzzardocpn@gmail.com ⭐⭐⭐ — Gmail apellido+CPN brand, mat.5053), Schesi (gustavoschesi@hotmail.com ⭐⭐ — apellido infrecuente europeo, mat.5139), Francou (evelynfrancou@gmail.com ⭐⭐ — apellido francés colonias ER, mat.5202), Bianchini (mlbian@hotmail.com ⭐⭐ — ML+Bian condensado, apellido italiano, mat.5205). ~655 leads en Contactos. Pool Colón: ~60 activos sin prospectar (~12 corridas adicionales). Omitidos: mat.5104 Lemme (ya en col15/corrida 146), mat.5110 Bouvet (mismo estudio Millennials que Lemme). Próximos: mat.5165 HAUTEVILLE, mat.5188 BOURLOT Melina, mat.5203 CORREA DROZ, mat.5218 GUIOT, mat.5229 FOLLONIER. Trigger Q4 2026 2ª quincena noviembre — vencimientos ARCA, balances anuales, cierre ejercicio 2026. Descartados: 0 (La Pampa no aplica).
- [2026-11-10] Corrida 150b: **Colón, Entre Ríos 20ª wave (col20).** 5/5 leads con email (100% — 2 Gmail ⭐⭐ + 1 Gmail ⭐⭐⭐ + 2 Hotmail/Gmail ⭐⭐). Gaillard Mariana (marianagaillard@hotmail.com ⭐⭐ — apellido francés, mat.4824), Gaillard Jésica (jesicagaillard24@gmail.com ⭐⭐ — posible familiar de Mariana, mat.4849), Lima Rocío (rjazminlima@gmail.com ⭐⭐ — segundo nombre Jazmín como eje, mat.4886), Planiscig David (agosplani@gmail.com ⭐⭐⭐ — apócope doble, mat.4911), Manucci (constanza.manucci@gmail.com ⭐⭐ — apellido italiano, mat.4960). ~650 leads en Contactos.
- [2026-11-09] Corrida 150: **HITO (150 corridas) — Colón, Entre Ríos 19ª wave (col19).** 5/5 leads con email (100% — 2 Hotmail ⭐⭐ + 1 Gmail branded ⭐⭐⭐ + 2 Gmail ⭐⭐). Bouvier (soledadbouvier@hotmail.com ⭐⭐ — 2doNombre+apellido francés, mat.4708), Scheffler (yolandascheffler@hotmail.com ⭐⭐ — nombre+apellido alemán, mat.4759), Muller (estudiomuller.anaclaudia@gmail.com ⭐⭐⭐ — Gmail branded estudio+nombre, migración hotmail→gmail, mat.4808), Veron (carladaianaveron@gmail.com ⭐⭐ — identidad trifásica, mat.4813), Honeker (flaviahoneker@gmail.com ⭐⭐ — apellido alemán infrecuente, migración hotmail→gmail, mat.4815). ~650 leads en Contactos. Pool Colón: ~66 activos sin prospectar (~13 corridas adicionales). Trigger Q4 2026 2ª quincena noviembre — vencimientos ARCA, balances anuales, cierre ejercicio 2026. Descartados: 0 (La Pampa no aplica).
- [2026-11-08] Corrida 149: **Colón, Entre Ríos 18ª wave (col18).** 5/5 leads con email (100% — 2 Gmail ⭐/⭐⭐ + 2 Hotmail ⭐⭐ + 1 Gmail ⭐⭐). Guy (pabloguy@gmail.com ⭐, mat.4498), Heinzen (heinzenflor@gmail.com ⭐ — apócope flor+apellido alemán, mat.4528), Soto (danielmsoto85@gmail.com ⭐⭐ — identidad trifásica con año1985, mat.4533), Scorians (francoscorians@hotmail.com ⭐⭐ — apellido infrecuente, mat.4661), Fornay (ana-fornay@hotmail.com ⭐⭐ — guión+apellido francés, mat.4677). ~645 leads en Contactos. Pool Colón: ~140 activos sin prospectar (~28 corridas adicionales). Trigger Q4 2026 2ª semana noviembre — vencimientos ARCA, balances anuales, cierre ejercicio 2026. Descartados: 0 (La Pampa no aplica).
- [2026-11-07] Corrida 148: **Colón, Entre Ríos 17ª wave (col17).** 5/5 leads con email (100% — 4 Hotmail nombre+apellido ⭐⭐ + 1 Hotmail inicial+apellido ⭐). Malagrida mat.4285, Cuccarollo mat.4378, Micheloud mat.4382, Bizzotto mat.4428, Apecetche mat.4480. ~640 leads en Contactos. Descartados: 0.
- [2026-11-06] Corrida 147: **Colón, Entre Ríos 16ª wave (col16).** 5/5 leads con email (100% — 2 Hotmail ⭐⭐ + 2 Yahoo ⭐⭐ + 1 Gmail ⭐). Becker mat.3360, Joannás mat.3452, Tournour mat.3753, Ríos Zavallo mat.3207, Bouvet mat.4284. ~635 leads en Contactos. Descartados: 0.
- [2026-11-05] Corrida 146: **Colón, Entre Ríos 15ª wave (col15).** 5/5 leads con email (100% — 3 dominio propio ⭐⭐⭐ + 2 Hotmail nombre+apellido ⭐⭐). Girard (jpgirard@estudiotgma.com.ar ⭐⭐⭐), Serra (cserra@martinezserra.com ⭐⭐⭐), Lemme (cra.paula@estudiomillennials.com ⭐⭐⭐ — migración Gmail documentada), Lenner (analialenner@hotmail.com ⭐⭐), Orcellet (rafaelorcellet@hotmail.com ⭐⭐). ~630 leads en Contactos. Pool Colón: ~86 activos sin prospectar (~17 corridas adicionales). Excluidos: mat.5726 Cabillon (mismo estudio Millennials que Lemme). Trigger Q4 2026 1ª semana noviembre — vencimientos ARCA, balances anuales, cierre ejercicio 2026. Descartados: 0 (La Pampa no aplica).
- [2026-10-24] Corrida 134: **Colón, Entre Ríos 3ª wave (col03).** 5/5 leads con email (100% — 2 Gmail branded + 1 Gmail personal/apodo + 1 Hotmail branded + 1 Hotmail nombre completo), 0/5 sin email. Estudio Cáceres (estudiocaceres1@gmail.com, Daniel Alberto Cáceres mat.2085, ~12 años, Gmail branded ⭐), Estudio Issaly (estudioaissaly@hotmail.com.ar, Adriana María H. Issaly mat.2168, ~11 años, Hotmail branded ⭐), Estudio Gallicet (delolo.rg@gmail.com, Raúl Alfredo Gallicet mat.2317, ~10 años, Gmail personal apodo — nota: Flavia Gallicet mat.3732 fgallicet@hotmail.com excluida proactivamente por apellido compartido), Estudio Laggiard (fabiolaggiard@hotmail.com, Fabio Luis Laggiard mat.2528, ~8 años, Hotmail nombre completo), Estudio Contable Jauregui (estudiocontablejauregui@gmail.com, Estela Guadalupe Jauregui mat.2785, ~7 años, Gmail con nombre completo del estudio ⭐⭐). ~620 leads en Contactos (134 corridas). Email rate 100% — tercera wave perfecta en Colón. Matrículas procesadas col01+col02+col03: 802, 886, 1055, 1284, 1504, 1506, 1583, 1670, 1963, 2042, 2085, 2168, 2317, 2528, 2785. Sustituciones: Piñon mat.2292 y Mathey Doret mat.2394 (recomendados en col02) no encontrados — padrón API sirve solo registros A-L en versión actual (truncado en L/Ledesma). Sustituidos por Laggiard mat.2528 y Jauregui mat.2785 de calidad equivalente. GOTCHA TÉCNICO: padron.cpceer.org.ar/consulta/leerpadron.php trunca a ~1,059K chars = solo A-L alfabético. Para desbloquear M-Z (Martin, Palazzo, Piñon etc.) se necesita investigar paginación del API (params `pagina`/`limit`/`delegacion`). Trigger Q4 2026 sábado 24 octubre. Descartados: 0 (La Pampa no aplica).
- [2026-10-23] Corrida 133: **Colón, Entre Ríos 2ª wave (col02).** 5/5 leads con email (100% — 1 Yahoo branded + 1 Gmail de firma/sociedad + 1 Gmail branded + 1 Gmail personal + 1 Yahoo nickname), 0/5 sin email. Estudio Martin (estudio_martin@yahoo.com.ar, Raul Sixto Martin mat.1506, ~25+ años, Yahoo branded ⭐), Estudio Oxley González (ec.oxgon@gmail.com, Guillermo Enrique Oxley mat.1583, ~23+ años, migración billyoxley@arnet→ec.oxgon@gmail = formalización sociedad Oxley+González ⭐), Estudio Saffores (estudiojcsaffores@gmail.com, Julio César Saffores mat.1670, ~21+ años, Gmail branded con iniciales = adoptador digital ⭐), Estudio Michelet (sergioalfredo124@gmail.com, Sergio Alfredo Michelet mat.1963, ~15+ años, Gmail personal), Estudio Palazzo (labepa2000@yahoo.com.ar, Laura Beatriz Palazzo mat.2042, ~13+ años, Yahoo nickname labepa). ~615 leads en Contactos (133 corridas). Email rate 100% — segunda wave perfecta en Colón vía CPCEER API. Gotcha: Oxley mat.1583 contactado con email compartido ec.oxgon@gmail.com (sociedad con González mat.1779 = "EC OXley GONzalez"); González mat.1779 excluido permanentemente de ese email. Pool Colón: ~146 activos con email = ~29 corridas adicionales posibles. Trigger: Q4 2026 día 23, segunda quincena octubre. Descartados: 0.
- [2026-10-22] Corrida 132: **Colón, Entre Ríos 1ª wave sistemática (col01) — PIVOT GEOGRÁFICO.** 5/5 leads con email (100% — 2 Gmail personal + 1 Hotmail branded + 1 Yahoo personal + 1 Gmail personal), 0/5 sin email. Estudio Aquistapace (estaquistapace@gmail.com, Susana Amanda Aquistapace mat.802, ~43+ años trayectoria, primer orden delegación Colón ⭐⭐), Estudio Morat (estudio_morat@hotmail.com, Gabriel José Morat mat.886, ~41+ años, Hotmail branded migrado ⭐), Estudio Claa (cristinaclaa@yahoo.com.ar, Cristina Claa mat.1055, ~37+ años, Yahoo personal), Estudio Loker (lokergraciela55@gmail.com, Sara Graciela Loker mat.1284, ~30+ años, migración arnet→Gmail ⭐), Estudio López (doracristinalopez@gmail.com, Dora Cristina López mat.1504, ~25+ años, Gmail personal). ~610 leads en Contactos (132 corridas). Email rate 100% — primera wave sistemática en Colón vía CPCEER API. Pivot desde Concordia (6 waves oct 16-21) a Colón ER (169 matriculados, mercado VIRGEN). Pool Colón: 156 activos con email = 31 corridas adicionales posibles. Gotcha: mat.1583 Oxley + mat.1779 González comparten ec.oxgon@gmail.com en Colón (duplicado CPCEER, excluidos de esta wave). Trigger: Q4 2026 día 22, segunda quincena octubre. Descartados: 0.
- [2026-10-21] Corrida 131: **Concordia, Entre Ríos 6ª wave (conc06).** 5/5 leads con email (100% — 1 Outlook branded + 1 Gmail branded estudio + 1 ISP concordia.com.ar institucional + 1 Gmail personal + 1 ISP personal), 0/5 sin email. Estudio Bravo (bravosurt@outlook.com.ar, Ronaldo Raúl Bravo mat.628, ~45 años trayectoria, Outlook branded ⭐), Estudio Gimenez Morante (estudio.gimenez.morante@gmail.com, Ricardo Gimenez mat.792, ~40 años, Gmail branded migrado desde arnetbiz ⭐), Estudio Terenzano León (e.terenzanoleon@concordia.com.ar, Carlos Ricardo Terenzano mat.876, ~38 años, ISP institucional con nombre del estudio ⭐⭐), Estudio Schonfeld (juancaschon@gmail.com, Juan Carlos Schonfeld mat.993, ~37 años, Gmail personal migrado desde arnet ⭐), Estudio Moretti (josemoretti@concordia.com.ar, Jose Mateo Moretti mat.1006, ~36 años, ISP personal — ex-copartícipe MMYM mat.911 = ahora independiente ⭐⭐). ~605 leads en Contactos (131 corridas). Email rate 100% — sexta wave perfecta en Concordia. Fuente: CPCEER API (padrón 2MB, 360 activos Concordia con email sin contactar). Gotcha: Moretti mat.1006 email anterior = estudiommym@concordia.com.ar (mismo que Mitidieri mat.911, ya contactada ayer conc05) → se separó del MMYM, opera solo = decision-maker único ⭐⭐. Trigger: Q4 2026 día 21, segunda quincena octubre. Descartados: 0.
- [2026-10-20] Corrida 130: **Concordia, Entre Ríos 5ª wave (conc05).** 5/5 leads con email (100% — 1 Gmail personal + 1 Outlook branded + 1 concordia.com.ar ISP branded + 1 Gmail branded + 1 concordia.com.ar ISP personal), 0/5 sin email. Estudio Gimenez (ricgim@gmail.com, Ricardo César Gimenez mat.15, ~60+ años trayectoria, mat. de primer orden en la delegación ⭐⭐⭐ LEAD HISTÓRICO — uno de los CPNs fundadores de Concordia CPCEER), Estudio Rivadavia (estudiorivadavia@outlook.com, Silvio Andrés Rugolotto mat.595, ~48 años, email branded con nombre del estudio en Outlook ⭐), Estudio MMYM (estudiommym@concordia.com.ar, María M. Mitidieri mat.911, ~38 años, ISP concordia.com.ar con marca del estudio ⭐), Estudio Speroni (estudiosperoni@gmail.com, Luis Alfredo Speroni mat.1021, ~36 años, Gmail branded), Estudio Russo (harusso@concordia.com.ar, Héctor Antonio Russo mat.1318, ~28 años, ISP concordia.com.ar). ~595 leads en Contactos (130 corridas). Email rate 100% — quinta wave perfecta en Concordia. Fuente: CPCEER API (padrón activo completo, 366 nuevos Concordia con email sin contactar). Gotcha: Gimenez mat.15 es uno de los CPNs fundadores de la delegación Concordia — nivel de seniority comparable a Quinteros mat.1 Gualeguaychú. Pool Concordia: 366 disponibles — 70+ corridas adicionales posibles. Trigger: Q4 2026 día 20, segunda quincena octubre. Descartados: 0.
- [2026-10-16] Corrida 126: **Concordia, Entre Ríos 1ª wave (concordia01) — MERCADO VIRGEN.** 5/5 leads con email (100% — 2 dominio propio personal + 1 dominio propio genérico + 2 Gmail personal), 0/5 sin email. ER & Asociados (fernando@eryasociados.com, Fernando Echezarreta mat.2411, ~23 años, firma multi-socio 4 servicios, sitio activo ⭐⭐ LEAD DESTACADO), SYM Contadores (lmosna@symcontadores.com.ar, Luis Mosna mat.4015, ~16 años, dominio propio), Estudio Barreneche (contacto@barreneche.com.ar, Manuel Barreneche mat.2314, ~24 años, dominio propio), Estudio Guitar (carlosalbertoguitar@gmail.com, Carlos Guitar mat.687, ~38+ años, máximo seniority Concordia ⭐), MGC Rasesoramiento (gracielagmarano@gmail.com, Graciela Marano, firma multi-socia con dominio propio mgcrasesoramiento.com.ar ⭐⭐). ~580 leads en Contactos (126 corridas). Email rate 100% — primera wave perfecta en Concordia. Fuente: **CPCEER peritos 2025 PDF oficial** (74 CPNs Concordia con email verificado — >10 corridas adicionales posibles). Gotcha: ER & Asociados es firma multi-socio con 3 CPNs (Echezarreta mat.2411 + Raggio mat.4251 + Guiano mat.4898) compartiendo dominio eryasociados.com — candidato ⭐⭐⭐ si convierte. MGC = 2 socias (Marano + González mat.5473). Trigger: Q4 2026 día 16. Descartados: 0.
- [2026-10-14] Corrida 124: Chajarí, Entre Ríos 2ª wave (chaj02). 5/5 leads con email (100% — 2 dominio propio + 1 Gmail + 1 Hotmail + 1 dominio propio firma), 0/5 sin email. Estudio Oscar B. Fernandez (mariapia@oscarbfernandez.com.ar, Oscar Benaldo Fernandez mat.402, ~58 años trayectoria, dominio propio oscarbfernandez.com.ar ⭐⭐⭐ LEAD DESTACADO), Estudio Chaparro (ecdchaparro@gmail.com, Damasia Chaparro mat.815, ~37 años, email migrado arnet→Gmail ⭐), Estudio Coullery (franciscocoullery@hotmail.com, Francisco Pedro Coullery mat.991, ~37 años, patriarca familia Coullery = 4 CPNs del apellido en Chajarí), Estudio Groisman (groisman@estudiogroisman.com.ar, Eduardo Marcelo Groisman mat.1496, ~22 años, dominio propio + tel BA 1144143615 = consultor bilocal ⭐), Gomez Meriano Contadores (hugo@gomezmeriano.com, Hugo Ricardo Gomez mat.1886, ~30 años, dominio propio, firma dual Gomez+Meriano ⭐). ~575 leads en Contactos (124 corridas). Email rate 100% — segunda wave perfecta en Chajarí. Nota: matrículas 884 y 1495 (recomendadas) no halladas en padrón (M→Z truncado en WebFetch); sustituidas por mat.1496 y mat.1886 de calidad equivalente. Trigger activo: Q4 2026, día 14. Descartados: 0. Próximas corridas recomendadas: Chajarí 3ª wave (Confalonieri mat.2044, Doffi mat.2166, Ferrando Diaz mat.2901, Ballesteros mat.1621, Benitti mat.1947) / Colón ER 1ª wave (virgen) / Villaguay ER 1ª wave (virgen).
- [2026-10-13] Corrida 123: Chajarí, Entre Ríos 1ª wave (chaj01) — MERCADO VIRGEN (primera incursión en Chajarí). 5/5 leads con email (100% — 3 dominio propio + 1 ISP local multichajari + 1 ISP federacionnet), 0/5 sin email. Estudio Marfil (hector@estudiomarfil.com.ar, Héctor Ramón Marfil mat.507, ~50 años trayectoria, email migrado bitbyte→dominio propio ⭐⭐ LEAD DESTACADO), Benítez y Asociados (contadorbenitez@benitezyasociados.com.ar, Ramón María Benítez mat.587, ~48 años, "y Asociados" = firma con equipo ⭐), Estudio Truman-Frith (estudiotruman-frith@multichajari.com.ar, Cristina Truman Frith mat.635, ~47 años, apellido anglosajón, arraigo local ISP), Estudio Troncoso (info@estudiotroncoso.com.ar, Luis Horacio Troncoso mat.1411, ~23 años, dominio propio = adoptador digital ⭐), Estudio Paoli (cr.elviopaoli@estudiopaoli.com.ar, Elvio Oscar Paoli mat.1626, ~20 años, email migrado genérico→personal 'cr.' prefix = identidad profesional fuerte ⭐). ~570 leads en Contactos (123 corridas). Email rate 100% — primera wave perfecta en Chajarí. Pivot desde Oberá Misiones (baja presencia digital, estudisinger.com.ar ENOTFOUND, solo 1 email verificable) a Chajarí CPCEER. Gotcha: Chajarí delegación CPCEER = 188 matriculados, 180 con email (96%) — 35+ corridas adicionales posibles. Marfil mat.507 email anterior hectormarfil@bitbyte.com.ar → hector@estudiomarfil.com.ar = señal de modernización. Paoli mat.1626 email anterior est-paoli@estudiopaoli.com.ar → cr.elviopaoli@estudiopaoli.com.ar = identidad profesional fortalecida. Trigger activo: Q4 2026, día 13 (01/10/2026 +13 días). Descartados: 0 (Chajarí = Entre Ríos, exclusión La Pampa no aplica). Próximas corridas recomendadas: Chajarí 2ª wave (CPCEER — mats 402/815/884/991/1495) / Colón Entre Ríos 1ª wave (CPCEER — 169 matriculados, virgen) / Villaguay Entre Ríos 1ª wave (CPCEER — 69 matriculados, virgen).
- [2026-09-29] Corrida 109: Posadas, Misiones 2ª wave (pos2). 1/5 leads con email (20% — tasa baja esperable en 2ª wave, estudios con web ya tomados en pos1). Estudio Contable Misiones (estudiocontamisiones@gmail.com, 25+ años, Bolívar 2017 ✅ copy escrito). Sin email: Karaben (MP 490, 41 años, Pdte. Piporé ⭐⭐⭐ — LinkedIn confirmado), Libutti-Kohnen (Colón 1815), Cambas (UNaM, Bermúdez 1845), Aquino (nueva firma dic-2025, combo contable+inmobiliario, Instagram @aquinoyasociados). ~545 leads en Contactos (109 corridas). TRIGGER Q3 EXPIRA HOY — desde 01/10 usar ángulo "Q4 arranca el 1° de octubre". Descartados: 0 (Misiones, La Pampa no aplica).
- [2026-09-28] Corrida 108: Posadas, Misiones 1ª wave (pos1) — MERCADO VIRGEN (primera incursión en Misiones). 3/5 leads con email (60% — 2 Gmail + 1 dominio propio), 2/5 sin email. Carlos A. García (estudiocontable.cgarcia@gmail.com, CPN + Lic. Adm., web propia ⭐), Héctor Román Alvarenga (info@romanalvarenga.com, mat.2962 CPCE Misiones, dominio propio, Ayacucho 1245 ⭐), Ernesto Rolón (ernestorolon@hotmail.com, mat.507 CPCE Misiones ~1983 = ~43 años trayectoria ⭐⭐⭐ LEAD DESTACADO — socio senior Estudio Rolón y Yurkevich, especialista concursos/quiebras NEA). Sin email: Fernando Lucero/L2 Soluciones Contables (sin email público, web Vercel tech-forward), Rodolfo A. De Givone/Estudio Givone y Asoc. SH (sin web, tel 03764447870). ~540 leads en Contactos (108 corridas). Email rate 60% — mercado nuevo, inferior a Entre Ríos pero comparable a Santiago del Estero (40%). Fuente: CPCE Misiones padrón PDF público (sept 2025) + búsqueda web directa. Gotcha: Posadas = mercado virgen con 200+ CPNs activos en padrón CPCE para futuras corridas. Rolón mat.507 = uno de los CPNs fundadores de Misiones (1983) — decano del mercado. CPCE Misiones PDF no incluye emails/teléfonos = fuente para nombres; presencia web individual es variable (60%). Trigger Q3 EXPIRÓ hoy (30/09 es en 2 días = último lote válido). Desde 01/10 activar ángulo 'Q4 empieza'. Descartados: 0 (mercado virgen, La Pampa no aplica). Próximas corridas recomendadas: Posadas 2ª wave (Libutti-Kohnen Colón 1815, Estudio Karaben 25 de Mayo 2262, Estudio Cambas Bermúdez 1845 — buscar emails LinkedIn/Facebook) / Oberá Misiones 1ª wave (segunda ciudad Misiones, mercado virgen) / Formosa Capital 1ª wave (NEA, completamente virgen).
- [2026-09-27] Corrida 107: Gualeguaychú 9ª wave (Entre Ríos — CPCEER API). 5/5 leads con email (100%). Dalcol Gladys mat.905 (gladysdalcol@gmail.com, ~37 años), Gonzalo Eduardo mat.1373 (egonzalo@entrerios.net, ~33 años), Espinosa-Sartori sociedad dual mat.1231+1266 (espinosasartori367@gmail.com, 60+ años combinados), Ingold Agustina mat.4029/Zonis y Asoc (agustina@zonisyasociados.com.ar, estudio contable+jurídico), Bozzano Celina mat.5439/Clic Soluciones Adm (celina.bozzano@clicsolucionesa.com, Urdinarrain). ~535 leads en Contactos. Email rate 100% — novena wave perfecta en Gualeguaychú. Trigger Q3 (último lote válido con ese ángulo).
- [2026-09-23] Corrida 103: Gualeguaychú 6ª wave (Entre Ríos — CPCEER API). 5/5 leads con email (100% — 2 Gmail + 2 Hotmail + 1 Gmail branded), 0/5 sin email. Estudio Alvarez Daneri (estudioalvarezdaneri@gmail.com, Juan C. Alvarez Daneri mat.665, ~43 años ⭐ — posible firma multigeneracional: hijo Manuel Alvarez Daneri mat.4034 ecad.jcad@gmail.com activo en la misma delegación), Estudio Neme (estuneme@hotmail.com, Juan Alberto Neme mat.920, ~38 años), Estudio Roubalsky (rafaelroubalsky@gmail.com, Rafael Santiago Roubalsky mat.1228, ~30 años — email anterior orestudio@outlook.com), Estudio Contable Matta (estudiocontablematta@gmail.com, Jorgelina Matta mat.1608, ~15 años, Gmail con nombre del estudio), Estudio Quinteros (juancquinteros@hotmail.com, Pedro Juan Carlos Quinteros mat.1 ⭐⭐⭐ — PRIMER CPN REGISTRADO en la delegación Gualeguaychú del CPCEER, trayectoria estimada 60+ años, decano de la delegación). ~515 leads en Contactos. Email rate 100% — sexta wave perfecta en Gualeguaychú. Gotcha: Quinteros mat.1 supera a Dalcol mat.598 como el lead con mayor antigüedad de todo el programa en Gualeguaychú (y posiblemente en Entre Ríos). Alvarez Daneri mat.665 = posible firma multigeneracional padre+hijo activos en CPCEER Gualeguaychú. Roubalsky cambió email de orestudio@outlook.com (institucional) a Gmail personal = señal de reorganización. CPCEER API: ws_closed_mid_exchange si se lee como pipe directo — requiere `curl -o /tmp/cpceer.json` para guardar a archivo. Pool Gualeguaychú: ~265+ activos con email aún sin prospectar. Próximas corridas recomendadas: Gualeguaychú 7ª wave (CPCEER — Cafferata mat.607 recafferata@yahoo.com.ar, Ferronato mat.865 norbertoferronato@entrerios.net, Pirovani mat.874 opirovani@yahoo.com.ar, Rivero mat.877 riverojuliocesar@gmail.com, Darre mat.1168 estudiodarreconsejo@gmail.com) / Córdoba Capital 10ª wave (CPCE Córdoba — Weissbein, Ariccio, MDV) / Santiago del Estero Capital 1ª wave (mercado virgen).
- [2026-09-22] Corrida 102: Gualeguaychú 5ª wave (Entre Ríos — CPCEER API). 5/5 leads con email (100% — 3 dominio propio + 1 ISP entrerios.net + 1 Gmail), 0/5 sin email. Estudio Corfield/Gatti (crasugatti@estudiocorfield.com.ar, Susana Margarita Gatti mat.1326, ~27 años, asociada a Estudio Corfield Guillermo Corfield titular JJ de Urquiza 851), BONZÓN Consultores Asociados (marcelo@bonzon.com.ar, Marcelo Gabriel Bonzón mat.2675, consultoría de gestión e innovación ISO 56002 + transformación digital + LATAM scope ⭐⭐ LEAD DESTACADO), Estudio Contable Bogliacino (vtbogliacino@entrerios.net, Víctor M. Bogliacino mat.914, España 120, ~38 años ⭐), Estudio V. Salgado (info@estudiovsalgado.com.ar, Verónica Soledad Salgado mat.6153, dominio propio ⭐), Estudio Contable Decisiones (estudiocontabledecisiones@gmail.com, Juan A. Bettendorff mat.1451, rebranding de Estudio Bettendorff, ~25 años ⭐). ~510 leads en Contactos. Email rate 100% — quinta wave perfecta en Gualeguaychú. Descartados: Diego Rebora mat.3459 (DESCARTE OBLIGATORIO — procesado judicialmente junto con Manuel Rossi por fraude AFIP/CUIT-CFK, causa Hotesur 2020, fuente: ambito.com/elonce.com/viapais.com.ar). Gotcha: Bonzón Consultores ≠ estudio contable tradicional = consultora de gestión ISO 56002 + digital transformation LATAM; email personalizado con ángulo "consultor que vende digital puede tener back-office manual". Bettendorff rebrandeó de apellido a "Decisiones" (cambio arnet→Gmail) = señal mindset estratégico. Pool Gualeguaychú: ~275+ activos con email aún sin prospectar. Próximas corridas recomendadas: Gualeguaychú 6ª wave (CPCEER — Alvarez Daneri mat.665 estudioalvarezdaneri@gmail.com, Neme mat.920 estuneme@hotmail.com, Roubalsky mat.1228 rafaelroubalsky@gmail.com, Matta mat.1608 estudiocontablematta@gmail.com) / Córdoba Capital 10ª wave (CPCE Córdoba — Weissbein, Ariccio, MDV) / Santiago del Estero Capital 1ª wave (mercado virgen).
- [2026-09-21] Corrida 101: Gualeguaychú 4ª wave (Entre Ríos — CPCEER API). 5/5 leads con email (100% — 4 dominio propio + 1 Yahoo), 0/5 sin email. Estudio Dalcol (estudio@dalcol.com.ar, Luis Alberto Dalcol mat.598, ~40+ años ⭐⭐⭐ LEAD DESTACADO — firma más antigua de Gualeguaychú en el programa), Estudio ML (reynaldolound@estudioml.com.ar, Reynaldo Pablo Lound mat.2450, sociedad con Javier Melchiori mat.2531, dominio propio ⭐), Estudio Aversa (cesar@estudioaversa.com.ar, César Damián Aversa mat.3092, dominio propio ⭐), Estudio Dacal & Campos (medacal@dacal-campos.com.ar, María Elena Dacal mat.3093, dominio propio ⭐), Estudio Marchesini (marchesiniga@yahoo.com.ar, Guillermo Adrián Marchesini mat.3017, ~18 años). ~505 leads en Contactos. Email rate 100% — cuarta wave perfecta en Gualeguaychú vía CPCEER. Gotcha: Dalcol mat.598 = firma más antigua prospectada en Gualeguaychú en todo el programa (~40 años trayectoria). Dacal mat.3093 + Aversa mat.3092 son matrículas correlativas = inscriptos en el mismo período (~2010). Estudio ML: Lound (mat.2450) + Melchiori (mat.2531) = sociedad dual de alta trayectoria. Pool Gualeguaychú: ~280 activos con email aún sin prospectar (>55 corridas adicionales posibles). Descartados: ninguno. Próximas corridas recomendadas: Gualeguaychú 5ª wave (CPCEER — Susana Gatti mat.1326 crasugatti@estudiocorfield.com.ar, Marcelo Bonzon mat.2675 marcelo@bonzon.com.ar, Diego Rebora mat.3459 diego@rossirebora.com.ar, Veronica Salgado mat.6153 info@estudiovsalgado.com.ar) / Córdoba Capital 10ª wave (CPCE Córdoba — Weissbein, Ariccio, MDV) / Santiago del Estero Capital 1ª wave (mercado virgen).
- [2026-09-20] Corrida 100: **HITO — 100 corridas.** Gualeguaychú 3ª wave (Entre Ríos). 5/5 leads con email (100% — 3 dominio propio + 2 Gmail), 0/5 sin email. Estudio Larrivey y Asociados (esteban.larriveyasociados@gmail.com, Esteban Félix Larrivey mat.4091, Pbtro. J.M. Colombo 1170, ~12 años trayectoria), Estudio Albónico Contadores (estalbo@gmail.com, Guillermo Fabián Albónico mat.1796, 25 de Mayo 366, ~28 años ⭐), Del Monte & Asociados (mariodelmonte@estudiodelmonte.com.ar, Mario Luis Del Monte mat.1371, Luis N Palma 2004, 4 profesionales + corresponsales BA/Paraná/Uruguay, especialista síndico concursal ⭐⭐ LEAD DESTACADO), Estudio Inchausti (estinch@urdi.com.ar, Luis A. Inchausti mat.1457, Urdinarrain Depto.Gualeguaychú, dominio local propio, ~30 años, único estudio del radio ⭐⭐), Estudio Johanson (alejandrojohanson@estudiojohanson.com.ar, Alejandro Walter Johanson mat.3145, Gualeguaychú, dominio propio = adoptador digital, ~18 años ⭐⭐). ~500 leads en Contactos. Email rate 100% — tercera wave perfecta en Gualeguaychú vía CPCEER API. Gotcha: Inchausti está en Urdinarrain (localidad rural del Depto. Gualeguaychú) = primer lead rural del programa, perfil agropecuario/PyME local. Del Monte: 4 profesionales + corresponsales en 3 ciudades = mayor firma de la wave. Descartados: ninguno. Próximas corridas recomendadas: Gualeguaychú 4ª wave (CPCEER — Aversa César mat.3092 cesar@estudioaversa.com.ar, Dacal María Elena mat.3093 medacal@dacal-campos.com.ar, Marchesini Guillermo mat.3017 marchesiniga@yahoo.com.ar) / Córdoba Capital 10ª wave / Santiago del Estero Capital 1ª wave (provincia sin cobertura, mercado virgen).
- [2026-09-19] Corrida 99: Concepción del Uruguay 1ª wave (Entre Ríos). 5/5 leads con email (100% — 2 dominio propio + 3 Gmail), 0/5 sin email. Estudio Amoroso (raquamoroso@hotmail.com, Olga Raquel Amoroso mat.2097, 30 años trayectoria), Estudio Almeda (ivanalmeda0@gmail.com, Julio Iván Almeda mat.2564, 26 años, tuvo dominio propio ivanalmeda.com.ar), Estudio Contable Arralde (estudiocontablearralde@gmail.com, María Arralde mat.3602, email con nombre del estudio), Estudio Contable Casandra (estudiocontablecasandra@gmail.com, Casandra Alberto mat.4629, ~10-12 años en crecimiento), Estudio Argacha (eduardoargacha@gmail.com, Eduardo Argacha mat.3365, ~20 años). ~495 leads en Contactos. Email rate 100%.
- [2026-09-18] Corrida 98: Concordia 3ª wave (Entre Ríos). 5/5 leads con email (100% — todos dominio propio), 0/5 sin email. Marso y Asociados (edgardomarso@marsoyasociados.com.ar, Buenos Aires 220, Edgardo José mat.1068 + Eugenio mat.4124, 2ª generación activa ⭐), Estudio Di Domenico (cra.maite@estudiodidomenico.com.ar, Maite Di Domenico mat.1353, relanzó estudio propio desde Estudio Janin ⭐ — disparador único de modernización), Estudio Zabaleta (administracion@estudiozabaleta.com.ar, Roberto Enrique Zabaleta mat.1532, Instagram @contabilidad.zabaleta activo = adoptador digital ⭐), Estudio Cocco (jjcocco@estudiococco.com, Jorge José Cocco mat.1826, Pellegrini O 1391, dominio propio + Leonela Cocco mat.4580 también activa ⭐), Renieri & San Miguel Contadoras (contadoras@renierisanmiguel.com.ar, Cristina Flora Renieri mat.1945 + Haydee Ceferina San Miguel mat.1752, sociedad dual ⭐). ~490 leads en Contactos. Email rate 100% — tercera wave perfecta en Concordia vía CPCEER API. Gotcha: Di Domenico cambió email de @estudiojanin.com.ar a @estudiodidomenico.com.ar (campo correoanterior CPCEER) = disparador de apertura único (relanzó estudio propio). Leonela Agustina Cocco (mat.4580) también activa en Concordia = posible 2ª generación Cocco. Eduardo A. San Miguel (mat.2545 easanmiguel@concordia.com.ar) es tercer San Miguel — socio diferente al estudio Renieri-San Miguel. Sitios web de los 5 leads no accesibles (ENOTFOUND/503) — contexto obtenido 100% vía CPCEER API. Descartados: ninguno. Próximas corridas recomendadas: Concordia 4ª wave (CPCEER — pool 447 CPNs, estimado 4-6 corridas adicionales) / Gualeguaychú 3ª wave (CPCEER — Larrivey mat.4091 esteban.larriveyasociados@gmail.com, Albónico mat.1796 estalbo@gmail.com, Del Monte mat.1371 mariodelmonte@estudiodelmonte.com.ar, Inchausti mat.1457 estinch@urdi.com.ar) / Concepción del Uruguay 1ª wave (CPCEER — mercado virgen) / Córdoba Capital 10ª wave (CPCE Córdoba).
- [2026-09-17] Corrida 97: Concordia+Gualeguaychú 2ª wave (Entre Ríos). 5/5 leads con email (100% — 3 dominio propio/ISP + 2 Gmail), 0/5 sin email. Consultora Marturet y Asociados (informacion@consultoramarturet.com.ar, Coldaroli 345, Concordia, ~44 años, foco procesos administrativos PyMEs + empresas familiares, dos generaciones Héctor mat.1466 + Gastón mat.5131 ⭐⭐ LEAD DESTACADO — alineación perfecta con oferta OPTIMIZAR), Estudio Chaia (estudiochaia@entrerios.net, Urquiza 545 Gualeguaychú, Carlos Fabián Chaia mat.2369, entrerios.net ISP local ⭐ — pre-identificado corrida 95 sin email, ahora confirmado CPCEER), Altamirano-Pizzini Estudio Contable (mariaselva@concordia.com.ar, Bolivia 1095 Concordia, socios María Selva Pizzini mat.3728 + Julio César Altamirano mat.4302 ⭐ — pre-identificado corrida 95 sin email, ambos confirmados CPCEER), Barbiero Contadores (silvana@barbierocontadores.com.ar, Gualeguaychú, Silvana Barbiero mat.1756, dominio propio ⭐), Estudio FT Fernández-Tesone (antonio@estudioft.com.ar, Gualeguaychú, Antonio Tesone mat.1223 + Diego Fernández mat.1211, mat.1223 muy baja = larga trayectoria ⭐). ~485 leads en Contactos. Email rate 100% — segunda wave perfecta en Concordia+Gualeguaychú. **GOTCHA MAYOR: CPCEER API desbloqueada** — padron.cpceer.org.ar/consulta/leerpadron.php retorna JSON completo sin autenticación (3.657 registros con email, teléfono, delegación, matrícula). Pool Entre Ríos completo ahora accesible: Concordia 447 CPNs, Gualeguaychú 319, Paraná (mayor), Concepción del Uruguay, Chajarí. Esto elimina el bottleneck de "pool web agotado" para todas las delegaciones de Entre Ríos. Descartados: ninguno en La Pampa (exclusión solo para contables de La Pampa — no aplica). Próximas corridas recomendadas: Concordia 3ª wave (CPCEER — Marso y Asoc mat.1068/4124 edgardomarso@marsoyasociados.com.ar, Di Domenico mat.1353 cra.maite@estudiodidomenico.com.ar, Zabaleta mat.1532 administracion@estudiozabaleta.com.ar, Cocco mat.1826 jjcocco@estudiococco.com, Renieri-San Miguel mat.1752 contadoras@renierisanmiguel.com.ar) / Gualeguaychú 3ª wave (CPCEER — Larrivey mat.4091 esteban.larriveyasociados@gmail.com, Albónico mat.1796 estalbo@gmail.com, Del Monte mat.1371 mariodelmonte@estudiodelmonte.com.ar, Inchausti mat.1457 estinch@urdi.com.ar) / Concepción del Uruguay 1ª wave (CPCEER — mercado virgen) / Córdoba Capital 10ª wave (CPCE Córdoba).
- [2026-09-16] Corrida 96: Río Cuarto Capital 2ª wave (Córdoba interior). 2/5 leads con email (40% — 1 ISP arnet + 1 dominio propio), 3/5 sin email. JUS Estudio Jurídico Notarial Alonso (estudiojus@arnet.com.ar, Mendoza 824, Dres. Gumersindo/Jorge/Mónica/Miguel/Hernán Alonso + Ricardo Marrero, fundado 1924 — 100+ años, triple especialidad jurídica+notarial+contable ⭐⭐ LEAD DESTACADO — primer estudio centenario de Río Cuarto en el programa), Estudio Contable Dalio (contacto@estudiodalio.com.ar, +54 358 4185936, planificación impositiva estratégica como servicio central, orientado a PyMEs ⭐). Sin email: Cerioni Valsecchi Contadores y Abogados (Cabrera 525 RC + sede CABA Newbery 1682, tel 0358 478 03 03, ceval.com.ar sin email publicado — Pedro Valsecchi CPN + Nicolás/Gustavo/Lucas Cerioni, dual contable+jurídico ⭐), Estudio Contable Battaglino (solo Facebook @estudiocontablebattaglino, agro+laboral+impositivo+societario+previsional, pre-identificado corrida 94), Estudio Integral en Ciencias Económicas y Jurídicas (Lavalle 984, tel 0358 4631348, ÚNICO en RC con triple especialidad Despachante de Aduana+Sindicatura Concursal+Escribano+Abogado — Marta Zabala CPN+Despacho Aduana, Edgardo Pereyra CPN+Sindicatura Concursal, Gastón Pereyra Abogado+Escribano+DDHH ⭐). ~480 leads en Contactos. Email rate 40% — esperado para 2ª wave con pool libre online parcialmente agotado. Descartados: Ribotta & Asociados (General Cabrera, no Río Cuarto capital), econtableak.com.ar (CABA/PBA), ecoag.com.ar (Olavarría BA), RC Estudio Contable Impositivo (webnode → Ramos Mejía BA), Santarelli y Asociados (Villa General Belgrano), Carranza y Asociados (San Francisco Córdoba), Rumie Vittar (sin email — candidato wave 3), Mentucci & Asociados (sin email — candidato wave 3). Gotcha: JUS Alonso ⭐⭐ fundado 1924 = primer estudio centenario de Río Cuarto en el programa (supera a Sibona 35 años y Scapin). Estudio Integral Lavalle 984 = ÚNICO en RC con Despachante de Aduana + Sindicatura Concursal + Escribano en un mismo equipo. Pool RC web agotándose: wave 3 requiere CPCE Córdoba Delegación Río Cuarto (Moreno 152, RC) para Battaglino, Carrera, Magnago (Paunero 135), Mentucci (Alonso 720), Rumie Vittar (San Martín 10), Cerioni Valsecchi (contacto tel/LinkedIn), Estudio Integral (contacto tel). Disparador: Q4 2026 arranca 01/10 — mayor presión fiscal del año. Próximas corridas recomendadas: Río Cuarto Capital 3ª wave (CPCE RC Moreno 152 — Battaglino, Carrera, Magnago, Mentucci, Rumie Vittar, Cerioni Valsecchi, Estudio Integral) / Concordia+Gualeguaychú 2ª wave (CPCEER — Altamirano-Pizzini Bolivia 1095 Concordia, Chaia Urquiza 545 Gualeguaychú, Albónico 25 de Mayo 366, Larrivey Asociados Colombo 1170) / Córdoba Capital 10ª wave (CPCE Córdoba directorio matrícula).
- [2026-09-15] Corrida 95: Concordia + Gualeguaychú (Entre Ríos) 1ª wave — MERCADO VIRGEN (primera incursión en ambas ciudades). 5/5 leads con email (100% — 1 dominio propio + 4 Gmail), 0/5 sin email. Velasco Benedetto & Asociados (contacto@velascobenedetto.com.ar, Estrada 286, dual jurídico+contable, dominio propio ⭐ LEAD DESTACADO), Morera-Azambuya & Asociados (morera.azambuya.contable@gmail.com, Ituzaingó 1050, 2 CPNs + 1 abogado, 23 años trayectoria jurídica ⭐), Hoffmann (estudiocontablehoffmann@gmail.com, La Rioja 984, Mat.4289 CPCEER, multi-sector: empresas/monotributo/transporte/asociaciones civiles/sindicatos), Ronconi (ronconi.estudiocontable@gmail.com, Ituzaingo 849, Cra. Alejandra Ronconi Mat.3019, unipersonal, Wix), Colombo-Azarola (cdracolombo@gmail.com, Ituzaingo 1692 Gualeguaychú, dual contable+inmobiliario, contabilidad en la nube + legajo en línea declarados ⭐ adoptador digital avanzado). ~475 leads en Contactos. Email rate 100% — primera wave perfecta. Descartados: Altamirano-Pizzini (Bolivia 1095, Concordia, sin email online — candidato wave 2 CPCEER), Chaia & Asoc (Urquiza 545, Gualeguaychú, sin email — candidato wave 2 CPCEER), Albónico (25 de Mayo 366, Gualeguaychú, dominio ENOTFOUND — candidato wave 2). Gotcha: Colombo-Azarola ⭐ es el primer estudio del programa de Gualeguaychú con cloud accounting + legajo en línea declarado. Velasco Benedetto ⭐ tiene dominio propio con Cloudflare (email confirmado en múltiples directorios). Pool Concordia estimado 6-8 leads adicionales; pool Gualeguaychú 4-6 leads adicionales — ambos vía CPCEER. Disparador: cierre de Q3 2026 el 30/09 (en 15 días) — estados contables a corte septiembre + pico de actualización. Próximas corridas recomendadas: Río Cuarto Capital 2ª wave (Battaglino Facebook @estudiocontablebattaglino, Mentucci, Carrera — CPCE RC para Magnago) / Concordia+Gualeguaychú 2ª wave (CPCEER: Altamirano-Pizzini Bolivia 1095, Chaia Urquiza 545, Albónico 25 de Mayo 366, Larrivey Asociados Colombo 1170) / Córdoba Capital 10ª wave (CPCE Córdoba).
- [2026-09-14] Corrida 94: Río Cuarto Capital 1ª wave — MERCADO VIRGEN (Córdoba interior, primera incursión). 4/5 leads con email (80% — 3 dominio propio + 1 Gmail), 1/5 sin email. Scapin & Asociados (estudio@scapinyasociados.com.ar, Tablada 48, software propio de gestión contable, agronegocios+industrial ⭐), Estudio Integral Sibona (administracion@estudiosibona.com, 35+ años, agronegocios+defensa fiscal AFIP/ARCA+consultoría, 5 áreas ⭐⭐), Fauda & Asociados (fauda@estudiofauda.com.ar, Alvear 154, 16+ años, 200+ clientes agro+cripto+exportadores+USA, tech-adjacent ⭐⭐ LEAD DESTACADO), Gaumet & Asociados (gaumetyasociados@gmail.com, Rioja 169, Gmail). Sin email: Estudio Magnago Jurídico-Contable (Paunero 135, 45+ años, jurídico+contable, candidato ⭐ wave 2 vía CPCE RC). ~470 leads en Contactos. Email rate 80% — excelente para mercado virgen (comparable a Mendoza 1ª wave y Neuquén 1ª wave). Descartados: Rios Ramirez (Lima, Perú), Bruschetti (Mar del Plata, no Río Cuarto). Gotcha: Fauda ⭐⭐ con 200+ clientes multi-perfil (cripto, agro, USA) es el lead con mayor complejidad operativa y apertura tech de la corrida. Scapin ⭐ es el primer estudio del programa con software propio de gestión contable-administrativa (ángulo: la capa de automatización sobre el software que ya tienen). Pool Río Cuarto: 51+ estudios en directorio local, estimado 4-5 waves adicionales. Wave 2: CPCE Córdoba Delegación Río Cuarto para Magnago + Battaglino (agro+laboral, Facebook @estudiocontablebattaglino) + Carrera + Mentucci. Próximas corridas recomendadas: Río Cuarto Capital 2ª wave / Córdoba Capital 10ª wave (CPCE) / Concordia/Gualeguaychú (Entre Ríos, mercados vírgenes).
- [2026-09-07] Corrida 87: Santa Fe Capital 2ª wave. 3/5 leads con email (60% — 1 dominio cpn.org.ar + 2 dominio propio), 2/5 sin email. Estudio Bruera (estudiobruera@cpn.org.ar, Mitre 5555, titular no publicado, impositivo+contable+laboral — pre-identificado corrida 86 ⭐), Gestionar Estudio Contable (consultas@gestionarestudiocontable.com, Salta 2972 Of.3, desde 2011, cobertura 6 provincias + Santa Fe en modalidad remota ⭐⭐), FC&A Florencia Costa & Asociados (contacto@fcya.com.ar, San Jerónimo 1834 Of.14, Florencia Costa CPN 12+ años, 9 áreas de servicio, BPO societario explícito a otros estudios ⭐⭐ LEAD DESTACADO). Sin email: Estudio Valentín Haquin y Asociados (4 de Enero 1576, sin web — requiere CPCE Santa Fe), Estudio Miqueri y Asociados SRL (fundado 1983 por CPN Jorge Rubén Miqueri, 10-19 prof., sitio estudiomiqueri.com.ar con restricción de acceso, titular miembro CENCyA FACPCE ⭐). ~435 leads en Contactos. Email rate 60% — esperado para 2ª wave (pool online libre parcialmente agotado). Descartados: Estudio Dutto SF (ya en base corrida 06-16), Bertorello & Bertorello (escribanía, fuera del ICP), Bertorello y Asoc (comercio exterior, fuera ICP), Saied y MQ (CABA). Gotcha: FC&A ⭐⭐ es el primer estudio de Santa Fe Capital del programa con BPO societario explícito a terceros — ángulo de apertura único. Gestionar es primer estudio de SF Capital del programa con cobertura 6 provincias remota desde 2011. Ley Tributaria 2026 de Santa Fe (IIBB deducible por nuevos empleados) usado como disparador de timing. Miqueri titular con rol FACPCE/CENCyA = potencial referenciador. Próximas corridas recomendadas: Santa Fe Capital 3ª wave (CPCE Santa Fe — Haquin email, Miqueri email, Melini SRL J J de Urquiza 2295, nuevas búsquedas) / Mendoza Capital 5ª wave (CPCEMZA — Herrera & Ontivero, Codina, Rivarola cuando activo) / Neuquén Capital 5ª wave (CPCE Neuquén — Ferraris, Baum, Dominguez Bacci).
- [2026-09-06] Corrida 86: Santa Fe Capital 1ª wave — MERCADO VIRGEN (capital provincial, diferente de Rosario). 5/5 leads con email (100% — 3 dominio propio + 1 Outlook personal + 1 Gmail). Estudio Contable Huber (info@estudiohuber.com.ar, Moreno 2308 Of.6°B, 25 años, "auditoría de sistemas de información" como servicio propio ⭐), Estudio Hosch (hosch@estudiohosch.com.ar, Urquiza 2921, titular Alejandro, consultoría integral asesoramiento integral + valor agregado), Estudio Caselli & Asociados SRL (secretaria.estudiocaselli@gmail.com, Omar José Caselli fundador 1983, Entre Ríos 3042, ~40 años, 3 socios CPNs ⭐), SB Estudio Contable (slbetique@outlook.com, Sergio Luis Betique CPN CPCE SF desde 1998, Gdor. Freyre 1059, 28+ años, "Soluciones Tecnológicas" como servicio propio + trabajo remoto ⭐⭐ LEAD DESTACADO), Estudio Capri (recepcion@estudiocapri.com, 1ro de Enero 2247 Puerto Amarras, 25+ años, 3 sedes SF Capital+San Carlos Centro+San Justo ⭐). ~430 leads en Contactos. Email rate 100% — mejor corrida posible para mercado virgen. Descartados: Estudio Bruera SF (Mitre 5555, sin titular publicado — reservado 2ª wave), Haquin y Asociados (argentino.com.ar 403, sin web — reservado 2ª wave vía CPCE Santa Fe). Gotcha: SB Betique ⭐⭐ es el primer estudio del programa con "Soluciones Tecnológicas" como nombre explícito de servicio propio en su sitio web — adoptador digital de alta apertura. Estudio Caselli 1983 es la firma más antigua encontrada en Santa Fe Capital. Estudio Capri multi-sede es primer lead del programa con 3 sedes en Santa Fe provincia — ángulo centralización único. Pool Santa Fe Capital estimado: 6-8 corridas adicionales (mercado virgen). Próximas corridas recomendadas: Santa Fe Capital 2ª wave (Bruera SF Mitre 5555, Haquin 4 de Enero 1576 vía CPCE Santa Fe, Gestionar, nuevas búsquedas) / Mendoza Capital 5ª wave (CPCEMZA — Herrera & Ontivero, Codina, Rivarola cuando activo) / Neuquén Capital 5ª wave (CPCE Neuquén — Ferraris Bv. España 228, Baum Pte. J.A. Roca 494, Dominguez Bacci Alte. Brown 437) / Bahía Blanca 5ª wave (CPBA Delegación BB).
- [2026-09-05] Corrida 85: Bahía Blanca 4ª wave. 2/5 leads con email (40% — ambos dominio propio), 3/5 sin email. Estudio Marcos (administracion@estudiomarcos.com.ar, Guillermo Andres Marcos socio + María Romina Marcos 2ª generación activa, Moreno 62 2do Piso, fundado 1977 47 años, juridico-contable — Derecho Comercial+Tributario+Laboral+Civil+Penal, 6+ profesionales ⭐), LITA Estudio Contable (info@litacontable.com, Yrigoyen 1434, contable+impositivo+laboral, web propia + Instagram activo @lita.contable, titular no publicado). Sin email: Estudio Juridico Contable Chucair (Alsina 184, dual juridico-contable, pre-identificado wave 82), Estudio Contable Holmann Patricia (Villarino 365, unipersonal), Estudio Berman (Av. Colón 369 P3-OfD, contable+jubilaciones+marcas, web: estudioberman.com). ~425 leads en Contactos. Email rate 40% — señal clara de agotamiento del pool libre de Bahía Blanca (waves 2 y 3 dieron 80% y 60% respectivamente). Descartados: Faure & Rueda (= Rueda y Asociados ya en base corrida 82), NAQ (Villa Luzuriaga CABA, no BB), Parrotta-Rossetti (ya en base corrida 82, site 403 reincidente), Abraham (ya en base corrida 80), GL/JM&A/Almaraz/Giagante/ZBS/Fioretti/Arribillaga (ya en base waves previas). Gotcha: Pool Bahía Blanca prácticamente agotado en fuentes web. Estudio Marcos ⭐ es el primer estudio del programa en BB con segunda generación activa documentada y especialización jurídica+contable dual completa. LITA tiene presencia Instagram+web = adoptador digital. Parrotta-Rossetti website ahora activo (parrotta-rossetti.com.ar) pero ya está en base corrida 82 sin email — para actualizar email buscar vía CPBA. Próximas corridas recomendadas: Santa Fe Capital 1ª wave (mercado virgen — diferente al pool de Rosario/CPCESFE2) / Mendoza Capital 5ª wave (CPCEMZA — Herrera & Ontivero Av. San Martín 1052, Codina 9 de julio 1485, Rivarola & Rivarola cuando activo) / Neuquén Capital 5ª wave (CPCE Neuquén — Ferraris, Baum, Dominguez Bacci) / Bahía Blanca 5ª wave (CPBA Delegación BB para ampliar pool).
- [2026-09-04] Corrida 84: Mendoza Capital 4ª wave. 4/5 leads con email (80% — todos dominio propio), 1/5 sin email. Cardoso & Bustelo Abogados Contadores (contadores@cardosobustelo.com.ar, Juan Cruz Cardoso socio, Espejo 509 P1, 50+ años, dual jurídico-contable + Informática Forense, 9 oficinas ARG + 3 internacionales Brasil/Uruguay/Chile ⭐), Aliaga Fernandez y Asociados (info@aliagafernandez.com.ar, Av. Colón 430 5°P, outsourcing contable y administrativo como servicio explícito + auditoría + sindicatura ⭐), Estudio Llopart (contador@estudiollopart.com.ar, España 596 P2, dual contable+jurídico + planificación sucesoria ⭐), TGA Auditores & Consultores Contables (info@tgya.com.ar, Armando Griffouliere fundador, San Martín 941 P9, fundada 1999 25 años, 35+ profesionales, outsourcing contable y laboral explícito, vitivinicultura+construcción+petróleo+minería ⭐⭐ LEAD DESTACADO). Sin email: Estudio Menacho (estudiomenacho.com.ar, solo formulario, outsourcing explícito, multi-área). ~420 leads en Contactos. Email rate 80%. Descartados: Vallinas (ya en base corrida 73), Integral Mendoza (ya en base corrida 73), Rivarola & Rivarola (HTTP 500 segunda corrida consecutiva), Herrera & Ontivero (splash page sin email), Estudio Anta (503), MH Contadores (firma colombiana Bogotá), Barrera y Asociados (empresa mexicana), Vázquez Viera (Cylex 403 sin web propia). Gotcha: TGA en directorios figura como "Estudio Terranova Griffouliere y Asociados" pero el sitio propio tgya.com.ar usa "TGA Auditores & Consultores Contables" — usar nombre del sitio. contadoresenmendoza.com.ar tiene 123 estudios pero perfiles sin emails; sirve para descubrir nombres → buscar sitio propio. Rivarola & Rivarola 500 segunda vez seguida → wave 5 requiere CPCEMZA. curl --cacert /root/.ccr/ca-bundle.crt confirmado necesario. Próximas corridas recomendadas: Mendoza Capital 5ª wave (CPCEMZA — Herrera & Ontivero Av. San Martín 1052, Codina 9 de julio 1485, Rivarola & Rivarola cuando activo, Cappellani 261-4201600, Anta cuando activo) / Bahía Blanca 4ª wave (CPBA Delegación BB — Parrotta-Rossetti, Chucair, Giagante ⭐⭐ pendiente email) / Neuquén Capital 5ª wave (CPCE — Ferraris, Baum, Dominguez Bacci) / Paraná 3ª wave (CPCEER).
- [2026-09-03] Corrida 83: San Luis Province 2ª wave. 2/5 leads con email (40% — 2 dominio propio), 3/5 sin email. Pereira & Asociados Contadores Públicos (estudio@pereirayasociados.com.ar, Fernando Pereira socio, Pueyrredón 581 Villa Mercedes, fundada 1971 53 años, SMS Latinoamérica, ACCA Silver Learning Partner, BPO + transformación digital como servicio propio ⭐⭐ LEAD ESTRELLA), Consorcio San Luis / Estudio Giannini (contable@consorciosanluis.com.ar, CPN Esteban Giannini MP:2347, Maipú 181 San Luis Capital, contabilidad en la nube como servicio propio para consorcios + portal web propio ⭐). Sin email: Cianchino & Asociados (cianchino.com, solo WhatsApp +54 9 2664 731101, Parque Industrial Norte, 15+ años, 120+ empresas, posicionamiento tech explícito), Bonino & Asoc (boninoyasociados.com.ar — 503 persistente desde corrida 79, Colón 327, CPN Eleonora Bonino UBA fundada 2002), Falvo Morelli (sin web propia, Tomás Jofré 1086, pre-identificado corrida 79). ~415 leads en Contactos. Email rate 40% — esperado para 2ª wave de San Luis Province (fáciles agotados en corrida 79). Descartados: A&T Consultores (firma colombiana Bogotá, diferente al homónimo sanluiseño), SM Estudio (smestudiocontable.com.ar — Ramos Mejía BA, diferente al SM en San Luis Capital), Moreno Chediack + Manissero (ya en base corrida 79). Gotcha: CPCESANLUIS.org.ar devuelve 503 intermitente. curl API requiere --cacert /root/.ccr/ca-bundle.crt (proxy egress, confirmado corrida 82). Próximas corridas recomendadas: Mendoza Capital (mercado virgen, alta presencia web) / Bahía Blanca 4ª wave (CPBA Delegación BB — Parrotta-Rossetti, Chucair, Giagante pendiente email) / Neuquén Capital 5ª wave (CPCE físico) / Paraná 3ª wave (CPCEER).
- [2026-09-02] Corrida 82: Bahía Blanca 3ª wave. 4/5 leads con email (80% — 3 dominio propio + 1 Gmail), 1/5 sin email. Rueda & Asociados (info@ruedayasociados.com.ar, CPN Pablo A. Rueda, Saavedra 39 P11, ~50 años, auditoría+agro+inmobiliario+laboral ⭐), ZBS Estudio Jurídico Contable (estudiozbs@gmail.com, Zelarrayán 394, dual jurídico-contable, WhatsApp activo), JM&A Contadores (info@jmacontadores.com, Jorge Munguía, Av. Colón 391, fundada 1968 por Alfredo Irisarri — 58 años, dos sedes BB+CABA, auditoría+impositivo+laboral+societario ⭐⭐), Contadores Galán-Lorenzo & Asoc. ESTUDIO GL (info@glestudio.com.ar, tres socios Lorenzo-Galán, Chiclana 681, 40+ años, impositivo+laboral+agropecuario+construcción+colegios+sector público ⭐). Sin email: Estudio Parrotta-Rossetti (Angel Brunel 118, 50+ años, site 403). ~410 leads en Contactos. Email rate 80%. Descartados: Figueras Blanes (contratista eléctrico, no contable), GAM Estudio (CABA), Estudio MC (CABA), APF & Asociados (dominio caído), Giagante (sin email, ya 5 completos), Gutierrez B & Trape J P (sin email). Gotcha: curl al API requiere --cacert /root/.ccr/ca-bundle.crt (proxy egress) — sin el flag falla con ws_closed_mid_exchange. ZBS: estudio-zbs.com.ar ENOTFOUND pero email Gmail confirmado en múltiples directorios. Pool BB 3ª wave: 4ª wave puede requerir CPBA Delegación BB físico o LinkedIn.
- [2026-09-01] Corrida 81: Neuquén Capital 4ª wave. 5/5 leads con email (100% — 4 dominio propio + 1 Hotmail), 0/5 sin email. Pemp Diez & Asociados (estudio@pempdiezasoc.com.ar, Ministro González 175 PB, fundada 1991, 2 sedes Nqn Capital + San Martín de los Andes, especialización Oil & Gas + docentes ⭐), Estudio Bellini & Asociados (info@estudiobelliniweb.com.ar, Las Azucenas 36, CPN María Paola UNCo, 20+ años, contable+impositivo+laboral), RS Contadores Neuquén (info@rscontadoresneuquen.com, Belgrano 1216, Instagram activo @contadoresneuquen — pre-identificado 2026-06-15 sin email entonces ⭐), Estudio Jurídico Sánchez Salas (info@sanchezsalas.com.ar, Belgrano 1216, dual jurídico-contable L-V 9-18hs), Estudio CG y Asociados SRL (elvisgavilan@hotmail.com, Pilotto 430, socios Gavilán + Cr. Carcione, SRL multi-área auditoría+impositivo+laboral+cooperativas). ~405 leads en Contactos. Email rate 100% — consistente con waves 2 y 3 de Neuquén Capital. Descartados: Ferraris (sin email web), Baum (sin email web), Dominguez Bacci (Cylex 403 / finanzasargentina vacío) — los 3 reservados wave 5 vía CPCE Neuquén; Carnicero ya en base (wave 1). Gotcha: RS Contadores email ahora confirmado (en 2026-06-15 sitio tenía email enmascarado). Sánchez Salas y RS Contadores comparten Belgrano 1216 (edificio compartido). Ferraris+Baum+Dominguez Bacci siguen sin email web: wave 5 requiere CPCE Neuquén directorio matrícula. Próximas corridas recomendadas: Neuquén Capital 5ª wave (CPCE Neuquén — Ferraris Bv. España 228, Baum Pte. J.A. Roca 494, Dominguez Bacci Alte. Brown 437) / Bahía Blanca 3ª wave (CPBA Delegación BB — Sinigaglia, Narvarte, Abraham+nuevos) / San Luis Capital 2ª wave (CPCE San Luis — Falvo Morelli, Bonino) / Paraná Capital 3ª wave (CPCEER — Diaz Barzola, Escales, Salomon, Abib, Molaro).
- [2026-08-31] Corrida 80: Bahía Blanca 2ª wave. 3/5 leads con email (60% — todos dominio propio), 2/5 sin email. Estudio Giagante (no email, Cr. Guillermo Giagante CPN UNS + MDM UCEMA, Alvarado 234, fundado 1966 — 60 años, SMS Latinoamérica desde 2004, tercerización procesos admin + consultoría gerencial + Centro de Capacitación propio ⭐⭐ LEAD ESTRELLA — 4º SMS del programa), Estudio Arribillaga (info@estudioarribillaga.com.ar, 25 de Mayo 632, 4 líneas de servicio ✓), Estudio Almaraz y Asoc. (info@estudioalmaraz.com.ar, General Paz 543, 21 años trayectoria ✓), Estudio Lucero / ELyCA (info@elyca.com.ar, Brandsen 103 T2 P2, 2 sedes BB+CABA + especialización Sellos múltiples jurisdicciones + Bolsa de Comercio SF desde 2013 ✓), Abraham y Asociados (no email, Alejandro Abraham, Yrigoyen 442 P3-4, 10+ staff). ~400 leads en Contactos. Email rate 60% — consistente con corrida 79. Descartados: GL Estudio/JM&A/Fioretti (ya en base, corrida 15), Lorenzo y Asociados (La Pampa exclusión confirmada), Satelier-Miravalles/Sinigaglia/Narvarte/Marzano (sin email/web), ZBS (ENOTFOUND), Figueroa (500). Gotcha: Giagante ⭐⭐ es el único estudio de Bahía Blanca del programa con membresía SMS, con el mayor perfil académico de gestión y que ya vende tercerización de procesos. ELyCA es el primer estudio BB del programa con especialización en Impuesto de Sellos y dos plazas. CPBA Delegación Bahía Blanca (dlgbahiablanca@cpba.com.ar) desbloquea pool completo de matriculados para 3ª wave. Pool estimado: 6-8 corridas adicionales. Próximas corridas recomendadas: Bahía Blanca 3ª wave (CPBA Delegación BB — Sinigaglia O'Higgins 471, Narvarte, Abraham+nuevos) / San Luis Capital 2ª wave (CPCE San Luis — Falvo Morelli, Bonino) / Paraná Capital 3ª wave (CPCEER — Diaz Barzola, Escales, Salomon, Abib, Molaro) / Neuquén Capital 4ª wave (CPCE Neuquén — Pemp Diez, Ferraris, Baum, Dominguez Bacci).
- [2026-08-30] Corrida 79: San Luis Province — PRIMERA INCURSIÓN (San Luis Capital + Villa Mercedes). 3/5 leads con email (60% — 2 dominio propio + 1 Gmail), 2/5 sin email. Estudio Manissero (estudio@estudiomanissero.com.ar, Cr. Lic. Raúl J. Manissero + Cr. Ignacio R. Manissero socios, Ricardo D'agnillo 92 Villa Mercedes, outsourcing administrativo + agropecuario + alianzas estratégicas ⭐⭐ LEAD ESTRELLA), Moreno Chediack Asociados (adm@morenochediack.com.ar, 9 de Julio 827 San Luis Capital, multi-área + sitio web en construcción ⭐), Adm Sáez Farez & Asociados (estudio.saezfarez@gmail.com, Bolívar 1420 San Luis Capital, dual contabilidad+inmobiliaria, Gmail). Sin email: Falvo Morelli (Tomás Jofré 1086, Angel Facundo Falvo Morelli CPN CPCE San Luis, sin web), Bonino & Asoc (Colón 327 San Luis Capital, sin web). ~395 leads en Contactos. Email rate 60% — primera wave de San Luis Province, presencia digital media comparable a Bahía Blanca interior. Descartados: Paraná 3ª wave (Diaz Barzola 403 persistente 3ª corrida, Escales 503 persistente, Salomon/Abib/Molaro sin email), Corrientes Capital (baja presencia digital), Santiago del Estero Capital (muy baja presencia digital). Gotcha: Estudio Manissero es el único de San Luis con outsourcing + agro + alianzas estratégicas — perfil de mayor ROI esperado. Moreno Chediack tiene sitio en construcción = adoptador activo de mejoras. CPCE San Luis en cpcesanluis.org.ar con PDF matriculados disponible — fuente para waves futuras. Bartolomé Abdala descartado (Senador Nacional + Presidente Provisional del Senado desde 2023). Próximas corridas recomendadas: San Luis Capital 2ª wave (CPCE San Luis — Falvo Morelli, Bonino + nuevos) / Paraná Capital 3ª wave (REQUIERE CPCEER — Diaz Barzola, Escales, Salomon, Abib, Molaro) / Corrientes Capital 1ª wave (REQUIERE CPCE Corrientes directorio web) / Neuquén Capital 4ª wave (CPCE Neuquén — Pemp Diez, Ferraris, Baum, Dominguez Bacci).
- [2026-08-29] Corrida 78: Paraná Capital 2ª wave. 2/5 leads con email (40% — ambos dominio propio), 3/5 sin email. Hundt-Bottazzi (info@estudiohb.com.ar, Cr. Oscar Hundt + Hugo Bottazzi fundadores 1986 + Agostina Bottazzi 2013 + Melanie Hundt 2020, Alsina 415, 38 años, auditoría+fiscal+laboral+agro+industrial, apertura tech declarada en sitio ⭐⭐ LEAD ESTRELLA), Politi Muani & Asoc (info@estudiopolitimuani.com, Luis Politi área jurídica + Eduardo Muani área contable, Perú 287, dual jurídico-contable, doble ciclo mensual de obligaciones ⭐). Sin email: Estudio de León (Av. Zanni 1390 — pre-identificado corrida 77), Estudio Mayor–Consultores y Contadores (tel 431 1666 — pre-identificado corrida 77), Estudio Cerini & Asociados (Tucumán 550, Abelardo Cerini, jurídico-contable). ~390 leads en Contactos. Email rate 40% — esperado para 2ª wave con pool online parcialmente agotado. Descartados: Diaz Barzola (403 persistente — 2ª corrida consecutiva, requiere CPCEER), Escales (503 persistente — 2ª corrida consecutiva, requiere CPCEER), Salomon (sin web/email, solo tel). Gotcha: Hundt-Bottazzi ⭐⭐ es el primer estudio de Paraná Capital con declaración explícita de actualización tecnológica y dos generaciones activas — apertura tech declarada como disparador de apertura excepcional. Vinculados a UNER/FCECO (reclutan graduados). Próximas corridas recomendadas: Paraná Capital 3ª wave (REQUIERE CPCEER padron.cpceer.org.ar — Diaz Barzola Pasaje Falucho 325, Escales Gral. Belgrano 470, Salomon Salvador Caputto 906, Abib Villaguay 83, Molaro & Dreiszigacker Corrientes 267) / Neuquén Capital 4ª wave (CPCE Neuquén — Pemp Diez, Ferraris, Baum, Dominguez Bacci) / Córdoba Capital 10ª wave (CPCE Córdoba — Weissbein mat.10-09765-8, Ariccio, MDV).
- [2026-08-28] Corrida 77: Paraná Capital (Entre Ríos) 1ª wave — MERCADO VIRGEN. 5/5 leads con email (100% — 2 dominio propio + 1 ISP regional + 2 Gmail). Borré & Asociados (contadores@borreyasociados.com.ar, Luis/Alejandra/Elina Borré, Gualeguaychú 359, 30+ años, multi-sector agro+industrial+comercial+servicios+cooperativas ⭐⭐), Estudio Contable Deharbe-Castellani-López (estudiodlc@gigared.com, Cr. Gustavo Deharbe + Héctor Castellani + Hugo López, G. Saraví 41, 23+ años, impositivo nacional/provincial/municipal+laboral+contabilidad ⭐), Estudio Rubinich (estudiorubinich@gmail.com, Villaguay 51 P2, BI+Big Data+Analytics como servicio propio ⭐⭐⭐ LEAD ESTRELLA — único del programa con oferta de Inteligencia de Negocios), Grupo Cantondebat (contable.estudiocantondebat@gmail.com, Av. Almte. Brown 858, contabilidad+auditoría+seguros+admin inmueble, amplia trayectoria), Estudio Contable Cejas (consultas@estudiocontablecejas.com, Cra. Vanina Gisela Cejas MP 5666, formadora activa de contadores, remoto toda Entre Ríos, 15 reseñas 5★ ⭐). ~385 leads en Contactos. Email rate 100%. Decisión estratégica: waves recomendadas corrida 76 (Neuquén 4ª, Córdoba 10ª, Mendoza 4ª) requieren CPCE físico inaccesible por web; apertura de Paraná Capital virgen garantizó 5/5. Descartados: Diaz Barzola (403 persistente, dominio @diaz-barzola.com.ar — reservado 2ª wave vía CPCEER), Escales (503 persistente), Larrosa-Duarte (sin email), Paredes (La Plata no Paraná), Estudio Mayor (sin web/email). Gotcha: Estudio Rubinich ⭐⭐⭐ es el ÚNICO estudio contable de todo el programa con oferta propia de BI/Big Data/Analytics — disparador de apertura excepcional. CPCEER directorio disponible en padron.cpceer.org.ar/consulta/ para waves futuras. Próximas corridas recomendadas: Paraná Capital 2ª wave (Diaz Barzola vía CPCEER, Escales cuando 503 resuelto, Estudio Mayor, Salomon Salvador Caputto 906, De León Av. Zanni 1390) / Neuquén Capital 4ª wave (CPCE Neuquén — Pemp Diez, Ferraris, Baum, Dominguez Bacci) / Córdoba Capital 10ª wave (CPCE Córdoba — Weissbein, Ariccio, MDV).
- [2026-08-27] Corrida 76: Neuquén Capital 3ª wave. 5/5 leads con email (100% — 4 dominio propio + 1 Gmail). CSB & Asociados (central@csbya.com.ar, Jose Maria Bugner + Veronica Ruatta, La Rioja 617, 46 años fundada 1980, liderazgo auditoría Oil&Gas/minería/construcción, outsourcing+ERP declarado ⭐⭐ LEAD ESTRELLA), Estudio Soto (info@estudio-soto.com.ar, Carlos Soto, Talero 375 P3, 4 líneas servicio, outsourcing, activo en redes, Guía Vaca Muerta ⭐), Asesores & Novamind (estconta33@gmail.com, Guía Vaca Muerta, sector energético ⭐), P&S Estudio Contable — Ponci & Spadaro (info@psestudio.com.ar, Tucumán 335, outsourcing administrativo declarado ⭐), Estudio Bacci (info@estudiobacci.com, Caviahue 302, PyMEs+empresas, 4 áreas). ~380 leads en Contactos. Email rate 100%. Descartados: Aristi Eyheraguibel (Roca 150 — misma dirección que Eyheraguibel wave 2), Estudio Carnicero/Ignacio Carnicero (Brentana 635 — ya en base como Zelarayán y Carnicero wave 1), Virtual Contas (ENOTFOUND), Tajtelbaum (503), Pemp Diez (sin email — candidato wave 4 vía CPCE). Gotcha: Guía Vaca Muerta agotada para Neuquén Capital en fuentes accesibles por web. Wave 4 requiere CPCE Neuquén directorio. Próximas corridas recomendadas: Neuquén Capital 4ª wave (CPCE Neuquén — Pemp Diez Mtro. González 175, Ferraris Bv. España 228, Baum Pte. J.A. Roca 494, Dominguez Bacci Alte. Brown 437) / Córdoba Capital 10ª wave (CPCE Córdoba — Weissbein mat.10-09765-8, Ariccio Esquiú 62, MDV Av. Rafael Núñez 4775) / Mendoza Capital 4ª wave (CPCEMZA — Codina, Herrera & Ontivero, Rivarola & Rivarola).
- [2026-08-26] Corrida 75: Neuquén Capital 2ª wave. 5/5 leads con email (100% — todos dominio propio). Estudio Ferro (info@estudio-ferro.com.ar, Catriel 190, equipo con especialistas IT propios declarados — ÚNICO en Neuquén Capital ⭐⭐ LEAD ESTRELLA), Estudio Contable Vermeulen (info@vermeulen.com.ar, Javier Vermeulen CPN docente UNC, Caviahue 328 + sucursal CABA, 21 años ⭐), Estudio Guillermina Gil (info@ecguillerminagil.com, Guillermina Gil + 3 profesionales, Blvd. España 185, 4 áreas, 12 años ⭐), Estudio Eyheraguibel & Asociados (estudio@easociados.com.ar, Roca 150 2°P, multi-socio, Guía Vaca Muerta ⭐), Larrondo Tonelli Azcarate & Asoc. SRL (tonellijc@ltayasoc.com.ar, Diagonal 25 de Mayo 244 P5, 3 socios, CUIT 30-71235317-8, Guía Vaca Muerta ⭐). ~375 leads en Contactos. Email rate 100%. Descartados: Borja Estudio (503 persistente), PH Consultores (sin email), Zelarayán y Carnicero (ya en base, wave 1). Pivot estratégico: las waves recomendadas (Córdoba 10ª, Mendoza 4ª, Tucumán 5ª) requieren CPCE directorio inaccesible por web — Neuquén Capital 2ª wave dio 5/5 en primera pasada. Gotcha estrella: Guía Vaca Muerta es la mejor fuente para Neuquén (emails + direcciones + sesgo Oil & Gas). Pool Neuquén Capital: 3-4 leads adicionales disponibles para 3ª wave (CSB, Soto, Asesores & Novamind). Próximas corridas recomendadas: Neuquén Capital 3ª wave (CSB & Asociados central@csbya.com.ar La Rioja 617, Estudio Soto info@estudio-soto.com.ar Talero 375, Asesores & Novamind estconta33@gmail.com) / Córdoba Capital 10ª wave (CPCE Córdoba — Weissbein mat.10-09765-8, Ariccio, MDV) / Mendoza Capital 4ª wave (Codina vía CPCEMZA, Herrera & Ontivero vía CPCEMZA).
- [2026-08-25] Corrida 74: Córdoba Capital 9ª wave. 5/5 leads con email (100% — 4 dominio propio + 1 Gmail). Armando & Asociados (secretaria@estudioarmando.ar, Av. Colón 172 P1, 54 años trayectoria, CPCE mat. 21-00005-0, UIF inscripta, 11-50 empleados ⭐⭐), Estudio Estevez y Asociados (info@estevezyasoc.com.ar, Jose Estevez CPN + 3 socios, Rosario de Sta. Fe 71, 30+ años ex-firmas internacionales, ofrecen "tableros de control" como servicio ⭐⭐), Estudio Contable Del Boca (estudio@estudio-delboca.com.ar, Christopher Del Boca, Luis de Tejeda 4531, perfil doble contable+productor de bolsa, autodescripción "proactivo y actualizado" ⭐), Dutto & Asociados (administracion@duttoyasociados.com.ar, sociedad CUIT 30-70777611-7, Tucumán 26 P3 Centro, 30+ años, consultoría tecnológica declarada explícita ⭐⭐), Estudio Contable Mariano Bruzzo (brzasesoriacontable@gmail.com, CPN unipersonal, Av. Colón 184 P8 Of.1 ⭐). ~370 leads en Contactos. Email rate 100%. Descartados: ~20 leads ya en base (waves 1-8), ~10 leads fuera de Córdoba Capital (CABA/GBA/interior), 2 sitios con 503 persistente. Gotchas: Dutto & Asociados tiene ZoomInfo con tel UK "+44 3424552682" (data quality issue); email confirmado por patrón dominio + CUIT cuitonline.com; DIFERENTE de "Estudio Dutto SF" (Santa Fe, ya documentado 2026-06-16). Pool Córdoba Capital: agotado en fuentes web estándar; próxima corrida requiere CPCE Córdoba directorio matrícula. Próximas corridas recomendadas: Córdoba Capital 10ª wave (CPCE Córdoba — Weissbein mat.10-09765-8, Ariccio, MDV) / Mendoza Capital 4ª wave (Codina, Herrera & Ontivero vía CPCEMZA) / Tucumán Capital 5ª wave (Moreno + Comba vía CPCE Tucumán).
- [2026-08-24] Corrida 73: Mendoza Capital 3ª wave. 3/5 leads con email (60%), 2/5 sin email. Santander & Pedroza (pedrozasantanderestudio@yahoo.com, Suipacha 385, 10+ años, impositivo+F.931+SAS/SRL, Yahoo — email rate mantenido), Darío Vallinas (cpnvallinas@gmail.com, Av. Bandera de los Andes 3170 Guaymallén, CPN Mat.9156 CPCEMZA + Lic.Adm.Empresas, 56 reseñas 5★ Google, unipersonal ⭐), Estudio Codina (sin email, 9 de julio 1485 2°P, Alejandro Miguel Codina titular CUIT 20-22189216-0, 80+ años trayectoria + soporte IT como servicio propio ⭐⭐⭐ LEAD ESTRELLA — firma más antigua Mendoza del programa), Herrera & Ontivero (sin email, Av. San Martín 1052 P.1 Dpto.10, tel (0261) 420-3316, splash page — buscar email vía CPCEMZA), Estudio Integral Mendoza (info@estudiointegralmza.com, Cdra. Laura Odorico + Cdra. Patricia Araujo, Almirante Brown 2076 Godoy Cruz, 5 áreas: jurídica+contable+financiera+registral+notarial ⭐). ~365 leads en Contactos. Email rate 60% — pool Mendoza Capital 3ª wave con candidatos pre-identificados exitosos. Descartados: Rivarola & Rivarola (ryrestudio.com.ar inaccessible hoy — reservado 4ª wave, tel 0261-429-5314 o CPCEMZA). Gotchas: Estudio Codina 80+ años es la firma más antigua del programa en Mendoza Capital (OCAR 1942 Córdoba sigue siendo el primero nacional) y la única en Mendoza que ofrece soporte IT como servicio propio = apertura tech declarada; Estudio Integral es primer estudio con área notarial del programa; Vallinas Guaymallén unipersonal de alta demanda (56 reseñas 5★). Próximas corridas recomendadas: Mendoza Capital 4ª wave (Codina vía CPCEMZA/tel, Herrera & Ontivero vía CPCEMZA/tel, Rivarola & Rivarola cuando sitio activo, Estudio Menacho formulario) / Tucumán Capital 5ª wave (Moreno San Martín 891 + Comba Salta 78 vía CPCE Tucumán) / Córdoba Capital 9ª wave (Weissbein vía CPCE mat.10-09765-8, Ariccio).
- [2026-08-23] Corrida 72: Córdoba Capital 8ª wave. 3/5 leads con email (60%), 2/5 sin email. Martinez Wehbe & Asociados (consultas@martinezwehbe.org, Yamil Wehbe, Ituzaingó 87 Córdoba, 50+ años, 70+ profesionales, 5 sedes Córdoba/VB/RC/Santa Rosa/Catamarca, jurídico-contable multi-área ⭐⭐ — firma radicada en Córdoba, sucursal Santa Rosa NO activa exclusión La Pampa), Auren Córdoba (cor@auren.ar, Pablo Crespo partner, Bolívar 542, red internacional 50+ países, auditoría+fiscal+outsourcing ⭐⭐ — 4ta firma de red internacional del programa, distinta de Auren Tucumán corrida 67), Di Pinto & Lanzinetti (carodipinto@hotmail.com, Carolina Di Pinto socia, Juan Gandasegui 4829, impositivo+laboral dual ⭐ — email Hotmail personal), FW Estudio Contable/Federico Weissbein (sin email, fwcontable.com, Caseros 228 Córdoba — ⭐⭐⭐ LEAD ESTRELLA Presidente Directorio CPCE Córdoba + Profesor titular UNC, efecto multiplicador potencial en la provincia), Estudio Peinó/Fernando Peinó (sin email, Ayacucho 367 Piso 3° Of.B, CPN+MBA, 41★ ContadoresYa, digital-first ⭐⭐). ~360 leads en Contactos. Email rate 60% — pool Córdoba Capital en su 8ª wave en agotamiento progresivo online. Descartados: Cavaliere (503 persistente múltiples corridas — @estudiocontablecavaliere Instagram es CABA, no Córdoba), Ariccio (503, email ZoomInfo no confirmable), Guerrero (503 persistente), Tagliavini (Santiago del Estero), MM & Asociados (Lomas de Zamora), varios GBA/CABA descartados, ~20 leads ya en base. Caso límite documentado: Martinez Wehbe tiene sucursal Santa Rosa; exclusión La Pampa aplica solo a estudios RADICADOS en La Pampa — incluido correctamente. Próximas corridas recomendadas: Mendoza Capital 3ª wave (CPCEMZA para Herrera & Ontivero, Rivarola, Codina) / Córdoba Capital 9ª wave (requiere CPCE Córdoba — Weissbein vía matrícula, Ariccio cuando uptime recuperado) / Tucumán Capital 5ª wave (Moreno San Martín 891 + Comba Salta 78 vía CPCE Tucumán).
- [2026-08-22] Corrida 71: Mendoza Capital 2ª wave. 5/5 leads con email (100% dominio propio). Estudio Tripoli (info@estudiotripoli.com, Sergio Trípoli + Gustavo Miquelarena Meritello socios, Rivadavia 42 4°P, fundado 1957 — 70 años, ⭐⭐⭐ LEAD ESTRELLA — 2° más antiguo del programa tras OCAR 1942, menciona IA/automatización en servicios), PNA NEXIA (estudiocontable@pna-nexia.com.ar, Roberto G. Palumbo CPN, Rivadavia 76 Piso 1 — 3er estudio de red internacional del programa: Crowe Sánchez Matías + Auren Peña Critto + NEXIA Palumbo ⭐⭐), ECAS Servicios Contables Integrales (info@ecasweb.com, Matías J. L. Cornejo fundador, Rivadavia 662 Of.1, 22 años, fideicomisos inmobiliarios ⭐⭐), Contadores y Asesores Mza (info@contadoresyasesores.com.ar, José Luis Mercado + Evelyn Conti + Nicolás Mercado 3 socios, 20 años ⭐⭐), Estudio Pedratti (info@estudiopedratti.com.ar, Ozamis Sur 4 Piso 1 Maipú/Gran Mendoza, titular no publicado). ~355 leads en Contactos. Email rate 100% — 5/5 dominio propio. Mendoza Capital está virgen (la 1ª wave fue 06-13 con Xubio context). Candidatos detectados sin email para 3ª wave: Herrera & Ontivero (web splash page), Rivarola & Rivarola (sitio 500), Estudio Codina, Santander & Pedroza (Yahoo reservado), Darío Vallinas (Gmail reservado). Nuevo gotcha: Estudio Tripoli 1957 es el 2° más antiguo del programa y ÚNICO estudio que ofrece IA como servicio externo — disparador perfecto de apertura tech interna. Próximas corridas recomendadas: Mendoza Capital 3ª wave (Herrera & Ontivero vía CPCEMZA, Rivarola cuando activo, Codina email) / Córdoba Capital 8ª wave (Cavaliere Instagram, Peinó CPCE mat.10194540, Ariccio CPCE) / Tucumán Capital 5ª wave (Moreno San Martín 891, Comba Salta 78 vía CPCE Tucumán).
- [2026-08-21] Corrida 70: Rosario 6ª wave. 3/5 leads con email (todos dominio propio), 2/5 sin email. T&M Estudio Contable (info@estudiocontabletm.com.ar, Santiago Marino CPN UNR, España 1127, 10+ años, PyMEs/monotributistas ⭐), AMP Estudio (contacto@ampestudio.com.ar, Bernabé Alcácer Lic.Adm.UCA+Matías Tantoni CPN UNR, San Lorenzo 1538 2A, impuestos+previsional+auditoría ⭐), CIFEM Consultores de Empresas (info@cifemconsultores.com, Hector Yuvone Socio, Córdoba 1147 Piso 5, fundada 1966 — 60 años, red SMS Latinoamérica ⭐⭐ LEAD DESTACADO — segundo SMS del programa en Rosario), Sivori Freytes Pire y Asoc SC (sin email, Santa Fe 849 Piso 3, SC múltiples socios — buscar CPCESFE2), Graciela Zampa y Asoc (sin email, Pje D Deheza 809 — pre-identificada corrida 59). ~350 leads en Contactos. Email rate 60% — todos dominio propio (comparable a wave 4). Descartados: Monasterio & Asociados (DESCARTE DURO — firma Crowe Rosario con oficinas en Santa Rosa La Pampa + General Pico + Eduardo Castex + Macachín La Pampa → exclusión territorial Larrañaga ⭐ gotcha importante), GS Consultora (ENOTFOUND reconfirmado), SAS Estudio (ENOTFOUND), Herusa (ENOTFOUND), Montes (ENOTFOUND), Estudio Pyme (Villa Adelina BA, no Rosario). Pre-identificados wave 5 (Almada, Frasesores, Chiarotti) ya en base → no repetir. Nuevo gotcha: CIFEM (1966) es la firma más antigua del programa en Rosario ⭐⭐ — supera a Scarabino (1988-89) y Fattal Jaef (1967). Próximas corridas recomendadas: Rosario 7ª wave (CPCESFE2 Maipú 1344 Rosario — Sivori Freytes Pire, Graciela Zampa + nuevas búsquedas directorio matriculados) / Córdoba Capital 8ª wave (Cavaliere Instagram, Peinó CPCE mat.10194540, Ariccio CPCE) / Tucumán Capital 5ª wave (Moreno San Martín 891, Comba Salta 78 vía CPCE Tucumán).
- [2026-08-20] Corrida 69: Córdoba Capital 7ª wave. 4/5 leads con email (2 Gmail + 2 dominio propio), 1/5 sin email. Estudio Contable Inmobiliario Portelli & Asociados (estudioportelli@gmail.com, Javier Alejandro Portelli CPN CPCE mat.10.14055.0, Corro N°440, doble rubro contable+inmobiliario — ciclos mensuales expensas+sueldos consorcio ⭐), Lozano & Asoc. (mlozano@lozanocontable.com.ar, Bv. San Juan 373 16°A, 20+ años trayectoria, sueldos+balances+impositivo+consorcios ⭐), AV Consultora Financiera (avconsultorafinanciera@gmail.com, fundada 2016, enfoque inversiones+KPIs+PyMEs, consultorafinancieracordoba.com ⭐), HG Legal y Finanzas (info@hglf.com.ar, firma dual abogados+contadores PyMEs, F.931+IVA+IIBB+planes AFIP+sueldos en paralelo ⭐), Estudio Ariccio (sin email, Federico Ariccio CPN, Esquiú 62 piso 3 of.231, 10+ profesionales — dominio @estudioariccio.com.ar activo pero email titular no publicado — buscar CPCE Córdoba o LinkedIn). ~345 leads en Contactos. Email rate 80% (4/5). Descartados: Guerrero (Villa Santa Cruz del Lago, no Capital — confirmado), Cavaliere (503 tercera corrida consecutiva — probar Instagram @estudiocontablecavaliere), Laso-Werbin (ENOTFOUND), Davicino (Buenos Aires no Córdoba), Carranza (San Francisco Córdoba no Capital), RGA Estudio (Buenos Aires). Nuevo gotcha: Castaño Gomez Castaños tiene email real contacto@estudiocontablecordoba.com (descubierto hoy) pero ya estaba en base Corrida 56 como "nuevo" — si se quiere reactivar, actualizar manualmente en CRM. Pool Córdoba Capital: 1-2 corridas adicionales viables online; luego requiere CPCE Córdoba directo. Próximas corridas recomendadas: Córdoba Capital 8ª wave (Cavaliere Instagram, Peinó CPCE mat.10194540, Ariccio CPCE) / Rosario 6ª wave (CPCESFE2 — Almada, Frasesores, Chiarotti) / Tucumán Capital 5ª wave (Moreno San Martín 891, Comba Salta 78 vía CPCE Tucumán).
- [2026-08-19] Corrida 68: Tucumán Capital 4ª wave. 4/5 leads con email (100% dominio propio), 1/5 sin email. Estudio Concilio & Sarralde (estudio@concilioysarralde.com, Salta 78 4°D, CUIT SAS 30715862065, especialistas auditoría+impuestos), Estudio Brandan & Vionnet (info@estudiobyv.com, San Martín 960 5°A, foco liquidación sueldos ⭐), Estudio Contable Mohamed (info@estudiocontablemohamed.com, 4 provincias NOA: Tucumán+Salta+Jujuy+Catamarca, 10+ años ⭐⭐), Ortega y Asociados (ortegag@ortegayasociados.com, José Colombres 372, contable+fiscal+financiero para autónomos y empresas comerciales), Estudio Moreno y Asociados (sin email, CPN José Damián Moreno, San Martín 891, 50+ años — estado "nuevo"). ~340 leads en Contactos. Descartados en investigación: Acotto (inmobiliaria), Monmany (sin web/email), Chiaramonte & Sánchez (Luján BA), Constantin (Bella Vista BA), P&S/Ponci & Spadaro (Neuquén Capital), Fortino (constructora). Nuevos gotchas: Brandan & Vionnet ⭐ primer lead de Tucumán con foco explícito en liquidación sueldos, Mohamed ⭐⭐ primer lead activo en 4 provincias NOA simultáneas. Pool Tucumán Capital estimado 1 wave adicional.
- [2026-08-18] Corrida 67: Tucumán Capital 3ª wave. 5/5 leads con email (100% — todos dominio propio), 0/5 sin email. Estudio Contable Malla & Asociados (info@estudiomalla.com.ar, Patricia Malla CPN Coach Ontológico, Salta 449, 30+ años NOA, alianza activa con Tiempo Soluciones Informáticas ⭐), Marchese Grandi Mesón & Asociados / MGM (contacto@mgmyasoc.com.ar, San Martín 836, fundada 1974, 52 años, ~110 empleados, 300+ empresas cartera NOA+Centro+Cuyo, oficina en Santiago del Estero ⭐⭐⭐ LEAD ESTRELLA — FIRMA MÁS GRANDE DE TUCUMÁN EN EL PROGRAMA), Estudio Godoy Y Asociados (estudiogodoy@estudiogodoy.com.ar, San Martín 610, fundado 1978, cobertura 6 provincias NOA ⭐), Auren Tucumán/Peña Critto (tucumanauren@tuc.auren.com, Gerardo Peña Critto CPN, San Martín 573, red global Auren España/Portugal/Alemania/México, 6 oficinas en AR ⭐⭐ — PRIMERA FIRMA RED INTERNACIONAL EN TUCUMÁN), Estudio Benito Contadores Públicos (contacto@ebenito.com.ar, Giselle Courtade Zamora, Av. Sarmiento 280, 30+ años, auditoría+impuestos+laboral, 4 socios ⭐). ~335 leads en Contactos. Email rate 100% — tercera corrida consecutiva perfecta en Tucumán Capital (3 waves seguidas con 5/5 o 4/5 todos dominio). Estudio Moreno (San Martín 891) y Comba (Salta 78) siguen sin email publicado — pendientes CPCE Tucumán. Nuevos gotchas: MGM es la firma más grande encontrada en Tucumán (110+ empleados, 300+ empresas — primera con 100+ empleados del programa), Auren es la primera firma de red internacional prospectada en Tucumán (afiliada global desde 2003), Estudio Godoy fue pre-identificado en 06-13 sin email y hoy confirmado con dominio propio. Pool de Tucumán Capital estima 2-3 corridas adicionales. Próximas corridas recomendadas: Tucumán Capital 4ª wave (Moreno San Martín 891 + Comba Salta 78 vía CPCE Tucumán, Monmany 9 de Julio 216, Acotto San Lorenzo 201, Demonte & Manzano Lamadrid 117) / Rosario 6ª wave (CPCESFE2 — Almada, Frasesores, Chiarotti) / Córdoba Capital 7ª wave (CPCE — Peinó mat.10194540, Cavaliere, MDV Av. Rafael Núñez 4775).
- [2026-08-17] Corrida 66: Córdoba Capital 6ª wave. 4/5 leads con email (2 dominio propio + 1 Yahoo + 1 Gmail), 1/5 sin email. OCAR – Bagur & Viano (ocar@ocar.com.ar, Deán Funes 669, fundada 1942 ⭐⭐⭐ LEAD ESTRELLA — firma más antigua del programa en todo el país), Pragma Consultores (info@pragmaconsultores.ar, 100% remoto y digital PyMEs ⭐), Sanguedolce / Cra. Verónica (cra.sanguedolce@yahoo.com.ar, impositivo+laboral Yahoo), Silvana Molina (molina.silvana@gmail.com, comex+BCRA A6401 Gmail ⭐), Peinó CPN+MBA (sin email, Ayacucho 367, contadorpeino.com con Cloudflare — buscar CPCE/matrícula 10194540 ⭐⭐). ~330 leads en Contactos. Email rate 80% (4/5). Descartados: Cavaliere (503 nuevamente), MDV (no encontrado en fuentes web), Guerrero (Villa Santa Cruz del Lago, no Córdoba Capital), S&G Estudio (Av. Córdoba CABA, no Córdoba Capital), Estudio Costas (Villa Carlos Paz, no Córdoba Capital). Nuevos descubiertos: OCAR 1942 (firma más antigua del programa ⭐⭐⭐), Silvana Molina (primer estudio con especialización comex+BCRA A6401 ⭐), Pragma (modelo 100% digital ⭐). Próximas corridas recomendadas: Córdoba Capital 7ª wave (buscar Peinó vía CPCE mat.10194540, Cavaliere vía Instagram @estudiocontablecavaliere, MDV vía CPCE) / Rosario 6ª wave (CPCESFE2 — Almada, Frasesores, Chiarotti) / Tucumán Capital 3ª wave (CPCE Tucumán — Moreno San Martín 891, Comba Salta 78).
- [2026-08-16] Corrida 65: Tucumán Capital 2ª wave. 5/5 leads con email (4 dominio propio + 1 Yahoo), 0/5 sin email. López Ríos & Asociados (contacto@lopezriossa.com, San Martín 890, desde 1982, miembro SMS Latinoamérica desde 2007 ⭐⭐ — segundo SMS del programa después de Hadad/Salta), SM Sánchez Matías Estudio Contable (danielamatias@sanchezmatias.com, General Paz 576, CUIT SANCHEZ MIGUEL MATIAS, miembro independiente de Crowe en Argentina ⭐⭐⭐ LEAD ESTRELLA — primero de red Crowe en el programa), Abdelnur & Asociados (gustavo_abdelnur@yahoo.com.ar, socios Ignacio Agustín Abdelnur CPN Tributación + Gustavo Daniel Abdelnur CPN Auditoría, clientes exportadores/importadores ⭐), Estudio Contable Jorge Toledo y Asociados (estudio@estudiojorgetoledo.com.ar, CPN Jorge Toledo, Salta 126, 27 años trayectoria, ángulo "Gestión Inteligente" ⭐), AMG y Asociados (entrada@amgyasociados.com, Lavalle 596, contabilidad+auditoría+impuestos+desarrollo de sistemas ⭐ primer estudio con dev de sistemas propio en Tucumán). ~325 leads en Contactos. Email rate 100% — primer wave virgen de Tucumán Capital, pool de alta calidad. Descartados: Estudio Moreno (sin email/solo formulario), Estudio Comba (sin email/formulario), Estudio SCR (dominio ENOTFOUND), Marcotullio y Godoy (ya prospectados 2026-06-13). Nuevos descubiertos: Sánchez Matías (Crowe ⭐⭐⭐ — único Crowe del programa), López Ríos (SMS ⭐⭐), AMG (dev de sistemas ⭐). Próximas corridas recomendadas: Tucumán Capital 3ª wave (Estudio Moreno San Martín 891 + Comba Salta 78 — vía CPCE Tucumán) / Córdoba Capital 6ª wave (CPCE Córdoba — Weissbein, Peinó, MDV, Guerrero, Cavaliere ⭐⭐⭐) / Rosario 6ª wave (CPCESFE2).
- [2026-08-15] Corrida 64: Salta Capital 4ª wave. 3/5 leads con email (todos dominio propio), 2/5 sin email. Aguilera y Asociados (info@aguilerayasoc.com.ar, CPN Flavio Aguilera, Florida 711, clientes agropecuarios/industriales/servicios NOA ⭐), Estudio Hadad y Asociados (estudio@hadadconsultores.com, Pueyrredón 563, miembro SMS, clientes minería+forestación ⭐⭐ primer SMS del programa en Salta), Specterman & Asociados (consultora@specterman.com.ar, Sandra Zabala, Rivadavia 690, consultora RRHH+contabilidad+impuestos ⭐ primera consultora multi-línea del programa en Salta), Guaymás/Rangeon (sin email, Necochea 470, 30+ años jurídico-contable — cargado como nuevo), Nexus Consultoría (sin email, Caseros 1642 — cargado como nuevo). ~320 leads en Contactos. Email rate 60% — señal de agotamiento del pool online en Salta Capital (pool libre casi exhausto tras 4 waves; wave 5 requiere CPCE Salta). Descartados: CMF (solo Facebook, sin email), L&N (sin email en ningún directorio), S&G/Taboada/Rodriguez (CABA/Buenos Aires, no Salta). Nuevos descubiertos: Hadad (SMS member ⭐⭐, Pueyrredón 563) y Specterman (multi-línea, Rivadavia 690). Próximas corridas recomendadas: Córdoba Capital 6ª wave (CPCE Córdoba — Weissbein, Peinó, MDV, Guerrero, Cavaliere ⭐⭐⭐ — mayor ROI esperado) / Rosario 6ª wave (CPCESFE2) / Salta Capital 5ª wave (vía CPCE Salta para CMF, L&N y nuevos).
- [2026-08-14] Corrida 63: Salta Capital 3ª wave. 5/5 leads con email (3 dominio propio + 1 Gmail + 1 Hotmail), 0/5 sin email. MR & Asociados (info@mryasociados.com.ar, Mariano Ramón CPA, Del Milagro 98, dos sedes Salta+Jujuy + outsourcing ⭐), Estudio Feccia & Asociados (estudiofeccia@gmail.com, Marcela Feccia CPN, 20 de Febrero 631, Gmail), Estudio Contable Romero y Asociados (estudioromeroimpuestos@hotmail.com, Ricardo Romero CPN MP 875, Alvarado 1399, atención por turno = cartera alta), Mi Contador de Salta (info@micontadordesalta.com, David Jorge Flores CPN Mat. 10-2286, 100% digital/remoto ⭐ — primer contador totalmente digital del programa en Salta), Consultora Pluss S.A. (consultora@pluss.com.ar, 25+ años, España 21, auditoría+impositivo+RRHH+outsourcing+precios de transferencia). ~315 leads en Contactos. Email rate 100% — tercera corrida consecutiva en Salta Capital con tasa perfecta. Stats endpoint devolvió 401 (gotcha conocido). Container reiniciado durante la corrida; retomada limpiamente. Descartados: Estudio D'Andrea (Godoy Cruz, Mendoza — no Salta), Masoli-Peveri-Palermo (San Justo BA), Lavalle (011 = CABA), CMF/Nexus/L&N/Guaymás-Rangeon (sin email publicado — reservados 4ª wave). Próximas corridas recomendadas: Salta Capital 4ª wave (CMF Laprida 455, Guaymás/Rangeon Necochea 470, Nexus Caseros 1642, L&N Las Heras, Aguilera Florida 711) / Rosario 6ª wave (CPCESFE2 — Almada, Frasesores, Chiarotti) / Córdoba Capital 6ª wave (vía CPCE — Weissbein, Peinó, MDV, Guerrero, Cavaliere).
- [2026-08-13] Corrida 62: Salta Capital 2ª wave. 5/5 leads con email (4 dominio propio + 1 Hotmail), 0/5 sin email. Freytes & Asociados (secretaria@estudiofreytes.com.ar, multi-área con equipo secretaría ⭐, Güemes 36), Barrantes & Asociados (info@barrantes.com.ar, tiene área de soporte en sistemas e informática = apertura tech ⭐⭐, Belgrano 1557), Estudio Contable NAAM / CPN Nora Acosta (naam_nora@hotmail.com, representación ante múltiples organismos fiscales, Parque Belgrano), Estudio Campastro — Consultores de Empresas (mario_campastro@campastro.com.ar, Mario Campastro, 50 años trayectoria ⭐, España 77), DOCTA Estudio Contable (info@estudiocontabledocta.com.ar, IIBB multilateral + sueldos + remoto 100% ⭐, El Carril). ~310 leads en Contactos. Email rate 100% — mejor corrida desde Rosario 3ª wave (corrida 58). Salta Capital prácticamente virgen: solo 2 leads desde 2026-06-14. Gea Consultores descartado (San Francisco Solano, Buenos Aires, no Salta). LACLÉ (Las Heras 1323 Salta) descartado (solo formulario web, sin email directo). MdP 5ª wave descartada hoy (19 leads ya en base + Terreu 503 + CIR formulario JS). Próximas corridas recomendadas: Rosario 6ª wave (CPCESFE2 para Almada, Frasesores, Chiarotti) / Salta 3ª wave / Córdoba Capital 6ª wave.
- [2026-08-12] Corrida 61: Rosario 5ª wave (búsqueda libre, sin CPCESFE2). 2/5 leads con email (1 dominio propio + 1 Gmail), 3/5 sin email. Scarabino & Asociados (info@scarabino.com, 35+ años, San Juan 4025, titular no publicado ⭐⭐), Estudio Contable MV (estudio.cpmv@gmail.com, Gmail, 2020, Wheelwright 1539, titular M.V. iniciales ⭐), Almada & Asociados Consultores Tributarios (sin email, Lorena Almada CPN UNR, Urquiza 2535 PB, sitio 503 ⭐⭐ — pre-identificada lista 5ª wave), Frasesores Estudio Contable (sin email, Dr. Matías Fernández + Dr. Matías Roldán, 2006, portal login ⭐ — buscar vía CPCESFE2/LinkedIn), Chiarotti Consultores SRL (sin email, Pablo Eugenio Chiarotti CPN, Urquiza 2185, solo Facebook ⭐). ~305 leads en Contactos. Email rate 40% — el pool online libre de Rosario está agotándose progresivamente (wave 5 libre < wave 4 60% < wave 3 100%). 6ª wave requiere CPCESFE2 o contacto directo con el Consejo (+54 341 477-2727). Sitios con 503 para reintentar: almadayasoc.com.ar, abriata.com, estudiolingua.com.ar. GS Consultora (gs-consultora.com.ar) parece dominio abandonado (ENOTFOUND). Próximas corridas recomendadas: Rosario 6ª wave (vía CPCESFE2 — Almada, Frasesores, Chiarotti + nuevos) / MdP 5ª wave (Terreu, BC, CIR cuando sitios activos) / Córdoba Capital 6ª wave (vía CPCE Córdoba — Weissbein, Peinó, MDV, Guerrero, Cavaliere).
- [2026-08-11] Corrida 60: Córdoba Capital 5ª wave. 2/5 leads con email (1 dominio propio + 1 Hotmail), 3/5 sin email. ACLIF (laura@aclif.com.ar, titular Laura, asesoramiento integral contable+laboral+impositivo+financiero ⭐⭐), Grupo Farah (estudiofarah@hotmail.com.ar, estudio contable+inmobiliario, primer lead doble rubro del programa ⭐), F. Weissbein & Asoc. (sin email, Federico Weissbein CPN Presidente Directorio Caja de Previsión CPCE Córdoba + Profesor titular UNC ⭐⭐⭐ — buscar vía CPCE dir. mat. 10-09765-8), Fernando Peinó (sin email, CPN+MBA UNC énfasis digital ⭐⭐ — buscar @crpeino o CPCE), Estudio MDV (sin email, Av. Rafael Núñez 4775, iniciales M.D.V., pre-identificado corrida 56). ~300 leads en Contactos. Email rate 40% — señal de agotamiento avanzado del pool libre en Córdoba Capital; wave 6 requiere CPCE Córdoba directorio. Candidatos con 503 para reintentar: Estudio Guerrero (estudio-guerrero.com.ar) y Cavaliere (estudiocavaliere.com.ar). ACP Asociados descartado (Córdoba, España — no Argentina). Próximas corridas recomendadas: Córdoba Capital 6ª wave (vía CPCE Córdoba — Weissbein, Peinó, MDV, Guerrero, Cavaliere) / MdP 5ª wave / Rosario 5ª wave (vía CPCESFE2).
- [2026-08-10] Corrida 59: Rosario 4ª wave. 3/5 leads con email (2 dominio propio + 1 Hotmail verificado), 2/5 sin email. Rubiolo & Asociados (contacto@rubiolo.ar, Rubén+Nicolás Rubiolo, 50 años segunda generación ⭐⭐), Galleano-Zamorano y Asoc. (estudiogalleano-zamorano@hotmail.com, Silvio Galleano CPN-UNR, 50+ años multidisciplinario CPs+Doctores Admin+Sociólogos ⭐), Estudio GVL/Graciela Vargas Landriel (info@gracielavargaslandriel.com, 5 profesionales incl. especialista en procesos ⭐), Fittipaldi y Asoc. (sin email, 17+ prof. bilingüe 55+ años, Jorge Fittipaldi en FECOI), Gallar Forli y Asoc. (sin email, sin sitio web, Catamarca 1653). ~295 leads en Contactos. Tasa email 60% — señal de agotamiento del pool online en Rosario; wave 5 requiere CPCESFE2 para Zampa, Sivori Freytes, Fittipaldi, Gallar Forli, Almada. Próximas corridas recomendadas: Rosario 5ª wave (vía CPCESFE2) / Córdoba Capital 5ª wave (Macario, MDV, Castaño via CPCE) / MdP 5ª wave.
- [2026-08-09] Corrida 58: Rosario 3ª wave. 5/5 leads con email de dominio propio (100%). Felcaro Roldán & Asoc. (contacto@felcaroroldanyasoc.com.ar, PKF International partner, 2 socios ⭐⭐), Fattal Jaef & Asoc. (contacto@estudiofattaljaef.com.ar, desde 1967, 57 años, multidisciplinario ⭐⭐), Lorenzini y Asoc. (estudio@lorenziniyasoc.com.ar, 40+ años, CPN+Abogada dual), Calore & Asoc. (contacto@estudio-calore.com.ar, desde 1976, concursos y quiebras), ECC Estudio Cooperativo Contable (info@estudiocoopcontable.coop.ar, coop autogestionada, sector social/público). Lorenzo y Asociados descartado (confirmada sucursal Santa Rosa La Pampa). ~290 leads en Contactos. Próximas corridas recomendadas: Rosario 4ª wave (Graciela Zampa, GS Consultora, GVL, Fittipaldi vía CPCESF) / Córdoba Capital 5ª wave (Macario, MDV, Castaño via CPCE) / MdP 5ª wave.
- [2026-08-08] Corrida 57: Rosario 2ª wave. 5/5 leads con email (4 dominio propio + 1 Gmail). Addoumie & Tomé (ex-Deloitte, 2 socias, impositivo+auditoría multi-sector ⭐), A.C.I.F. (De Pauli + Samborski, 30+ años, auditoría+laboral, red interdisciplinaria ⭐), LESA (Leandro Giordani, foco PyMEs+emprendedores), CPB (estudio digital-cloud, sin socio nombrado), Guastella & Asoc. (agro+comex+industrial, 30+ años, Gmail, pre-identificado 17/06/2026). ~285 leads en Contactos. La Plata 5ª wave descartada por pool exhausto (sitios caídos, solapamiento con corridas anteriores). Próximas corridas recomendadas: Rosario 3ª wave / Córdoba Capital 5ª wave (Macario, MDV, Castaño via CPCE) / MdP 5ª wave (cuando Terreu/BC/CIR activos).
- [2026-08-07] Corrida 56: Córdoba Capital 4ª wave. 4/5 leads con email (2 dominio propio + 2 Gmail), 1/5 sin email. Borgarello y Asociados (Claudio Borgarello, 20+ años, consultoría internacional + auditoría, email nominativo ⭐), K&S Contadores Públicos (Marcelo Kanoivicki, 25+ años, precios de transferencia + compliance internacional ⭐), Estudio Contable CSL (Gmail, sin nombre titular, Bedoya 868), Grupo Blason (Gmail, sin nombre titular, Urca/Patria), Castaño Gomez Castaños & Asoc. (Juan Martín Castaño, sin email). ~280 leads en Contactos. Pre-identificados Macario y MDV sin email disponible online — candidatos para 5ª wave vía CPCE Córdoba. Próximas corridas recomendadas: Córdoba Capital 5ª wave (Macario, MDV, Castaño via CPCE) / La Plata 5ª wave (vía CPBA) / MdP 5ª wave (cuando Terreu/BC/CIR activos).
- [2026-08-06] Corrida 55: Córdoba Capital 3ª wave. 5/5 leads con email (4 dominio propio + 1 Gmail). Estudio Bruera (Federico A. Bruera, 60+ años segunda generación, distinto del Bruera SF ⭐), LACLÉ Estudio Jurídico Contable (Alfredo I. Carabajal + 2 socios, firma dual con sucursal en Salta ⭐), Estudio Contable Pérez Rodríguez (José Antonio Pérez Rodríguez, desde 1965 59 años), Fussion Consultora (info@fussionconsultora.com, Tax+Legal+Contable+Payroll+Intl, sin nombre socio), Estudio Dominguez y Asociados (Gmail, desde 1993 pionero online, sin nombre titular). ~275 leads en Contactos. Pivot correcto: Córdoba 3ª wave dio 5/5 email vs 60% de La Plata wave 4. Próximas corridas recomendadas: Córdoba Capital 4ª wave (Macario, CSL, Blason, MDV) / La Plata 5ª wave (vía CPBA/licuo) / MdP 5ª wave (cuando Terreu/BC/CIR activos).
- [2026-08-05] Corrida 54: La Plata 4ª wave. 3/5 leads con email (todos dominio propio), 2/5 sin email. Estudio Contable Paredes (Joaquín Paredes, Calle 528 — DIFERENTE del Paredes/adminparedes.com prospectado 01/08, doble flujo impositivo+consorcios ⭐), Estudio Artigas (José + Brenda Artigas, familia 30 años, sitio 503 email confirmado Google), Estudio Lanzillotta (Andrea Lanzillotta, estudio JURÍDICO para PyMEs/emprendedores, primer jurídico puro de La Plata waves ⭐), Pasari Lamothe Coulomme (sin email, multi-socio cobertura regional), Andrea Ducar (sin email, solo WhatsApp). ~270 leads en Contactos. Orbea descartado (dominio vendido). Wave 4ª tiene menos email rate (60%) que waves 1-3 (93-100%) — el pool de fácil acceso digital se está agotando. Próximas corridas recomendadas: La Plata 5ª wave (vía CPBA La Plata o licuo) / Córdoba 3ª wave / MdP 5ª wave (cuando Terreu/BC/CIR vuelvan activos).
- [2026-08-04] Corrida 53: Mar del Plata 4ª wave. 5/5 leads con email (3 dominio propio + 2 Gmail). Los 6 candidatos pre-identificados resultaron sin email disponible (pivot a nuevos). ECGM (Gonzalez-Mallistreli-Rodriguez, desde 1998, portal propio ⭐), Estudio Ardiles (Falucho 1254, dominio propio), ACG Alquezar-Colombo-Galván (35 años, 3 socios, jurídico-contable ⭐), Estudio Otamendi (desde 2001, dominio propio), MB Estudio Integral (Gmail, Facebook). ~265 leads en Contactos. Próximas corridas recomendadas: Mar del Plata 5ª wave (Terreu, CIR, BC — revisar cuando sitios estén activos) / La Plata 4ª wave (Paredes/Joaquín, Orbea) / Córdoba 3ª wave.
- [2026-08-03] Corrida 52: La Plata 3ª wave. 5/5 leads con email (4 dominio propio + 1 personal Gmail). Ferrari & Asociados (Alejandro Ferrari, 28 años trayectoria ⭐), Estudio Taxation (Ana Laura Sabio, multipaís + capacitaciones ⭐), ACF Consultora (Yesica Vicario, CP+LAE ⭐), Estudio Zambernardi (sin nombre titular, sitio 503 pero email activo), Contalp (estudio 100% online, digital-first). ~260 leads en Contactos. Estudio Piccoli-Hernando y Venturini descartados (sin email online). Próximas corridas recomendadas: La Plata 4ª wave (Paredes/Joaquín — verificar independencia de adminparedes.com) / Mar del Plata 4ª wave / Córdoba 3ª wave.
- [2026-08-01] Corrida 51: La Plata 2ª wave. 5/5 leads con email verificado (4 dominio propio + 1 personal). Estudio Garcia (Fernando D. Garcia, menciona IA en su sitio ⭐⭐), Tabani (3 profesionales ⭐⭐), Consultoría Jurídico Contable Venice+Vega Pallaro (dual jurídico-contable ⭐), Bordagaray (20+ años, 4 áreas), Paredes (contabilidad+consorcios). ~255 leads en Contactos. Próximas corridas recomendadas: La Plata 3ª wave / Mar del Plata 4ª wave / Córdoba 3ª wave.
- [2026-07-31] Corrida 50 **HITO ~250 leads**: Mar del Plata 3ª wave. 5/5 leads con email dominio propio (KMP Gestión, Moreno Bech, Lemberger, GC Consultora, JDY Asociados). Pivot estratégico desde PBA Sur (baja presencia digital) a MdP (alta presencia garantizada). KMP Gestión y JDY Asociados son candidatos ⭐⭐ por perfiles únicos en el programa (Transformación Digital y gestión contenciosa ARCA). Ángulo: post-pico ARCA → sistematizar antes del cierre de ejercicio diciembre 2026. Próximas corridas recomendadas: Mar del Plata 4ª wave / La Plata 2ª wave / Córdoba 3ª wave.
- [2026-07-30] Corrida 49: Punta Alta (Partido de Coronel Rosales, PBA Sur) inaugurada. 0/5 leads con email (patrón baja presencia digital extendido incluso a ciudad de ~60k). ~245 leads en Contactos. Próximas corridas recomendadas: Mar del Plata 3ª wave / La Plata 2ª wave / Córdoba 3ª wave (mayor presencia digital garantizada). CPBA delegación Bahía Blanca (dlgbahiablanca@cpba.com.ar) cubre Coronel Rosales — fuente para emails futuros.
- [2026-07-29] Corrida 48: Coronel Pringles (PBA Sur) + Benito Juárez (PBA Sur) inaugurados. 2/5 leads con email (ambos dominio propio: Coronel Estudio, Cañete Sastre). ~240 leads en Contactos. Ángulo pivotado a post-pico fiscal: "terminó julio, sistematizá antes del cierre de ejercicio". 3 leads sin email para corrida futura vía CPBA delegaciones locales.
- [2026-07-27] Corrida 47: Coronel Suárez (PBA Sur) + Balcarce (PBA Sur) inaugurados. 3/5 leads con email (2 con dominio propio verificado: Gariglio, Neri Asociados). ~235 leads en Contactos. **Último día del vencimiento RG ARCA 5851/2026 — OUTREACH_ENABLED=true es la acción de mayor impacto posible.**
- [2026-07-26] Corrida 46: Saladillo + Bolívar (PBA Centro-Sur/Centro) inaugurados. 0/5 leads con email (ciudades con baja presencia digital de email). ~230 leads en Contactos. **Vencimiento RG ARCA 5851/2026 MAÑANA 27/07 — activar OUTREACH_ENABLED=true es obligatorio.**
- [2026-07-25] Corrida 45: Lincoln (PBA Noroeste) inaugurado. 5/5 leads con email. ~225 leads en Contactos. Última corrida antes del vencimiento RG ARCA 5851/2026 el 27/07. **Activar OUTREACH_ENABLED=true.**
- [2026-06-14] Corrida borrador expandida a Salta Capital + Mar del Plata. Salta: Estudio Diéguez (email inferido, ZoomInfo) + Simesen de Bielke (referente NOA >50 años, email de dominio propio). Mar del Plata: Posadas (email personal verificado), Apphatie (sin email), B&R/SMS (genérico, sin nombre). 3 emails escritos, 2 sin contactar.

## Gotchas descubiertos (continuación — 2026-06-20)
- [2026-06-20] Juan Pablo Melnik (Catamarca, CPN Matrículas 1117): Vocal Titular 1 CPCE Catamarca, docente FCE UNCa (carrera CPN), síndico judicial, speaker sobre "Digitalización del Estudio Contable" en CPCE Catamarca (taller reprogramado 2x por demanda). Tiene YouTube propio con contenido de estudio contable digital. Perfil de adoptador temprano idéntico a Rojas Naser ⭐⭐. CANDIDATO PRIORITARIO para encontrar email en corrida futura (vía cpcecat.org.ar comisiones, LinkedIn o YouTube). Ángulo sugerido: "ya enseñás digitalización — OPTIMIZAR es la capa de automatización que le sigue al software".
- [2026-06-20] Marnetto & Brigido (La Rioja Capital, desde 1980): email info@estudiomarnetto.com.ar verificado (dominio propio). Primer estudio de La Rioja Capital en el programa. Servicios: impositivo, contable, legal, agropecuario, proyectos de inversión. Candidato ⭐ para primer envío en La Rioja.
- [2026-06-20] La Rioja Capital tiene baja presencia web de estudios contables. La mayoría usa solo directorios físicos (Licuo, argentino.com.ar) sin sitio propio. Fuentes adicionales para corridas futuras: CPCE La Rioja, Estudio Quijano y Asociados, Estudio José Mario Brizuela (Carmelo Valdez 165), AP Group (San Martin 117 - 5º Piso, ECONNREFUSED hoy).
- [2026-06-20] Catamarca Capital tiene capacidad para 5+ corridas adicionales. Candidatos identificados: Estudio Haddad y Asociados (Rojas 600 — Juan Pablo Haddad CPN, robado en 2019 y siguió operando), Estudio Vega Pedro-Maria (Vicario Segura 782), Estudio Cordoba Mauvecin (República 476), Rivera Michea & Asociados (email pendiente).
- [2026-06-20] CPCE Catamarca (cpcecat.org.ar): sitio activo, publica comisiones con nombres de vocales. Fuente confiable para encontrar emails de profesionales en corridas futuras. Melnik es Vocal Titular 1 → su email probablemente publicado en página de autoridades.
- [2026-06-20] Decisiones tomadas: La Rioja Capital (primera incursión) + Catamarca Capital (primera incursión). Completa el cinturón NOA (Mendoza ✓, Tucumán ✓, Salta ✓, Jujuy ✓, La Rioja ✓, Catamarca ✓). 5/5 × 200 al CRM. Hito: 50 leads en borrador (10 corridas).

## Gotchas descubiertos (continuación — 2026-06-19)
- [2026-06-19] Rojas Naser (Jujuy): CPN speaker sobre Libro de Sueldos Digital en CPCEs de Mendoza, Río Negro, San Luis, La Rioja, Entre Ríos y Jujuy. Usa software ISO 9001. Mentalidad tech consolidada → ángulo "capa siguiente de automatización" mucho más efectivo que el ángulo de dolor estándar. Candidato ⭐⭐ para primer envío real en Jujuy.
- [2026-06-19] Estudio Lasquera (Jujuy): cofundadoras Gabriela Lasquera y Mirta Puente. Email cpnglasquera@estudiolasquera.com.ar verificado (dominio propio). Web en mantenimiento pero email activo. Primer Jujuy del programa.
- [2026-06-19] Alvarenga & Asociados (Posadas, Misiones): primera incursión de OPTIMIZAR en Misiones. Email info@estudioalvarenga.com.ar verificado (dominio propio). Servicio dual laboral + impositivo → ángulo de doble carga.
- [2026-06-19] Grosso Juárez y Asociados (Jujuy): 20+ años, dos socios (D. Grosso y B. Juárez). Sitio estgrossojuarez.com caído (ECONNREFUSED). Email dgrossso@arnet.com.ar inferido desde resultados de búsqueda. Validar antes del envío real vía CPCE Jujuy. Arnet como proveedor sugiere profesional establecido.
- [2026-06-19] Jujuy tiene capacidad para 5+ corridas adicionales. Candidatos para próximas corridas: BMB Estudio Contable & Gestión (Belgrano 775), Estudio M&Co Soluciones Empresariales, Estudio Velazquez, Daniel Hugo Guantay (sin email), Estudio Amerise.
- [2026-06-19] Posadas (Misiones) tiene 20+ estudios en directorio guia-misiones.miguiaargentina.com.ar. Para próximas corridas: Estudio Lindstrom-Ramirez y Asoc. (Jujuy 2126), Zimmermann Estudio Contable y Jurídico (San Lorenzo 1752), Britto Julio C e Hijo, Pretzel y Asociados (Av Lavalle 2634).
- [2026-06-19] Corrientes Capital: segundo intento sin resultados de calidad. Facebook bloquea sin login; CPCE Corrientes no devuelve directorio privado via ACGRA; Páginas Amarillas renderiza vacío. Postergado hasta contar con fuente dedicada (CPCE Corrientes directorio matriculados).
- [2026-06-19] Yellpo.com: dominio en liquidación (redirige a GoDaddy "for sale"). No usar como fuente en corridas futuras.
- [2026-06-19] Decisiones tomadas: Jujuy Capital (primera incursión NOA) + Posadas Misiones (primera incursión NEA/Misiones). 5/5 × 200 al CRM.

## Gotchas descubiertos (continuación — 2026-06-18)
- [2026-06-18] Pronea (Resistencia, Chaco): equipo interdisciplinario CPN + abogados, 20+ años en el NEA. Eduardo Muñoz Manni (CPN). Email propio (info@pronea.com.ar). Candidato ⭐ para primer envío en el NEA — sector con baja exposición a propuestas tech.
- [2026-06-18] Estudio San Cristóbal (Resistencia, Chaco): familia San Cristóbal, 40+ años, segunda generación. Actuación en Chaco y todo el NEA. Daniel San Cristóbal (UNNE 1989) es el socio activo más reciente. Candidato ⭐ para primer envío en el NEA.
- [2026-06-18] Resistencia (Chaco) tiene capacidad para 5+ corridas adicionales. Primer NEA prospectado — mercado poco saturado por propuestas tech. Posibles fuentes futuras: guia-chaco.miguiaargentina.com.ar, licuo.com.ar/resistencia, Páginas Amarillas Resistencia.
- [2026-06-18] Corrientes Capital: múltiples búsquedas sin resultados de calidad (estudios sin sitio web accesible o confundidos con "Av. Corrientes" de CABA). Postergado a corrida futura. Fuente sugerida: CPCE Corrientes (buscar directorio matriculados).
- [2026-06-18] SBS Estudio Jurídico y Contable (San Juan): nombre de socio no publicado en el sitio. Investigar vía cpcesj.org.ar (tiene sección "consulta de asesor") o LinkedIn antes del envío real. Email Gmail → deliverability más baja que dominios propios.
- [2026-06-18] Lescuras & Asoc. (San Juan, 48+ años, 300+ clientes): contacto solo por WhatsApp/teléfono, sin email publicado. Candidato de alta calidad para corrida futura con investigación adicional (cpcesj.org.ar o LinkedIn).
- [2026-06-18] cpnmapsa.com (Estudio Manrique-Palacio-Saball, San Juan): ECONNREFUSED. Candidato para corrida futura cuando el sitio esté accesible.
- [2026-06-18] Decisiones tomadas: San Juan Capital + Resistencia/Chaco (NEA primera incursión). 5/5 × 200 al CRM.

## Gotchas descubiertos (continuación — 2026-06-17)
- [2026-06-17] Bisonni Estudio Contable (Rosario): único estudio del programa que ofrece Business Intelligence + tableros de control como servicio. También criptos y activos digitales. Email personal (daniel.bisonni@hotmail.com.ar). Candidato ⭐⭐ para primer envío real.
- [2026-06-17] Estudio Pereiro Pereiro (Rosario): única especialización en recupero IVA exportadores del programa. Si convierte, abre segmento "estudios con clientes comex" para corridas futuras (Avellaneda 1435, gustavopereiro@hotmail.com).
- [2026-06-17] Contadores Rosario (Pablo Morales): certificación ISO 9001:2015 — rara en el sector. Primera empresa certificada en calidad del portafolio. Señal de mentalidad de proceso estructurado.
- [2026-06-17] Guastella & Asoc (Rosario, Córdoba 797 P.5): 30+ años, especializado en agro/industria/comex. Email Gmail genérico (estudiocontableguastella@gmail.com) pero SIN nombre de socio publicado. Reservar para corrida futura (investigar titular en CPCESF o LinkedIn).
- [2026-06-17] Priotti & Asociados (Rosario, con oficinas en Uruguay): email protegido por JavaScript en el sitio web. No extraíble. Estudio con perfil contable+jurídico interesante. Reservar para corrida futura (intentar vía formulario web o CPCESF).
- [2026-06-17] Rosario tiene capacidad para 10+ corridas adicionales — mercado muy poco trabajado (8 leads en total tras esta corrida, en una ciudad de 1.4M).

## Gotchas descubiertos (continuación — 2026-06-15)
- [2026-06-15] GL Estudio (Bahía Blanca): segundo email operativo estudiogl@bvconline.com.ar (BVConline, plataforma de verificación de negocios). Puede ser canal secundario si info@ no responde.
- [2026-06-15] Estudio Vermeulen (Javier Vermeulen, Neuquén + CABA, 2005): email real no extraíble del sitio (contact page 404; formato enmascarado en WebFetch). Candidato para corrida futura vía LinkedIn o CPCE Neuquén.
- [2026-06-15] RS Contadores Neuquén (Belgrano 1216): misma limitación de email enmascarado. Titular no publicado. Candidato corrida futura.
- [2026-06-15] Vaca Muerta angle: Estudio Carnicero confirma nicho de estudios contables especializados en Oil & Gas en Neuquén. Fuente valiosa: Guía Vaca Muerta (guiavacamuerta.com/categorias/estudios-contables.htm). Explorar en corrida dedicada.
- [2026-06-15] CPN Zelarayán (Neuquén): contadoras/contadores independientes sin equipo = CTA de máxima urgencia en temporada pico. Segmento a explorar más en Patagonia.
- [2026-06-15] CPCE Bahía Blanca: publica directorio de matriculados — fuente para corridas futuras en la ciudad (quedan sin cubrir Estudio Villar, Estudio Correa y otros).
- [2026-06-15] CRM stats endpoint (/api/crm/stats) respondió 401 durante la corrida. No bloquea operación pero limita la lectura de métricas de tasa de respuesta. Reportar al equipo de desarrollo.
- [2026-06-16] Hay dos estudios "Bruera" en Argentina: Estudio Bruera Santa Fe (estudiobruera.com / Mitre 5555, SF) y Estudio Bruera Córdoba (estudiobruera.com.ar / Italia 2981, Córdoba). Son estudios diferentes. No confundir al hacer outreach.
- [2026-06-16] SB Estudio Betique (SF): publica email personal slbetique@outlook.com Y sbetique@gmail.com + WhatsApp. Alta accesibilidad digital, ideal para test de primer lote cuando se active envío.
- [2026-06-16] Estudio Dutto (SF): único estudio del programa que declara servicios "informático-tecnológico". Ángulo diferenciado vs. corridas previas. Director Martín Dutto: perfil académico UNL (adoptante temprano).
- [2026-06-16] Estudio Capri (SF): email alternativo recepcion@estudiocapri.com y aangeloni@estudiocapri.com (San Justo). Usar si mcapri@ no responde.
- [2026-06-16] Sitios caídos en Paraná esta corrida: escales.com.ar (503), durandoyasociados.com.ar (ECONNREFUSED), estudiodlc.com (ECONNREFUSED), diaz-barzola.com.ar (403). Socios DLC identificados: Deharbe, Castellani, López. Todos son candidatos para corrida futura.
- [2026-06-16] paranaonline.com.ar lista estudios y contadores en Paraná con datos. Fuente valiosa para corridas futuras en Entre Ríos (Paraná, Concordia, Gualeguaychú, Colón).

## Gotchas descubiertos
- Lorenzo y Asociados (red nacional, sede en Bella Vista BA) lista una sucursal "Santa Rosa" — ante la duda se descartó; verificar si esa Santa Rosa es La Pampa antes de incluirlos.
- Tres de cinco emails encontrados son buzones genéricos (estudio@, info@, contacto@). Para estudios más chicos los emails personales de socios aparecen en la web; para estudios con red/alianzas no siempre.
- Disparador transversal más potente identificado: temporada DDJJ Ganancias/Bienes Personales período 2025, vencimiento extendido a julio 2026 (RG ARCA 5851/2026) — todos los estudios contables en pico de carga.
- [2026-06-12] Estudio Varese (Martínez, GBA, desde 1960): no publica nombres de socios. Candidato para corrida futura con investigación adicional (LinkedIn/CPCE).
- [2026-06-12] Martínez Cataldi y Asociados (CABA, Coghlan): tampoco publica socios. Email funcional pero sin nombre para personalizar. Reservar para corrida futura.
- [2026-06-12] En estudios con equipo grande (del Amo, 7+ profesionales), el ángulo "multiplicador" funciona mejor que el de "ahorro de horas de un solo contador".
- [2026-06-13] Implementadores Xubio en Mendoza (Torre-Pulisich, Maipy): ya adoptaron tecnología contable — apertura natural a capa siguiente de automatización. Ángulo sugerido: "ya usás Xubio, OPTIMIZAR es lo que viene después".
- [2026-06-13] Estudio Godoy y Asociados (Tucumán, 30 años): sin nombre de socio publicado. Investigar vía LinkedIn o CPCE de Tucumán antes de activar envío.
- [2026-06-13] Estudios del NOA (Tucumán, Salta, Jujuy) reciben menos propuestas tech que CABA — posible diferenciador en próximas corridas.
- [2026-06-14] Estudio Diéguez (Salta, 11-50 prof.): web devuelve 403, email gdieguez@estudio-dieguez.com.ar inferido vía ZoomInfo. Validar antes del envío real.
- [2026-06-14] Simesen de Bielke (Salta, >50 años): referente NOA en impuestos, ex-presidente CPCE, dictan Posgrado en UNSa. Muy consultados por pares → posible early adopter de tech y multiplicador. Email "administracion@" semi-genérico pero de dominio propio; dirigido a Valeria (2ª gen).
- [2026-06-14] Estudio Apphatie (Mar del Plata, desde 1975, 3 generaciones): muy consolidado pero sin email publicado. CPCE Buenos Aires puede ser fuente para conseguir contacto.
- [2026-06-14] B&R / SMS Latinoamérica (Mar del Plata): perfil corporativo con red regional — posiblemente los socios no son públicos. Investigar vía LinkedIn o SMS Argentina.
- [2026-06-14] Para Salta en general: La Guía Salta lista 20+ estudios pero la mayoría sin web propia. CPCE de Salta puede tener directorio de matriculados con emails. Fuente valiosa para próximas corridas en el NOA.

## Gotchas descubiertos (continuación — 2026-07-10)
- [2026-07-10] Estudio Mancinella & Asociados (Moreno, ~20 años): Pablo Mancinella, fundador. Email info@estudiomancinella.com.ar (dominio propio, verificado). Servicios: auditoría, RRHH/sueldos, impuestos AFIP/ARBA, consultoría administrativa. Perfil PyME consolidado en GBA Oeste. Candidato ⭐ primer envío en Moreno. Ángulo: casi 20 años de trayectoria = cartera pesada, automatizar el flujo manual es el siguiente paso obvio.
- [2026-07-10] Sendros & Asociados (Moreno, desde 2013): CP Tatiana Sendros, fundadora. España 714 4to A, Moreno. Email info@estudiosendros.com.ar (dominio propio, verificado). Especialidad: PyMEs y cooperativas = vencimientos cruzados en julio. Candidata ⭐ primer envío en Moreno.
- [2026-07-10] SMA Estudio Contable Integral (Moreno): titular S. Arias (nombre completo no publicado). Victorica 525, Moreno. Email nominativo sarias@smaestudio.com.ar (dominio propio, verificado). Servicios integrales: impuestos, sueldos, balances, auditorías, trámites IGJ/DPPJ. Email nominativo con inicial solamente — personalización reducida.
- [2026-07-10] Estudio Contable Blanco (Moreno, 35+ años): sin email publicado. Sitio web estudioblanco.net con error 503. Presencia en redes (@estudiocontableblanco, blancoestudiocontable). Candidato para corrida futura cuando el sitio esté operativo o vía CPBA delegación Moreno.
- [2026-07-10] **Moreno (GBA Oeste):** municipio de ~450k hab. Densidad media de estudios con web propia. cercanooeste.com es la fuente más efectiva para la zona. Capacidad 5+ corridas adicionales. Candidatos pendientes: Estudio Blanco (buscar email), Estudio Contable Impositivo Moreno, Estudio Jurídico Contable MG, otros en licuo.com.ar/moreno y cercanooeste.com.
- [2026-07-10] **José C. Paz (GBA Norte):** municipio de ~300k hab. BAJA presencia digital de estudios contables — ninguno con web propia encontrada, solo Facebook/Instagram. Estrategia recomendada: CPBA delegación José C. Paz para obtener directorio de matriculados con emails. Arriegui es el único lead con identidad mínima (Facebook) en esta corrida. Mercado existe pero requiere estrategia alternativa.
- [2026-07-10] **HITO: 150 leads en borrador (30 corridas).** Moreno (GBA Oeste) inaugurado ✓. José C. Paz (GBA Norte) inaugurado ✓. GBA: 17 municipios cubiertos. Hito de 150 leads.
- [2026-07-10] **ALERTA TIMING MÁXIMA (17 días):** el vencimiento RG ARCA 5851/2026 (27/07/2026) está a 17 días. Con 150 leads en Contactos (≥130 con email válido), urgencia máxima para activar `OUTREACH_ENABLED=true`.

## Gotchas descubiertos (continuación — 2026-07-07)
- [2026-07-07] Estudio Paz & Asoc. (Vicente López, 2022): Pablo Alejandro Paz, fundador. Ávalos 2829, VL. Email info@estudiopaz.com.ar (dominio propio, verificado). Blog técnico activo con artículos recientes sobre ARBA/AGIP. Perfil de adoptador temprano ⭐. Ángulo: estudio joven y digital — OPTIMIZAR es la capa de automatización que le sigue al crecimiento digital.
- [2026-07-07] Parra Estudio Contable (Olivos, Vicente López, 25+ años): sin nombre de socio publicado. Email consultas@estudioparra.com.ar (dominio propio, verificado). Carlos Gardel 2001, Olivos. Sitio: estudio-parra.com. Cartera consolidada en zona de alta renta. Candidato para corrida futura con investigación adicional del nombre del socio vía CPBA delegación Vicente López.
- [2026-07-07] Estudio Contable Collado (Vicente López, 30+ años): email estudiocollado@gmail.com obtenido del registro oficial de comercios del municipio (comercios.vicentelopez.gov.ar). Ing. Guillermo Marconi 2324. Tel.: 11 6525-2656. Nombre de socio no publicado. 30+ años + cartera PyME = alto volumen DDJJ julio. Candidato para buscar nombre socio vía CPBA.
- [2026-07-07] Estudio Contable MD (Tigre, fundado por D'Agostino + Mammarella): PRIMER ESTUDIO 100% DIGITAL del programa. Sin sede física, operación virtual completa. CP Juan Ignacio D'Agostino (UBA) + CP Lucila Belén Mammarella (UNSAM). Email nominativo ignacio.dagostino@mdestudiocontable.com.ar. Matriculado CPCE PBA + CPCECABA. Ángulo diferenciado único: "ya eliminaron la oficina, automatizar el flujo manual es el paso siguiente obvio". Candidato ⭐ primer envío en Tigre.
- [2026-07-07] Estudio Trinchinetti (San Fernando, matrimonio CPNs): Dr. Carlos A. Trinchinetti + Dra. Adriana E. Trinchinetti. Junín 1356, San Fernando. Email clientes@estudiotrinchinetti.com.ar (dominio propio). Servicios societarios + fiscales + administraciones rurales = vencimientos cruzados múltiples en julio. Candidato ⭐ primer envío en San Fernando.
- [2026-07-07] **Vicente López:** municipio de alta renta del GBA Norte (~270k hab). Directorio oficial de comercios (comercios.vicentelopez.gov.ar) es fuente confiable con email y teléfono verificados por el municipio. Alta densidad de estudios con web propia. Capacidad 10+ corridas. Candidatos pendientes: Budic Antonio (J. de Garay 2509, Olivos — sin email, investigar CPBA), P&L Estudio (sitio caído HTTP 500), Estudio Integral TAS (@estudiointegraltas Instagram).
- [2026-07-07] **Tigre:** municipio en crecimiento del GBA Norte (~350k hab). Primer estudio digital nativo (MD) encontrado. Baja saturación de propuestas tech. Candidatos pendientes para corridas futuras: otros estudios en licuo.com.ar/tigre, Don Torcuato, General Pacheco. Capacidad 5+ corridas.
- [2026-07-07] **San Fernando:** primer estudio encontrado con perfil rural+societario (Trinchinetti). Mercado con potencial. Capacidad 5+ corridas.
- [2026-07-07] **HITO: 135 leads en borrador (27 corridas).** Vicente López (GBA Norte) inaugurada ✓. Tigre (GBA Norte) inaugurado ✓. San Fernando (GBA Norte) inaugurado ✓. GBA: 11 municipios cubiertos. Próximos GBA sugeridos: San Isidro, Hurlingham, Pilar, Florida orbital.
- [2026-07-07] **ALERTA TIMING MÁXIMA (20 días):** el vencimiento RG ARCA 5851/2026 (27/07/2026) está a 20 días. Con 135 leads en Contactos (≥115 con email válido), el warm-up debe iniciarse urgente. La ventana de activación óptima SE CERRÓ — cada día adicional sin envío reduce la efectividad del timing.

## Gotchas descubiertos (continuación — 2026-06-30)
- [2026-06-30] Pagliano Ciencias Económicas (San Rafael, Mendoza): Diego Hernán Pagliano, CPN + Lic. Adm. Empresas (UNCuyo), CUIT 20-25766335-4 verificado. Estudio unipersonal, mentor en Cámara de Comercio de San Rafael. Email personal Gmail verificado vía CUITonline. Primer candidato ⭐ San Rafael. Ángulo: estudio unipersonal = todo el pico de julio recae sobre él.
- [2026-06-30] Estudio Contable AG (San Rafael, Mendoza): socios Renzo O. Gili Carrillo (CPN UNCuyo) + María Celeste Andreoni. Barcala 547 Of. 2-3 / Av. Rivadavia 55, San Rafael. Email genérico info@estudiocontableag.com (dominio propio). Segundo lead San Rafael. Buscar email personal de Gili Carrillo vía CPCE Mendoza para corrida futura.
- [2026-06-30] ECOAG (Olavarría, Buenos Aires): estudio especializado en gestión agropecuaria. Titular Giacomaso (inicial S., nombre no confirmado). Email sgiacomaso@gmail.com visible en ecoag.com.ar. Cartera en 6 ciudades PBA (productores agro). Primer lead Olavarría. Ángulo: cartera agro = DDJJ complejas en julio.
- [2026-06-30] Estudio Contable Ibarlucía (Olavarría, Buenos Aires): Contadora Vanesa Ibarlucía. Av. Colón 1919, Olavarría. Email estudiocontableibarlucia@gmail.com verificado en sitio propio. Cartera diversa: cooperativas, constructoras, fideicomisos. Segundo lead Olavarría con email verificado.
- [2026-06-30] Estudio Secondi & Asociados (Olavarría, Buenos Aires): Belgrano 2013. Clientes corporativos: Arcor, Loma Negra, La Serenísima, Papel Misionero, CMPC, Cementos Avellaneda. Sistema propio e-7400. Sin email publicado ni nombre de titular. Candidato ⭐ para corrida futura — investigar vía CPBA Olavarría o LinkedIn. Perfil corporativo diferente al ICP habitual pero potencial alto.
- [2026-06-30] San Rafael, Mendoza: baja presencia digital en estudios contables. La mayoría solo figura en directorios (Licuo, MisterWhat, PaginasAmarillas) con teléfono y dirección pero sin web propia ni email. Fuente efectiva: búsquedas de nombre en Facebook + Google. CPCEMZA (cpcemza.org.ar) tiene padrón de matriculados accesible y delegación San Rafael — fuente clave para próximas corridas. Capacidad para 10+ corridas en San Rafael (23+ estudios en MisterWhat, 17+ en guia-mendoza, 18+ en infoisinfo pero sin contacto digital).
- [2026-06-30] Olavarría, Buenos Aires: primera incursión exitosa. Hub agroindustrial (~100k hab, Loma Negra/cemento + agro). Baja exposición tech = diferenciador real. Candidatos adicionales para próximas corridas: Gelso-Destassi (9 de julio 2369, tel 02284 441992), Arias & Asociados (sgto cabral 2811), Dietrich Estudio Contable (Alsina 2521), Álvarez Castarés (Facebook activo, buscar email), Nemcek Juan Pablo (negocio.site caído hoy). Fuente: olavarria.licuo.com.ar (18 resultados), olavarria.infoisinfo-ar.com.
- [2026-06-30] **HITO: 100 leads en borrador (20 corridas).** San Rafael (Mendoza) inaugurada ✓. Olavarría (Buenos Aires) inaugurada ✓. Mendoza interior abierto (San Rafael). PBA centrosur abierto (Olavarría).

## Gotchas descubiertos (continuación — 2026-06-29)
- [2026-06-29] Estudio Bocco (Villa María, Córdoba, 13 años, agropecuario): dominio propio verificado (info@estudiobocco.com). Matrícula 10-17852-6. Especializado en tributación + agro + laboral. Candidato ⭐ para primer envío en Villa María. Ángulo: zona agropecuaria con clientes BP y Ganancias = julio es el mes más intenso del año.
- [2026-06-29] Estudio Barceló (Villa María): email personal Yahoo publicado en sitio propio (ebarcelogili@yahoo.com.ar). CPN María José Barceló. Contacto fácil, estudio orientado a PyMEs y particulares.
- [2026-06-29] Alvarez & Asociados S.A.S. (Villa María, ~40 años, fundado 1986, CUIT 30-71631053-8): sin email ni nombre de titular publicado. Sitio caído (503). Investigar vía CPCE Córdoba delegación Villa María (Mendoza 1439, Villa María). Candidato ⭐ para corrida futura.
- [2026-06-29] Estudio Ronconi (Gualeguaychú, Entre Ríos): CPN Alejandra M. Ronconi (matrícula 3019), estudio unipersonal. Email Gmail verificado en sitio Wix. Ángulo: la carga operativa de un estudio unipersonal en julio es la más alta del año.
- [2026-06-29] Estudio Fernandez Tesone (Gualeguaychú, +40 años, +200 empresas activas ⭐): el prospecto de mayor volumen de esta corrida. Sin email ni titular publicado. Sitio caído. Candidato prioritario para corrida futura vía CPCE Entre Ríos delegación Gualeguaychú. Con 200+ empresas en cartera, es el prospecto de mayor impacto potencial de todo Gualeguaychú.
- [2026-06-29] Villa María tiene capacidad para 5+ corridas adicionales. Candidatos pendientes: Magnago (mencionado corrida 06-25, email pendiente CPCE Córdoba), otros estudios en buscador5900.com.ar/profesionales, CPCE Córdoba delegación Villa María como fuente.
- [2026-06-29] Gualeguaychú: primera incursión exitosa. Hub turístico-industrial ~90k hab. Baja exposición tech = diferenciador real. Candidatos adicionales: Estudio Grosso (telexplorer.com.ar/Gualeguaychu), Estudio Vásquez, Estudio Pagnanini. CPCE Entre Ríos delegación Gualeguaychú como fuente para próximas corridas.
- [2026-06-29] Entre Ríos completa: Paraná ✓, Concordia ✓, Gualeguaychú ✓. Córdoba interior: Río Cuarto ✓, Villa María ✓. Hito 95 leads (19 corridas).

## Gotchas descubiertos (continuación — 2026-06-28)
- [2026-06-28] SAIPE Estudio Contable S.A. (Rafaela, SF): firma S.A. multi-sucursal con 6 sedes (Rafaela, Humberto, Ataliva, Sarmiento, Vera, Reconquista). 4 socios con emails personales en dominio propio: alfiore@saipe.com.ar (fundador), mbruno@saipe.com.ar (impuestos), fabioairasca@ y mgrande@ (inferidos). Candidato ⭐ para primer envío en Rafaela. Ángulo multi-sucursal: cada hora automatizada se multiplica por 6 sedes.
- [2026-06-28] Laura, Sasia y Asociados S.A. (Rafaela, SF, 70 años): la firma más antigua de la corrida y del programa. José Sasia verificado en LinkedIn. Email info@ls-sa.com.ar. Ángulo diferenciado: "70 años de adaptación constante = la firma que siempre adoptó lo que venía". Candidato ⭐ para primer envío en Rafaela.
- [2026-06-28] Estudio Ayuste (Rafaela, SF, 30+ años): equipo de 5+ profesionales con emails en dominio propio (cayuste@, lpietrobon@, mrbarberis@, fgaggiotti@, sbersano@). Email personal de titular verificado. Candidato sólido para primer envío.
- [2026-06-28] Rafaela, Santa Fe: ciudad con alta densidad de estudios con web propia y emails publicados. Capacidad para 5+ corridas adicionales. Candidatos pendientes: Cassina (Alvear 360, sin email), Ingaramo (Colón 332, sin email), Carlos Sara y Asoc (San Martín 226, sin email). Fuentes: rafaela.licuo.com.ar, argentino.com.ar/rafaela, Páginas Amarillas Rafaela.
- [2026-06-28] Junín, Buenos Aires: mercado con BAJA presencia digital — ningún estudio contable tiene web indexada ni email publicado en directorios. Estrategia recomendada: contactar CPBA delegación Junín (dlgjunin@cpba.com.ar / 0236-443-3952) para obtener padrón de matriculados con emails. Firmas objetivo: Daniel Massari ⭐ (Suárez 225), Balbi-Bergamini ⭐ (A Roca 119), Di Prinzio (Lavalle 120), García (B De Miguel 111). El mercado existe (hub agroindustrial ~100k hab) pero requiere estrategia de contacto alternativa.
- [2026-06-28] Hito: 90 leads en borrador (18 corridas). Rafaela SF inaugurada ✓. Junín BA inaugurado ✓. Santa Fe interior: Rafaela ✓ (suma a: Santa Fe Capital ✓, Rosario ✓, Paraná ✓).

## Estado del sistema (infra — lo mantiene el equipo de desarrollo, NO lo cambian las corridas)
- Plataforma OPTIMIZAR **deployada en producción** (EasyPanel): CRM + Prospección IA operativos.
- Backend: endpoints externos OK, **migración aplicada**, **chat en vivo sobre el plan funcionando**.
- **Prospección diaria automática: ACTIVA en MODO BORRADOR** (busca y escribe; NO envía nada).
- **Envío real de correos: APAGADO** (`OUTREACH_ENABLED=false`). Encender tras validar emails + warm-up.
- Corridas borrador completadas: 11/06 (Córdoba/Rosario), 12/06 (CABA/GBA), 13/06 (Mendoza/Tucumán), 14/06 (Salta/Mar del Plata), 15/06 (Bahía Blanca/Neuquén), 16/06 (Santa Fe/Paraná), 17/06 (Rosario expansión), 18/06 (San Juan/Resistencia Chaco), 19/06 (Jujuy/Posadas Misiones), 20/06 (La Rioja Capital/Catamarca Capital), 21/06 (La Plata/San Luis Capital), 22/06 (Córdoba 2° lote/Comodoro Rivadavia), 23/06 (Corrientes Capital/Santiago del Estero Capital), 24/06 (Formosa Capital/Bariloche Río Negro), 25/06 (Río Cuarto/Río Gallegos Santa Cruz), 26/06 (Tandil/General Roca Río Negro), 27/06 (Concordia Entre Ríos/Pergamino Buenos Aires), 28/06 (Rafaela Santa Fe/Junín Buenos Aires), 29/06 (Villa María Córdoba/Gualeguaychú Entre Ríos), 30/06 (San Rafael Mendoza/Olavarría Buenos Aires), 01/07 (Ushuaia Tierra del Fuego/Necochea Buenos Aires), 02/07 (San Nicolás de los Arroyos Buenos Aires/Venado Tuerto Santa Fe), 03/07 (Lomas de Zamora GBA Sur/Morón GBA Oeste), 04/07 (Quilmes GBA Este/Avellaneda GBA Sur), 05/07 (Lanús GBA Sur/General San Martín GBA Norte), 06/07 (Merlo GBA Oeste/Tres de Febrero GBA Oeste), 07/07 (Vicente López GBA Norte/Tigre+San Fernando GBA Norte), 08/07 (San Isidro GBA Norte/Pilar GBA Norte), 09/07 (Hurlingham GBA Oeste/Escobar GBA Norte), 10/07 (Moreno GBA Oeste/José C. Paz GBA Norte), 11/07 (San Miguel GBA Norte/Malvinas Argentinas GBA Norte), 12/07 (Florencio Varela GBA Sur/Berazategui GBA Sur/La Matanza GBA Oeste), 13/07 (Almirante Brown GBA Sur/Esteban Echeverría GBA Sur), 14/07 (Ituzaingó GBA Oeste/Zárate BA Norte/Campana BA Norte), 15/07 (Luján PBA Oeste/San Pedro PBA Norte), 16/07 (Chivilcoy PBA Oeste/San Francisco Córdoba), 17/07 (**Villa Carlos Paz Córdoba/Tres Arroyos Buenos Aires**), 18/07 (**Azul Buenos Aires/Chascomús Buenos Aires**), 19/07 (**Mercedes Buenos Aires/Reconquista Santa Fe**), 20/07 (**Bragado Buenos Aires/9 de Julio Buenos Aires**) → **200 leads en borrador (40 corridas)** 🎯, 21/07 (**Mar del Plata 2ª wave — 5/5 con email**) → **205 leads en borrador (41 corridas)**, 22/07 (**Trenque Lauquen PBA Oeste — primera incursión, 4/5 con email**) → **~210 leads en borrador (42 corridas)**, 23/07 (**Pehuajó PBA Oeste — primera incursión, 3/5 con email**) → **~215 leads en borrador (43 corridas)**, 24/07 (**25 de Mayo PBA Centro — primera incursión, 2/5 con email**) → **~220 leads en borrador (44 corridas)**, 25/07 (**Lincoln PBA Noroeste — primera incursión, 5/5 con email, segmento mixto contable+jurídico**) → **~225 leads en borrador (45 corridas)**, 26/07 (**Saladillo PBA Centro-Sur + Bolívar PBA Centro — primera incursión ambas, 0/5 con email, ciudades con baja presencia digital**) → **~230 leads en borrador (46 corridas)**, 27/07 (**Coronel Suárez PBA Sur + Balcarce PBA Sur — primera incursión ambas, 3/5 con email, 2 emails dominio propio**) → **~235 leads en borrador (47 corridas)**, 29/07 (**Coronel Pringles PBA Sur + Benito Juárez PBA Sur — primera incursión ambas, 2/5 con email dominio propio, ángulo pivotado a post-pico**) → **~240 leads en borrador (48 corridas)**, 30/07 (**Punta Alta Coronel Rosales PBA Sur — primera incursión, 0/5 con email, presencia digital baja aún en ~60k hab**) → **~245 leads en borrador (49 corridas)**, 31/07 (**Mar del Plata 3ª wave — 5/5 con email dominio propio, pivot a ciudad con alta presencia digital**) → **~250 leads en borrador (50 corridas)** 🎯, 01/08 (**La Plata 2ª wave — 5/5 con email, 4 dominio propio + 1 personal, Estudio Garcia menciona IA ⭐⭐**) → **~255 leads en borrador (51 corridas)**, 03/08 (**La Plata 3ª wave — 5/5 con email, 4 dominio propio + 1 personal Gmail, Ferrari 28 años ⭐, Taxation multipaís ⭐, ACF CP+LAE, Zambernardi, Contalp digital-first**) → **~260 leads en borrador (52 corridas)**, 04/08 (**Mar del Plata 4ª wave — 5/5 con email, 3 dominio propio + 2 Gmail, ECGM portal propio ⭐, ACG 35 años jurídico-contable ⭐, Otamendi 25 años, Ardiles, MB Integral**) → **~265 leads en borrador (53 corridas)**, 05/08 (**La Plata 4ª wave — 3/5 con email (todos dominio propio), 2/5 sin email, Paredes/Joaquín Calle 528 impositivo+consorcios ⭐, Artigas familia 30 años, Lanzillotta jurídico PyMEs primer jurídico puro, Pasari Lamothe Coulomme + Ducar sin email**) → **~270 leads en borrador (54 corridas)**, 06/08 (**Córdoba Capital 3ª wave — 5/5 con email, 4 dominio propio + 1 Gmail, Bruera 60 años segunda generación ⭐, LACLÉ dual jurídico-contable 3 socios+Salta ⭐, Pérez Rodríguez 59 años, Fussion multi-disciplinaria, Dominguez online-first 33 años**) → **~275 leads en borrador (55 corridas)**, 07/08 (**Córdoba Capital 4ª wave — 4/5 con email (2 dominio propio + 2 Gmail), Borgarello 20 años consultoría intl ⭐, K&S 25 años precios de transferencia+compliance ⭐, CSL y Blason Gmail, Castaño Gomez sin email**) → **~280 leads en borrador (56 corridas)**, 08/08 (**Rosario 2ª wave — 5/5 con email, 4 dominio propio + 1 Gmail, Addoumie & Tomé ex-Deloitte ⭐⭐, ACIF 30 años auditoría ⭐, LESA PyMEs, CPB digital-cloud, Guastella agro+comex 30 años**) → **~285 leads en borrador (57 corridas)**, 09/08 (**Rosario 3ª wave — 5/5 con email todos dominio propio, Felcaro Roldán PKF partner ⭐⭐, Fattal Jaef 57 años multidisciplinario ⭐⭐, Lorenzini 40 años dual CPN+Abogada, Calore 50 años concursos/quiebras, ECC cooperativa sector social**) → **~290 leads en borrador (58 corridas)**, 10/08 (**Rosario 4ª wave — 3/5 con email (2 dominio propio + 1 Hotmail), Rubiolo 50 años 2ª generación ⭐⭐, GVL Graciela Vargas Landriel especialista en procesos ⭐, Galleano-Zamorano 50+ años multidisciplinario ⭐, Fittipaldi+Gallar Forli sin email**) → **~295 leads en borrador (59 corridas)**, 11/08 (**Córdoba Capital 5ª wave — 2/5 con email (1 dominio propio + 1 Hotmail), ACLIF/Laura integral ⭐⭐, Grupo Farah contable+inmobiliario ⭐, Weissbein Presidente Caja CPCE+UNC sin email ⭐⭐⭐, Peinó CPN+MBA sin email ⭐⭐, MDV sin email**) → **~300 leads en borrador (60 corridas)** 🎯, 12/08 (**Rosario 5ª wave — 2/5 con email (1 dominio propio + 1 Gmail), Scarabino 35+ años ⭐⭐, Estudio MV Gmail, Almada/Frasesores/Chiarotti sin email**) → **~305 leads en Contactos (61 corridas)**, 13/08 (**Salta Capital 2ª wave — 5/5 con email (4 dominio propio + 1 Hotmail), Freytes multi-área ⭐, Barrantes sistemas ⭐⭐, NAAM organismos fiscales, Campastro 50 años ⭐, DOCTA 100% remoto ⭐**) → **~310 leads en Contactos (62 corridas)**, 14/08 (**Salta Capital 3ª wave — 5/5 con email (3 dominio propio + 1 Gmail + 1 Hotmail), MR & Asociados multisede NOA ⭐, Mi Contador digital-first ⭐, Pluss 25 años, Feccia Gmail, Romero Hotmail**) → **~315 leads en Contactos (63 corridas)**, 15/08 (**Salta Capital 4ª wave — 3/5 con email (todos dominio propio), 2/5 sin email, Aguilera y Asoc Florida 711 clientes NOA agro/industrial ⭐, Hadad Consultores Pueyrredón 563 miembro SMS ⭐⭐ primer SMS en Salta, Specterman Rivadavia 690 RRHH+contabilidad+impuestos ⭐ primera consultora multi-línea, Guaymás/Rangeon Necochea 470 30+ años sin email, Nexus Caseros 1642 sin email**) → **~320 leads en Contactos (64 corridas)**, 16/08 (**Tucumán Capital 2ª wave — 5/5 con email (4 dominio propio + 1 Yahoo), López Ríos SMS 1982 ⭐⭐, Sánchez Matías Crowe ⭐⭐⭐ LEAD ESTRELLA primero red Crowe del programa, Abdelnur exportadores/importadores ⭐, Toledo 27 años Gestión Inteligente, AMG dev sistemas ⭐**) → **~325 leads en Contactos (65 corridas)** 🎯, 17/08 (**Córdoba Capital 6ª wave — 4/5 con email (2 dominio propio + 1 Yahoo + 1 Gmail), OCAR 1942 ⭐⭐⭐ LEAD ESTRELLA firma más antigua del programa, Pragma digital-first, Sanguedolce impositivo+laboral Yahoo, Molina comex+BCRA Gmail ⭐, Peinó CPN+MBA sin email ⭐⭐**) → **~330 leads en Contactos (66 corridas)**. Tucumán Capital: pool de alta calidad, email rate 100% primer wave. Cinturón NOA completo (Mendoza, Tucumán, Salta, Jujuy, La Rioja, Catamarca, Santiago del Estero ✓). Cuyo completo (Mendoza, San Juan, San Luis). Mendoza interior: San Rafael ✓. Patagonia: Neuquén ✓, Comodoro ✓, Bariloche ✓, Río Gallegos ✓, General Roca ✓, Ushuaia ✓. NEA completo: Chaco ✓, Misiones ✓, Corrientes ✓, Formosa ✓. Córdoba interior: Río Cuarto ✓, Villa María ✓, San Francisco ✓, Villa Carlos Paz (sierra/Punilla) ✓. PBA interior: La Plata ✓ **(4ª wave, pausada)**, Bahía Blanca ✓, **Mar del Plata (4ª wave) ✓**, Tandil ✓, Pergamino ✓, Junín ✓, Olavarría ✓, Necochea ✓, San Nicolás de los Arroyos ✓, Zárate ✓, Campana ✓, Luján ✓, San Pedro ✓, Chivilcoy ✓, Tres Arroyos ✓, Azul ✓, Chascomús ✓, **Trenque Lauquen ✓**, **Pehuajó ✓**, **25 de Mayo ✓**, **Lincoln ✓**. Entre Ríos completo: Paraná ✓, Concordia ✓, Gualeguaychú ✓. Santa Fe interior: Rafaela ✓, Venado Tuerto ✓, Reconquista ✓ (SF norte), **Rosario (3ª wave) ✓**. GBA municipios: 25 cubiertos. PBA Oeste: Luján ✓, Chivilcoy ✓, Mercedes ✓, **Trenque Lauquen ✓**, **Pehuajó ✓**. PBA Centro: **25 de Mayo ✓**. PBA Noroeste: **Lincoln ✓**. PBA Norte Paraná: San Pedro ✓. PBA Sur agro: Tres Arroyos ✓. PBA Sur interior: **Coronel Pringles ✓**, **Benito Juárez ✓**, **Punta Alta (Coronel Rosales) ✓**. Córdoba Punilla: VCP ✓.
- [2026-08-24] Corrida 73 completada: **Mendoza Capital 3ª wave — 3/5 con email (60%), Santander & Pedroza Yahoo ⭐, Vallinas unipersonal 56★ ⭐, Codina 80+ años+IT ⭐⭐⭐ LEAD ESTRELLA sin email, Herrera & Ontivero sin email, Estudio Integral 5 áreas Godoy Cruz ⭐** → **~365 leads en Contactos (73 corridas)**.
- [2026-08-22] Corrida 71 completada: **Mendoza Capital 2ª wave — 5/5 con email dominio propio (100%), Estudio Tripoli 1957 ⭐⭐⭐ LEAD ESTRELLA (70 años, menciona IA/automatización), PNA NEXIA (Roberto Palumbo, red NEXIA intl ⭐⭐), ECAS/Cornejo (22 años, fideicomisos ⭐⭐), Contadores y Asesores Mza (3 socios ⭐⭐), Pedratti Maipú ⭐** → **~355 leads en Contactos (71 corridas)**.
- Pendiente real: validar calidad de los emails y, cuando se apruebe, encender el envío (flip a push-vivo).

## Gotchas descubiertos (continuación — 2026-07-31)
- [2026-07-31] **Corrida 50 — HITO: ~250 leads en Contactos.** Mar del Plata 3ª wave. **5/5 leads con email de dominio propio verificado** — confirmando que MdP es la ciudad de mayor presencia digital del programa. Pivot estratégico desde PBA Sur (0-2/5 email en últimas 3 corridas) a ciudad con alta presencia digital probada. Ángulo: post-pico ARCA 5851/2026 → sistematizar antes del cierre de ejercicio diciembre 2026.
- [2026-07-31] **KMP Gestión** (Saavedra 2906, MdP): Firma multidisciplinaria 20+ profesionales. Directoras Paola Manzo + María Santorsola. Email info@kmpgestion.com.ar. **LEAD ESTRELLA** ⭐⭐: María Santorsola tiene "Directora de Estrategia Tributaria y Transformación Digital" en su cargo. Primera empresa del programa con un rol explícito de Transformación Digital. Si convierte, abre segmento "firmas con área de innovación interna" para corridas futuras.
- [2026-07-31] **JDY Asociados (Jaureguiberry & Di Genaro)** (Rawson 1857, MdP): Estudio jurídico-contable especializado en ARCA/ARBA. Socios: Marcos Jaureguiberry + Darío Di Genaro. Email recepcion@jdyasociados.com.ar. **Primer estudio especializado en gestión contenciosa ARCA/ARBA del programa** ⭐⭐. Ángulo único: automatizar seguimiento de expedientes/estados ante ARCA. Si convierte, abre segmento de estudios de defensa fiscal.
- [2026-07-31] **Estudio Moreno Bech** (San Luis 3395, MdP): dos socios (Gustavo Moreno + Enrique Bech), cuatro líneas de servicio (auditoría, impuestos, contable, análisis). Email info@morenobech.com.ar. Candidato ⭐ por perfil clásico de dos socios con cartera consolidada.
- [2026-07-31] **Estudio Contable Lemberger** (Jara 131, MdP): tiene línea de "nuevos negocios/startups" además de servicios contables estándar → mentalidad abierta a tecnología. Email info@estudiolemberger.com.ar. Nombre de titular no publicado.
- [2026-07-31] **GC Consultora** (Garay 2972, MdP): consultora joven multidisciplinaria. Email info@gcconsultora.com.ar. Nombre de titular no publicado. Perfil de emprendedor = más apertura a propuestas tech.
- [2026-07-31] **Mar del Plata candidatos para corrida 4ª wave:** Angelucci Labari Dazeo (Alberti 2666), Baldini Martinez y Asoc (Mitre 2744, 2° piso), Segura-Dafinis-Zagnoli & Asoc (Salta 2921), Estudio Mar del Plata / Ana Rabino-Reimond Rogers-Emilio Guaschi (estudiomardelplata.com.ar — 30+ años, email requiere JS, obtener vía tel.), Lopez Lopez (Facebook activo estudiocontableimpositivoLopezLopez), Brelles Mariño Lopez Domaica & Asoc (Av. Colón 2817).

## Gotchas descubiertos (continuación — 2026-08-24)
- [2026-08-24] **Estudio Codina** (9 de julio 1485 2° Piso, Mendoza Capital. Tel: +54 261 420 5010): 80+ años de trayectoria — estudio más antiguo detectado en Mendoza Capital del programa (OCAR Córdoba 1942 sigue siendo el primero nacional). Titular: Alejandro Miguel Codina (CUIT 20-22189216-0 verificado). Diferencial clave: ofrece soporte IT/sistemas de gestión como servicio explícito en su web → única firma de Mendoza Capital con apertura tech declarada. Sin email publicado. Próxima acción: contactar vía CPCEMZA directorio matrícula o llamado al +54 (261) 420 5010. Candidato ⭐⭐⭐ LEAD ESTRELLA para próxima wave con email.
- [2026-08-24] **Estudio Integral Mendoza** (info@estudiointegralmza.com, Almirante Brown 2076, B° Bombal, Godoy Cruz): primer estudio del programa con área notarial explícita. Socias: Cdra. Laura Odorico (contable) + Cdra. Patricia Araujo (contable). 5 áreas interdisciplinarias (jurídica, contable, financiera, registral, notarial) = flujos documentales cruzados = caso de uso de automatización más complejo y de mayor valor que el estudio monopropósito. Email dominio propio activo.
- [2026-08-24] **Darío Vallinas** (cpnvallinas@gmail.com, Av. Bandera de los Andes 3170, Guaymallén): CPN Mat. 9156 CPCEMZA + Licenciado en Administración de Empresas. 56 reseñas 5★ Google = cartera robusta para estudio unipersonal. Ángulo personalizado: cada hora automatizada es hora disponible para nuevos clientes sin contratar.
- [2026-08-24] **Rivarola & Rivarola** (ryrestudio.com.ar, 9 de Julio 1257, Piso 7, Mendoza Capital): sitio inaccessible hoy (TLS/red). Teléfono disponible: (0261) 429-5314. Email no encontrado online. Reservado para 4ª wave — vía CPCEMZA o llamado directo.

## Gotchas descubiertos (continuación — 2026-08-22)
- [2026-08-22] **Estudio Tripoli** (info@estudiotripoli.com, Rivadavia 42 4° Piso Of.10, Mendoza Capital. Tel +54 261 4200500): LEAD ESTRELLA ⭐⭐⭐ Corrida 71. Fundado en 1957 (70 años) — 2° estudio más antiguo del programa (solo detrás de OCAR Córdoba, 1942). Socios: Sergio Andrés Trípoli y Gustavo Andrés Miquelarena Meritello. DATO CLAVE: el sitio web incluye explícitamente "automatización de procesos e IA" como área de consultoría → único estudio del programa que ofrece IA como servicio externo = apertura tech declarada públicamente. Demostrar que lo que hacen afuera pueden tenerlo también internamente. Servicios: auditoría, impositivo, societario, consultoría IFRS, outsourcing administrativo, IA/automatización.
- [2026-08-22] **PNA NEXIA** (estudiocontable@pna-nexia.com.ar, Rivadavia 76 Piso 1 Of.F, Mendoza Capital): CPN Roberto G. Palumbo (identificado vía licuo.com.ar Mendoza). Red internacional NEXIA (150+ países, 440+ ciudades). Es el 3er estudio de red internacional en el programa: Crowe (Sánchez Matías, Tucumán, corrida 65), Auren (Peña Critto, Tucumán, corrida 67), y ahora NEXIA Mendoza. Ángulo idéntico: la adopción de red internacional es señal de apertura a estándares de eficiencia → automatización interna es coherente con ese estándar.
- [2026-08-22] **ECAS** (info@ecasweb.com, Rivadavia 662 Of.1, Mendoza Capital): Fundado en 2002 por Matías J. L. Cornejo. 22 años. Especialidad en fideicomisos inmobiliarios y de construcción — nicho con alto volumen documental (DDJJ, contratos, liquidaciones), único en el programa para Mendoza. Servicios para extranjeros también como nicho diferencial.
- [2026-08-22] **Contadores y Asesores Mza** (info@contadoresyasesores.com.ar, Mendoza Capital): 3 socios con nombres y universidades confirmados: José Luis Mercado (U. Aconcagua), Evelyn Conti (UCA), Nicolás Mercado (UCA). Desde 2008, 20+ años experiencia. Tel 261-575-5642. Primera firma del programa en Mendoza con perfil de 3 socios multiuniversitarios.
- [2026-08-22] **Mendoza Capital pool**: pool estimado 5+ corridas adicionales. Candidatos para 3ª wave: Herrera & Ontivero (web splash page — buscar email vía CPCEMZA o tel (0261) 420-3316), Rivarola & Rivarola (ryrestudio.com.ar — sitio 500 hoy, 9 de julio 1257), Estudio Codina (9 de julio 1485 2° piso — sin email online, tel +54 261 420 5010), Estudio Menacho (solo formulario), Santander & Pedroza (pedrozasantanderestudio@yahoo.com — Yahoo, reservado), Darío Vallinas (cpnvallinas@gmail.com, Guaymallén — Gmail, reservado). CPCEMZA (cpcemza.org.ar) recomendado para 3ª wave.

## Gotchas descubiertos (continuación — 2026-08-17)
- [2026-08-17] **OCAR — Bagur, Viano & Scalerandi** (Deán Funes 669, 1° Piso, Córdoba Capital): FIRMA MÁS ANTIGUA DEL PROGRAMA en todo el país — fundada en 1942 (84 años). Supera a Fattal Jaef (1967, Rosario) y a Larrañaga y Asociados (nuestro caso de referencia). Email: ocar@ocar.com.ar (dominio propio verificado). Socios actuales: Gustavo Adolfo Bagur (CPN UNC) + Ricardo Alfredo Viano (CPN UCC). Posicionamiento declarado: "trabaja con la élite del empresariado cordobés y nacional." Servicios: auditoría, impuestos, societario, consultoría. Tel: +54 (0351) 424 3300. Ángulo sugerido: la empresa más antigua merece la automatización más moderna.
- [2026-08-17] **Fernando Peinó** (Ayacucho 367, Córdoba Capital. CUIT 20-29465477-2. Mat. 10194540): sitio contadorpeino.com protegido con anti-bot (Cloudflare o similar). Email no extraíble por WebFetch ni por búsqueda directa. Perfil: CPN UNC + MBA Dirección de Empresas (UNC), lideró transformación digital de su propio estudio, blog técnico activo. Candidato ⭐⭐ para siguiente wave. Acción recomendada: buscar email vía CPCE Córdoba directorio matrícula 10194540 (cpce-cba.org.ar) o LinkedIn "Fernando Peinó Córdoba".
- [2026-08-17] **Estudio Contable Cavaliere & Asoc.** (estudiocavaliere.com.ar): 503 por tercera vez consecutiva. Sitio inaccesible pero confirmada la existencia del estudio vía Instagram @estudiocontablecavaliere + historial en resultados web. Próxima acción: buscar email en Instagram DM o vía CPCE Córdoba.
- [2026-08-17] **Silvana Molina** (Av. Rafael Núñez 3868 1er piso of 81 / Pelagio Luna 3305, Córdoba Capital. Tel: +54 351 362 3548): PRIMER estudio del programa con especialización en comercio internacional y acreditación BCRA A6401. Web: msilvanex.com.ar (email protegido en el sitio). Email molina.silvana@gmail.com confirmado vía snippet de exportadoresdecordoba.com (sitio devolvió 403 al fetch). Si convierte, abre segmento "estudios comex" único en el programa.
- [2026-08-17] **Pragma Consultores** (pragmaconsultores.ar, Córdoba Capital): no confundir con "Grupo Pragma" CABA (30-68150323-0). Son entidades distintas. La de Córdoba es un estudio local 100% digital para RI y PyMEs. Nombre del titular no encontrado en fuentes web.
- [2026-08-17] **Córdoba Capital 6ª wave — análisis del pool**: el pool libre de Córdoba Capital está siendo completado. Weissbein (CPCE), MDV (Av. Rafael Núñez 4775) y Cavaliere siguen sin email accesible online. La 7ª wave requiere necesariamente fuentes directas (CPCE Córdoba directorio, Instagram DMs, o llamado telefónico) para estos candidatos identificados.

## Gotchas descubiertos (continuación — 2026-08-16)
- [2026-08-16] **SM – Sánchez Matías Estudio Contable** (General Paz 576, San Miguel de Tucumán): PRIMER estudio del programa en la red **Crowe** (red internacional, 400+ profesionales desde 1940). CUIT: 20-30597951-2 (SANCHEZ MIGUEL MATIAS). Email danielamatias@sanchezmatias.com sugiere socia "Daniela Matías". Candidato ⭐⭐⭐ estrella de la corrida. Ángulo: estándares Crowe exigen eficiencia — automatización interna es coherente con ese estándar.
- [2026-08-16] **López Ríos & Asociados** (San Martín 890, 2do Piso, San Miguel de Tucumán): segundo estudio de la red SMS Latinoamérica en el programa (el primero fue Estudio Hadad, Salta, corrida 64). Fundada en 1982, miembro SMS desde 2007. Cobertura NOA y toda Argentina/América. Sin nombre de socio publicado en sitio; ZoomInfo muestra Pablo Correa (Contador) y Federico Galup (Soporte Técnico). Email contacto@lopezriossa.com. Ángulo: la adopción de SMS en 2007 como señal de apertura a redes que multiplican valor → OPTIMIZAR es la siguiente capa.
- [2026-08-16] **AMG y Asociados** (Lavalle 596, San Miguel de Tucumán): primer estudio de Tucumán Capital que ofrece "desarrollo de sistemas" como servicio propio. Socios con perfil académico-profesional (no se publican nombres). Email entrada@amgyasociados.com. Ángulo único: "te automatizamos internamente lo que vos construís para otros". Sin nombre de socios — candidato para encontrar titular vía CPCE Tucumán en 3ª wave.
- [2026-08-16] **Tucumán Capital pool:** estimado 30-40 estudios con presencia digital, wave 1 virgen dio 5/5 email (100%). Candidatos para 3ª wave sin email online: Estudio Moreno (San Martín 891, CPN José Damián Moreno, 50+ años — solo formulario web), Estudio Comba (Salta 78, 9° Piso, sin email ni socio en sitio — solo formulario), Crexes Consultores (participa en prácticas UNT FACE), Estudio León y Asociados (San Martín 980). CPCE Tucumán (cgcetucuman.org.ar) es la fuente recomendada para obtener emails en wave 3.
- [2026-08-16] **Abdelnur & Asociados** (San Miguel de Tucumán): socios Ignacio Agustín Abdelnur (CPN, Especialista en Tributación) + Gustavo Daniel Abdelnur (CPN, Especialista en Auditoría). Clientes exportadores/importadores + NIIF/RT FACPCE. Email Yahoo gustavo_abdelnur@yahoo.com.ar. Candidato ⭐ con ángulo documentación de comercio exterior.

## Gotchas descubiertos (continuación — 2026-08-15)
- [2026-08-15] **Soler Portal & Savoy Estudio Contable** (Caseros 665, Piso 1, Of. 116/118, Salta Capital. Tel: (387) 422-1673): tres socios (Soler, Portal, Savoy). Dominio estudiocontablesoler.com existe con email info@estudiocontablesoler.com visible en sitio — sitio muestra "en construcción", email no confirmado como activo en el mismo estudio. Candidato ⭐ para Salta Capital 5ª wave — verificar identidad llamando antes de incluir en copy.
- [2026-08-15] **Corrida 64 — Salta Capital 4ª wave. Email rate 60% (3/5).** Agotamiento del pool online en Salta Capital confirmado: 4 de las 5 waves previas tenían candidatos sin email publicado (CMF/L&N/Nexus/Guaymás-Rangeon). aguilerayasoc.com.ar y specterman.com.ar devuelven 503 persistente — emails confirmados cruzando múltiples directorios (Yelp, Cylex, Argentino, MiGuiaArgentina). Salta Capital 5ª wave requiere CPCE Salta directorio de matriculados.

## Gotchas descubiertos (continuación — 2026-08-09)
- [2026-08-09] **Corrida 58 — Rosario 3ª wave. 5/5 leads con email de dominio propio (100%).** Primer lote de Rosario con tasa de email perfecta (vs. 4/5 en corrida 57). Rosario consolida como ciudad de alta presencia digital: 15 leads en 3 waves, todos con email. Pool estimado 7–9 corridas adicionales.
- [2026-08-09] **Felcaro Roldán & Asociados** (contacto@felcaroroldanyasoc.com.ar, Paraguay 777 Torre Bolsa Comercio, Rosario): PROSPECTADO. Socios: Jorge Fernando Felcaro (CPN, UNL) + Sergio Miguel Roldán (CPN+Lic.Admin.Empresas, UNR). Alianza estratégica PKF Argentina desde 2012 (PKF International: 440 ciudades, 150 países). Sergio Roldán integra Comisión Directiva del Instituto Tributario del CPCESF. Primer estudio PKF del programa ⭐⭐. Ángulo único: "garantizar los estándares PKF sin aumentar horas del equipo".
- [2026-08-09] **Fattal Jaef & Asociados** (contacto@estudiofattaljaef.com.ar, Presidente Roca 984, Rosario): PROSPECTADO. Fundado 1967 (57+ años, máxima antigüedad de las 3 waves Rosario). Equipo: Dr. Roberto Fattal Jaef (Economista, fundador), Cp. María del Carmen Laborde (Contabilidad/Impuestos/Insolvencia), Dr. Agustín Fattal Jaef (Abogado), Dr. Federico Ricagni. Áreas: inversiones, economía, impuestos, societario, insolvencia/reestructuración, laboral, accidentes, sucesiones, derecho deportivo. Firma verdaderamente multidisciplinaria ⭐⭐ — el pain de sistemas desconectados entre áreas es el ángulo más natural.
- [2026-08-09] **Estudio Lorenzini y Asociados** (estudio@lorenziniyasoc.com.ar, Santa Fe 1363 1P Of.2, Rosario): PROSPECTADO. Fundadores: Oscar A. Lorenzini (CPN) + Adriana M. Boscia (Abogada). Más de 40 años. Firma dual contable-jurídica para empresas comerciales, industriales, agropecuarias, de servicios y ONGs. Especialidad adicional: devolución de IVA para exportadores — proceso manual de alto volumen.
- [2026-08-09] **Estudio Calore & Asociados** (contacto@estudio-calore.com.ar, Corrientes 861, Rosario): PROSPECTADO. Fundado en 1976 (~50 años). Nombre de socios no publicado en el sitio. Especialización en concursos y quiebras — nicho con carga de trazabilidad judicial única en el programa. Pitch adaptado: tablero de control de vencimientos judiciales con alertas automáticas.
- [2026-08-09] **ECC - Estudio Cooperativo Contable** (info@estudiocoopcontable.coop.ar, San Lorenzo 1521 P.1, Rosario): PROSPECTADO. Fundado 2013. Cooperativa autogestionada, estructura horizontal. Presente en SF, Córdoba, BA, CABA. Clientes: organismos públicos, cooperativas, mutuales, federaciones, fundaciones, colegios profesionales, medios comunitarios. Nicho del sector social/público — primer estudio cooperativo del programa. Pitch adaptado a rendición de cuentas multi-organización. Menor fit ICP vs. estudios comerciales, pero email de dominio propio (.coop.ar) = entregabilidad buena.
- [2026-08-09] **Lorenzo y Asociados DESCARTADO** (estudiolorenzoasoc.com): Confirmada sucursal en Santa Rosa, La Pampa (aparece en su sección "Ubicaciones"). Gotcha del 11/06/2026 cerrado definitivamente — NO prospectar, cláusula de no competencia aplica (sede en Bella Vista BA pero presta servicios activamente en La Pampa). Firmas con oficinas/cobertura en La Pampa que NO son estudios contables RADICADOS allí siguen siendo un caso de borde — en este caso se descarta por precaución contractual.
- [2026-08-09] **Monasterio & Asociados (Crowe Argentina Litoral)** DESCARTADO: Firma de 160 empleados, 5 oficinas, 35.000 liquidaciones de sueldos/mes, ya usa RPA+SAP+VISMA HR. Demasiado grande para el ICP de OPTIMIZAR y ya tiene stack de automatización propio. Email litoral@crowehorwath.com.ar es demasiado corporativo para cold outreach efectivo. NO prospectar firmas Crowe/Big4 adjacent.
- [2026-08-09] **Rosario — candidatos para 4ª wave:** Graciela Zampa y Asoc. (Pje D. Deheza 809, tel (0)341 435-0667, sin email web público — buscar vía CPCESF), Estudio GVL - Graciela Vargas Landriel (gracielavargaslandriel.com — buscar email en el sitio), Fittipaldi y Asoc. (Jorge+Guido Fittipaldi, estudiofittipaldi.com — sin email público, buscar vía CPCESF), GS Consultora (F. Vera Mujica 1007 — sin datos online), Sivori Freytes Pire y Asoc. SC (Santa Fe 849 P.3, tel 0341 440-2001 — sin email publicado). Fuente recomendada: cpcesf.org.ar directorio de matriculados para los que no tienen email web.

## Gotchas descubiertos (continuación — 2026-08-08)
- [2026-08-08] **Corrida 57 — Rosario 2ª wave. 5/5 leads con email (4 dominio propio + 1 Gmail).** La Plata 5ª wave descartada por pool exhausto. Pivot a Rosario 2ª wave: ciudad de 1.4M con solo 8 leads históricos tras la 1ª wave (17/06/2026). Alta calidad de leads: 4/5 con email nominativo de dominio propio. Rosario tiene capacidad para 8–10 corridas adicionales.
- [2026-08-08] **Addoumie & Tomé** (miaddoumie@estudio-at.com.ar, Av. Corrientes 1715 P.2 Of.12, Rosario): PROSPECTADO. Firma ex-Deloitte. María Isabel Addoumie (UCA, Honor Diploma, investigadora CECYT) + María Soledad Tomé (UNR, ex-Randstad). Servicios: impositivo, societario, laboral, auditoría, multi-sector (industria, agro, financiero, comex). Candidato ⭐⭐ — ángulo "mantener los estándares Big4 con equipo chico" es único en el programa.
- [2026-08-08] **A.C.I.F.** (consultas@estudiocontableacif.com.ar, Mitre 846 P.3 Of.301-303, Rosario): PROSPECTADO. CP Carlos A. De Pauli + CPN Silvia C. Samborski (ambos UNR, matriculados CPCESF + CPCE Córdoba). 30+ años. Auditoría, societaria, impositivo, laboral, RRHH, mediación. Red interdisciplinaria (abogados, escribanos, aseguradores). Candidato ⭐ por cartera grande y multi-área.
- [2026-08-08] **LESA Estudio Contable** (info@estudiolesa.com.ar, Lavalle 1879, Rosario): PROSPECTADO. Asociado Leandro Giordani (CPN, LinkedIn confirmado). Foco en PyMEs, emprendedores y entes sin fines de lucro. Alto volumen de trámites periódicos por tipo de cartera.
- [2026-08-08] **CPB Estudio Contable** (contacto@estudiocpb.com, Rosario): PROSPECTADO. Estudio moderno con acceso digital en la nube. Planes por tipo societario, e-commerce tributario multi-jurisdiccional. Sin socio nombrado público. Ángulo "next step digital" diferenciado.
- [2026-08-08] **Guastella & Asoc.** (estudiocontableguastella@gmail.com, Córdoba 797 P.5 Edif. La Bola de Nieve, Rosario): PROSPECTADO. Pre-identificado en estado.md (17/06/2026). Matrícula CPCESF 21.180. 30+ años. Especializado agro+comex+industrial. Gmail genérico, sin socio nombrado público. Deuda de gotcha cerrada.
- [2026-08-08] **Rosario — candidatos para 3ª wave:** Priotti & Asociados (con oficinas en Uruguay — email JS protegido, buscar vía CPCESF o formulario web), Bisonni (daniel.bisonni@hotmail.com.ar, Business Intelligence + criptos ⭐⭐), Contadores Rosario/Pablo Morales (ISO 9001 — raro en el sector ⭐), Estudio Pereiro Pereiro (gustavopereiro@hotmail.com, ya prospectado 17/06 — no repetir). Fuente más efectiva: cpcesf.org.ar directorio matriculados + licuo.com.ar/rosario.

## Gotchas descubiertos (continuación — 2026-08-06)
- [2026-08-06] **Corrida 55 — Córdoba Capital 3ª wave. 5/5 leads con email (4 dominio propio + 1 Gmail).** Pivot correcto desde La Plata (wave 4 solo 60% email) a Córdoba Capital. Córdoba 3ª wave recupera tasa de email al 100% (80% dominio propio). Córdoba Capital sigue siendo una ciudad poco trabajada para su tamaño (275 leads totales en el programa, solo 15 de Córdoba Capital en 3 waves).
- [2026-08-06] **Estudio Bruera Córdoba** (info@estudiobruera.com.ar, Italia 2981): PROSPECTADO. Socios: Cr. Federico A. Bruera (segunda generación, hijo del fundador Alberto J.C. Bruera), Cra. Edith C. Subert, Sra. Dolores Dorrhofer. Fundado diciembre 1965 (60+ años). Confirmado distinto del Estudio Bruera Santa Fe (estudiobruera.com). Email de dominio propio verificado. Candidato ⭐ por trayectoria multigeneracional.
- [2026-08-06] **LACLÉ Estudio Jurídico Contable** (lacle@estudiocl.com, 27 de Abril 370 Torre Ángela, Córdoba): PROSPECTADO. Firma dual jurídico-contable. Tres socios contadores: Alfredo I. Carabajal, Diego E. Romero, Nicolas Molina Brendolise. Desde 2010. Sucursal activa en Salta Capital. Candidato ⭐ por estructura dual y multi-provincial que multiplica la carga de procesos manuales.
- [2026-08-06] **Fussion Consultora** (info@fussionconsultora.com, Córdoba + Villa Mercedes SL): PROSPECTADO. Primera firma del programa con línea explícita de International Business. Sin nombre de socios publicado — investigar en corrida futura vía LinkedIn o formulario web.
- [2026-08-06] **Estudio Dominguez y Asociados** (serviciosdominguezyasociados@gmail.com, San Martín 70, Córdoba): PROSPECTADO. Desde 1993, pionero en contabilidad online, 7 empleados. Dominio propio existe (estudiodominguezyasociados.com) pero DNS no resuelve hoy. ZoomInfo confirma emails @estudiodominguezyasociados.com (Contador General: Pablo Maldini). Para corrida futura: vía LinkedIn para nombre del fundador/titular.
- [2026-08-06] **Córdoba Capital — candidatos para 4ª wave:** Estudio Macario & Asociados (Av. Vélez Sarsfield 56 EP, tel 0351 422-9664 — sin email público hoy), Estudio CSL (Bedoya 797), Grupo Blason (Leguizamón 3857 Barrio Urca), Estudio MDV (Av. Rafael Núñez 4775), Estudio Estebenet (Mateo Beres 280, Alta Gracia — fuera de Córdoba Capital). Fuentes adicionales: Xubio directorio provincia=7, CPCE Córdoba directorio matriculados, licuo.com.ar/cordoba.

## Gotchas descubiertos (continuación — 2026-08-04)
- [2026-08-04] **Corrida 53 — Mar del Plata 4ª wave. 5/5 leads con email (3 dominio propio + 2 Gmail).** Pivot necesario: los 6 candidatos pre-identificados en estado.md carecen de email público. Patrón diferente a waves 2-3 (5/5 email). La 4ª wave dependió de descubrimiento fresco en mardelbuscador.com y búsquedas directas.
- [2026-08-04] **ECGM – González-Mallistreli-Rodriguez** (ecgm.com.ar, Rawson 2290, estudio.ecgm@gmail.com): 3 socios, desde 1998, portal de clientes online propio + blog de novedades activo. Primer estudio con portal propio del programa en MdP → ángulo "next step tras digitalización" muy efectivo. Candidato ⭐ para primer envío real.
- [2026-08-04] **ACG – Alquezar Colombo Galván & Asociados** (legalservices.com.ar, San Luis 2776, info@legalservices.com.ar): 3 socios identificados (Marcelo Eduardo Alquezar director, Rubén Colombo, Sergio Galván), desde 1991 (35 años). Firma jurídico-contable con recupero de créditos → ángulo multi-área. Candidato ⭐ por antigüedad y volumen estimado de cartera.
- [2026-08-04] **Estudio Otamendi** (estudiootamendi.com, Dorrego 2004, estudio@estudiootamendi.com): desde 2001, 25 años. Sitio propio activo con dominio. Nombre de titular no publicado — buscar vía CPBA Mar del Plata para personalizar follow-up.
- [2026-08-04] **Estudio Ardiles** (estudioardiles.com.ar, Falucho 1254 1°P, info@estudioardiles.com.ar): "Profesionales en ciencias económicas". Sitio retornó 500 durante esta corrida — puede ser temporal. Email verificado desde índice de Google. Nombre completo del titular no publicado.
- [2026-08-04] **MB Estudio Contable Integral** (Facebook @EstudiocontableintegralMB, mb.estudiocontableintegral@gmail.com): sin sitio web propio, solo Facebook. Lead de menor calidad del lote. Para follow-up: buscar nombre de titular en Facebook.
- [2026-08-04] **Candidatos MdP sin email para corrida futura:** Angelucci Labari Dazeo (Alberti 2666, tel 0223 493-3153), Baldini Martinez (Mitre 2744, tel 0223 495-2774, dominio bmyasoc.com.ar caído), Segura-Dafinis-Zagnoli (Salta 2921, tel 0223 474-9774), Estudio Mar del Plata/Rabino-Rogers-Guaschi (email JS protegido, buscar Guaschi vía eco.mdp.edu.ar), Lorenzini Manes Ri (España 3293, tel 0223 473-204), Estudio Terreu (estudioterreu.com.ar, 503 hoy), Estudio BC (estudiobordehorecastellote.com.ar, 503 hoy), Estudio CIR (contadormardelplata.com.ar, email no indexado).

## Gotchas descubiertos (continuación — 2026-08-03)
- [2026-08-03] **Corrida 52 — La Plata 3ª wave. 5/5 leads con email (4 dominio propio + 1 personal).** Confirma patrón de alta presencia digital en La Plata (≥4/5 email en las 3 primeras waves). Ángulo post-ARCA sigue vigente apuntando al cierre de ejercicio diciembre 2026.
- [2026-08-03] **Ferrari & Asociados (Alejandro D. Ferrari, info@crferrari.com.ar)**: 28 años de trayectoria, egresado UNLP 1998. Calle 45 e/ 30 y 31 Nº 1769 4C, La Plata. Servicios contables, impositivos, laborales y gerenciales. Sitio crferrari.com.ar activo. Candidato ⭐ por volumen de cartera acumulado y énfasis en optimización de recursos. Ángulo: "ya tienen el know-how, falta el sistema escalable".
- [2026-08-03] **Estudio Taxation (Ana Laura Sabio, anasabio@estudiocontabletaxation.com)**: La Plata. Presencia multipaís (Argentina, Francia, España, EE.UU.). Capacitaciones, talleres, consultoría + contabilidad estándar. Sitio estudiotaxation.com activo (caída previa fue temporal). LinkedIn activo. Email de respaldo: estudiotaxationcp@gmail.com. Candidato ⭐ por diversidad de servicios y perfil de expansión activa. Ángulo: doble carga operativa (capacitación + contabilidad).
- [2026-08-03] **ACF Consultora (Yesica L. Vicario, acfconsultora@gmail.com)**: La Plata. CP + Lic. Administración de Empresas. Sitio acfconsultora.com.ar activo. Usa Gmail sin dominio propio — señal de margen de profesionalización digital. Receptiva a conversaciones sobre procesos y eficiencia por su formación dual. Ángulo: "tu formación LAE ya entiende de sistemas, falta implementarlo".
- [2026-08-03] **Estudio Zambernardi (info@zambernardi.com.ar, sin nombre titular)**: Calle 38 Nº 467 e/ 4 y 5, La Plata. Sitio zambernardi.com.ar sigue en HTTP 503 (caída recurrente, no temporal). Email confirmado en directorios. Para corrida futura: buscar nombre de titular vía CPBA La Plata o directorio comercial para personalizar.
- [2026-08-03] **Contalp (info@contalp.com, sin nombre titular)**: La Plata, 100% online. Especializado en monotributo, IVA, ganancias, ARCA, PyMEs. Digital-first. Sitio contalp.com activo. Para corrida futura: buscar nombre de titular para personalizar asunto y cuerpo. Perfil de adoptante temprano — potencial ⭐ si convierte.
- [2026-08-03] **Estudio Contable Paredes (Joaquín Paredes, info@estudiocontableparedes.com.ar)**: Calle 528 Nº 3579 e/ 30 y 31, La Plata. sitio estudiocontableparedes.com.ar activo. Aparentemente distinto del ya prospectado "Paredes / adminparedes.com" (titular diferente, dirección diferente, dominio diferente). **Verificar independencia** antes de incluir en outreach — apellido coincidente podría generar confusión. Candidato para La Plata 4ª wave.
- [2026-08-03] **La Plata presencia digital acumulada:** 3 waves completadas, 15 leads totales, 14/15 con email (93%). Ciudad de altísima presencia digital — supera incluso Mar del Plata (2/3 waves con 5/5 y 1/3 wave anterior con menos). Capacidad restante estimada: 101 leads sin cubrir (116 total - 15 prospectados). Candidatos para 4ª wave: Paredes/Joaquín (verificar), Orbea y Asociados, Zambernardi 2ª vez con nombre de titular, más de licuo.com.ar/la-plata.

## Gotchas descubiertos (continuación — 2026-08-01)
- [2026-08-01] **Corrida 51 — La Plata 2ª wave. 5/5 leads con email verificado (4 dominio propio + 1 email personal).** Pivot a La Plata como segunda ciudad con alta presencia digital probada. Capacidad estimada: 10+ corridas adicionales (116+ estudios en Páginas Amarillas La Plata). Ángulo vigente: post-pico ARCA 5851/2026 → sistematizar antes del cierre de ejercicio diciembre 2026.
- [2026-08-01] **Estudio Garcia (Fernando D. Garcia, fgarcia@estudiogarcia.com.ar)**: 25+ años en La Plata + CABA. **Menciona IA y herramientas modernas en su propio sitio** → adoptante temprano ⭐⭐. Ángulo diferenciador: "ya tienen la visión, falta el sistema". Si convierte, abre segmento "estudios que ya adoptaron discurso tech pero no tienen automatización".
- [2026-08-01] **Estudio Contable Tabani (Luciana Tabani, ltabani@estudiotabani.com.ar)**: Equipo de 3 profesionales (Juan Ángel Tabani fundador UNLP 1971, Luciana Tabani 20+ años, Luciano Almada). Email personal de dominio propio. Ángulo de multiplicador: cada hora automatizada impacta a los 3 contadores ⭐⭐.
- [2026-08-01] **Consultoría Jurídico Contable (Venice + Vega Pallaro, consultas@consultoriajuridicocontable.com)**: Firma dual jurídica+contable. Socios: Dr. Miguel Ángel Venice (área jurídica) + Cra. Sonia Vega Pallaro (área contable). Calle 48 N° 632 Piso 11 Of. 147. Perfil de doble carga ⭐.
- [2026-08-01] **Estudio Contable Bordagaray y Asociados (consultas@estudiobordagaray.com.ar)**: 20+ años, Calle 12 Nº 823, La Plata. Cuatro áreas de servicio (contable, impositiva, laboral, administración). Email de dominio propio sin nombre de titular.
- [2026-08-01] **Estudio Contable Impositivo Paredes (info@adminparedes.com)**: Calle 6 Nº 1512 5ºF, La Plata. Combinación contabilidad+impositivo+administración de consorcios = nicho de doble ciclo de procesos manual.
- [2026-08-01] **Candidatos para La Plata 3ª wave:** Estudio Zambernardi (info@zambernardi.com.ar, Calle 38 Nº 467 e/ 4 y 5 — sitio 503 hoy), Estudio Taxation (estudiotaxation.com — sitio 503 hoy), Estudio Piccoli-Hernando (tel 0221 451 1516, sin web publicada), Estudio Libran (ya prospectado), Estudio Venturini (dominio caído). Fuentes para próximas corridas: licuo.com.ar/la-plata, paginasamarillas.com.ar/La Plata (116 resultados), CPBA sede La Plata.

## Gotchas descubiertos (continuación — 2026-07-30)
- [2026-07-30] **Punta Alta (Partido de Coronel Rosales, ~60k hab) — primera incursión ✓.** Ciudad naval/industrial. Presencia digital estudios contables: BAJA a pesar del tamaño mayor. Ningún estudio publica email en directorios digitales. Patrón consistente con PBA Sur independientemente del tamaño de ciudad. Estudios identificados (sin email): FN Estudio (Pisciolari Chauvié), Benítez-Trinchero (493 reseñas Google, el más grande), Montivero (25 de Mayo 566), Aramayo (Pellegrini 498), Laura Maldonado (jurídico-contable). Para emails futuros: **CPBA delegación Bahía Blanca** (dlgbahiablanca@cpba.com.ar / 0291 453-7363) cubre el Partido de Coronel Rosales. Capacidad 5+ corridas adicionales cuando se obtenga el padrón.
- [2026-07-30] **Patrón consolidado PBA Sur: baja presencia digital es regla, no excepción.** El patrón se confirma desde Saladillo/Bolívar (~35k) hasta Punta Alta (~60k). Estrategia recomendada para las próximas corridas: pivot a ciudades con presencia digital alta probada — **Mar del Plata 3ª wave** (5/5 email en 2ª wave), **La Plata 2ª wave**, **Córdoba capital 3ª wave**, o **Rosario 2ª wave** (10+ corridas estimadas de capacidad).
- [2026-07-30] **FN Estudio Contable (Pisciolari Chauvié Federico Nicolás, CPN UNS):** mejor lead de la corrida por calidad de datos. Estudio joven, perfil digital (327 seguidores Facebook), ángulo de escalado sin contratar personal es muy efectivo para este perfil. Para corrida futura: buscar email vía CPBA delegación Bahía Blanca o LinkedIn.
- [2026-07-30] **Estudio Benítez-Trinchero:** 493 reseñas Google con 4.0 estrellas = el estudio contable con mayor visibilidad digital de toda Punta Alta. Se autoproclama orientado a "excelencia e innovación". Cartera grande → ángulo de automatización de alto impacto. Para corrida futura: buscar email vía CPBA delegación Bahía Blanca.

## Gotchas descubiertos (continuación — 2026-07-12)
- [2026-07-12] Estudio Contable Rosa Martin (Florencio Varela, GBA Sur): Cdra. Rosa Martin. sitio rosamartin.com.ar activo. Email info@rosamartin.com.ar (dominio propio, verificado). Especialización: IVA, ingresos brutos, ganancias humanas y jurídicas, bienes personales. Cartera múltiple activa. Candidata ⭐ primera incursión Florencio Varela.
- [2026-07-12] P&S Estudio Contable (San Justo, La Matanza): CP Fernando Luis Scandella + CPN María Laura Patrone. Perú 2518 1° Of. 3, San Justo (también Bolívar 423 1°A, Ramos Mejía). Email contacto@estudiocontablepys.com.ar (dominio propio, verificado). Tel: (011) 4350-0759. Primer estudio de La Matanza en el programa. Ángulo: estudio de dos socios = multiplicar capacidad sin sumar horas. Candidato ⭐ La Matanza.
- [2026-07-12] Estudio Jurídico Contable Brayotta (Ramos Mejía, La Matanza): Dra. María Luz Brayotta (jurídico) + Cdra. María Celeste Brayotta (contable). Las Heras 1068, Ramos Mejía. Email consultas@estudiobrayotta.com (dominio propio, verificado). Estudio familiar dual. Ángulo diferenciado: automatizar la parte contable libera tiempo para el área jurídica. Candidata ⭐ Ramos Mejía.
- [2026-07-12] Estudio Contable Noro-Enriquez & Asoc (Berazategui): Email estudiocontablenoroenriquez@gmail.com (Gmail, verificado). Tel: 4216-6109 / 15-3891-0945. Presencia Wix+Facebook+Instagram. Nombres de socios Noro y Enriquez no publicados. Primer estudio de Berazategui en el programa. Pendiente: encontrar nombres via Facebook antes del envío real.
- [2026-07-12] Estudio Contable BGP (Juan M. Gutierrez, Berazategui): Calle 457 N°1329. Email info@estudiocontablebgp.com.ar (dominio propio, verificado). Servicios contables, impositivos, societarios y laborales. Nombre del titular no publicado. Segundo estudio de Berazategui en el programa.
- [2026-07-12] **Florencio Varela (GBA Sur, ~490k hab):** primera incursión. Baja presencia digital — mayoría sin web propia. Solo Rosa Martin verificada con dominio. Candidatos pendientes: Contalex/Diéguez (dieguezcontalex.com.ar — ESERVFAIL hoy, titular Eduardo Diéguez identificado), Estudio Sosa (Jorge Newbery 28, sin email), Villarreal Edgardo F CPN (Mitre 302, sin email), Estudio Robles (sitio 403 para crawlers). Fuente: CPBA delegación Florencio Varela. Capacidad 5+ corridas.
- [2026-07-12] **Berazategui (GBA Sur, ~340k hab):** primera incursión. Presencia digital media. Candidatos pendientes: Dr. Horacio Fiorentino (25 años trayectoria, Calle 13 4760, sin email), Yacopini & Marquez (Calle 150 1454, sin email/web), Castagno & Asociados (Calle 138 1005, sin email). Fuente: laguiadeberazategui.com.ar. Capacidad 5+ corridas.
- [2026-07-12] **La Matanza (GBA Oeste, ~1.9M hab) — HITO: municipio más populoso del GBA inaugurado ✓.** Alta presencia digital. Candidatos pendientes: SM Estudio Contable (info@smestudiocontable.com.ar, 15 años, Ramos Mejía — sin nombre titular), Estudio Contable RCG (rranieri@estudiocontablercg.com.ar conocido, sitio caído 503 hoy, múltiples socios). onlinecontable.com.ar (MG Estudio, Ramos Mejía). Capacidad 10+ corridas.
- [2026-07-12] **HITO: 160 leads en borrador (32 corridas).** Florencio Varela (GBA Sur) inaugurado ✓. Berazategui (GBA Sur) inaugurado ✓. La Matanza (GBA Oeste) inaugurado ✓. GBA: 22 municipios cubiertos. Próximos GBA sugeridos: Florencio Varela 2ª vuelta (Contalex/Diéguez cuando sitio vuelva), Almirante Brown (GBA Sur), Esteban Echeverría (GBA Sur), Ezeiza (GBA Sur).
- [2026-07-12] **ALERTA TIMING MÁXIMA (15 días):** el vencimiento RG ARCA 5851/2026 (27/07/2026) está a 15 días. Con 160 leads en Contactos (≥140 con email válido), urgencia máxima para activar `OUTREACH_ENABLED=true`.

## Gotchas descubiertos (continuación — 2026-07-11)
- [2026-07-11] Estudio Contable Paredes (San Miguel): Dr. Christian M. Paredes (CP + Lic. Administración). San Miguel, PBA. Email contacto@estudioparedes.com.ar (dominio propio, verificado). Atención integral a empresas, comercios y particulares; también atiende en CABA. Perfil dual = cartera heterogénea con múltiples tipos de declaración en julio. Candidato ⭐ primer envío en San Miguel.
- [2026-07-11] Santarsiero Videla (San Miguel, desde 2005): Romina Santarsiero + Claudio Martín Videla. Rodríguez Peña 952, San Miguel. Email info@santarsiero-videla.com.ar (dominio propio, verificado). Servicios: impuestos, sueldos, auditoría de estados contables, constitución de sociedades. 20+ años con dos socios = alto volumen de liquidaciones en julio. Candidato ⭐ primer envío en San Miguel.
- [2026-07-11] Dr. Daniel Gustavo Constantin (Bella Vista, Partido San Miguel): San Juan 1508, Bella Vista. Email info@estudiodgconstantin.com.ar (dominio propio verificado). Email alternativo: daniel@estudiodgconstantin.com.ar. Servicios: impositivo, laboral, contable y societario. Énfasis en ética y discreción. Primer estudio de Bella Vista en el programa. Candidato ⭐ primer envío en Bella Vista.
- [2026-07-11] Flores & García Asociados (Los Polvorines, Malvinas Argentinas, 16+ años): CP Santiago Flores + CP Cecilia García. Sitio propio activo (estudiofloresgarciaasoc.com.ar) que devuelve 403 para crawlers. Email no indexado en ningún directorio público. Primer estudio de Malvinas Argentinas en el programa. Acción futura: formulario web o CPBA delegación Malvinas Argentinas.
- [2026-07-11] Dra. María E. Medvedev (Los Polvorines, Malvinas Argentinas): Perfil LinkedIn activo ("Estudio Contable Malvinas Argentinas") + Facebook. También figura en directorio Bella Vista/San Miguel junto a Víctor Hugo Anzuinelli (Serrano 1645, tel. 4667-0933) — posible red de colaboración o doble sede. Email no publicado. Candidata para corrida futura vía Facebook/LinkedIn o CPBA.
- [2026-07-11] **San Miguel (Partido de San Miguel, ~280k hab):** alta densidad digital — 3/3 leads con email verified_domain en primera incursión. Bella Vista pertenece al Partido de San Miguel (CP B1661). Municipio con capacidad 10+ corridas adicionales. Candidatos pendientes: gbk Estudio Contable (Paunero 460, SM), Murphy-Bortot (Sarmiento 1496, SM), Caironi-Larrechea (Ángel D'Elía 1158, SM), Estudio RLB (Gúemes 1221, SM), Dra. Natalia Nuñez (Sarmiento 1697, SM). Fuentes: zonaclick.com.ar/rubros/estudios-contables, guiadebellavista.com.ar.
- [2026-07-11] **Malvinas Argentinas (Los Polvorines/Grand Bourg, ~320k hab):** presencia digital similar a José C. Paz — mayoría de estudios solo con teléfono en directorios. Flores & García y Medvedev son los únicos con identidad digital mínima. CPBA delegación Malvinas Argentinas es la fuente recomendada para próximas corridas. Capacidad 5+ corridas con investigación adicional.
- [2026-07-11] **HITO: 155 leads en borrador (31 corridas).** San Miguel (GBA Norte) inaugurado ✓. Malvinas Argentinas (GBA Norte) inaugurado ✓. GBA: 19 municipios cubiertos. Próximos GBA sugeridos: Florencio Varela (GBA Sur), Berazategui (GBA Este), San Miguel 2ª vuelta (gbk + Murphy-Bortot + Caironi-Larrechea).
- [2026-07-11] **ALERTA TIMING MÁXIMA (16 días):** el vencimiento RG ARCA 5851/2026 (27/07/2026) está a 16 días. Con 155 leads en Contactos (≥135 con email válido), urgencia máxima para activar `OUTREACH_ENABLED=true`.

## Gotchas descubiertos (continuación — 2026-07-29)
- [2026-07-29] **Coronel Pringles (PBA Sur, ~18k hab) — primera incursión ✓.** Ciudad ganadera/agropecuaria. Hub contable identificado: 8+ estudios en telexplorer (Abejdid, Moreno, Dominguez, Domecq, Germain, Uriarte, Molina, Valls-Valentini). **Coronel Estudio Contable (Cdra. Natalia Coronel, coronelestudio.com.ar, 2006)** es el único con dominio propio y email verificado ⭐. Estudio Uriarte (Pellegrini 601) es estudio de dos generaciones — candidato prioritario para email vía CPBA. Fuente más efectiva: telexplorer.com.ar + coronelestudio.com.ar. Capacidad 5+ corridas adicionales.
- [2026-07-29] **Benito Juárez (PBA Sur, ~20k hab) — primera incursión ✓.** Hub ganadero. Presencia digital MUY BAJA: ningún estudio contable con sitio web propio ni email publicado encontrado. Leads identificados: Lapenta (dos generaciones: Jorge Antonio + Jorge Luis, Sgto Cabral 117), Di Nillo Homero V. (Zibecchi 18), Goñi Julio (Brown 342, servicios legales + contables). **Sin emails en esta corrida.** Fuente para emails futuros: **CPBA Delegación Benito Juárez** + contacto telefónico directo. Capacidad 3+ corridas cuando se obtenga el padrón.
- [2026-07-29] **Consultora Cañete Sastre** (Coronel Suárez, ya prospectada el 27/07 como ciudad — pero esta consultora NO estaba en el lote anterior). Email consultas@canetesastre.com.ar (dominio propio ✓). Especialización agropecuaria dual: contabilidad + gestión de empresas agropecuarias. Cobertura en Benito Juárez y zona sur PBA. Ángulo diferenciador: cartera agropecuaria con DDJJ complejas (Bienes Personales con activos rurales + Ganancias PH con explotaciones). Lead nuevo ⭐.
- [2026-07-29] **Pivote de ángulo post-vencimiento RG ARCA.** A partir de hoy el ángulo "urgencia fiscal de julio" queda agotado. Nuevo ángulo: "terminó el pico más intenso del año — ahora es el momento de sistematizar antes del cierre de ejercicio diciembre 2025 y la campaña de ingresos brutos de fin de año". Este ángulo es válido hasta ~septiembre 2026. Próximo timing natural: vencimientos de DDJJ período 2026-I (estimado sept/oct 2026).
- [2026-07-29] PBA Sur con baja presencia digital es el patrón consistente en ciudades <30k hab. Estrategia recomendada para próximas corridas en estas ciudades: contactar CPBA delegaciones locales + complementar con corridas en ciudades con mejor presencia digital (Mar del Plata 3ª wave, La Plata 2ª wave, etc.).

## Gotchas descubiertos (continuación — 2026-07-27)
- [2026-07-27] **Coronel Suárez (PBA Sur, ~35k hab) — primera incursión ✓.** Hub agroindustrial/ganadero. Alarcia & Asociados (1986, 3 socios, 11 prof.) es el estudio más arraigado de la ciudad — dominio propio pero sin email publicado. Gariglio Legal & Contable (40+ años, 3 sedes: C. Suárez + Bahía Blanca + CABA) es el lead más caliente — email verificado, área contable propia + multi-sede = ángulo de coordinación poderoso ⭐. HG Consultora (Gmail, en construcción) en crecimiento. Fuentes futuras: CPBA Delegación Coronel Suárez, licuo.com.ar/coronelsuarez. Capacidad 5+ corridas.
- [2026-07-27] **Balcarce (PBA Sur, ~40k hab) — primera incursión ✓.** Hub agropecuario (papas/agro) + balneario (F1 patria). Neri Asociados (neriasociados.com.ar, email verificado) es el lead mejor posicionado digitalmente de la ciudad ⭐. López Silva solo tiene Instagram activo (sin email). Fuentes futuras: CPBA Delegación Balcarce, Instagram de estudios activos, paginasamarillas.com.ar/balcarce. Capacidad 5+ corridas.
- [2026-07-27] **CIERRE DE VENTANA ARCA.** Hoy es el último día del vencimiento RG ARCA 5851/2026 (Bienes Personales + Ganancias PH 2025). Post-27/07, el próximo timing natural será presentación período 2026-I (estimado sept/oct 2026). Con ~235 leads en Contactos (≥188 con email válido), activar OUTREACH_ENABLED=true es la acción de mayor impacto. El equipo completó 47 corridas continuas.

## Gotchas descubiertos (continuación — 2026-07-26)
- [2026-07-26] **Saladillo (PBA Centro-Sur, ~35k hab) — primera incursión ✓.** Presencia digital MUY BAJA: solo 2 estudios en licuo.com.ar para toda la ciudad (Refort Hnos + Lambert). Sin emails publicados en ningún directorio. AREA Estudio Contable (Cra. Antonella B. Ninni + Cra. Camila Tonelli, UNLP) tiene FB activo y posible web (areaestudiocontable.com.ar, DNS inestable). Adrián Angeletti (Av. Belgrano 3339, tel 02344 450857) confirmado en Páginas Amarillas. Fuente para emails futuros: **CPBA Delegación más cercana** + contacto telefónico directo. Candidatos sin email: Lambert Jorge O (12 de Octubre 3115), Gomez-Mengarelli/Gustavo Gómez (Av. Cabral 3173, síndico Cooperativa Agrícola de Saladillo).
- [2026-07-26] **Bolívar (PBA Centro, ~35k hab) — primera incursión ✓.** Presencia digital media-baja. 11 estudios en La Guía Bolívar con teléfono pero sin email. Varios tienen Instagram activo (@estudioservera.lapalma, @estudiocontableutelli, @estudiobellomo, @dpasesoramientocontable). Estudio CHOREN: titular confirmado = **Horacio R. Choren** (identificado vía Telexplorer). Sitio estudiochoren.com.ar DNS no activo al relevamiento. Fuente para emails futuros: CPBA Delegación Bolívar + Instagram bio de los estudios activos en redes.
- [2026-07-26] Candidatos Bolívar para corridas futuras: García Sardón Ramiro (Necochea 300, 5+ directorios confirman), Servera & Lapalma (Av. Venezuela 176, @estudioservera.lapalma), BELLOMO (Olascoaga 165, @estudiobellomo), Morales Manso (J A Roca 727), UTELLI (Olascoaga 108), Fal y Pasquet Asociados (Las Heras 79, estudio jurídico), Longobardi & Porta (abogadas, Bolívar 746).
- [2026-07-26] **HOY es el último día del timing RG ARCA 5851/2026.** Con ~230 leads en Contactos (≥185 con email válido), el flip de OUTREACH_ENABLED a true es la acción de mayor impacto posible. Post-27/07, el próximo timing natural será presentación del período 2026-I (est. sept/oct 2026).

## Gotchas descubiertos (continuación — 2026-07-25)
- [2026-07-25] **ÚLTIMA CORRIDA ANTES DEL VENCIMIENTO (2 días).** Corrida 45: Lincoln PBA Noroeste, primera incursión. 5/5 leads con email. Segmento mixto: 1 estudio contable (Huzman) + 4 estudios jurídicos. **~225 leads en Contactos (≥185 con email válido). ACTIVAR OUTREACH_ENABLED=true ES LA ACCIÓN DE MAYOR IMPACTO POSIBLE.**
- [2026-07-25] Estudio Huzman (Lincoln, 2 generaciones CPNs): Pedro J. Huzman (T° 93 F° 96) + Alejandro M. Huzman (T° 99 F° 27). Email estudiohuzman@gmail.com (Gmail, directorio local La Posta del Noroeste). Av. Massey 1027 1° piso, Lincoln. Cartera cerealero-ganadera en noroeste bonaerense. Candidato ⭐ primer envío en Lincoln.
- [2026-07-25] Estudio Jurídico Levetti & Asociados (Lincoln, multi-sede): Norberto Levetti. Email contacto@estudiojuridiconorbertolevetti.com.ar (dominio propio, verificado). Sedes en Lincoln (Salta 234), La Plata, Rosario y CABA. Especialidad: empresarial, laboral, salud, familia. **Único lead con email de dominio propio de la corrida.** Candidato ⭐⭐ primer envío.
- [2026-07-25] Dr. Bracken + Yarza + Guagnini (Lincoln, abogados autónomos + equipo): tres estudios jurídicos de Lincoln con emails personales. Yarza usa @speedy.com.ar (ISP histórico Telefónica Argentina) — posible rebote alto, verificar antes del envío. Guagnini email de PDF 2018 — verificar vigencia.
- [2026-07-25] **Lincoln (PBA Noroeste, ~42k hab) — presencia digital MUY BAJA para estudios contables:** ningún email publicado en licuo, telexplorer, miguiaargentina para los 8+ estudios contables conocidos (Agostani, Rotelli, Azar, Moral, Palumbo-Hermida, Mango, etc.). **Fuente clave para corridas futuras: CPBA Delegación Lincoln** (dlglincoln@cpba.com.ar / 02355 422221 / Av. 25 de Mayo 182) — cubre Lincoln, Carlos Tejedor, General Villegas, General Pinto y Florentino Ameghino. Capacidad 5+ corridas contables cuando se obtenga el padrón.
- [2026-07-25] **La Posta del Noroeste** (guia.lapostadelnoroeste.com.ar): directorio local de Lincoln activo con emails de contadores y abogados. La fuente más efectiva de la corrida para Lincoln. Usarla en corridas futuras.
- [2026-07-25] **Guía Judicial CADJJ** (cadjj.org.ar): PDF oficial del Colegio de Abogados del Departamento Judicial Junín (jurisdicción Lincoln). Matrícula + nombre + email de abogados habilitados. Fuente valiosa para corridas de estudios jurídicos en toda la zona.
- [2026-07-25] **Saladillo (PBA Centro-Sur, ~35k hab):** ciudad con mejor presencia digital identificada durante la investigación de Lincoln. Presencia: AREA - Estudio Contable (Facebook activo), Estudio Contable Robles (web propia), Estudio Contable Adrián Angeletti (Páginas Amarillas), Refort Hnos (Ministro Sojo 3446), Lambert Jorge O (12 de Octubre 3115). Candidato ⭐ para primera corrida post-vencimiento.

## Gotchas descubiertos (continuación — 2026-07-24)
- [2026-07-24] Mansilla & Giangrieco (25 de Mayo, dos socios): Sergio Mansilla + Giangrieco. Email info@mygcontable.com.ar (dominio propio, verificado). Calle 14 Nº554, 25 de Mayo. Tel: 02345 46-4647 / WA: +54 2345 56-4889. **Especialización agropecuaria confirmada vía LinkedIn** (contenido sobre productores, gestión financiera agrícola). Único estudio de 25 de Mayo con dominio propio + redes activas. Candidato ⭐⭐ primer envío. Ángulo diferenciador: "cartera de productores agropecuarios + Bienes Personales con activos rurales en el pico de julio".
- [2026-07-24] Estudio Di Risio (Chivilcoy, 25+ años, atiende 25 de Mayo): CPN Leandro Fabián Di Risio. info@estudiodirisio.com.ar (dominio propio, verificado). Suipacha 428, Chivilcoy (CP 6620). Atiende explícitamente: Chivilcoy, Moquehuá, Alberti, Bragado, Suipacha, 25 de Mayo y zona. **NO estaba en corrida 07/16 de Chivilcoy — lead nuevo.** Ángulo único: multi-ciudad PBA Oeste en el mismo pico. Candidato ⭐ primer envío.
- [2026-07-24] **25 de Mayo (PBA Centro, ~37k hab):** primera incursión ✓. Hub agroindustrial/cerealero. Presencia digital MUY BAJA — mayoría de estudios contables son miembros de la Cámara pero sin web ni email publicados. Fuente más efectiva: **camara25.com.ar** (directorio de socios, sección Consultoras/Estudios Contables con 7+ firmas). Candidatos con email JS-protegido en la Cámara (recuperar con navegador): Asesoramiento Contable (Calle 8 N°1049, tel 02345-462423), Juan Carlos Cioffi (Calle 31 N°1548, tel 02345-15410037). Candidatos sin email: Lucas Labollita (Calle 9 N°1051, tel 02345-463460), Estudio Ramírez (Calle 10 N°1130, tel 02345-465837). Fuente para corridas futuras: CPBA Delegación 25 de Mayo. Capacidad 3+ corridas adicionales.
- [2026-07-24] **ALERTA TIMING FINAL (3 días):** vencimiento RG ARCA 5851/2026 el 27/07/2026 a **3 días**. Con ~220 leads en Contactos (≥182 con email válido), esta es la última corrida antes del vencimiento. **Activar OUTREACH_ENABLED=true HOY es obligatorio para aprovechar la ventana.**
- [2026-07-24] Proxy 502 intermitente en endpoint /api/crm/external/contactos: Lead 4 requirió 3 reintentos. Patrón: primera llamada falla con exit code 56, simplificar payload + reintentar resuelve. Documentado.

## Gotchas descubiertos (continuación — 2026-07-23)
- [2026-07-23] Angelotti & Asociados (Pehuajó, 15+ años): Luciano Angelotti, titular. info@angelottiasociados.com.ar (dominio propio, verificado). Artigas 673, Pehuajó. Tel: 2396580535. Servicios: impositivo, societario, laboral, financiero, Tango Gestión (representante oficial), IA para negocios. **ÚNICO estudio de Pehuajó con oferta de IA documentada en el programa.** Candidato ⭐⭐ primer envío en Pehuajó. Ángulo diferenciador: "ya venden IA — OPTIMIZAR es la automatización interna del propio estudio" (mismo ángulo que Torre-Pulisich en Mendoza).
- [2026-07-23] M&M Asociados Consultores (Pehuajó): mymestudiocontable@hotmail.com.ar (de directorio/Facebook). Lucio Mansilla 444. Tel: 02396 41-2678. 498 reseñas Google 4.0★ — una de las firmas más activas de Pehuajó. Triple especialización impositivo+contable+laboral. Titular no identificado. Candidato ⭐ primer envío en Pehuajó.
- [2026-07-23] CB Consultores (Pehuajó, 10+ años): cbconsultores@cbconsultores.com.ar (email inferido — sitio cb-consultores.com en 503 al momento del relevamiento). L N Alem 751. Tel: (02396) 470600. LinkedIn + Facebook activos. Multi-área: RRHH + impositivo + contabilidad. Riesgo de rebote si el sitio sigue caído — verificar antes de envío real.
- [2026-07-23] Branchesi - Castiglia (Pehuajó, 40+ años): autodefinidos "líderes en Ciencias Económicas zona oeste PBA". Landa 709. Tel: (02396) 473-028. Sin email ni web. Canal de entrada: teléfono. Candidato para corrida futura cuando se obtenga email (vía CPBA Trenque Lauquen que cubre Pehuajó: dlgtrenquelauquen@cpba.com.ar).
- [2026-07-23] AMG Estudio Integral (Pehuajó): Echeverría 1017. Grupo de CPNs (AMG = iniciales). Sin email. Tel parcial. Canal: teléfono. Corrida futura.
- [2026-07-23] **Pehuajó (PBA Oeste, ~40k hab):** primera incursión ✓. Hub agroindustrial. Presencia digital MEDIA — 3/5 leads con email verificable en primera corrida. 7+ candidatos sin email identificados (Aristizabal, Duhalde, Rea, Crocce, Demichelis, Gimenez, Báez). Fuente clave para corridas futuras: **CPBA Delegación Trenque Lauquen** (dlgtrenquelauquen@cpba.com.ar / 02392 365026) cubre Pehuajó, Pellegrini, Tres Lomas, Salliqueló, Pehuajó, Carlos Casares y más. Directorio paginasamarillas.com.ar tiene 16 resultados pero renderiza por JS. Capacidad 5+ corridas adicionales.
- [2026-07-23] **ALERTA TIMING FINAL (4 días):** vencimiento RG ARCA 5851/2026 el 27/07/2026 está a **4 días**. Con ~215 leads en Contactos (≥178 con email válido), esta es la última corrida antes del vencimiento. **Activar OUTREACH_ENABLED=true HOY es obligatorio para aprovechar la ventana.**

## Gotchas descubiertos (continuación — 2026-07-22)
- [2026-07-22] Contadora Estefanía Moro (Trenque Lauquen, unipersonal): moroestefania@hotmail.com (verificado en sitio propio estefaniamoro.com). Jauretche 1030, TL. Especializada en emprendedores: Monotributo, RI, impuestos, finanzas. Web profesional + Instagram @contadoraestefaniamoro activo. Candidata ⭐ primer envío en TL. Ángulo: toda la carga de julio recae sobre una sola persona.
- [2026-07-22] P&S Estudio Contable Integral (Trenque Lauquen, dos socias): Cdra. Andrea S. Prieto + Cdra. Yamila N. Sánchez. estudiocontable2161@gmail.com (Gmail, directorio). San Martín 420, TL. Horario acotado (8-11:45hs L-V) → pico de julio comprime aún más el tiempo disponible. Tel: (02392) 41-2420. Candidatas para primer envío en TL.
- [2026-07-22] Estudio Contable Roca Danda (Trenque Lauquen, 3 profesionales): CPN Alejandro Roca + Cdra. Mercedes Martins + Cdr. Daniel Villena. cpnrocaalejandro@hotmail.com (Hotmail personal de Alejandro, directorio TL). Uriburu 540, TL. Atención virtual incluida. Tel: (02392) 41-5511. Tres socios coordinando cartera = ángulo de coordinación en pico.
- [2026-07-22] Consultora Iriarte (Trenque Lauquen): Jorge Iriarte, titular. contador@consultorairiarte.com.ar (email en directorio guiaurbana.com.ar; dominio consultorairiarte.com.ar caído hoy). San Martín 526. Tel: (02392) 43-1635 / 41-5555. Verificar antes del envío real — dominio caído = riesgo de deliverability.
- [2026-07-22] Estudio Contable Abraham (Trenque Lauquen, fundado 1994): CPN Leandro César Abraham, 30+ años. Gobernador Irigoyen 12, TL. Instagram @estudiocontableabraham activo. Tel: (02392) 41-0470. Sin email publicado. Canal: DM Instagram o telefónico. Candidato ⭐ para corrida futura.
- [2026-07-22] **todotrenque.com.ar**: directorio local de Trenque Lauquen con 51+ contadores listados. Alta calidad — incluye nombre, teléfono, dirección y algunos emails. Bloquea curl (406) pero accesible via WebSearch. Fuente clave para 5+ corridas adicionales en TL. Candidatos pendientes: Beltran & Genoni (42-3652, Avellaneda 125), ZAZ/Zambiasio (43-1830), Arzú Cueli Santos (Monferrand 207, 42-4441), Núñez y Sánchez (J.A. Roca 802), Pablo Larrosa (25 de Mayo 369, WA).
- [2026-07-22] **Delegación CPBA Trenque Lauquen**: dlgtrenquelauquen@cpba.com.ar / (02392) 365026 / Sarmiento 308. Cubre TL, Pellegrini, Tres Lomas, Salliqueló, Pehuajó, Carlos Casares y más. Fuente indispensable para obtener emails de los 8 candidatos sin email de esta corrida.
- [2026-07-22] **Trenque Lauquen (PBA Oeste, ~45k hab):** primera incursión ✓. Hub cerealero/agroindustrial. Presencia digital MEDIA — 4/5 leads con email en primera corrida. Zona con baja exposición a propuestas tech = diferenciador real. Capacidad 5+ corridas adicionales. PBA Oeste interior parcialmente cubierto: Luján ✓, Chivilcoy ✓, Mercedes ✓, Trenque Lauquen ✓. Pendientes: Pehuajó, Carlos Casares, General Villegas.
- [2026-07-22] **HITO: ~210 leads en borrador (42 corridas).** Trenque Lauquen (PBA Oeste interior) inaugurado ✓.
- [2026-07-22] **ALERTA TIMING CRÍTICA (5 días):** el vencimiento RG ARCA 5851/2026 (27/07/2026) está a **5 días**. Esta corrida puede ser la última antes del vencimiento. Con ~210 leads en Contactos (≥175 con email válido), activar `OUTREACH_ENABLED=true` HOY es la última ventana viable.

## Gotchas descubiertos (continuación — 2026-07-21)
- [2026-07-21] Planners & Doers (Mar del Plata, 25+ años): Dra. Adriana Patricia Lázaro (CP UNMDP 1992, Marketing Specialist UNCPBA 1997, Síndica concursal UNMDP 2004). estudio@plannersdoers.com.ar (dominio propio, verificado). Av. Colón 3445 Piso 7°C, MdP. Cartera regional diversificada: PyMEs, restaurantes, turismo, constructoras, logística en MdP + Balcarce, Pinamar, Miramar, Villa Gesell, Santa Clara del Mar. Perfil único por triple especialización — ningún otro estudio del programa combina CP + Marketing + Síndica. Candidato ⭐⭐ primer envío en MdP 2ª wave.
- [2026-07-21] Leandro Mariano Bruschetti (Mar del Plata, unipersonal): leandro.bruschetti@gmail.com (Gmail personal, verificado en sitio propio). CP + Lic. Administración (CPBA Legajo 42142/1). España 4027, MdP. Liquidación impuestos nac/prov/mun, sueldos por convenios, societario, estados contables. Máximo impacto en unipersonales en período de vencimientos.
- [2026-07-21] Ricardo Panza Estudio Contable (Mar del Plata): info@ricardopanza.com.ar (dominio propio, verificado). Chubut 981 Of. 3. Único estudio MdP del programa con perfil docente universitario + consultoría de marketing — señal clara de apertura a innovación. Segundo perfil "innovador" después de Bisonni (BI) en Rosario.
- [2026-07-21] RUA | LAREU (Mar del Plata, Almirante Brown 3071 Piso 2): Joaquín Rua (Abogado) + Francisco Lareu (CP). info@rualareu.com (dominio propio, verificado). Primer estudio jurídico-contable propiamente dicho de MdP en el programa (B&R de la 1ª corrida era más corporativo). Servicios: planificación fiscal, auditoría, consultoría, comercio exterior, sueldos + derecho laboral, civil, familia, compliance. Ángulo "dos frentes simultáneos" diferenciado.
- [2026-07-21] Estudio Mar del Plata (Rabino-Rogers-Guaschi, 30+ años): socios identificados (Ana Rabino CP, Reimond Rogers CP, Emilio Guaschi CP, Ona Rogers Abogada) pero email protegido con JavaScript en el sitio. Candidato ⭐ para corrida futura con email vía CPBA delegación MdP (dlgmardelplata@cpba.com.ar) o formulario web. Especialidad en síndicos concursales y litigios fiscales (AFIP).
- [2026-07-21] **Mar del Plata (2ª wave):** 5/5 leads con email en esta corrida — la mejor tasa de emails de cualquier corrida PBA reciente (Bragado/9Jul: 1/5, Azul/Chascomús: 3/5). Ciudad con alta presencia digital de estudios contables. Candidatos pendientes: Estudio Mar del Plata (Rabino-Rogers-Guaschi, investigar email), GC Consultora (buscar titular en LinkedIn), Messina María (Catamarca 2076, tel 223-494-0725), Segura-Dafinis-Zagnoli (Salta 2921, tel 223-474-9774), Fares-Amalfitano-Romano (Olavarría 3165, tel 223-451-1331), Angelucci Labari Dazeo (Alberti 2666). Fuente clave: CPBA delegación MdP. Capacidad 10+ corridas adicionales.
- [2026-07-21] **HITO: 205 leads en borrador (41 corridas).** Mar del Plata 2ª wave completada con calidad máxima (5/5 con email). Primer hito post-200 leads.
- [2026-07-21] **ALERTA TIMING CRÍTICA (6 días):** el vencimiento RG ARCA 5851/2026 (27/07/2026) está a **6 días**. Con ~205 leads en Contactos (≥170 con email válido), esta es la ventana final para activar `OUTREACH_ENABLED=true`. Warm-up de 1-2 días + envío los días 23-26 es el único escenario que aprovecha el vencimiento.

## Gotchas descubiertos (continuación — 2026-07-17)
- [2026-07-17] Estudio Costas (Villa Carlos Paz, Córdoba, 15+ años, 11 empleados): Mauro Costas (gerente/titular, identificado en sección Nosotros). consultas@estudiocostas.com (dominio propio, verificado). Sabattini 57 PA, VCP. Equipo de 11 profesionales publicado — el único del programa con equipo tan grande en zona serrana. Ángulo multiplicador: cada hora automatizada impacta en 11 personas en pico de julio. Candidato ⭐⭐ primer envío en VCP.
- [2026-07-17] Estudio Contable Di Giácomo (Tres Arroyos, Buenos Aires): Dr. Francisco Di Giácomo (CP, UNLaPlata, CPCE PBA Reg. 40461/6). administracion@estudiodigiacomo.com (dominio propio, verificado). Istilart 380 PA, Tres Arroyos. Primer estudio con especialización agropecuaria EXPLÍCITA del programa en PBA Sur. Servicios adicionales: RRHH, servicios digitales. Candidato ⭐⭐ primer envío en Tres Arroyos — diferenciador de zona agro.
- [2026-07-17] Estudio Contable Colombo (Tres Arroyos): J.I. Colombo (iniciales publicadas en email). estudiocontable.colomboji@gmail.com (Gmail, indexado en directorio). Humberto Primo 677, Tres Arroyos. Facebook @Estudio-Contable-Colombo. Nombre completo no publicado — investigar en corrida futura.
- [2026-07-17] Estudio Gallara (VCP): Domingo Gallara + Dra. Monica Tiratel. Doble perfil contable + seguros Sancor Oficial. Las Heras 385. Sin email publicado (solo WhatsApp: +54 9 3541 573660). Candidatos para corrida futura cuando se consiga email vía CPCE Córdoba delegación VCP o contacto por WhatsApp.
- [2026-07-17] María Laura Penci (VCP, Estudio Contable Penci): nombre verificado vía LinkedIn + argentino.com.ar. Estudio unipersonal, Schubert 61, VCP. Google 5.0★. Sin email publicado — candidata para corrida futura vía LinkedIn.
- [2026-07-17] **Villa Carlos Paz (Valle de Punilla, Córdoba, ~80k hab):** primera incursión. Característica única: zona turística con alta tenencia de propiedades de segunda vivienda → vector Bienes Personales de inmuebles de veraneo adicional al ángulo estándar. Presencia digital media — algunos estudios sin email (Gallara, Penci, Ingaramo-Dalla Nora, Alasino-Gimenez). Fuente clave para próximas corridas: CPCE Córdoba delegación VCP. Capacidad 5+ corridas adicionales.
- [2026-07-17] **Tres Arroyos (PBA Sur, ~60k hab):** primera incursión. Hub cerealero de PBA Sur — ángulo agropecuario diferenciado. Baja exposición tech. Di Giácomo tiene excelente presencia digital. Candidatos para 2ª corrida: Ferrari (Sarmiento 334, Pedro/Clara/Alfonso, CP+abogados — DNS caído hoy), Prado (Córdoba 260, desde 1982 — sitio 503 hoy), Pandolfo-Barcala (Sebastián Costa 368, CP Claudio Pandolfo + Lic. Betina Barcala), Mancini-Rossi (Alsina 119). Fuente: CPBA delegación Tres Arroyos (dlgtresarroyos@cpba.com.ar / 02983.424603). Capacidad 5+ corridas.
- [2026-07-17] **HITO: 185 leads en borrador (37 corridas).** Villa Carlos Paz (Córdoba, Valle de Punilla) inaugurado ✓. Tres Arroyos (Buenos Aires, PBA Sur) inaugurado ✓. Córdoba sierra/punilla abierta. PBA Sur agropecuaria abierta.
- [2026-07-17] **ALERTA TIMING CRÍTICA (10 días):** el vencimiento RG ARCA 5851/2026 (27/07/2026) está a **10 días**. Con 185 leads en Contactos (≥160 con email válido), urgencia máxima para activar `OUTREACH_ENABLED=true`. Con 10 días hábiles, un warm-up express de 3 días seguido de envío escalonado es viable.

## Gotchas descubiertos (continuación — 2026-07-18)
- [2026-07-18] Estudio Contable Gustavo López (Azul, Buenos Aires): Gustavo López, titular. Comandante Franco 539, Azul + Alem 407, Tandil + CABA. Email info@estudiocontablelopez.com.ar (dominio propio, verificado). Atiende PyMEs y cooperativas en 3 ciudades. Ángulo multi-sede: cada hora automatizada se multiplica en tres oficinas. Candidato ⭐ primer envío en Azul.
- [2026-07-18] Jorge Tártara (Azul, Buenos Aires): Estudio Contable e Impositivo unipersonal. España 808, Azul. Email jorgetartara@gmail.com (Gmail, verificado en Guia Nativa). Tel: 02281 15668248. Servicios: monotributo, DDJJ, impuestos, consultoría. Ángulo unipersonal: todo el pico de julio recae sobre una sola persona. Candidato ⭐ primer envío en Azul.
- [2026-07-18] Estudio Contable Impositivo Benítez & Cacciabue (Chascomús, Buenos Aires): desde 2019. Email estudiocontable.2019@gmail.com (Gmail, verificado en sitio Wix). Tel: 11-3683-3691. Servicios: impuestos, monotributo, análisis financiero, sociedades, auditoría. Primera incursión de OPTIMIZAR en Chascomús. Candidato ⭐ primer envío en Chascomús.
- [2026-07-18] Wilson & Marina (Chascomús): Carlos Luis Wilson, titular. Trayectoria consolidada en Chascomús, especializado en asesoramiento PyMEs. Sitio wilson-marina.com.ar en construcción. Instagram: @estudio_wilsonmarina (1.1k+ seguidores). Email protegido con spam-guard en elcronista.ar. Acción futura: DM en Instagram @estudio_wilsonmarina o CPBA delegación Chascomús.
- [2026-07-18] Estudio Humarán (Chascomús, Bartolomé Mitre 172): 30+ años. Web propia estudiohumaran.com.ar activa. Solo WhatsApp +54 2241534650 publicado — sin email en ningún directorio ni página. Titular no publicado. Acción futura: CPBA delegación Chascomús (dlgchascomus@cpba.com.ar / 02241 42 5227) para obtener email y nombre del titular.
- [2026-07-18] **Azul, Buenos Aires (~65k hab, CP 7300):** primera incursión. Hub agro-regional de PBA centro-sur. Presencia digital BAJA de estudios contables — mayoría solo en directorios (Licuo, TeleXplorer) sin web propia ni email publicado. Candidatos pendientes con solo teléfono: Ferreyra-Schwerdt (España 1100, 02281 42-3715), Bianchini (Castellar 847, 40+ años, Facebook @bianchinicontable), Mayer Estela (Rauch 691), Frangi Mario (Moreno 691), Reyero (Burgos 698). Fuente clave: CPBA delegación Azul o padrón on-line CPBA. Capacidad 5+ corridas.
- [2026-07-18] **Chascomús, Buenos Aires (~45k hab, CP 7130):** primera incursión. Hub turístico (laguna) + agro. Presencia digital MUY BAJA — mayoría de estudios sin web propia ni email. CPBA delegación Chascomús: Remedios de Escalada 160 / (02241) 42 5227 / dlgchascomus@cpba.com.ar — fuente indispensable para próximas corridas. Candidatos pendientes: Chiacchio y Gil (Libres del Sur 181, 02241 43-1191), Humarán (email pendiente), Wilson & Marina (email pendiente). Capacidad 5+ corridas.
- [2026-07-18] **HITO: 190 leads en borrador (38 corridas).** Azul (PBA centro-sur) inaugurado ✓. Chascomús (PBA) inaugurado ✓. PBA interior: Azul ✓. PBA sur-turístico: Chascomús ✓.
- [2026-07-18] **ALERTA TIMING CRÍTICA (9 días):** el vencimiento RG ARCA 5851/2026 (27/07/2026) está a **9 días**. Con 190 leads en Contactos (≥163 con email válido), urgencia máxima para activar `OUTREACH_ENABLED=true`. Warm-up express de 2-3 días + envío escalonado sigue siendo viable.

## Gotchas descubiertos (continuación — 2026-07-20)
- [2026-07-20] Estudio Contable Acosta & Asoc. (Bragado, ~35k hab): Martín Arturo Acosta, titular. Necochea 758, Bragado. Email martinaacosta@hotmail.com (verificado en directorio puntoclick + Facebook @estudiocontablemartinacosta + Instagram @estudiocontableacosta 638 seguidores). Servicios: contable, impositivo, previsional, financiero a Monotributistas, Autónomos, PyMEs. Único lead con email de Bragado. Candidato ⭐ primer envío en Bragado.
- [2026-07-20] Estudio Vives (Bragado): Cesáreo Martín Vives (CPN) + Fabián Alberto Vives (Abogado). Gral. Paz 1968. Dual contable+jurídico. Sin email publicado. Candidato para 2ª corrida Bragado vía CPBA dlgbragado@cpba.com.ar.
- [2026-07-20] Estudio Bagattin & Asoc (Bragado): Rubén N. Bagattin (CPN) + abogados. Pellegrini 2040. Multi-disciplinar, rating 5★. Sin email publicado. Sitio estudiobagattin.com caído (ENOTFOUND). Candidato para 2ª corrida Bragado vía CPBA.
- [2026-07-20] Estudio Jurídico Contable Impositivo Lespade (9 de Julio): Marisa Lespade (posible titular — verificar). Freyre 1184, 9 de Julio. Triple especialización jurídico+contable+impositivo. Facebook: EJCLespade. Sin email publicado. Candidato para 2ª corrida 9 de Julio vía Facebook o Cámara de Comercio.
- [2026-07-20] **Bragado, Buenos Aires (~30k hab, CP 6640):** primera incursión. Presencia digital MUY BAJA — mayoría de estudios contables sin web propia ni email publicado. Solo Acosta tiene email disponible. Fuente clave: CPBA delegación Bragado, Alsina Nº 51, Bragado, Tel: 02342-579043, dlgbragado@cpba.com.ar (8-14hs). Candidatos pendientes con teléfono solo: Pildain Juan José (Del Busto 2146, 02342-42-2464), Sarsotti-Del Buono (Elizondo 2276, 02342-42-1842), CR Ramos Jorge Daniel (Lamadrid 10, 02342-42-7113), Olivieri Carlos A (F. Quiroga 51, 02342-43-0582), Gorjon (Pringles 10), Goncalves Johana (Juan M. de Rosas 1524). Capacidad 5+ corridas. Dato útil: Cargill tiene presencia en Bragado → vector para estudios con clientes agroexportadores.
- [2026-07-20] **9 de Julio, Buenos Aires (~45k hab, CP 6500):** primera incursión. Presencia digital BAJA — 30+ contadores en directorio local pero NINGUNO con email publicado. Hub cerealero de PBA Oeste = alta proporción de clientes agropecuarios en cartera. Fuente clave: Cámara de Comercio camaradecomercio@internueve.com.ar / Av. San Martín 1223 / Tel: 02317-431560. Candidatos adicionales: Fasciolo Reinaldo (Av. Mitre 1284 P1), Seisdedos Juan M. (CPN UBA, Facebook activo), Aita Hugo (Urquiza 1054), Pancotti Silvina + D'Amico Eliana (Santa Fe 701, estudio jurídico-contable dual). Capacidad 5+ corridas.
- [2026-07-20] **HITO: 200 leads en borrador (40 corridas).** Bragado (PBA Oeste) inaugurado ✓. 9 de Julio (PBA Oeste) inaugurado ✓. Hito 200 leads alcanzado.
- [2026-07-20] **ALERTA TIMING CRÍTICA (7 días):** el vencimiento RG ARCA 5851/2026 (27/07/2026) está a **7 días**. Con 200 leads en Contactos (≥166 con email válido), es la última ventana viable para activar `OUTREACH_ENABLED=true` + warm-up y aprovechar el timing máximo. Un warm-up de 3 días + envíos los días 24-26 es el único escenario que aprovecha el vencimiento.

## Gotchas descubiertos (continuación — 2026-07-19)
- [2026-07-19] Estudio Norte — Virili e Hijos (Reconquista, SF): Ismael Néstor Virili, titular. Estudio jurídico-contable con dos ramas separadas (contable + jurídica, cada una con email propio) y dos sedes: Reconquista (Moreno 750) y Calchaquí, SF. Email contable-rqta@estudionortevirili.com.ar (dominio propio, verificado). WhatsApp 3482 649-837. Candidato ⭐ primer envío en Reconquista. Ángulo: multi-sede + multi-rama = coordinación manual compleja, doble carga en julio.
- [2026-07-19] Gianneschi Ana María H (Reconquista, SF): contadora pública independiente, estudio unipersonal, Alvear 1202. Email anagianneschi@hotmail.com (verificado en guiaurbana.com.ar). Horario publicado L-S 8-12 y 15-19hs. Sin web propia. Candidata ⭐ para envío unipersonal. Ángulo: toda la carga de julio recae sobre una sola profesional.
- [2026-07-19] Estudio Vallese & Asociados (Mercedes, BA, desde 1974, 50+ años): Dr. Raúl Alberto Vallese, fundador. Sedes en Mercedes y CABA/GBA. Red de colaboradores externos. Email info@estudiovallese.com.ar (inferred — dominio estudiovallese.com.ar confirmado, empleados con ese dominio visibles en ZoomInfo). Blog activo. Tel: (02324) 432-238. Candidato ⭐ primer envío en Mercedes. Ángulo: 50 años de cartera + dos geografías = coordinación en pico máximo.
- [2026-07-19] Gorosterrazú Edgardo & Santiago (Mercedes, BA): estudio familiar padre-hijo. Calle 24 N° 740. Tel: (02324) 42-1652. Dominio estudiogorosterrazu.com.ar existe pero caído. Email pendiente vía CPBA delegación Mercedes (dlgmercedes@cpba.com.ar). Candidato para 2ª corrida Mercedes.
- [2026-07-19] Lagos Marcelo Miguel (Mercedes, BA): estudio unipersonal, Calle 28 N° 471. Tel: (02324) 42-0100. Sin web propia. Email pendiente vía CPBA delegación Mercedes. Candidato para 2ª corrida Mercedes.
- [2026-07-19] SAIPE Reconquista (Gral. Obligado 493, 2° piso): ya cargado en corrida 2026-06-28 (Rafaela, ID lead-2026-06-28-001, mismo email recepcion@saipe.com.ar). NO volver a cargar. Mismo empresa, misma dirección de contacto.
- [2026-07-19] García Víctor y Asociados (Reconquista, Presidente Roca 1024): dominio vgarciayasociados.com.ar propio pero sitio 503. Email inferred. Candidato para corrida futura cuando el sitio vuelva a operar.
- [2026-07-19] **Mercedes, BA (~75k hab, CP 6600):** primera incursión. Hub comercial-ganadero de PBA Oeste. Presencia digital media-baja. CPBA delegación Mercedes (dlgmercedes@cpba.com.ar) es fuente clave para emails. Capacidad 5+ corridas.
- [2026-07-19] **Reconquista, SF (~80k hab, CP 3560):** primera incursión. Hub agroindustrial norte santafesino (algodón, ganadería, industria forestal). Baja exposición tech = diferenciador real. Fuentes adicionales: reconquista.licuo.com.ar, guiaurbana.com.ar Reconquista, CPCE SF delegación Reconquista. Capacidad 5+ corridas.
- [2026-07-19] **HITO: 195 leads en borrador (39 corridas).** Mercedes (BA, PBA Oeste) inaugurada ✓. Reconquista (SF norte) inaugurada ✓. SF interior: Rafaela ✓, Venado Tuerto ✓, Reconquista ✓ (SF norte abierto). PBA Oeste: Mercedes ✓, **Bragado ✓**, **9 de Julio ✓**.
- [2026-07-19] **ALERTA TIMING CRÍTICA (8 días):** el vencimiento RG ARCA 5851/2026 (27/07/2026) está a **8 días**. Con 195 leads en Contactos (≥165 con email válido), urgencia máxima para activar `OUTREACH_ENABLED=true`. Warm-up express de 2 días + envío escalonado es la única ventana viable restante.

## Última corrida
**Fecha:** 2027-01-02 | **Corrida:** 203 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Agencias de marketing/publicidad/comunicación (directorio Argentina Creativa, Cancillería)
**Cupo usado:** 5 leads | **Emails:** 5/5 | **Cargados a Contactos:** 5/5 × HTTP 200 (agm01-001..005, sufijo -20270102)
**Leads:** Bordó, Red MC, Serrano Digital, Punto MKT, Almar Comunica. Ver reportes/2027-01-02.md.

## Corrida anterior (202)
**Fecha:** 2027-01-01 | **Segmento:** Seguridad privada y limpieza | **Cargados:** 5/5 (200), 2/5 con email. Ver reportes/2027-01-01.md.

## Corrida anterior (201)
**Fecha:** 2026-12-30 | **Corrida:** 200 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables/jurídicos con notas patrocinadas (Perfil/Caras) y estudios online (CABA, Puerto Madryn)
**Cupo usado:** 5 leads | **Emails:** 2/5 | **Cargados a Contactos:** 5/5 × HTTP 200 (adv01-001..005, sufijo -20261230)
**Leads:** Contablix, Castellet Legal Partners, IB Estudio Contable, Estudio Scolaro, Estudio Álvarez y Asociados. Dedupe: Chiaramonte & Sánchez descartado. Ver reportes/2026-12-30.md.

## Corrida anterior (199)
**Fecha:** 2026-12-27 | **Corrida:** 197 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** PyMEs de servicios técnicos (ingeniería Córdoba, consultora RRHH) — cambio de rubro
**Cupo usado:** 4 leads (lote parcial) | **Emails:** 4/4 | **Cargados a Contactos:** 4/4 × HTTP 200 (ing01-001..004, sufijo -20261227)
**Leads:** DSPI, Depro, Cuben, MB Consultora. Dedupe: 0. Ver reportes/2026-12-27.md.

## Corrida anterior (196)
**Fecha:** 2026-12-25 | **Corrida:** 195 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios jurídicos Santa Fe Capital (x2), Mar del Plata, Paraná
**Cupo usado:** 4 leads (lote parcial) | **Emails:** 4/4 | **Cargados a Contactos:** 4/4 × HTTP 200 (sfe01-001, sfe01-002, mdp01-001, par01-001, sufijo -20261225)
**Leads:** DKB Abogados, DGV Abogados, Moriondo Coste, ALNA Abogados. Dedupe: 0. Ver reportes/2026-12-25.md.

## Corrida anterior (193)
**Fecha:** 2026-12-23 | Estudios jurídicos interior, 5/5 cargados.

## Corrida anterior (192)
**Fecha:** 2026-12-22 | **Corrida:** 192 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios jurídicos Rosario + Córdoba (ros01/cba01)
**Cupo usado:** 5 leads | **Emails:** 4/5 | **Cargados a Contactos:** 5/5 × HTTP 200 (ros01-001..004, cba01-001, sufijo -20261222)
**Leads:** Castagno Franchi Marcos & Ryan, Baravalle y Granados, Araya Maderna Ilharrescondo, Herrera & Flamenco, Casanova Abogados (sin email). Dedupe: 0. Ver reportes/2026-12-22.md.

## Corrida anterior (191)
**Fecha:** 2026-12-21 | **Corrida:** 191 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios jurídicos CABA (caba01) vía directorio abogados.com.ar
**Cupo usado:** 5 leads | **Emails:** 5/5 | **Cargados a Contactos:** 5/5 × HTTP 200 (caba01-001..005-20261221)
**Leads:** Lorente & López, Fontán Balestra, De Dios & Goyena, Brons & Salas, Estudio Ymaz. Dedupe: 0 duplicados.
**Descartados:** La Plata/Mar del Plata sin emails verificables. Ver reportes/2026-12-21.md.

## Corrida anterior (corrida 187 — gua03)
**Fecha:** 2026-12-09 | **Corrida:** 179 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Concepción del Uruguay, Entre Ríos — 1ª wave (cdu01) — plaza inaugural**
**Cupo usado:** 5 leads | **Emails:** 4/5 (80%) | **Sin email:** 1/5 (20%)
**Leads cargados a Contactos:** 5 (5/5 × HTTP 200 ✅, IDs cdu01-20261209-001 a 005)
**Leads:** Paula N. Pintos / Gestionar (paula.n.pintos@gmail.com ⭐), Manuel Jramoy / Estudio Jramoy (estudiojramoy@gmail.com ⭐⭐), Andres Jorge Pascal / Estudio Pascal (estudiocontablepascal@gmail.com ⭐⭐, sitio web propio), Hugo Francou / Estudio Francou (estudiofrancou@arnet.com.ar ⭐, Arnet = trayectoria madura), María Magdalena Buffa (sin email, Bv. Constituyentes 314, candidata futura CPCEER CdU).
**Fuente:** Páginas Amarillas + TeleXplorer + miguiaargentina.com.ar + D&B.
**Trigger:** Q4 2026: 22 días al cierre ejercicio 2026, vencimientos ARCA diciembre, balances anuales.
**Descartados:** Ninguno La Pampa (exclusión dura no aplica: todos son CdU, ER). Horn (lphorn@horn-ramos.arnetviz.com.ar) descartado por dominio sospechoso.
**~775 leads en Contactos (estimado).**
**Próximas (cdu02+):** Concepción del Uruguay pool activo: Tourfini C. Mauricio (Alberdi 894), Nadia Vanina Telis (Galarza 658), Estudio Satto y Asoc., Moreno-Azcurrain (CPN Nacionales), Delorenzi Jorge L., Gonella Miguel A. & Norma. TeleXplorer pág 2 (9 registros). Email Buffa via delegacion_uruguay@cpceer.org.ar.

## Corrida anterior (vil05 — 2026-12-08)
**Fecha:** 2026-12-08 | **Corrida:** 178 | **Segmento:** Villaguay, ER — 5ª wave (vil05) | **Emails:** 4/5
**Leads:** García Portilla (portilla.garcia@gmail.com ⭐⭐), CPN Eugenia García (cpneugenia@gmail.com ⭐⭐⭐), Buthay Belén (buthaybel@gmail.com ⭐⭐), Juan Esteban Bouvet (juanestebanbouvet@gmail.com ⭐⭐), Eugenia Milagros Vega (sin email, Gen Z primer año CPN). IDs: vil05-20261208-001 a 005.

## Corrida anterior (vil04 — 2026-12-07)
**Fecha:** 2026-12-07 | **Corrida:** 177 | **Segmento:** Villaguay, ER — 4ª wave (vil04) | **Emails:** 1/5
**Leads:** Devetter Monica (mat.1678, Gmail nombre propio ⭐), Hallam Hugo (sin email), Thamm Alfredo Ceferino (sin email, posible dup vil01), González Dolores Mercedes (sin email, posible dup vil01), Badano Marta Graciela (sin email, Vocal Suplente CPCEER). IDs: vil04-20261207-001 a 005.

## Corrida anterior (vil03 — 2026-12-06)
**Fecha:** 2026-12-06 | **Corrida:** 176 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Villaguay, Entre Ríos — 3ª wave (vil03)**
**Cupo usado:** 5 leads | **Emails:** 5/5 (100%) | **Sin email:** 0/5
**Leads cargados a Contactos:** 5 (5/5 × HTTP 200 ✅, IDs vil03-20261206-001 a 005)
**Leads:** Clark Leandra María (mat.1937, Gmail nombre.apellido ⭐⭐), Gamarnik Silvina Andrea (mat.2205, Gmail migración Yahoo→Gmail ⭐⭐), Baldoni María Alejandra (mat.2334, Gmail inicial M + cotidiano ⭐⭐), Beltrame Silvia Elena (mat.2642, Gmail apellido+nombre+inicial E ⭐⭐), Cañas Laura Andrea (mat.3486, Gmail prefijo CRA profesional ⭐⭐).
**~760 leads en Contactos.**

## Corrida anterior (vil02 — 2026-12-05)
**Fecha:** 2026-12-05 | **Corrida:** 175 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Villaguay, Entre Ríos — 2ª wave (vil02)**
**Cupo usado:** 5 leads | **Emails:** 5/5 (100%) | **Sin email:** 0/5
**Leads cargados a Contactos:** 5 (5/5 × HTTP 200 ✅, IDs vil02-20261205-001 a 005)
**Leads:** Greca Cesar Manuel (mat.1093, Hotmail apellido+nombre ⭐⭐), Devetter Mercedes Del C. (mat.1327, Gmail apodo Miky ⭐⭐), Bidart Silvia Maria Luisa (mat.1610, Gmail nombre+apellido+2014 ⭐⭐), Bouvet Hugo Leonel (mat.1680, Gmail 2do nombre Leonel ⭐⭐), Kuttel Jorge Osvaldo (mat.1704, Gmail apellido condensado Kutt ⭐⭐).
**~755 leads en Contactos.**

## Gotchas descubiertos (continuación — 2026-12-07)
- [2026-12-07] **padrón CPCEER bloqueado (login requerido).** padron.cpceer.org.ar redirigió a /login/ en esta corrida. El pipeline de matrícula secuencial (fuente principal para vil01-vil03 con 100% tasa de email) está temporalmente bloqueado. Opciones para próximas corridas: TeleXplorer, Google Maps "contador público Villaguay", LinkedIn, boletines CPCEER PDF, contactar delegación directamente.
- [2026-12-07] **Posible duplicado vil04 ↔ vil01:** TeleXplorer devolvió "Alfredo Ceferino Thamm (Rivadavia 463)" y "Dolores Mercedes González (San Martín 1518)" — coinciden exactamente con nombres de corrida 174 (vil01): "Thamm Alfredo Ceferino mat.1823" y "González Dolores Mercedes mat.1709". El padrón los tenía con email (Gmail branded). Los external_ids son distintos (vil04-004/005 vs vil01-003/005), por lo que el CRM los registró como contactos separados. Si se recupera el padrón, unificar estos registros con el email correcto.
- [2026-12-07] **Villaguay agotamiento inminente.** Con 4 waves completadas (20 leads en 4 días), el pool de Villaguay se acerca al límite (50-100 CPNs activos estimados). Pivot recomendado: **Concordia, Entre Ríos** (200k hab, mercado virgen, delegación CPCEER activa) o **Gualeguaychú** (90k hab).

## Corrida anterior (vil01 — 2026-12-04)
**Fecha:** 2026-12-04 | **Corrida:** 174 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Villaguay, Entre Ríos — 1ª wave (vil01) — MERCADO VIRGEN**
**Cupo usado:** 5 leads | **Emails:** 5/5 (100%) | **Sin email:** 0/5
**Leads cargados a Contactos:** 5 (5/5 × HTTP 200 ✅, IDs vil01-20261204-001 a 005)
**Leads:** Cortea Eduardo Santiago (mat.45, Hotmail apócope Santi ⭐⭐⭐), Van Cauwenberghe Graciela (mat.1328, Gmail VC+48 ⭐⭐), González Dolores Mercedes (mat.1709, Gmail branded triple ⭐⭐), Thamm Alfredo Ceferino (mat.1823, Gmail branded estudio+apellido alemán ⭐⭐), Dirr Nélida Noemí (mat.2047, Gmail inicial+apellido+econtable ⭐⭐)
**~755 leads en Contactos.**

## Corrida anterior (par08 — 2026-12-03)
**Fecha:** 2026-12-03 | **Corrida:** 173 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Paraná, Entre Ríos — 8ª wave (par08)**
**Cupo usado:** 5 leads | **Emails:** 5/5 (100%) | **Sin email:** 0/5
**Leads cargados a Contactos:** 5 (5/5 × HTTP 200 ✅, IDs par08-20261203-001 a 005)
**Leads:** Bisay Plassy Luciano (mat.14522, Outlook apellido_compuesto_completo ⭐⭐), Longo Guido Augusto (mat.5854, Outlook nombre+iniciales ⭐⭐, perito judicial 4 fueros), Giovannini Sara Yasmin (mat.5879, Gmail segundo_nombre+apellido+15 ⭐⭐, perita judicial 4 fueros), Bertolin Fernando Manuel (mat.5944, Gmail nombre.apellido.arg ⭐⭐, perito 3 fueros), Molina María de los Ángeles (mat.5563, Gmail contable+c+41 ⭐⭐, perita contencioso)
**Fuente:** PDF oficial CPCEER peritos judiciales MUI Paraná 2026 (públicos). API padrón bloqueada en cloud (ENOTFOUND).
**Trigger:** Q4 2026: 28 días al cierre ejercicio 2026, vencimientos ARCA diciembre.
**Descartados:** Bettini mat.5626 (ya prospectada oct-07), Dittler mat.5582 (Sauce Montrull, no Paraná ciudad), Haffner mat.5542 (Crespo, no Paraná ciudad).
**~755 leads en Contactos.**
**Próximas (par09):** Continuar PDF peritos MUI Paraná 2026 — reserva 15+ CPNs en mat.5570-5600 y mat.6000-6150 sin prospectar.

## Corrida anterior (par07 — 2026-12-02)
**Fecha:** 2026-12-02 | **Corrida:** 172 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Paraná, Entre Ríos — 7ª wave (par07)**
**Cupo usado:** 5 leads | **Emails:** 5/5 (100%) | **Sin email:** 0/5
**Leads cargados a Contactos:** 5 (5/5 × HTTP 200 ✅, IDs par07-20261202-001 a 005)
**Leads:** Suárez Jesús A. (mat.14090, suarez.a.jesus@gmail.com ⭐⭐), Irigoitia Romero Álvaro (mat.14093, alvaro.irigoitia@gmail.com ⭐⭐), Saluzzo Sheila Belén (mat.14100, sheilabelensaluzzo@gmail.com ⭐⭐), Quintana Evelyn (mat.14101, evelyn.quintana098@gmail.com ⭐⭐), Kranevitter Cecilia (mat.14102, kranevittercecilia@hotmail.com ⭐⭐)
**~750 leads en Contactos.**

## Corrida anterior (par04 — 2026-11-29)
**Fecha:** 2026-11-29 | **Corrida:** 170 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Paraná, Entre Ríos — 4ª wave (par04)**
**Cupo usado:** 5 leads | **Emails:** 5/5 (100%) | **Sin email:** 0/5
**Leads cargados a Contactos:** 5 (5/5 × HTTP 200 ✅, IDs par04-20261129-001 a 005)
**Leads:** Vincent Valentina (mat.6268, Gmail+1998 ⭐⭐⭐), Schreiner Fischer Evelyn Solan (mat.6277, Gmail+apellidos alemanes ⭐⭐⭐), Trocello Monica Silvina (mat.6282, Gmail+2 ⭐⭐), Quindt Merayo Juana (mat.6287, Gmail apellido.nombre ⭐⭐⭐), Herrera Mariela Belen (mat.6289, Gmail triple bloque ⭐⭐)
**Fuente:** CPCEER padrón API (padron.cpceer.org.ar — 3.675 registros). Leads identificados en corrida par03 (2026-11-28).
**Trigger:** Q4 último domingo noviembre 2026 — diciembre a 32 días, cierre ejercicio 2026, vencimientos ARCA diciembre.
**Próximas (par05):** Continuar pool Paraná mat > 6289 con área 3434/3435 y Gmail Activo. ~26 leads disponibles.

## Corrida anterior (par03 — 2026-11-28)
**Fecha:** 2026-11-28 | **Corrida:** 169 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Concordia, Entre Ríos — 6ª wave (con06)**
**Cupo usado:** 5 leads | **Emails:** 5/5 (100%) | **Sin email:** 0/5
**Leads cargados a Contactos:** 5 (5/5 × HTTP 200 ✅, IDs con06-01 a 05)
**Leads:** Ben Santiago (mat.2696, dominio propio ⭐⭐⭐⭐), D'Avis Ramón (mat.2905, dominio propio ⭐⭐⭐⭐), Gil Juan Manuel (mat.3320, dominio propio ⭐⭐⭐⭐*), Bonazzola Eliana (mat.3687, web activa ⭐⭐⭐⭐), Ferreyra Paola (mat.4409, CPN+Coach gestionup.com.ar ⭐⭐⭐⭐)
**Fuente:** CPCEER padrón API — candidatos identificados en corrida con05 (2026-11-20).
**Trigger:** Q4 2026 segunda quincena noviembre — cierre diciembre a 6 semanas.
**Gotcha:** Gil (mat.3320) dominio estudiocontablegil.com.ar no resolvió desde cloud env (ENOTFOUND — posible restricción de red, no necesariamente dominio inexistente). Email de padrón CPCEER authoritative.
**Próximas (con07):** GUTIERREZ Norberto (mat.2349, omar.gutierrez@sgcconcordia.com ⭐⭐⭐), + apellidos G-K del padrón con dominio propio.

## Corrida anterior (con01 — referencia)
**Fecha:** 2026-11-13 | **Corrida:** ~154 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Colón, Entre Ríos — 23ª wave (col23: Eggs mat.5231, Gulermone mat.5248, Rey mat.5253, Fusay mat.5257, Sigot mat.5264)**
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads cargados a Contactos:** 5 (5/5 × HTTP 200 ✅, IDs col23-20261113-001 a 005)
**Emails válidos:** 5/5 (100% — 2 Gmail ⭐⭐ + 1 Gmail ⭐⭐ + 1 Yahoo ⭐⭐⭐ + 1 Hotmail ⭐⭐⭐)
**Emails escritos:** 5/5 (todos con copy personalizado)
**Sin email (not_found):** 0
**Descartados:** 0 (La Pampa no aplica — Colón es Entre Ríos; ningún duplicado)
**Pool Colón restante:** ~52 activos > mat.5264 (~10 corridas adicionales posibles)
**Archivos:** borrador-2026-11-13.jsonl / reportes/2026-11-13.md
**Gotchas nuevos:** [2026-11-13] animor_sig (mat.5264 Sigot Romina): "animor" = "Romina" al revés — identidad más creativa del programa hasta ahora. No revelar el truco en el copy. [2026-11-13] EGGS mat.5231 ≠ EGGS mat.4802 (col19) — mismo apellido, personas distintas ✅. [2026-11-13] FOLLONIER Tania mat.5298 (próxima col24): verificar relación con Hugo Follonier mat.5229 (col22) — espaciar si OUTREACH_ENABLED=true. [2026-11-13] SIGOT mat.5264 y OGARA SIGOT mat.5358 — posibles familiares, espaciar. ~660 leads en Contactos. Próximas col24: mat.5298 Follonier Tania, mat.5308 Bonin Martín, mat.5358 Ogara Sigot Lucila, mat.5359 Jacquet Anahí, mat.5377 Gimenez Luciana.

## Corrida anterior (2026-11-12)
**Fecha:** 2026-11-12 | **Corrida:** 153 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Colón, Entre Ríos — 22ª wave (col22: Hauteville mat.5165, Bourlot Melina mat.5188, Correa Droz mat.5203, Guiot mat.5218, Follonier Hugo mat.5229)**
**Cupo usado:** 5 leads | **Leads cargados a Contactos:** 5 (5/5 × HTTP 200 ✅)
**Archivos:** borrador-2026-11-12.jsonl / reportes/2026-11-12.md

## Corrida anterior (2026-11-11)
**Fecha:** 2026-11-11 | **Corrida:** 152 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Colón, Entre Ríos — 21ª wave (col21: Bourlot Marisa mat.4988, Guzzardo mat.5053, Schesi mat.5139, Francou mat.5202, Bianchini mat.5205)**
**Cupo usado:** 5 leads | **Leads cargados a Contactos:** 5 (5/5 × HTTP 200 ✅)
**Archivos:** borrador-2026-11-11.jsonl / reportes/2026-11-11.md

## Corrida anterior (2026-11-10)
**Fecha:** 2026-11-10 | **Corrida:** 151 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Colón, Entre Ríos — 20ª wave (col20: Gaillard Mariana mat.4824, Gaillard Jésica mat.4849, Lima mat.4886, Planiscig David mat.4911, Manucci mat.4960)**
**Cupo usado:** 5 leads | **Leads cargados a Contactos:** 5 (5/5 × HTTP 200 ✅)
**Archivos:** borrador-2026-11-10.jsonl / reportes/2026-11-10.md

## Corrida anterior (2026-11-09)
**Fecha:** 2026-11-09 | **Corrida:** 150 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Colón, Entre Ríos — 19ª wave (col19: Bouvier mat.4708, Scheffler mat.4759, Beaumont mat.4774, Viollaz mat.4791, Eggs mat.4802)**
**Cupo usado:** 5 leads | **Leads cargados a Contactos:** 5 (5/5 × HTTP 200 ✅)
**Archivos:** borrador-2026-11-09.jsonl / reportes/2026-11-09.md

## Corrida anterior (2026-11-08)
**Fecha:** 2026-11-08 | **Corrida:** 149 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Colón, Entre Ríos — 18ª wave (col18: Guy mat.4498, Heinzen mat.4528, Soto mat.4533, Scorians mat.4661, Fornay mat.4677)**
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads cargados a Contactos:** 5 (5/5 × HTTP 200 ✅, IDs col18-20261108-001 a 005)
**Emails válidos:** 5/5 (100% — 2 Gmail ⭐/⭐⭐ + 2 Hotmail ⭐⭐ + 1 Gmail ⭐⭐)
**Emails escritos:** 5/5 (todos con copy personalizado)
**Sin email (not_found):** 0
**Descartados:** 0 (La Pampa no aplica — Colón es Entre Ríos; ningún duplicado)
**Pool Colón restante:** ~140 activos sin prospectar (~28 corridas adicionales posibles)
**Archivos:** borrador-2026-11-08.jsonl / reportes/2026-11-08.md
**Gotchas nuevos:** [2026-11-08] Guy Pablo (mat.4498): Triple nombre CPCEER (Pablo Raúl Alejandro). Gmail pabloguy = primer apellido solamente, identidad directa. [2026-11-08] Heinzen María Florencia (mat.4528): Apellido alemán (colonias alemanas Entre Ríos). Apócope "flor"=Florencia. Patrón identidad dual apócope+apellido europeo. [2026-11-08] Soto Daniel (mat.4533): Email danielmsoto85 encodes año1985 (~40 años), M=Matias (2do nombre). Identidad trifásica ⭐⭐. [2026-11-08] Scorians Franco (mat.4661): Apellido muy infrecuente (posible origen europeo). Hotmail nombre+apellido ⭐⭐. [2026-11-08] Fornay Ana (mat.4677): Apellido poco común posible origen francés (colonias Entre Ríos). Guión en email (ana-fornay) = cuidado en la identidad ⭐⭐. [2026-11-08] Mat gap 4481-4497: no hay activos Colón en ese rango. ~645 leads en Contactos. Próximas col19: mat.4678+ activos Colón (Bouvier mat.4708, Scheffler mat.4759, Beaumont mat.4774, Viollaz mat.4791, Eggs mat.4802).

## Corrida anterior (2026-11-07)
**Fecha:** 2026-11-07 | **Corrida:** 148 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Colón, Entre Ríos — 17ª wave (col17: Malagrida mat.4285, Cuccarollo mat.4378, Micheloud mat.4382, Bizzotto mat.4428, Apecetche mat.4480)**
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads cargados a Contactos:** 5 (5/5 × HTTP 200 ✅, IDs col17-20261107-001 a 005, CRM IDs 834-838)
**Emails válidos:** 5/5 (100% — 4 Hotmail nombre+apellido ⭐⭐ + 1 Hotmail inicial+apellido ⭐)
**Emails escritos:** 5/5 (todos con copy personalizado)
**Sin email (not_found):** 0
**Descartados:** 0 (La Pampa no aplica — Colón es Entre Ríos)
**Pool Colón restante:** ~81 activos estimados (~16 corridas adicionales posibles)
**Archivos:** borrador-2026-11-07.jsonl / reportes/2026-11-07.md
**Gotchas nuevos:** [2026-11-07] 3 de 5 leads con nombre Silvina/Silvia (Malagrida mat.4285, Micheloud mat.4382, Bizzotto mat.4428) — si OUTREACH_ENABLED=true: separar envíos para evitar colisión de asuntos similares. [2026-11-07] Padrón CPCEER JSON (2MB total) procesado eficientemente via curl + python parse por matricula — método óptimo confirmado. ~640 leads en Contactos. Próximas col18: mats 4481+ Colón activos continuación padrón.

## Corrida anterior (2026-11-06)
**Fecha:** 2026-11-06 | **Corrida:** 147 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Colón, Entre Ríos — 16ª wave (col16: Becker mat.3360, Joannás mat.3452, Tournour mat.3753, Ríos Zavallo mat.3207, Bouvet mat.4284)**
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads cargados a Contactos:** 5 (5/5 × HTTP 200 ✅, IDs col16-20261106-001 a 005)
**Emails válidos:** 5/5 (100% — 2 Hotmail ⭐⭐ + 2 Yahoo ⭐⭐ + 1 Gmail ⭐)
**Emails escritos:** 5/5 (todos con copy personalizado)
**Sin email (not_found):** 0
**Descartados:** 0 (La Pampa no aplica — Colón es Entre Ríos)
**Excluidos proactivos:** mat.1779 González (email compartido Oxley, perm.), mat.3732 Gallicet Flavia (apellido compartido, perm.)
**Pool Colón restante:** ~81 activos con email (~16 corridas adicionales posibles)
**Archivos:** borrador-2026-11-06.jsonl / reportes/2026-11-06.md
**Gotchas nuevos:** [2026-11-06] Joannás Natalia (mat.3452) probable familiar de Cristina Joannás (mat.3310, col13) — apellido infrecuente con tilde. Si OUTREACH_ENABLED=true: NO enviar a ambas simultáneamente, espaciar 2 semanas. [2026-11-06] CPCEER padrón API confirmado: https://padron.cpceer.org.ar/consulta/leerpadron.php devuelve JSON con 3.674 registros (apellido, nombre1, delegacion, matricula, estado, nrotelefono, correoanterior, correnuevo). Usar en corridas futuras para búsquedas directas y eficientes. [2026-11-06] Dos Yahoo en una corrida (Joannás + Ríos Zavallo): plataforma con alta fidelidad de identidad. ~635 leads en Contactos. Próximas col17: mat.4285 Malagrida, mat.4378 Cuccarollo, mat.4382 Micheloud, mat.4428 Bizzotto, mat.4480 Apecetche.

## Corrida anterior (2026-11-05)
**Fecha:** 2026-11-05 | **Corrida:** 146 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Colón, Entre Ríos — 15ª wave (col15: Girard mat.4549, Serra mat.4807, Lemme mat.5104, Lenner mat.3371, Orcellet mat.3948)**
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads cargados a Contactos:** 5 (5/5 × HTTP 200 ✅, IDs col15-20261105-001 a 005)
**Emails válidos:** 5/5 (100% — 3 dominio propio ⭐⭐⭐ + 2 Hotmail nombre+apellido completo ⭐⭐)
**Emails escritos:** 5/5 (todos con copy personalizado)
**Sin email (not_found):** 0
**Descartados:** 0 (La Pampa no aplica — Colón es Entre Ríos)
**Excluidos proactivos:** mat.1779 González (email compartido con Oxley, documentado col02), mat.3732 Flavia Gallicet (apellido compartido, documentado col03), mat.5726 Cabillon (mismo estudio que Lemme)
**Pool Colón restante:** ~86 activos con email (~17 corridas adicionales posibles)
**Archivos:** borrador-2026-11-05.jsonl / reportes/2026-11-05.md
**Gotchas nuevos:** [2026-11-05] estudiotgma.com.ar y martinezserra.com devuelven 503 (igual que corridas previas Colón — dominios activos pero sin sitio web accesible). estudiomillennials.com es dominio aparcado en Hostinger — email válido (provisionado en dominio propio). Lemme mat.5104: migración documentada cra.paulalemme@gmail.com → cra.paula@estudiomillennials.com = señal de modernización activa ⭐⭐⭐. Próximas col16: buscar mats 5100-5800 rango Colón (Argüelles, Benítez, Chirino, etc.). ~630 leads en Contactos.

## Corrida anterior (2026-11-04)
**Fecha:** 2026-11-04 | **Corrida:** 145 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Colón, Entre Ríos — 13ª wave (col13: Poggio mat.3156, Martínez mat.3165, Ledesma mat.3254, Joannas mat.3310, Varaldo mat.3328)**
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads cargados a Contactos:** 5 (5/5 × HTTP 200 ✅, IDs col13-20261104-001 a 005)
**Emails válidos:** 5/5 (100% — 2 Gmail nombre/apellido ⭐ + 1 Gmail apellido ⭐ + 1 Hotmail nombre propio poco frecuente ⭐ + 1 Hotmail nombre+apellido ⭐)
**Emails escritos:** 5/5 (todos con copy personalizado)
**Sin email (not_found):** 0
**Descartados:** 0
**Pool Colón restante:** ~96 activos con email (confirmado CPCEER API 2026-11-04)
**Archivos:** borrador-2026-11-04.jsonl / reportes/2026-11-04.md
**Gotchas nuevos:** [2026-11-04] ⚠️ mat.3328 Varaldo cargada por error — es socia de Otero-Varaldo (mat.3338, contactada en col11). Excluida permanentemente: varaldoandrea@gmail.com NO debe enviarse si OUTREACH_ENABLED=true. Agregar mat.3328 a lista de exclusiones permanentes. Próximas col14: mat.3360 Becker, mat.3371 Lenner, mat.3452 Natalia Joannas (posible familiar de Cristina mat.3310 — verificar antes de enviar), mat.3753 Tournour (migración Hotmail→Gmail ⭐), mat.3948 Orcellet.

## Corrida anterior (2026-11-03)
**Fecha:** 2026-11-03 | **Corrida:** 144 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Concordia, Entre Ríos — 1ª wave (con01: Azambuya mat.5553, Hoffmann, Fuser, Del Cerro-Vargas, Loiacono)**
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads cargados a Contactos:** 5 (5/5 × HTTP 200 ✅, IDs con01-20261103-001 a 005)
**Emails válidos:** 2/5 (40% — 1 Gmail triple apellido ⭐ + 1 Gmail branded completo ⭐)
**Emails escritos:** 2/5 (Azambuya ✅, Hoffmann ✅)
**Sin email (not_found):** 3 (Fuser, Del Cerro-Vargas, Loiacono)
**Descartados:** 0
**Cambio de delegación:** Colón → Concordia (3 corridas en Colón; Concordia = 2ª ciudad de Entre Ríos ~160k hab., base citrícola/industrial, delegación CPCEER activa)
**Limitación:** Padrón CPCEER Concordia no público → email coverage 40% vs ~100% en Colón
**Archivos:** borrador-2026-11-03.jsonl / reportes/2026-11-03.md
**Gotchas nuevos:** [2026-11-03] Cambio de delegación Colón→Concordia. Email coverage 40% (2/5) sin padrón público. Azambuya-Morera: estudio nuevo con horario amplio (7:30-20:30h) = crecimiento activo ⭐. Hoffmann: Gmail branded completo = marca establecida. Loiacono = Tesorero CPCEER Concordia = referente. Fuser/Del Cerro-Vargas: pendientes enriquecimiento email. Próx: Concordia con webs propias o saltar a Gualeguaychú/Paraná.

## Corrida anterior (2026-11-02)
**Fecha:** 2026-11-02 | **Corrida:** 143 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Colón, Entre Ríos — 12ª wave (col12: Perri mat.3286, Aguilar mat.4153, Seoane mat.4219, Martin mat.4314, Bochaton mat.4330)**
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads cargados a Contactos:** 5 (5/5 × HTTP 200 ✅, IDs col12-20261102-001 a 005, CRM IDs 789–793)
**Emails válidos:** 5/5 (100% — 2 Yahoo branded ⭐⭐ + 1 Hotmail branded ⭐⭐ + 1 Gmail local identity ⭐ + 1 Gmail MIGR Hotmail→Gmail + prefijo "cdora" ⭐⭐)
**Emails escritos:** 5/5 (Perri ✅, Aguilar ✅, Seoane ✅, Martin ✅, Bochaton ✅)
**Sin email (not_found):** 0
**Descartados:** González mat.1779 (permanente — email compartido Oxley) + Varaldo mat.3328 (permanente — socia de Otero col11) + Gallicet Flavia mat.3732 (proactivo — apellido compartido con Gallicet Raúl mat.2317 col03)
**Pool Colón restante:** ~97 activos con email sin contactar (~19 corridas adicionales posibles)
**Archivos:** borrador-2026-11-02.jsonl / reportes/2026-11-02.md
**Gotchas nuevos:** [2026-11-02] Bochaton mat.4330 migración Hotmail→Gmail + prefijo "cdora" = Contadora — señal de fortalecimiento identidad profesional activa ⭐⭐. Seoane mat.4219 "sfestudiocontable" = siglas SF desconocidas (posible socio/sociedad, investigar si convierte). Aguilar mat.4153 "aaguilarcolon" = único lead con ciudad en el email = señal de arraigo local fuerte. Trigger col12: segunda semana noviembre = vencimientos ARCA activos + cierre ejercicio 2026 en marcha.

## Corrida anterior (2026-11-01)
**Fecha:** 2026-11-01 | **Corrida:** 142 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Colón, Entre Ríos — 11ª wave (col11: Loker mat.3376, Santini mat.3170, Bravo mat.3284, Otero mat.3338, Guglielmino mat.3881)**
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads cargados a Contactos:** 5 (5/5 × HTTP 200 ✅, IDs col11-20261101-001 a 005)
**Emails válidos:** 5/5 (100% — 3 Gmail MIG Hotmail→Gmail ⭐ + 1 Gmail sociedad dual ⭐⭐ + 1 Gmail branded ⭐)
**Emails escritos:** 5/5 (Loker ✅, Santini ✅, Bravo ✅, Otero ✅, Guglielmino ✅)
**Sin email (not_found):** 0
**Descartados:** 1 (mat=17 Rodriguez Ana Mariela — "Activo Autobloqueado", relación de dependencia, no ICP) + permanente: González mat.1779 (email compartido Oxley) + Varaldo mat.3328 (misma sociedad que Otero mat.3338)
**Pool Colón restante:** ~111 activos con email sin contactar (~22 corridas adicionales posibles)
**Archivos:** borrador-2026-11-01.jsonl / reportes/2026-11-01.md
**Gotchas nuevos:** [2026-11-01] CPCEER API retornó padrón COMPLETO sin truncado A–L (3.659 registros, 2MB) — bug histórico del truncado parece resuelto en versión actual del endpoint. Otero mat.3338 / Varaldo mat.3328 comparten sociedad dual (email estudiocontableoterovaraldo@gmail.com) — Varaldo excluida permanentemente. Laura Loker mat.3376 / Graciela Loker mat.1284 (col01): apellido compartido, posible conexión familiar, emails distintos, ambas contactadas. mat=17 Rodriguez = "Activo Autobloqueado" + obs "relación de dependencia" = perfil a filtrar en futuras corridas. Trigger col11: 1° noviembre = inicio mes más crítico para estudios contables (vencimientos ARCA, balances anuales, cierre ejercicio 2026).

## Corrida anterior (2026-10-31)
**Fecha:** 2026-10-31 | **Corrida:** 141 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Colón, Entre Ríos — 10ª wave (col10: Sotelo mat.2619, Guiffre mat.2662, Zermathen mat.2526, Passadore mat.2822, Sigot mat.3196)**
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads cargados a Contactos:** 5 (5/5 × HTTP 200 ✅, IDs col10-20261031-001 a 005)
**Emails válidos:** 5/5 (100% — 1 Gmail Hnos familiar ⭐ + 1 Gmail personal migrado arnet ⭐ + 1 Hotmail nombre completo + 1 Hotmail nombre+apellido estable ⭐ + 1 Hotmail nombre_apellido)
**Emails escritos:** 5/5 (Sotelo ✅, Guiffre ✅, Zermathen ✅, Passadore ✅, Sigot ✅)
**Sin email (not_found):** 0
**Descartados:** 0 (La Pampa no aplica — Colón es Entre Ríos; González mat.1779 excluido permanentemente col02)
**Pool Colón restante:** ~106 activos con email sin contactar (~21 corridas adicionales posibles)
**Archivos:** borrador-2026-10-31.jsonl / reportes/2026-10-31.md
**Gotchas nuevos:** [2026-10-31] Sotelo mat.2619 sotelohnos@gmail.com = "Sotelo Hnos" = posible firma familiar ⭐ (Gmail lleva el nombre de la firma colectiva). Guiffre mat.2662 silviguiffre@gmail.com = migración activa desde estudiogyd@arnet.com.ar ⭐ (posible ex-sociedad GYD, ahora opera como Guiffre individual). Zermathen mat.2526 = entre los más senior de col10 (~13 años). Passadore mat.2822 carinapassadore@hotmail.com idéntico en campo anterior/nuevo = máxima estabilidad ⭐. CPCEER API retornó 200 OK (2MB, 3.659 registros). Trigger col10: 31 octubre = último día de Q4 mes 1, cierre ejercicio 2026 a 2 meses exactos. Próximos de alto valor col11: buscar mats 3200-3600 en CPCEER Colón (post-Sigot mat.3196) o pivotar a Villaguay ER 1ª wave (69 matriculados, virgen, mencionado desde corrida 123).

## Corrida anterior (2026-10-30)
**Fecha:** 2026-10-30 | **Corrida:** 140 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Colón, Entre Ríos — 9ª wave (col09: Bourlot mat.1531, Piñon mat.2292, Mathey Doret mat.2394, Mista mat.2523, Varona mat.3010)**
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads cargados a Contactos:** 5 (5/5 × HTTP 200 ✅, IDs col09-20261030-001 a 005)
**Emails válidos:** 5/5 (100% — 1 Gmail personal estable ⭐ + 1 Gmail personal apodo + 1 Hotmail personal año + 1 Yahoo apellido+nombre ⭐ + 1 Gmail branded migrado ⭐⭐)
**Emails escritos:** 5/5 (Bourlot ✅, Piñon ✅, Mathey Doret ✅, Mista ✅, Varona ✅)
**Sin email (not_found):** 0
**Descartados:** 0 (La Pampa no aplica — Colón es Entre Ríos; González mat.1779 excluido permanentemente col02)
**Pool Colón restante:** ~111 activos con email sin contactar (~22 corridas adicionales posibles)
**Archivos:** borrador-2026-10-30.jsonl / reportes/2026-10-30.md
**Gotchas nuevos:** [2026-10-30] Piñon mat.2292 y Mathey Doret mat.2394 eran los dos leads pre-recomendados en col02 que no aparecían porque el padrón estaba truncado A-L (gotcha col03). Hoy confirmados en padrón completo (2MB) — dato resuelto. Varona mat.3010 'estudiovarona@gmail.com' ⭐⭐ = Gmail branded con migración desde Hotmail = adoptador digital activo. CPCEER API retornó 200 OK con 2MB / 3.659 registros. Próximos de alto valor col10: Sotelo mat.2619 (sotelohnos@gmail.com — posible firma familiar ⭐), Guiffre mat.2662 (migración arnet→Gmail ⭐), Zermathen mat.2526 (Hotmail nombre completo), Passadore mat.2822 (Hotmail estable), Sigot mat.3196 (Hotmail).

## Corrida anterior (2026-10-29)
**Fecha:** 2026-10-29 | **Corrida:** 139 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Colón, Entre Ríos — 8ª wave (col08: Besson mat.2652, Vuagniaux mat.2566, Fornay mat.2783, Lara mat.3009, Scherpf mat.3034)**
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads cargados a Contactos:** 5 (5/5 × HTTP 200 ✅, IDs col08-20261029-001 a 005)
**Emails válidos:** 5/5 (100% — 1 dominio propio ⭐⭐⭐ + 1 dominio corporativo ⭐⭐ + 1 Outlook branded migrado ⭐ + 1 Gmail branded migrado ⭐⭐ + 1 Gmail territorial ⭐⭐)
**Emails escritos:** 5/5 (Besson ✅, Vuagniaux ✅, Fornay ✅, Lara ✅, Scherpf ✅)
**Sin email (not_found):** 0
**Descartados:** 0 (La Pampa no aplica — Colón es Entre Ríos; González mat.1779 excluido permanentemente por email compartido col02)
**Pool Colón restante:** ~121 activos con email sin contactar (~24 corridas adicionales posibles)
**Archivos:** borrador-2026-10-29.jsonl / reportes/2026-10-29.md

## Corrida anterior (2026-10-28)
**Fecha:** 2026-10-28 | **Corrida:** 138 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Colón, Entre Ríos — 7ª wave (col07: Eggs Silvana mat.4802, Eggs Gisela mat.5231, Eggs Jennifer mat.5717, Favre mat.5502, Germanier mat.2551)**
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads cargados a Contactos:** 5 (5/5 × HTTP 200 ✅, IDs col07-20261028-001 a 005)
**Emails válidos:** 5/5 (100% — 1 Hotmail apodo + 2 Gmail personal + 1 Gmail personal + 1 Gmail branded ⭐)
**Emails escritos:** 5/5 (Eggs Silvana ✅, Eggs Gisela ✅, Eggs Jennifer ✅, Favre ✅, Germanier ✅)
**Sin email (not_found):** 0
**Descartados:** 0 (ninguno en La Pampa; González mat.1779 ignorado por exclusión permanente email compartido col02)
**CRM:** 5/5 × HTTP 200 confirmado.
**Disparador:** Q4 2026 miércoles 28 octubre — vencimientos ARCA octubre, conciliaciones Q3, cierres de clientes activos.
**Archivos:**
- `funnel/leads/new/borrador-2026-10-28.jsonl` — 5 leads
- `funnel/reportes/2026-10-28.md` — reporte completo
**Total acumulado estimado en Contactos:** ~640 leads (138 corridas)
**Matrículas acumuladas Colón col01–col07:** 802, 886, 1055, 1284, 1504, 1506, 1583, 1670, 1963, 2042, 2085, 2168, 2317, 2488, 2528, 2543, 2551, 2653, 2785, 2991, 3044, 3112, 3206, 3418, 3587, 3795, 4316, 4751, 4802, 5231, 5432, 5502, 5702, 5717, 6106
**Gotchas nuevos:** [2026-10-28] Familia Eggs completada (Silvana mat.4802, Gisela mat.5231, Jennifer mat.5717) — todas contactadas en col07 como fue planeado. Si alguna responde, analizar potencial de firma familiar o red. Favre mat.5502 tel 1138041216 (prefijo 011) = posible operación bilocal Colón/BA. Germanier mat.2551 'contadorgermanier@gmail.com' ⭐ = el Gmail branded con perfil profesional más sólido de col07 (profesión+apellido = señal de identidad consolidada). Pool Colón: ~127 activos con email aún sin prospectar (~25 corridas adicionales). Próximos de alto valor: Besson mat.2652 (neris@estudiobesson.com.ar ⭐⭐ dominio propio), Fornay mat.2783 (estudiocontablecrf@outlook.com ⭐ Outlook branded), Vuagniaux mat.2566 (contable@noelma.com.ar ⭐ dominio propio).
**Próximas corridas recomendadas:** (A) Colón 8ª wave (col08) — Bourlot mat.1531, Besson mat.2652 ⭐⭐, Fornay mat.2783 ⭐, Vuagniaux mat.2566 ⭐, otros del pool CPCEER; (B) Villaguay ER 1ª wave (CPCEER — 69 mat., mercado VIRGEN); (C) Continuar Colón con los de dominio propio prioritarios.

## Corrida anterior (2026-10-27)
**Fecha:** 2026-10-27 | **Corrida:** 137 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Colón, Entre Ríos — 6ª wave (col06: Erramuspe mat.5432, Del Real Paulete mat.5702, Durand mat.3044, Diz mat.3418, Esteva mat.3795)**
**Cupo usado:** 5 leads / **CRM:** 5/5 × HTTP 200 ✅ / **Email rate:** 5/5 (100%)
**Archivos:** `borrador-2026-10-27.jsonl` / `reportes/2026-10-27.md`
**Total acumulado:** ~635 leads (137 corridas)

## Corrida anterior (2026-10-26)
**Fecha:** 2026-10-26 | **Corrida:** 136 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Colón, Entre Ríos — 5ª wave (col05: Challiol mat.3587, Delaloye J. mat.2543, Delaloye O. mat.2653, Cot mat.4316, Croizzad Zabalua mat.6106)**
**Cupo usado:** 5 leads / **CRM:** 5/5 × HTTP 200 ✅ / **Email rate:** 5/5 (100%)
**Archivos:** `borrador-2026-10-26.jsonl` / `reportes/2026-10-26.md`
**Total acumulado:** ~630 leads (136 corridas)

## Corrida anterior (2026-10-25)
**Fecha:** 2026-10-25 | **Corrida:** 135 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Colón, Entre Ríos — 4ª wave sistemática (col04: Aguilera mat.2488, Carosio mat.2991, Ballay mat.3112, Catelotti mat.3206, Blanc mat.4751)**
**Cupo usado:** 5 leads / **CRM:** 5/5 × HTTP 200 ✅ / **Email rate:** 5/5 (100%)
**Archivos:** `borrador-2026-10-25.jsonl` / `reportes/2026-10-25.md`
**Total acumulado:** ~625 leads (135 corridas)

## Corrida anterior (2026-10-21)
**Fecha:** 2026-10-21 | **Corrida:** 131 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Concordia, Entre Ríos — 6ª wave (conc06: Bravo mat.628, Gimenez Morante mat.792, Terenzano mat.876, Schonfeld mat.993, Moretti mat.1006)**
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads cargados a Contactos:** 5 (5/5 × HTTP 200 ✅, IDs conc06-20261021-001 a 005)
**Emails válidos:** 5/5 (100% — 1 Outlook branded + 1 Gmail branded estudio + 1 ISP concordia.com.ar institucional + 1 Gmail personal + 1 ISP personal)
**Emails escritos:** 5/5 (Bravo ✅, Gimenez Morante ✅, Terenzano ✅, Schonfeld ✅, Moretti ✅)
**Sin email (not_found):** 0
**Descartados:** 0
**CRM:** 5/5 × HTTP 200 confirmado. CRM externo stats: 105 oportunidades etapa "lead", 0 conversiones.
**Disparador:** Q4 2026 día 21 — segunda quincena octubre activa, pico vencimientos ARCA + cierres de período.
**Archivos:**
- `funnel/leads/new/borrador-2026-10-21.jsonl` — 5 leads
- `funnel/reportes/2026-10-21.md` — reporte completo
**Total acumulado estimado en Contactos:** ~605 leads (131 corridas)
**Hitos:** Moretti mat.1006 ⭐⭐ — ex-copartícipe Estudio MMYM (email anterior = estudiommym@concordia.com.ar = actual email de Mitidieri mat.911 ya contactada) → ahora opera independiente = decision-maker único. Gimenez Morante mat.792 ⭐ — migró arnetbiz→Gmail branded, posible sociedad dual con 'Morante'. Terenzano León mat.876 ⭐⭐ — email institucional e.terenzanoleon@concordia.com.ar = estudio con razón social propia.
**Gotchas nuevos:** [2026-10-21] Moretti mat.1006 email anterior = estudiommym@concordia.com.ar (mismo que Mitidieri mat.911 contactada ayer en conc05) → confirma que eran co-titulares; ahora Moretti tiene email propio = se separó. Fuente CPCEER API activa: 360 Concordia activos con email disponibles (70+ corridas adicionales posibles).
**Próximas corridas recomendadas:** (A) Concordia 7ª wave: Narbais José Raúl mat.596 (josenarbais4@gmail.com ⭐), Aguero mat.433 (maria999@concordia.com.ar — email podría ser secretaria/cónyuge, verificar), Schmukler mat.636 (jjss1944@gmail.com), Silva mat.708, Irurueta mat.711; (B) Colón Entre Ríos 1ª wave (CPCEER — 169 matriculados, mercado VIRGEN); (C) Gualeguaychú 22ª wave (Esponda mat.2455, Farabello Aníbal mat.4477, Farabello Ignacio mat.5150); (D) Córdoba Capital 10ª wave (Weissbein ⭐⭐⭐)

## Corrida anterior (2026-10-20)
**Fecha:** 2026-10-20 | **Corrida:** 130 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Concordia, Entre Ríos — 5ª wave (conc05: Gimenez mat.15, Rugolotto mat.595, Mitidieri mat.911, Speroni mat.1021, Russo mat.1318)**
**Cupo usado:** 5 leads
**Leads cargados a Contactos:** 5 (5/5 × HTTP 200 ✅)
**Emails válidos:** 5/5 (100%)
**Archivos:**
- `funnel/leads/new/borrador-2026-10-20.jsonl` — 5 leads
- `funnel/reportes/2026-10-20.md` — reporte completo
(Ver Decisiones tomadas [2026-10-20] arriba para detalle completo)

## Corrida anterior (2026-10-19)
**Fecha:** 2026-10-19 | **Corrida:** 129 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Concordia, Entre Ríos — 4ª wave (concordia04: Lis Riss mat.622, Ferrari mat.1044, Ferreyra mat.4409, Gerard mat.2910, Affranchino mat.1576)**
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads cargados a Contactos:** 5 (5/5 × HTTP 200 ✅, IDs conc04-20261019-001 a 005)
**Emails válidos:** 5/5 (100% — 2 dominio propio + 2 ISP local + 1 Gmail brandado)
**Emails escritos:** 5/5 (Lis Riss ✅, Ferrari ✅, Ferreyra ✅, Gerard ✅, Affranchino ✅)
**Sin email (not_found):** 0
**Descartados:** 5 (Zabaleta mat.1532 — ya hecho corrida 98; Renieri/San Miguel mat.1752 — ya hecho corrida 98; Cocco mat.1826 — ya hecho corrida 98; Velasco Benedetto — firma ya hecha corrida 95; Gutierrez mat.2349 sgcconcordia.com ENOTFOUND = riesgo bounce)
**CRM:** 5/5 × HTTP 200 confirmado
**Disparador:** Q4 2026 día 19 — sprint cierre anual. Segunda quincena octubre = pico ARCA IVA/Ganancias + cierres trimestrales.
**Archivos:**
- `funnel/leads/new/borrador-2026-10-19.jsonl` — 5 leads
- `funnel/reportes/2026-10-19.md` — reporte completo
**Total acumulado estimado en Contactos:** ~600 leads (129 corridas)
**Hitos:** Lis Riss mat.622 ⭐⭐ — mat.622 = máxima antigüedad visible en Concordia (~50+ años), dominio propio activo. Ferreyra Paola mat.4409 ⭐⭐ — CPN "reinventada en digital", fundó GestiónUp.com.ar (coaching digital), ángulo automatización diferenciador. Affranchino mat.1576 — firma familiar potencial (2 CPNs: Miguel mat.1576 + María A. mat.1852).
**Gotchas nuevos:** [2026-10-19] Recomendaciones corrida 128 (Zabaleta, Renieri, Cocco) estaban en sistema desde corrida 98 — estado.md no las cruzó con borradores de sept. LECCIÓN: verificar duplicados contra todo el historial, no solo los últimos 5 borradores. Gutierrez Norberto mat.2349 (sgcconcordia.com) ENOTFOUND = NO prospectar hasta verificar. GestiónUp fit ICP menor (coach digital, no estudio contable tradicional): si convierte, adaptar pitch; si no responde en 2 semanas, descartar.
**Próximas corridas recomendadas:** (A) Concordia 5ª wave ya ejecutada (corrida 130); (B) Colón Entre Ríos 1ª wave (CPCEER — 169 matriculados, mercado VIRGEN); (C) Gualeguaychú 22ª wave; (D) Córdoba Capital 10ª wave (Weissbein ⭐⭐⭐)

## Corrida anterior (2026-10-18)
**Fecha:** 2026-10-18 | **Corrida:** 128 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Concordia, Entre Ríos — 3ª wave (concordia03: Marsó mat.1068, Marturet mat.1466, Narbais mat.2737, Sagasti mat.996, Ben mat.2696)**
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads cargados a Contactos:** 5 (5/5 × HTTP 200 ✅, IDs conc03-20261018-001 a 005)
**Emails válidos:** 5/5 (100% — 5 dominio propio)
**Emails escritos:** 5/5 (Marsó ✅, Marturet ✅, Narbais ✅, Sagasti ✅, Ben ✅)
**Sin email (not_found):** 0
**Descartados:** 2 (Di Domenico mat.1353 — ya contactada corrida 98; Cardozo mat.1489 — dominio ENOTFOUND, alto riesgo bounce)
**CRM:** 5/5 × HTTP 200 confirmado
**Disparador:** Q4 2026 día 18 — sprint de cierre anual (octubre-diciembre). Vencimientos ARCA segunda quincena + cierres trimestrales.
**Archivos:**
- `funnel/leads/new/borrador-2026-10-18.jsonl` — 5 leads
- `funnel/reportes/2026-10-18.md` — reporte completo
**Total acumulado estimado en Contactos:** ~595 leads (128 corridas)
**Hitos:** Marso & Asociados (Edgardo Marsó mat.1068) ⭐⭐⭐ — 5 áreas de servicio + revisión de sistemas y procesos declarada en web + publicaciones técnicas CPCEER 2026. Consultora Marturet (mat.1466) ⭐⭐⭐ — desde 1982, especialista PyMEs/procesos administrativos/reorganización. Estudio Narbais (mat.2737) — firma multigeneracional potencial: José Raúl mat.596 + Rodrigo mat.2737 + Smitarello mat.2811 mismo dominio.
**Gotchas nuevos:** [2026-10-18] CPCEER Concordia: 398 activos, 380 con email disponibles (no contactados) = 75+ corridas adicionales posibles solo con esta delegación. Cardozo mat.1489 (carlos@estudiocardozo.com.ar): dominio estudiocardozo.com.ar ENOTFOUND → NO prospectar hasta verificar email alternativo. Marturet mat.1466 + Preuss mat.1545 comparten informacion@consultoramarturet.com.ar → si responden, indagar quién es el decision maker. Narbais mat.596 (josenarbais4@gmail.com) = probable titular histórico / padre fundador del Estudio Narbais — contactar en corrida futura con ángulo "firma fundada por usted, hoy manejada por Rodrigo".
**Próximas corridas recomendadas:** Ver corrida 129 (ejecutada 2026-10-19).

## Corrida anterior (2026-10-17)
**Fecha:** 2026-10-17 | **Corrida:** 127 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Concordia, Entre Ríos — 2ª wave (concordia02: Argoitia mat.2199, D'Avis mat.2905, Gil mat.3320, Janin mat.2591, Gerard mat.2506)**
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads cargados a Contactos:** 5 (5/5 × HTTP 200 ✅, IDs conc02-20261017-001 a 005)
**Emails válidos:** 5/5 (100% — 4 dominio propio + 1 ISP local concordia.com.ar)
**Emails escritos:** 5/5 (Argoitia ✅, D'Avis ✅, Gil ✅, Janin ✅, Gerard ✅)
**Sin email (not_found):** 0
**Descartados:** 2 (Raggio mat.4251 + González mat.5473 — mismas firmas contactadas ayer corrida 126)
**CRM:** 5/5 × HTTP 200 confirmado
**Disparador:** Q4 2026 día 17 — inicio sprint cierre anual (octubre-diciembre). Pico vencimientos ARCA + balances.
**Archivos:**
- `funnel/leads/new/borrador-2026-10-17.jsonl` — 5 leads
- `funnel/reportes/2026-10-17.md` — reporte completo
**Total acumulado estimado en Contactos:** ~590 leads (127 corridas)
**Hitos:** Estudio Janin (Mónica Janin mat.2591) — Di Domenico (corrida 98) se formó aquí = estudio referente que incuba profesionales. Argoitia — dominio propio argoitia.com ⭐⭐ adoptador digital. Gil — 2 profesionales bajo mismo dominio.
**Gotchas nuevos:** [2026-10-17] González Agustina mat.5473 tiene email personal maagustinagonzalez@gmail.com en CPCEER (no agustinagonzalez@mgcrasesoramiento.com.ar). La mgcrasesoramiento.com.ar es de Marano (titular). González es socia/empleada junior. Estudio Contable Gil tiene al menos 2 matriculados: Gil mat.3320 + Coradini mat.5727 bajo mismo dominio estudiocontablegil.com.ar.
**Próximas corridas recomendadas:** (A) Concordia 3ª wave (concordia03): rango M-N — Mendoza Carlos mat.1341 (estudiomendoza@arnet.com.ar, verificar), Penco Andrea mat.2909 (andsil259@hotmail.com, verificar vía CPCEER), Navarro, Nardecchia; (B) Chajarí 4ª wave (chaj04): continuar CPCEER rango G→L; (C) Colón Entre Ríos 1ª wave (CPCEER — mercado virgen); (D) Córdoba Capital 10ª wave (Weissbein ⭐⭐⭐)

## Corrida anterior (2026-10-16)
**Fecha:** 2026-10-16 | **Corrida:** 126 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Concordia, Entre Ríos — 1ª wave (concordia01) — MERCADO VIRGEN**
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads cargados a Contactos:** 5 (5/5 × HTTP 200 ✅, IDs concordia01-20261016-001 a 005)
**Emails válidos:** 5/5 (100% — 2 dominio propio personal + 1 dominio propio genérico + 2 Gmail personal)
**Emails escritos:** 5/5 (Echezarreta Fernando ✅, Mosna Luis ✅, Barreneche Manuel ✅, Guitar Carlos ✅, Marano Graciela ✅)
**Sin email (not_found):** 0
**Descartados:** 0 (Concordia = Entre Ríos, exclusión La Pampa no aplica)
**CRM:** 5/5 × HTTP 200 confirmado
**Disparador:** Q4 2026 día 16 (16/10/2026) — pico vencimientos segunda quincena octubre (IVA, Ganancias) + cierres trimestrales.
**Archivos:**
- `funnel/leads/new/borrador-2026-10-16.jsonl` — 5 leads
- `funnel/reportes/2026-10-16.md` — reporte completo
**Total acumulado estimado en Contactos:** ~585 leads (126 corridas)
**Hitos:** ER & Asociados (Echezarreta mat.2411) ⭐⭐ — firma multi-socio 4 servicios, sitio activo, 3 CPNs en el dominio. Guitar Carlos mat.687 ⭐ — máximo seniority en Concordia (~38+ años). MGC Rasesoramiento (Marano) ⭐⭐ — firma multi-socia dominio propio.
**Gotchas nuevos:** [2026-10-16] CPCEER peritos 2025 PDF (Concordia) = fuente de altísima calidad: 74 CPNs con email oficial verificado, disponible públicamente. Email rate 100% en primera ola (5/5). >10 corridas adicionales posibles con este padrón. ER & Asociados (3 CPNs: Echezarreta mat.2411 + Raggio mat.4251 + Guiano mat.4898) = posible Larrañaga de Concordia si convierte. González Agustina mat.5473 (agustinagonzalez@mgcrasesoramiento.com.ar) = contacto alternativo a Marano para MGC Rasesoramiento.
**Próximas corridas recomendadas:** (A) Concordia 2ª wave (concordia02): continuar CPCEER peritos 2025 — Raggio Juan Ignacio mat.4251 (juan@eryasociados.com), González Agustina mat.5473 (agustinagonzalez@mgcrasesoramiento.com.ar), Mendoza Carlos mat.1341 (estudiomendoza@arnet.com.ar), Penco Andrea mat.2909 (andsil259@hotmail.com), otros de la lista; (B) Chajarí 4ª wave (chaj04): continuar padrón CPCEER rango G→L; (C) Colón Entre Ríos 1ª wave (CPCEER — 169 matriculados, mercado virgen)

## Corrida anterior (2026-10-15)
**Fecha:** 2026-10-15 | **Corrida:** 125 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Chajarí, Entre Ríos — 3ª wave (chaj03: Confalonieri mat.2044, Doffi mat.2166, Ferrando Diaz mat.2901, Ballesteros mat.1621, Benitti mat.1947)**
**Ver:** `funnel/leads/new/borrador-2026-10-15.jsonl` y reportes/2026-10-15.md

## Corrida anterior (2026-10-14)
**Fecha:** 2026-10-14 | **Corrida:** 124 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Chajarí, Entre Ríos — 2ª wave (chaj02: Fernandez mat.402, Chaparro mat.815, Coullery mat.991, Groisman mat.1496, Gomez mat.1886)**
**Ver:** `funnel/leads/new/borrador-2026-10-14.jsonl` y estado.md corrida 124

## Corrida anterior (2026-10-13)
**Fecha:** 2026-10-13 | **Corrida:** 123 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Chajarí, Entre Ríos — 1ª wave (chaj01)**
**Ver:** `funnel/leads/new/borrador-2026-10-13.jsonl` y estado.md línea "Corrida 123"

## Corrida anterior (2026-10-12)
**Fecha:** 2026-10-12 | **Corrida:** 122 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Gualeguaychú 21ª wave (PDF peritos CPCEER 2026, guay21: 4 Diazes + Echeverria)**
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads cargados a Contactos:** 5 (5/5 × HTTP 200 ✅, IDs guay21-20261012-001 a 005)
**Emails válidos:** 5/5 (100% — 4 Gmail + 1 Hotmail-estudio)
**Emails escritos:** 5/5 (Diaz Alejandro ✅, Diaz Ricardo ✅, Diaz Roque ✅, Diaz Saverio ✅, Echeverria Claudia ✅)
**Sin email (not_found):** 0
**Descartados:** 0
**CRM:** 5/5 × HTTP 200 confirmado
**Disparador:** Q4 día 12 (12/10/2026) — peritos judiciales 2026 (doble carga juzgado + cierres trimestrales octubre). Trigger Q4 vigente todo octubre.
**Archivos:**
- `funnel/leads/new/borrador-2026-10-12.jsonl` — 5 leads
- `funnel/reportes/2026-10-12.md` — reporte completo
**Total acumulado estimado en Contactos:** ~565 leads (122 corridas)
**Hitos:** Diaz Ricardo Daniel mat.2149 ⭐ — ~66-71 años, email del estudio 'radpestudio', estructura formalizada. Diaz Saverio mat.6019 ⭐ — ~24-26 años, el CPN más joven del wave, alto potencial tech. Echeverria Claudia mat.2979 — primera "E" del programa en Gualeguaychú, 27+ años trayectoria. URL PDF CPCEER Gualeguaychú 2026 confirmada: `https://www.cpceer.org.ar/sites/default/files/documentos/peritos/justicia%20provincial/mui-gualeguaychu-2026-peritos.pdf`.
**Gotchas nuevos:** [2026-10-12] URL PDF CPCEER Gualeguaychú 2026 confirmada (distinta de Gualeguay PDF). Los PDFs son por jurisdicción: gualeguay ≠ gualeguaychu. Algunos CPNs con doble inscripción aparecen en ambos PDFs (ej. Gaitan mat.1248). Diaz Saverio mat.6019 = más joven del programa en guay waves (~24 años). Próximos en PDF Gualeguaychú: Esponda María Silvina (mat.2455, espondams@hotmail.com), Farabello Anibal (mat.4477, anibal.estudiofn@gmail.com), Farabello Ignacio (mat.5150, ignacio.estudiofn@gmail.com) — mismo domicilio Urquiza 901 = posible estudio familiar Farabello.
**Próximas corridas recomendadas:** (A) Gualeguaychú 22ª wave (guay22): continuar post-Echeverria en PDF — Esponda María Silvina (mat.2455, espondams@hotmail.com, Doello Jurado 638), Farabello Anibal (mat.4477, anibal.estudiofn@gmail.com, Urquiza 901), Farabello Ignacio (mat.5150, ignacio.estudiofn@gmail.com, Urquiza 901 — mismo edificio, posible estudio familiar), Fernandez Pedro Esteban (mat.4769, pedrofernandezestudio@gmail.com, Rivadavia 883); (B) Gualeguay ciudad 1ª wave (PDF propio, 38 leads: Avansatti, Barzola, Bauman…); (C) Victoria ER 1ª wave (ciudad virgen)

## Corrida anterior (2026-10-10)
**Fecha:** 2026-10-10 | **Corrida:** 120 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Gualeguaychú 19ª wave (PDF peritos CPCEER 2026, iniciales Ca/Ce/Ch/Co post-Casas)**
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads cargados a Contactos:** 5 (5/5 × HTTP 200 ✅, IDs guay19-20261010-001 a 005)
**Emails válidos:** 5/5 (100% — 3 Gmail/Hotmail variantes + 1 Hotmail + 1 Gmail de marca)
**Emails escritos:** 5/5 (Castelli ✅, Chichizola Calderale ✅, Chichizola Carlos ✅, Collazo ✅, Corona ✅)
**Sin email (not_found):** 0
**Descartados:** 4 (Colombo Marisa — ya prospectada corrida 95; Chichizola Facundo — ya prospectado corrida 115; Clivio Nelsón — LARROQUE, fuera de Gualeguaychú; Cortesi Gisela — PUEBLO GENERAL BELGRANO, fuera de ciudad)
**CRM:** 5/5 × HTTP 200 confirmado
**Disparador:** Q4 día 10 (10/10/2026) — peritos judiciales 2026 (doble carga juzgado + cierres trimestrales octubre). Trigger Q4 vigente todo octubre.
**Archivos:**
- `funnel/leads/new/borrador-2026-10-10.jsonl` — 5 leads
- `funnel/reportes/2026-10-10.md` — reporte completo
**Total acumulado estimado en Contactos:** ~555 leads (120 corridas)
**Hitos:** Corona Gisela mat.4035 ⭐ — email de marca 'estudio.contable.corona@gmail.com' = adoptador digital, ~18-20 años trayectoria, LEAD DESTACADO. Chichizola Carlos Eduardo mat.2407 ⭐ — 35+ años trayectoria, senior notable en galería Magnasco. Castelli Sofia + Chichizola Calderale comparten Alberdi 18 Piso 1 — posible edificio de jóvenes CPNs.
**Gotchas nuevos:** [2026-10-10] 4 Chichizolas en el PDF MUI-Gualeguaychú-2026: Facundo (mat.4575, prospectado corrida 115), Carlos Eduardo (mat.2407, hoy), María Laura Calderale (mat.6150, hoy), Rosana Noemí (mat.4901, rosanachichi@hotmail.com — pendiente guay20). Castelli (mat.6118) y Chichizola Calderale (mat.6150) comparten Alberdi 18 Piso 1 — mismo edificio pero firmas distintas. Colombo Marisa (cdracolombo@gmail.com, mat.3622) confirmada como la misma "Colombo-Azarola" de corrida 95 — descartada correctamente.
**Próximas corridas recomendadas:** (A) Gualeguaychú 20ª wave (guay20): Chichizola Rosana Noemí (mat.4901, rosanachichi@hotmail.com, Gervasio Mendez 1676), Dahuc Marcelo Javier (mat.1573, marcelodahuc@gmail.com, Rioja 454), continuar con D en el PDF MUI-2026; (B) Colón ER 2ª wave (emails pendientes: Lenner-Sigot, Otero-Varaldo, Mista, Poggio, Loker); (C) Victoria ER 1ª wave (ciudad virgen)

## Corrida anterior (2026-10-09)
**Fecha:** 2026-10-09 | **Corrida:** 119 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Gualeguaychú 18ª wave (PDF peritos CPCEER 2026)**
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads cargados a Contactos:** 5 (5/5 × HTTP 200 ✅, IDs guay18-20261009-001 a 005)
**Emails válidos:** 5/5 (100% — 2 Gmail + 2 Hotmail + 1 Fibertel ISP)
**Emails escritos:** 5/5 (Burgos ✅, Campi ✅, Carazzo ✅, Casas Gabriela ✅, Casas Yamila ✅)
**Sin email (not_found):** 0
**Descartados:** 0 (ninguno en La Pampa; ningún duplicado)
**CRM:** 5/5 × HTTP 200 confirmado
**Disparador:** Q4 en curso (día 9 del 09/10/2026) — peritos judiciales 2026 (doble carga). Trigger Q4 vigente todo octubre.
**Archivos:**
- `funnel/leads/new/borrador-2026-10-09.jsonl` — 5 leads
- `funnel/reportes/2026-10-09.md` — reporte completo
**Total acumulado estimado en Contactos:** ~595 leads (119 corridas)
**Hitos:** Burgos Nicolás Hernán mat.3307 ⭐⭐ — ~19-22 años trayectoria (mayor seniority del lote), email Fibertel ISP = arraigo territorial fuerte. Campi Florencia mat.5160 ⭐ — "88" en email = born ~1988, perfil millennial tech-receptivo. Casas Yamila mat.4277 ⭐ — Hotmail nombre+apellido = profesional establecida, ~14-17 años trayectoria.
**Gotchas nuevos:** [2026-10-09] Dos leads con apellido Casas (Gabriela mat.5309 y Yamila mat.4277) en la misma wave — posible relación familiar (misma ciudad, mismo apellido). Emails distintos (gabbycasas@hotmail.com vs yamilacasas@hotmail.com.ar) confirman que son personas diferentes. Continuar con inicial Ca/Ce/Ch en próxima wave.
**Próximas corridas recomendadas:** (A) Gualeguaychú 19ª wave (guay19): continuar PDF peritos MUI-Gualeguaychú-2026 — nombres con inicial Ca/Ce/Ch post-Casas: Castro, Celemin, Cereseto, Chaves, Chichizola (si hay otro distinto al ya prospectado), Colautti — buscar emails CPCEER API/web; (B) Colón ER 2ª wave (emails pendientes: Lenner-Sigot, Otero-Varaldo, Mista, Poggio, Loker — delegacion_colon@cpceer.org.ar); (C) Victoria ER 1ª wave (ciudad virgen)

## Corrida anterior (2026-10-08)
**Fecha:** 2026-10-08 | **Corrida:** 118 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Gualeguaychú 17ª wave (PDF peritos CPCEER 2026)**
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads cargados a Contactos:** 5 (5/5 × HTTP 200 ✅, IDs guay17-20261008-001 a 005)
**Emails válidos:** 5/5 (100% — 2 Gmail + 3 Hotmail)
**Emails escritos:** 5/5 (Borrajo ✅, Bracco ✅, Briozzo ✅, Britos ✅, Bultynch Levrand ✅)
**Sin email (not_found):** 0
**Descartados:** 0 (ninguno en La Pampa; ningún duplicado)
**CRM:** 5/5 × HTTP 200 confirmado
**Disparador:** Q4 en curso (día 8 del 08/10/2026) — peritos judiciales 2026 (doble carga). Trigger Q4 vigente todo octubre.
**Archivos:**
- `funnel/leads/new/borrador-2026-10-08.jsonl` — 5 leads
- `funnel/reportes/2026-10-08.md` — reporte completo
**Total acumulado estimado en Contactos:** ~590 leads (118 corridas)
**Hitos:** Britos Erica Romina mat.3722 ⭐⭐⭐ — ~22-24 años trayectoria (mayor seniority del lote), Andrade 1629, email ericabritos@hotmail.com. Borrajo Ignacio mat.4212 ⭐⭐ — ~18-21 años trayectoria, Ituzaingo 512, email nachoborrajo@hotmail.com. Bultynch Levrand Facundo mat.5719 ⭐ — email "contablesfb" = marca propia "Contables FB" establecida, Rawson 42.
**Gotchas nuevos:** [2026-10-08] Estado.md corrida 117 mencionaba "Bire mat.3959, Bozzano mat.5439" como próximos — esos matrículas NO están en el PDF CPCEER MUI-Gualeguaychú-2026 (pueden ser de otra delegación o fuente API ya no accesible). Confirmado con pdftotext -layout: los verdaderos próximos en B son Borrajo, Bracco, Briozzo, Britos, Bultynch Levrand. Bracco mat.4681 comparte dirección Bolívar 1676 con Aguilar mat.4658 (corrida 115) — posible edificio de oficinas compartido.
**Próximas corridas recomendadas:** (A) Gualeguaychú 18ª wave (guay18): Burgos Nicolás Hernán mat.3307 (burgosnicolas@fibertel.com.ar), Campi Florencia mat.5160 (florenciacampi88@gmail.com), Carazzo María Angela mat.4854 (mariancarazzo@gmail.com), Casas Gabriela mat.5309 (gabbycasas@hotmail.com), Casas Yamila mat.4277 (yamilacasas@hotmail.com.ar); (B) Colón ER 2ª wave (emails pendientes); (C) Victoria ER 1ª wave (ciudad virgen)

## Corrida anterior (2026-10-07)
**Fecha:** 2026-10-07 | **Corrida:** 117 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Gualeguaychú 16ª wave (PDF peritos CPCEER 2026 + CPCEER API)**
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads cargados a Contactos:** 5 (5/5 × HTTP 200 ✅, IDs guay16-20261007-001 a 005)
**Emails válidos:** 5/5 (100% — 2 Gmail + 2 Hotmail + 1 Gmail formato nombre.estudio)
**Emails escritos:** 5/5 (Benetti ✅, Bergara ✅, Bernigaud ✅, Bettini ✅, Farabello Nazer Ignacio ✅)
**Sin email (not_found):** 0
**Descartados:** 1 (Bentancur Jésica Daiana mat.4933 — ya prospectada corrida 114, guay13-20261004-004)
**CRM:** 5/5 × HTTP 200 confirmado
**Disparador:** Q4 en curso (día 7 del 07/10/2026) — peritos judiciales 2026 (doble carga). Trigger Q4 vigente todo octubre.
**Archivos:**
- `funnel/leads/new/borrador-2026-10-07.jsonl` — 5 leads
- `funnel/reportes/2026-10-07.md` — reporte completo
**Total acumulado estimado en Contactos:** ~585 leads (117 corridas)
**Hitos:** Bernigaud mat.3857 ⭐ — ~18-21 años trayectoria, email CPCEER API abernigaud@hotmail.com (corrida anterior no tenía email). Bettini mat.5626 ⭐ — email CPCEER API confirmado (corrida anterior sin email). Farabello Nazer Ignacio mat.5150 — segundo socio de Estudio Farabello Nazer S.R.L. prospectado (Aníbal ya en corrida 115); ambos socios ahora en Contactos.
**Gotchas nuevos:** [2026-10-07] Bernigaud Atilio Ramón mat.3857 — email confirmado CPCEER API: abernigaud@hotmail.com (PDF no lo incluía, API sí). Bettini María Gabriela mat.5626 — email confirmado: maria.gabriela.bettini@gmail.com, tel 0111558559249 (posible nro Buenos Aires, no afecta email). Farabello Nazer Ignacio mat.5150 cerrado — ambos socios de la S.R.L. en Contactos. CPCEER API sigue activa como fuente complementaria al PDF.
**Próximas corridas recomendadas:** (A) Gualeguaychú 17ª wave (PDF peritos + CPCEER API — continuar lista B: Bire mat.3959, Bozzano mat.5439, Briozzo mat.5606, Britos mat.3722 — buscar emails CPCEER API); (B) Colón ER 2ª wave (emails pendientes: Lenner-Sigot, Otero-Varaldo, Mista, Poggio, Loker — delegacion_colon@cpceer.org.ar); (C) Victoria ER 1ª wave (ciudad virgen)

## Corrida anterior (2026-10-06)
**Fecha:** 2026-10-06 | **Corrida:** 116 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Gualeguaychú 15ª wave (PDF peritos CPCEER 2026)**
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads cargados a Contactos:** 5 (5/5 × HTTP 200 ✅, IDs guay15-20261006-001 a 005)
**Emails válidos:** 5/5 (100% — 4 Gmail + 1 Fibertel ISP)
**Emails escritos:** 5/5 (Alcala ✅, Alessandrini ✅, Ardaiz ✅, Arosteguy ✅, Bauman ✅)
**Sin email (not_found):** 0
**Descartados:** 0 (ninguno en La Pampa; ningún duplicado)
**CRM:** 5/5 × HTTP 200 confirmado
**Disparador:** Q4 en curso (día 6 del 06/10/2026) — todos son peritos judiciales 2026 (doble carga). Trigger Q4 sigue vigente durante todo octubre.
**Archivos:**
- `funnel/leads/new/borrador-2026-10-06.jsonl` — 5 leads
- `funnel/reportes/2026-10-06.md` — reporte completo
**Total acumulado estimado en Contactos:** ~580 leads (116 corridas)
**Hitos:** Alcala mat.3333 ⭐ — ~20 años trayectoria, email Fibertel ISP = arraigo territorial fuerte. Alessandrini mat.5159 ⭐ — perfil millennial (born ~1992), email "gchu" = identidad local, más receptivo a propuestas tech. Ardaiz mat.4515 ⭐ — prefijo "cra" en email = CPN con identidad profesional activa, 25 de Mayo 1093. Arosteguy mat.3542 ⭐⭐ — ~16-20 años trayectoria, seniority alto, Alberdi 80.
**Gotchas nuevos:** [2026-10-06] PDF peritos MUI-Gualeguaychú-2026 sigue siendo fuente válida (~175 candidatos restantes). Extracción pdftotext muestra columnas intercaladas; mapeo email↔DNI↔dirección verificado cruzando búsquedas web. Alcala mat.3333 email Fibertel = ISP legacy pero email estable. Alessandrini mat.5159 (born ~1992) = CPN más joven de la wave.
**Próximas corridas recomendadas:** (A) Gualeguaychú 16ª wave (PDF peritos — Benetti Romeo Paolo mat.4075 romeobenetti@hotmail.com, Bentancur Jésica Daiana mat.4933 jbentancur.estudio@gmail.com, Bergara Uriel Ramiro mat.4934 urielbergara@gmail.com, Bernigaud Atilio Ramón mat.3857, Bettini María Gabriela mat.5626); (B) Farabello Nazer Ignacio (mat.5150, ignacio.estudiofn@gmail.com) — co-socio, incluir en próxima wave; (C) Colón ER 2ª wave (emails pendientes); (D) Victoria ER 1ª wave (ciudad virgen)

## Corrida anterior (2026-10-05)
**Fecha:** 2026-10-05 | **Corrida:** 115 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Gualeguaychú 14ª wave (PDF peritos CPCEER 2026)**
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads cargados a Contactos:** 5 (5/5 × HTTP 200 ✅, IDs guay14-20261005-001 a 005)
**Emails válidos:** 5/5 (100% — 4 Gmail + 1 Outlook de marca)
**Emails escritos:** 5/5 (Farabello Nazer ✅, Chichizola Lopez ✅, Aguilar ✅, Aielo ✅, Colombo ✅)
**Sin email (not_found):** 0
**Descartados:** 0 (ninguno en La Pampa; ningún duplicado)
**CRM:** 5/5 × HTTP 200 confirmado
**Disparador:** Q4 en curso (día 5 del 05/10/2026) — todos son peritos judiciales 2026 (doble carga). Trigger Q4 sigue vigente durante todo octubre.
**Archivos:**
- `funnel/leads/new/borrador-2026-10-05.jsonl` — 5 leads
- `funnel/reportes/2026-10-05.md` — reporte completo
**Total acumulado estimado en Contactos:** ~575 leads (115 corridas)
**Hitos:** Farabello Nazer Aníbal ⭐⭐ — Estudio Farabello Nazer S.R.L. (CUIT 30-71611479-8), estructura societaria, servicios contabilidad/auditoría/asesoría fiscal, lead flagged como prioridad en corrida 114. Chichizola Lopez ⭐ — Estudio Contable Chichizola (CUIT 30-71504585-7), 11 años trayectoria, email Outlook de marca. Colombo ⭐ — cdracolombo@gmail.com, identidad profesional con título integrado. Email rate 100%.
**Gotchas nuevos:** [2026-10-05] PDF peritos MUI-Gualeguaychú-2026 sigue siendo fuente válida (~185 candidatos restantes). Estudio Farabello Nazer S.R.L. confirmado en CUIT Online = firma con estructura societaria formal. Estudio Chichizola constituido 04/10/2015 = 11 años = aniversario de firma.
**Próximas corridas recomendadas:** (A) Gualeguaychú 15ª wave (PDF peritos — Alcala mat.3333, Alessandrini mat.5159, Ardaiz mat.4515, Arosteguy mat.3542, Bauman mat.5239); (B) Farabello Nazer Ignacio (mat.5150, ignacio.estudiofn@gmail.com) — co-socio, incluir en próxima wave; (C) Colón 2ª wave (emails pendientes); (D) Victoria ER 1ª wave (ciudad virgen)

## Corrida anterior (2026-10-04)
**Fecha:** 2026-10-04 | **Corrida:** 114 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Gualeguaychú 13ª wave (peritos PDF CPCEER 2026)**
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads cargados a Contactos:** 5 (5/5 × HTTP 200 ✅, IDs guay13-20261004-001 a 005)
**Emails válidos:** 5/5 (100% — 3 Gmail + 1 @ciudad.com.ar + 1 @casociados.com)
**Emails escritos:** 5/5 (Abramovich ✅, Alarcon ✅, Barzola ✅, Bentancur ✅, Corona ✅)
**Sin email (not_found):** 0
**Descartados:** 0 (ninguno en La Pampa; ningún duplicado)
**CRM:** 5/5 × HTTP 200 confirmado
**Disparador:** Q4 en curso (día 4 del 04/10/2026) — todos son peritos judiciales 2026 (doble carga).
**Archivos:**
- `funnel/leads/new/borrador-2026-10-04.jsonl` — 5 leads
- `funnel/reportes/2026-10-04.md` — reporte completo
**Total acumulado estimado en Contactos:** ~570 leads (114 corridas)
**Hitos:** Abramovich ⭐⭐ — dominio propio @casociados.com (C&A Asociados) + perito. Alarcon ⭐⭐ — Facebook activo + dominio @ciudad.com.ar. Tasa email_found 100%. 2/5 con dominio propio.
**Gotchas nuevos:** [2026-10-04] padron.cpceer.org.ar/api/ devuelve 404 (ahora requiere autenticación). Fuente reemplazada: PDF peritos CPCEER 2026 = ~200+ CPNs con email → 40+ corridas futuras. URL: cpceer.org.ar/sites/default/files/documentos/peritos/justicia%20provincial/mui-gualeguaychu-2026-peritos.pdf
**Próximas corridas recomendadas:** (A) Gualeguaychú 14ª wave (PDF peritos, ~195 candidatos restantes); (B) Farabello Nazer — anibal.estudiofn@gmail.com / ignacio.estudiofn@gmail.com (mat.4477/5150); (C) Colón 2ª wave (emails pendientes); (D) Victoria ER 1ª wave (ciudad virgen)

## Corrida anterior (2026-10-03)
**Fecha:** 2026-10-03 | **Corrida:** 113 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Gualeguaychú 12ª wave (CPCEER mat.2240+)**
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads cargados a Contactos:** 5 (5/5 × HTTP 200 ✅, IDs guay12-20261003-001 a 005)
**Emails válidos:** 5/5 (100% — 4 Gmail + 1 Hotmail)
**Emails escritos:** 5/5 (Powazniak ✅, Coria ✅, Diaz ✅, Pautasio ✅, Esponda ✅)
**Sin email (not_found):** 0
**Descartados:** 0 (ninguno en La Pampa; ningún duplicado)
**CRM:** 5/5 × HTTP 200 confirmado
**Disparador:** Q4 en curso (día 3 del 03/10/2026) — timing sigue vigente.
**Archivos:**
- `funnel/leads/new/borrador-2026-10-03.jsonl` — 5 leads
- `funnel/reportes/2026-10-03.md` — reporte completo
**Total acumulado estimado en Contactos:** ~565 leads (113 corridas)
**Hitos:** Díaz ⭐⭐⭐ — Estudio Santa Isabel 33 años + DUAL perito judicial (civil+laboral) + migración email arnet→Gmail reciente. Pautasio ⭐⭐ — ex-Tesorero Municipal Interino Gualeguaychú (Ord.10811/2005), UNER. Esponda ⭐ — perita judicial fuero civil/comercial 2026. Email rate 100%.
**Gotchas nuevos:** [2026-10-03] PDF peritos MUI-Gualeguaychú-2026 (cpceer.org.ar): parseable con `pdftotext`, fuente útil para identificar CPNs con carga documental doble. [2026-10-03] Pool Gualeguaychú mat.2240+: ~232 frescos disponibles (40+ corridas futuras). [2026-10-03] Díaz: campo `correoanterior`=arnet, `correnuevo`=Gmail — señal de modernización digital reciente.
**Próximas corridas recomendadas:** (A) Gualeguaychú 13ª wave (CPCEER mat.2456+, pool amplio); (B) Colón 2ª wave (emails pendientes: Lenner-Sigot, Otero-Varaldo, Mista, Poggio, Loker); (C) Guiffre-Delaloye email recovery via delegacion_colon@cpceer.org.ar ⭐⭐; (D) Victoria ER 1ª wave (ciudad virgen); (E) Gualeguay 3ª wave (Cherkasky, Bustos — buscar emails)

## Corrida anterior (2026-10-02)
**Fecha:** 2026-10-02 | **Corrida:** 112 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Gualeguay 2ª wave + Colón 1ª wave (ER) + Concordia 2ª wave (ER)**
**Cupo usado:** 5 leads / **CRM:** 5/5 × HTTP 200 ✅ / **Email rate:** 4/5 (80%)
**Leads:** Mendizábal (Gualeguay), Solari (Gualeguay), Besson (Colón), Guiffre-Delaloye (Colón, sin email), Hoffmann (Concordia)
**Disparador:** Q4 en curso (día 2 del 02/10/2026).
**Archivos:** borrador-2026-10-02.jsonl / reportes/2026-10-02.md

## Corrida anterior (2026-10-01)
**Fecha:** 2026-10-01 | **Corrida:** 111 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Gualeguaychú 11ª wave (guay11) + Gualeguay 1ª wave (González)**
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads cargados a Contactos:** 5 (5/5 × HTTP 200 ✅, IDs guay11-20261001-001 a 005)
**Emails válidos:** 5/5 (100% — 1 dominio ISP urdi.com.ar, 3 hotmail de marca, 1 Gmail de marca)
**Emails escritos:** 5/5 (Bourlot ✅, De Zan ✅, Castiglioni ✅, Carro ✅, González ✅)
**Sin email (not_found):** 0
**Descartados:** 0 (ninguno en La Pampa — exclusión no aplica; ningún duplicado)
**CRM:** 5/5 × HTTP 200 confirmado
**Disparador:** Q4 arrancó HOY (01/10/2026) — primer día del trimestre más exigente del año.
**Archivos:**
- `funnel/leads/new/borrador-2026-10-01.jsonl` — 5 leads
- `funnel/reportes/2026-10-01.md` — reporte completo
**Total acumulado estimado en Contactos:** ~555 leads (111 corridas)
**Hitos:** Carro ⭐⭐ — "Luis Carro - Soluciones Contables", J.B. Alberdi 89, Gualeguaychú, dirección y landline confirmados en licuo.com.ar + TeleXplorer. De Zan ⭐ — cobertura dual Gualeguaychú/Larroque (email anterior: estdezan@lrqnet.com.ar). Bourlot ⭐ — estudio1@urdi.com.ar = dominio ISP Urdinarrain, arraigo territorial.
**Gotchas nuevos:** [2026-10-01] FILTRO CPCEER CORREGIDO: campo delegacion substring "gualeguay" captura TANTO "Gualeguaychú" COMO "Gualeguay" (ciudad distinta ~100 km al norte). CORRECCIÓN: usar filtro exacto `delegacion == "Gualeguaychú"`. Pool Gualeguay = mercado virgen (~50.000 hab, ciudad universitaria). [2026-10-01] CPCEER API activa: pool Gualeguaychú = 325 leads mat > 1983 sin prospectar. [2026-10-01] TRIGGER Q4 activo: "Q4 arrancó hoy — el trimestre más cargado ya empieza." Válido hasta fin de octubre.
**Próximas corridas recomendadas:** (A) Gualeguaychú 12ª wave (CPCEER — mat.2240+, filtro exacto delegacion=="Gualeguaychú"); (B) Gualeguay 2ª wave (CPCEER — mercado virgen, filtro delegacion=="Gualeguay"); (C) Córdoba Capital 10ª wave (CPCE — Weissbein ⭐⭐⭐, Ariccio, MDV); (D) Concepción del Uruguay 2ª wave (CPCEER — pool 80+ virgen)

## Corrida anterior (2026-09-30)
**Fecha:** 2026-09-30 | **Corrida:** 110 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Gualeguaychú, Entre Ríos 10ª wave (guay10)**
**Cupo usado:** 5 leads / **CRM:** 5/5 × HTTP 200 ✅ / **Email rate:** 5/5 (100%)
**Leads:** Rojas (mat.1432), Fretin (mat.1723), Angerosa (mat.1744), Martinolich (mat.1804), Ghiglione (mat.1983)
**Disparador:** Q3 cierra HOY (30/09/2026) — último uso del trigger Q3.
**Archivos:** borrador-2026-09-30.jsonl / reportes/2026-09-30.md

## Corrida anterior (2026-09-29)
**Fecha:** 2026-09-29 | **Corrida:** 109 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Posadas, Misiones 2ª wave (pos2)**
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads cargados a Contactos:** 5 (5/5 × HTTP 200 ✅, IDs pos2-20260929-001 a 005)
**Emails válidos:** 1/5 (20% — 1 Gmail estudio)
**Emails escritos:** 1 (Estudio Contable Misiones ✅ — genérico por no encontrar nombre de socio)
**Sin email (not_found):** 4 (Karaben: email @estudiokaraben.com.ar parcialmente en ZoomInfo pero prefijo no visible; Libutti-Kohnen: sin web ni email; Cambas: sin web ni email; Aquino: solo Instagram)
**Descartados:** 0 (ninguno en La Pampa — exclusión no aplica; sin duplicados de pos1)
**CRM:** 5/5 × HTTP 200 confirmado
**Disparador:** Q3 cierra MAÑANA (30/09/2026) — ÚLTIMO DÍA del trigger Q3. Desde 01/10 activar ángulo "Q4 empieza".
**Archivos:**
- `funnel/leads/new/borrador-2026-09-29.jsonl` — 5 leads
- `funnel/reportes/2026-09-29.md` — reporte completo
**Total acumulado estimado en Contactos:** ~545 leads (109 corridas)
**Hitos:** Karaben (MP 490, 41 años, Presidente Piporé Cooperativa) ⭐⭐⭐ — uno de los CPNs más relevantes de Posadas, sin email en web. Aquino (firma <1 año, combo contable+inmobiliario) — perfil innovador receptivo a escala. Email rate cayó de 60% (pos1) a 20% (pos2) — esperable en 2ª wave cuando los estudios con web propia ya fueron prospectados.
**Gotchas nuevos:** [2026-09-29] Posadas pos2: email rate 20% (1/5). La 2ª wave agota los estudios con web propia; necesario usar LinkedIn + CPCE Misiones padrón PDF para obtener nombres y luego emails. Karaben LinkedIn confirmado (raul-karaben-11100239) — prioridad para recuperar email. [2026-09-29] TRIGGER Q3 EXPIRA HOY. Desde 01/10 usar: "Q4 arranca el 1° de octubre — el mejor momento para automatizar procesos antes del cierre de año." [2026-09-29] Karaben es doble perfil: CPN + Presidente Piporé Cooperativa Yerba Mate — candidato de alto perfil público en Posadas.
**Próximas corridas recomendadas:** (A) pos3 (Posadas 3ª wave): Zimmermann E. Contable y Jurídico (San Lorenzo 1752), Dra. Adriana Ríos (20 de Junio 4365), Hañiek & Asoc. (Padre Serrano 2465), Britto Julio C e Hijo (Buenos Aires 1247 Piso 1), Lindstrom-Ramirez y Asoc. (Jujuy 2126); (B) Email recovery: Karaben via LinkedIn, Aquino via @aquinoyasociados Instagram; (C) Oberá, Misiones (1ª wave) — segunda ciudad Misiones, mercado virgen

## Corrida anterior (2026-09-28)
**Fecha:** 2026-09-28 | **Corrida:** 108 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Posadas, Misiones 1ª wave (pos1)**
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads cargados a Contactos:** 5 (5/5 × HTTP 200 ✅, IDs pos1-20260928-001 a 005)
**Emails válidos:** 3/5 (60% — 2 Gmail + 1 dominio propio)
**Emails escritos:** 3 (García ✅, Alvarenga ✅, Rolón ✅)
**Sin email (not_found):** 2 (Lucero/L2 sin presencia email pública; De Givone/Givone y Asoc. sin web)
**Descartados:** 0 (ninguno en La Pampa — exclusión no aplica; mercado virgen, ningún duplicado)
**CRM:** 5/5 × HTTP 200 confirmado (IDs 473–477)
**Disparador:** Q3 cierra el 30/09/2026 (en 2 días) — ÚLTIMO LOTE con trigger Q3 activo.
**Archivos:**
- `funnel/leads/new/borrador-2026-09-28.jsonl` — 5 leads
- `funnel/reportes/2026-09-28.md` — reporte completo
**Total acumulado estimado en Contactos:** ~540 leads (108 corridas)
**Hitos:** Rolón mat.507 CPCE Misiones ⭐⭐⭐ — ~43 años de trayectoria, uno de los CPNs fundadores de Misiones, especialista en concursos/quiebras del NEA. García ⭐⭐ — doble formación CPN + Lic. Adm., web propia, perfil analítico tech-forward. Posadas = primera incursión en Misiones = MERCADO VIRGEN. CPCE Misiones padrón tiene 200+ CPNs activos en Posadas para corridas futuras.
**Gotchas nuevos:** [2026-09-28] Posadas = PRESENCIA DIGITAL MEDIA: 3/5 emails encontrados (60%) — mejor que Santiago del Estero (40%) pero inferior a Gualeguaychú (100%). Fuente principal CPCE Misiones PDF no incluye emails; requiere búsqueda web por nombre. [2026-09-28] TRIGGER: Q3 expiró el 30/09 (hoy es el último lote válido). Desde mañana 01/10 activar ángulo "Q4 empieza — la carga no para" o ángulo de fin de año fiscal.
**Próximas corridas recomendadas:** (A) Posadas 2ª wave: Libutti-Kohnen (Colón 1815, tel: 4437244), Estudio Karaben (25 de Mayo 2262, tel activo), Estudio Cambas (Bermúdez 1845), buscar emails via LinkedIn/Facebook; (B) Posadas 3ª wave: Zimmermann E. Contable y Jurídico (San Lorenzo 1752), Dra. Adriana Ríos (20 de Junio 4365), Hañiek & Asoc. (Padre Serrano 2465); (C) Oberá, Misiones (1ª wave) — segunda ciudad de Misiones, mercado virgen

## Corrida anterior (2026-09-27)
**Fecha:** 2026-09-27 | **Corrida:** 107 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Gualeguaychú 9ª wave (Entre Ríos — CPCEER API)**
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads cargados a Contactos:** 5 (5/5 × HTTP 200 ✅, IDs guay9-20260927-001 a 005)
**Emails válidos:** 5/5 (100% — 2 dominio propio, 1 ISP entrerios.net, 2 Gmail)
**Emails escritos:** 5 (Dalcol ✅, Gonzalo ✅, Espinosa-Sartori ✅, Ingold ✅, Bozzano ✅)
**Sin email:** 0
**Descartados:** 7 (Melchiori mat.2531 empresa duplicada Estudio ML; Levrino mat.1372 empresa duplicada Del Monte; Degui mat.3213 empresa duplicada Del Monte; Rebora mat.3459 DESCARTE OBLIGATORIO fraude judicial; Sahade mat.3803 email de empresa textil; Pombo mat.4475 email institucional CPCEER; Fernandez mat.1211 empresa duplicada Estudio FT)
**CRM:** 5/5 × HTTP 200 confirmado (nota: también existen orphans guay8-20260927-001 a 005 en CRM con los mismos datos, creados por error de nomenclatura antes de la corrección — datos idénticos, sin impacto operativo)
**Disparador:** Q3 cierra el 30/09/2026 (en 3 días) — ÚLTIMO LOTE con trigger Q3. Desde 01/10 cambiar a ángulo "Q4 empieza".
**Archivos:**
- `funnel/leads/new/borrador-2026-09-27.jsonl` — 5 leads
- `funnel/reportes/2026-09-27.md` — reporte completo
**Total acumulado estimado en Contactos:** ~535 leads (107 corridas)
**Hitos:** Dalcol mat.905 ⭐⭐ — tercer CPN apellido Dalcol en Gualeguaychú (posible firma familiar; Luis mat.598 guay4, Nicolás sin mat.). Bozzano mat.5439 ⭐⭐ — fundadora Clic Soluciones Administrativas (Urdinarrain, 12+ años): firma de soluciones admin para PyMEs = lead único como cliente directo O canal. Espinosa-Sartori mat.1231+1266 = sociedad dual, email compartido, 60+ años trayectoria combinada. Ingold/Zonis y Asociados mat.4029 = estudio contable+jurídico con web y Facebook activos.
**Gotchas nuevos:** [2026-09-27] Familia Dalcol: 3 CPNs activos en Gualeguaychú (Luis mat.598 guay4, Gladys mat.905 guay9, Nicolás mat.? 25 de Mayo 891). Posible firma multigeneracional Dalcol. [2026-09-27] Clic Soluciones Administrativas (Bozzano) en Urdinarrain = segundo lead rural de ese radio (primero Inchausti mat.1457 guay3). Perfil único: CPN que vende optimización admin a PyMEs. [2026-09-27] Q3 trigger expiró — usar ángulo "Q4 empieza — la carga no para" desde la próxima corrida.
**Próximas corridas recomendadas:** (A) Gualeguaychú 10ª wave (CPCEER — Rojas mat.1432 martinhernandorojas@gmail.com, Fretin mat.1723 mariofretin@gmail.com, Angerosa mat.1744 maagchu@yahoo.com.ar, Martinolich mat.1804 roberto.martinolich@gmail.com, Ghiglione mat.1983 contableghiglione@gmail.com); (B) Córdoba Capital 10ª wave (CPCE — Weissbein, Ariccio, MDV); (C) Concepción del Uruguay 2ª wave (CPCEER — pool 80+ sin prospectar)

## Corrida anterior (2026-09-26)
**Fecha:** 2026-09-26 | **Corrida:** 106 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Santiago del Estero Capital 2ª wave**
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads cargados a Contactos:** 5 (5/5 × HTTP 200 ✅)
**Emails válidos:** 2/5 (40% — 1 dominio propio institucional, 1 Gmail personal)
**Emails escritos:** 2 (Tagliavini ✅, Terrera ✅)
**Sin email (not_found):** 3 (Simonetti: Cloudflare obfuscation; Facello Palavecino: sin web; Integral del NOA: sin presencia digital)
**Descartados:** 0 (ninguno en La Pampa — exclusión no aplica; ningún duplicado)
**CRM:** 5/5 × HTTP 200 confirmado (IDs sde2-20260926-001 a 005)
**Disparador:** Q3 cierra el 30/09/2026 (en 4 días).
**Archivos:**
- `funnel/leads/new/borrador-2026-09-26.jsonl` — 5 leads
- `funnel/reportes/2026-09-26.md` — reporte completo
**Total acumulado estimado en Contactos:** ~530 leads (106 corridas)
**Hitos:** Primera corrida de SDE 2ª wave. Tagliavini ⭐⭐ — único estudio contable+inmobiliaria en SDE con web propia; Terrera ⭐⭐ — CPN independiente con web Wix activa, email Gmail directo al decisor. Simonetti ⭐⭐⭐ — firma más importante del NOA (1976, 3 sucursales, 5 socios) pero email bloqueado por Cloudflare.
**Gotchas nuevos:** [2026-09-26] Santiago del Estero = BAJA PRESENCIA DIGITAL CONFIRMADA: de ~15+ firmas identificadas en directorios, solo 2 tenían email público recuperable (email rate 40%). No escalar SDE sin acceso al directorio CPCESE privado o LinkedIn. Simonetti email Cloudflare: intentar contacto@estudiosimonetti.com.ar o llamar +54 385 5011194. Trigger Q3 cambia el 01/10 — actualizar copy a ángulo "Q4 empieza".
**Próximas corridas recomendadas:** (A) Córdoba Capital 10ª wave (CPCE — Weissbein mat.10-09765-8 ⭐⭐⭐, Ariccio, MDV Av. Rafael Núñez 4775); (B) Gualeguaychú 9ª wave (mat 1231 Espinosa+Sartori, 1250 Benedetti, rango 1300-1600); (C) SDE recupero Simonetti email (inferir o llamar)

## Corrida anterior (2026-09-25)
**Fecha:** 2026-09-25 | **Corrida:** 105 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Gualeguaychú 8ª wave (Entre Ríos — CPCEER API)**
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads cargados a Contactos:** 5 (5/5 × HTTP 200 ✅)
**Emails válidos:** 5/5 (100% — 1 entrerios.net ISP, 4 Gmail)
**Emails escritos:** 5 (Pinasco ✅, Martinet ✅, Temporetti ✅, Miño ✅, Maradey ✅)
**Sin email:** 0
**Descartados:** 0 (ninguno en La Pampa — exclusión no aplica)
**CRM:** 5/5 × HTTP 200 confirmado (IDs guay8-20260925-001 a 005)
**Disparador:** Q3 cierra el 30/09/2026 (en 5 días) — timing de cierre de trimestre.
**Archivos:**
- `funnel/leads/new/borrador-2026-09-25.jsonl` — 5 leads
- `funnel/reportes/2026-09-25.md` — reporte completo
**Total acumulado estimado en Contactos:** ~525 leads (105 corridas)
**Hitos:** Pivot estratégico: Mendoza Capital descartada (22+ leads ya en base, todos candidatos pre-identificados ya prospectados). CPCEER API guay8 entrega 100% email rate como todas las waves previas. Pinasco mat.984 ⭐ — ISP regional entrerios.net = CPN con arraigo provincial fuerte, ~35 años trayectoria.
**Gotchas nuevos:** [2026-09-25] Mendoza Capital 5ª wave: estado.md menciona candidatos ya en base (Herrera & Ontivero, Codina, etc). Actualizar: la 5ª wave requiere fuentes nuevas (CPCEMZA directorio, LinkedIn). Pool CPCEER guay rango 900-1300: candidatos con emails compartidos: Fernandez+Tesone (ya prospectados como FT), Espinosa+Sartori (reservados guay9). Q3 trigger vigente hasta 30/09.
**Próximas corridas recomendadas:** (A) Gualeguaychú 9ª wave (mat 1231 Espinosa, 1250 Benedetti, 1266 Sartori, rango 1300-1600); (B) Córdoba Capital 10ª wave (CPCE — Weissbein, Ariccio, MDV); (C) Santiago del Estero Capital 2ª wave (Bravo y Asociados, Integral del NOA, Simonetti — fuentes telexplorer.com.ar + CPCESE)

## Corrida anterior (2026-09-24)
**Fecha:** 2026-09-24 | **Corrida:** 104 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Gualeguaychú 7ª wave (Entre Ríos — CPCEER API)**
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads cargados a Contactos:** 5 (5/5 × HTTP 200 ✅)
**Emails válidos:** 5/5 (100% — 1 Yahoo, 1 entrerios.net ISP, 1 Yahoo, 1 Gmail, 1 Gmail branded)
**Emails escritos:** 5 (Cafferata ✅, Ferronato ✅, Pirovani ✅, Rivero ✅, Darre ✅)
**Sin email:** 0
**Descartados:** 0 (ninguno en La Pampa — exclusión no aplica)
**CRM:** 5/5 × HTTP 200 confirmado (IDs guay7-20260924-001 a 005)
**Disparador:** Q3 cierra el 30/09/2026 (en 6 días) — pico fiscal de cierre de trimestre.
**Archivos:**
- `funnel/leads/new/borrador-2026-09-24.jsonl` — 5 leads
- `funnel/reportes/2026-09-24.md` — reporte completo
**Total acumulado estimado en Contactos:** ~520 leads (104 corridas)
**Hitos:** Darre ⭐⭐⭐ — firma de 4 CPNs activos (Alfredo mat.1168, Miguel mat.3942, Eduardo mat.4099, Francisco mat.5584) bajo email compartido estudiodarreconsejo@gmail.com; dominio propio anterior estudiodarre.com.ar. Estudio multi-profesional con mayor volumen del pool guay7. Cafferata mat.607 ⭐⭐ — segunda matrícula más baja del programa en Gualeguaychú, ~44 años trayectoria.
**Gotchas nuevos:** [2026-09-24] Familia Darre: 4 CPNs con mismo apellido y mismo email centralizado en CPCEER. Migración de dominio propio a Gmail = centralización operativa reciente.
**Próximas corridas recomendadas:** (A) Gualeguaychú 8ª wave (CPCEER — matrículas 900-1100); (B) Córdoba Capital 10ª wave (CPCE — Weissbein, Ariccio, MDV); (C) Santiago del Estero Capital 1ª wave (mercado virgen)

## Corrida anterior (2026-09-18)
**Fecha:** 2026-09-18 | **Corrida:** 98 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Concordia 3ª wave (Entre Ríos)**
**Cupo usado:** 5 leads
**Leads cargados a Contactos:** 5 (5/5 × HTTP 200 ✅)
**Emails válidos:** 5/5 (100% — todos dominio propio)
**CRM:** 5/5 × HTTP 200 confirmado (IDs concordia3_*_20260918)
**Total acumulado estimado:** ~490 leads (98 corridas)
**Archivos:** `funnel/leads/new/borrador-2026-09-18.jsonl` | `funnel/reportes/2026-09-18.md`

## Corrida anterior (2026-09-13)
**Fecha:** 2026-09-13 | **Corrida:** 93 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables — **Corrientes Capital (NEA — 2ª wave)**
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads cargados a Contactos:** 5 (5/5 × HTTP 200 ✅)
**Emails válidos:** 1/5 (20% email rate — confirma baja presencia digital de Corrientes Capital)
**Emails escritos:** 1 (Martínez ✅)
**Sin email:** 4 (Canteros & Asociados, Vallejos Hnos, Custidiano, AG Estudio — todos candidatos CPCE Corrientes)
**Email status:** 1 Gmail personal (Martínez: crazunimartinez@gmail.com — vía Wix site propio)
**Descartados:** 2 (Pizzichini — dominio ENOTFOUND; MM Estudio — 503 Service Unavailable)
**CRM:** 5/5 × HTTP 200 confirmado (IDs lead-ctes-20260913-001 a 005)
**Disparador:** Sprint Q4 2026 — vencimientos, liquidaciones y cierres fiscales se superponen; 3 líneas de servicio paralelas por cliente sin sistematizar.
**Archivos:**
- `funnel/leads/new/borrador-2026-09-13.jsonl` — 5 leads
- `funnel/reportes/2026-09-13.md` — reporte completo
**Total acumulado estimado en Contactos:** ~465 leads (93 corridas)
**Hitos:** Martínez ⭐ — CPN Zuni Martínez, 20 años trayectoria, 3 servicios activos (contable+impositivo+laboral), único lead con email encontrado en 2ª wave. ContadoresYa sigue siendo la mejor fuente disponible para Corrientes Capital.
**Gotchas actualizados:** Corrientes Capital: baja presencia digital de estudios contables confirmada en 2ª wave (1/5 email = 20%). CPCE Corrientes (cpcecorrientes.org.ar) no tiene directorio público consultable — requiere llamada o formulario. ContadoresYa tiene 7 firmas con teléfono pero sin emails. Para aumentar tasa de email: LinkedIn manual o contacto telefónico previo.
**Próximas corridas recomendadas:** (A) Corrientes Capital 3ª wave enfocada en CPCE Corrientes vía teléfono/formulario para los 4 estudios sin email (Canteros & Asociados, Vallejos Hnos, Custidiano, AG Estudio); (B) Plaza nueva con mayor presencia digital: Resistencia/Chaco 3ª wave, Santiago del Estero, Posadas/Misiones 2ª wave; (C) Estudios jurídicos de Corrientes Capital (rubro distinto, diferente presencia digital)

## Corrida anterior (2026-09-12)
**Fecha:** 2026-09-12 | **Corrida:** 92 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables/jurídico-contables — **Corrientes Capital (NEA — 1ª wave, mercado VIRGEN)**
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads cargados a Contactos:** 5 (5/5 × HTTP 200 ✅)
**Emails válidos:** 3/5 (60% email rate — bueno para mercado virgen con baja presencia digital online)
**Emails escritos:** 3 (Gómez Sierra ✅, VB Estudio ✅, San Martin ✅)
**Sin email:** 2 (Ingaramo Gómez Vara — juridico-contable, sin email publicado; QL Quintana — Instagram activo, sin email)
**Email status:** 1 dominio propio (Gómez Sierra: contacto@gomezsierrayasoc.com ⭐⭐ — 40 años NEA), 1 personal hotmail (VB: vpau1988@hotmail.com), 1 Gmail (San Martin: sanmartin2130@gmail.com), 2 not_found
**Descartados:** 0 (ninguno en La Pampa, ningún duplicado)
**CRM:** 5/5 × HTTP 200 confirmado (IDs lead-ctes-20260912-001 a 005)
**Disparador:** Sprint pre-cierre ejercicio fiscal Q4 2026. Corrientes capital inaugurado como nuevo mercado del NEA (post Resistencia/Chaco 06-18 y Posadas/Misiones 06-19).
**Archivos:**
- `funnel/leads/new/borrador-2026-09-12.jsonl` — 5 leads
- `funnel/reportes/2026-09-12.md` — reporte completo
**Total acumulado estimado en Contactos:** ~460 leads (92 corridas)
**Hitos:** Gómez Sierra ⭐⭐ — firma contable+notarial 40+ años en NEA, dominio propio, primer estudio de Corrientes capital del programa. Ingaramo Gómez Vara SH ⭐ — juridico-contable fundado 1998, 4 apellidos, candidato para outreach vía Facebook @estudioigvch. QL Quintana ⭐ — CPN con estudio destacado por INFO Mercury Corrientes, nombre titular confirmado.
**Gotchas nuevos:** Corrientes capital tiene baja presencia digital de estudios contables en fuentes web estándar (ContadoresYa tiene 7 firmas con teléfono, sin emails). CPCEE Corrientes (cpcecorrientes.org.ar + cpcetramitesctes.com.ar) tiene directorio de matriculados pero requiere login — fuente para 2ª wave. VB Estudio: email personal hotmail (vpau1988@hotmail.com) — validar antes de activar envío. San Martin: web sanmartinestudiocontable.com.ar inaccesible (ENOTFOUND) — email Gmail verificado en múltiples directorios.
**Próximas corridas recomendadas:** Corrientes Capital 2ª wave (CPCE Corrientes directorio — Ingaramo @estudioigvch email, QL Quintana @estudio_contable_quintana, Canteros & Asociados, Custidiano, Vallejos Hnos.) / Paraná 3ª wave (CPCEER — Larrosa-Duarte, Werner & Orue, Diaz Barzola) / Mendoza Capital 5ª wave (Herrera & Ontivero, Codina, Rivarola)

## Corrida anterior (2026-09-11)
**Fecha:** 2026-09-11 | **Corrida:** 91 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables/jurídico-contables — **Paraná Capital, Entre Ríos (2ª wave)**
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads cargados a Contactos:** 5 (5/5 × HTTP 200 ✅)
**Emails válidos:** 2/5 (40% email rate — esperado para 2ª wave, pool alta visibilidad agotado en wave 1)
**Emails escritos:** 2 (Politi Muani ✅, Spessot ✅)
**Sin email:** 3 (Herrera — JS-obfuscado; Diaz Barzola — dominio @diaz-barzola.com.ar confirmado, email no publicado; Salomón — Presidente CPCEER Delegación Paraná, sin email en directorios)
**Email status:** 2 dominio propio (Politi Muani: info@estudiopolitimuani.com ⭐⭐ — fundado 1976 50 años, Spessot: jps@estudiospessot.com.ar ⭐ — perito CPCEER 2026), 3 not_found
**Descartados:** 0 (ninguno en La Pampa, ningún duplicado)
**CRM:** 5/5 × HTTP 200 confirmado (IDs lead-paran-20260911-001 a 005)
**Disparador:** Ventana estratégica pre-cierre ejercicio fiscal Q4 2026. Sprint de balances, liquidaciones IIBB Q3. Automatizar antes del sprint multiplica impacto.
**Archivos:**
- `funnel/leads/new/borrador-2026-09-11.jsonl` — 5 leads
- `funnel/reportes/2026-09-11.md` — reporte completo
**Total acumulado estimado en Contactos:** ~455 leads (91 corridas)
**Hitos:** Politi Muani ⭐⭐ — estudio jurídico-contable fundado en 1976 (50 años), 6 profesionales en dos áreas paralelas, Perú 287. Spessot ⭐ — perito judicial activo CPCEER 2026, email confirmado en documento oficial. Salomón ⭐⭐ — Presidente Delegación Paraná CPCEER; patrón confirmado = adoptador temprano de alta probabilidad.
**Gotchas nuevos:** CPCEER peritos PDF (mui-parana-2026-peritos.pdf) contiene emails de peritos — fuente de alta confianza para corridas futuras. Herrera (herreraestudio.com.ar): email JS-obfuscado en web propia, canal alternativo Instagram @herreraestudiocontable. Diaz Barzola: dominio @diaz-barzola.com.ar confirmado en ZoomInfo pero email no accesible sin cuenta premium. Salomón: sin datos de contacto en ningún directorio — acceder vía Facebook @SalomonEstudioContable o CPCEER Delegación Paraná.
**Próximas corridas recomendadas:** Paraná 3ª wave (CPCEER directorio o LinkedIn) / Mendoza Capital 5ª wave / Santa Fe Capital 5ª wave / Concordia o Gualeguaychú

## Corrida anterior (2026-09-10)
**Fecha:** 2026-09-10 | **Corrida:** 90 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables/impositivos — **Paraná Capital, Entre Ríos (1ª wave — mercado VIRGEN)**
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads cargados a Contactos:** 5 (5/5 × HTTP 200 ✅)
**Emails válidos:** 4/5 (80% email rate — excelente para primera wave en mercado virgen)
**Emails escritos:** 4 (Cejas ✅, Hundt-Bottazzi ✅, DLC ✅, Cantondebat ✅)
**Sin email:** 1 (Rudi Rudi — sitio 503; candidato Instagram/@CPCEER)
**Email status:** 2 dominio propio (Cejas: consultas@estudiocontablecejas.com ⭐, Hundt-Bottazzi: info@estudiohb.com.ar ⭐⭐), 1 ISP email (DLC: estudiodlc@gigared.com ⭐), 1 Gmail (Cantondebat: contable.estudiocantondebat@gmail.com)
**Descartados:** 1 — Estudio Gamarci (allanado oct 2024 "mesa de dinero" — riesgo reputacional)
**CRM:** 5/5 × HTTP 200 confirmado (IDs lead-paran-20260910-001 a 005)
**Disparador:** Ventana estratégica pre-cierre ejercicio fiscal Q4 2026. Sprint de balances, liquidaciones IIBB Q3. Automatizar antes del sprint multiplica impacto.
**Archivos:**
- `funnel/leads/new/borrador-2026-09-10.jsonl` — 5 leads
- `funnel/reportes/2026-09-10.md` — reporte completo
**Total acumulado estimado en Contactos:** ~450 leads (90 corridas)
**Hitos:** Paraná inaugurado ✅ — capital de Entre Ríos, primer mercado de la provincia con corrida dedicada (post-Borré de 06/16). 80% email rate en primera wave. Hundt-Bottazzi ⭐⭐ — mejor lead: 40 años, 4 socios multi-generacionales, cartera comercial/agropecuaria/industrial; dominio propio. DLC ⭐ — 3 socios que atienden personalmente, 23+ años; email ISP verificado en múltiples directorios.
**Gotchas nuevos:** Estudio Gamarci (9 de julio 326) — DESCARTADO PERMANENTEMENTE (allanado oct 2024 por causa "mesa de dinero", Andrés y Julio Gamarci). Rudi Rudi (rudirudiyasociados.com.ar): sitio 503; buscar email vía Instagram @rudirudiyasociados. DLC email gigared.com = ISP Telecom Argentina, válido como contacto de estudio. Paraná tiene capacidad para 10+ corridas: Larrosa-Duarte, Werner & Orue, Álvarez Nassau, Buron, Cuatrín & Barzanti, Gabas & Johnston, Aranguren Sampayo, Frutos Basgall, Giorgio, Escales (503 hoy).
**Próximas corridas recomendadas:** Paraná 2ª wave (pool residual + CPCEER directorio) / Concordia o Gualeguaychú (otras ciudades de Entre Ríos) / Mendoza Capital 5ª wave / Santa Fe Capital 5ª wave (CPCE Santa Fe C1)

## Corrida anterior (2026-09-09)
**Fecha:** 2026-09-09 | **Corrida:** 89 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables/impositivos — **Santa Fe Capital (4ª wave)**
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads cargados a Contactos:** 5 (5/5 × HTTP 200 ✅)
**Emails válidos:** 2/5 (40% email rate — 4ª wave: pool web parcialmente agotado, consistente con otras 4ª waves del programa)
**Emails escritos:** 2 (Forzani ✅, Seffino ✅)
**Sin email:** 3 (Fenoglio & Forchetti, Cibils y Asociados, Balderrama)
**Email status:** 1 dominio propio (Forzani: info@estudioforzani.com ⭐⭐), 1 Gmail (Seffino: estudioseffino@gmail.com ⭐)
**CRM:** 5/5 × HTTP 200 confirmado (IDs lead-sfc4-20260909-001 a 005)
**Disparador:** Sprint de cierre de ejercicio fiscal 2026 + coordinación multi-sede (ángulo único Forzani) + base consolidada 50 años (Seffino)
**Archivos:**
- `funnel/leads/new/borrador-2026-09-09.jsonl` — 5 leads
- `funnel/reportes/2026-09-09.md` — reporte completo
**Total acumulado estimado en Contactos:** ~445 leads (89 corridas)
**Hitos:** Estudio Forzani ⭐⭐ — primer estudio de Santa Fe Capital del programa con 3 sedes provinciales (SF Capital + Esmeralda + San Carlos Centro) y 12 profesionales; mayor escala de la 4ª wave; ángulo único = coordinación multi-sede. Estudio Seffino ⭐ — 50 años asesorando empresas en Santa Fe (base de clientes consolidada con alto volumen mensual fijo).
**Gotchas nuevos:** estudioseffino.com.ar ENOTFOUND (dominio intermitente) — usar Gmail estudioseffino@gmail.com como canal principal. Email rate 4ª wave SF Capital ~40% señal de límite del pool web libre; 5ª wave requiere CPCE Santa Fe C1 (cpcesfe1.org.ar, San Lorenzo 1849) para recuperar Fenoglio & Forchetti, Cibils y Asociados, Balderrama, Annichini Consultores (Francia 3225, tel 0342 456-6829).
**Próximas corridas recomendadas:** Santa Fe Capital 5ª wave (CPCE Santa Fe C1 — recuperar emails de Fenoglio & Forchetti, Cibils, Balderrama, Annichini; agregar nuevas firmas del directorio de matriculados) / Mendoza Capital 5ª wave (Herrera & Ontivero Av. San Martín 1052, Codina 9 de julio 1485, Rivarola & Rivarola) / Neuquén Capital 5ª wave (CPCE Neuquén — Ferraris Bv. España 228, Baum Pte. J.A. Roca 494, Dominguez Bacci Alte. Brown 437)

## Corrida anterior (2026-09-08)
**Fecha:** 2026-09-08 | **Corrida:** 88 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables/impositivos — **Santa Fe Capital (3ª wave)**
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads descartados:** 0 (ninguno de La Pampa, ningún duplicado)
**Emails escritos:** 2/5 (40% email rate — 3ª wave: pool alta visibilidad digital agotado en waves 1–2)
**Sin email:** 3 (Melini — dominio @estudiomelini.com.ar existe, email no publicado; Mohamad — sin web ni email; Cabral — sin web ni email)
**Email status:** 1 dominio propio (Paillet: estecofi@paillet.com.ar ⭐⭐), 1 Gmail (Sinchi & Gilliard: cpn.syg@gmail.com)
**CRM:** 5/5 × HTTP 200 confirmado
**Disparador:** Sprint de cierre de ejercicio fiscal 2026 (empresas con cierre 31/12) + ángulo CACEX SF para Paillet
**Archivos:**
- `funnel/leads/new/borrador-2026-09-08.jsonl` — 5 leads
- `funnel/reportes/2026-09-08.md` — reporte completo
**Total acumulado estimado en Contactos:** ~440 leads (88 corridas)
**Hitos:** Paillet y Asociados ⭐⭐ — primer estudio de Santa Fe Capital con membresía confirmada en CACEX SF (comercio exterior); ángulo de apertura único: sistematizar back-office para escalar comex. Sinchi & Gilliard — dos socios CPN con servicio integral, primer contacto directo con esta firma.
**Gotchas nuevos:** Email rate 3ª wave SF Capital ~40% — esperado (firmas con alta visibilidad digital cubiertas en waves 1–2). Melini con dominio propio activo pero web sin contenido accesible. Mohamad y Cabral sin presencia web. CPCE Santa Fe es la vía para recuperar emails de estas firmas en wave 4.
**Próximas corridas recomendadas:** Santa Fe Capital 4ª wave (CPCE Santa Fe — recuperar emails de Melini, Mohamad, Cabral, Seffino 50 años; agregar nuevas firmas del directorio colegial) / Mendoza Capital 5ª wave (Herrera & Ontivero, Codina, Rivarola) / Neuquén Capital 5ª wave (CPCE Neuquén — Ferraris, Baum, Dominguez Bacci)


## Corrida anterior (2026-09-03)
**Fecha:** 2026-09-03 | **Corrida:** 83 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables/impositivos — **San Luis Province (2ª wave)** (San Luis Capital + Villa Mercedes)
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads descartados:** 0 por La Pampa. Descartados durante investigación: A&T Consultores (firma colombiana — diferente al homónimo sanluiseño), SM Estudio Contable smestudiocontable.com.ar (Ramos Mejía BA — diferente al SM en San Luis Capital), Moreno Chediack Asociados + Estudio Manissero (ya en base corrida 79).
**Emails escritos:** 2/5 (40% email rate — 2ª wave: emails fáciles agotados en corrida 79)
**Sin email:** 3 (Cianchino — solo WhatsApp publicado; Bonino — web 503 persistente desde corrida 79; Falvo Morelli — sin web propia ni email en directorios)
**Email status:** 2 verified_domain (Pereira & Asociados, Consorcio San Luis/Giannini)
**CRM:** 5/5 × HTTP 200 confirmado (IDs 298–302)
**Disparador:** Automatización de flujos contables — ciclos mensuales repetitivos + caso real Larrañaga y Asociados. Ángulos específicos: SMS Latinoamérica + ACCA Silver Learning Partner + transformación digital como servicio propio (Pereira), cloud-first para consorcios = adoptador tecnológico natural (Giannini), posicionamiento 'tecnología que potencia tu negocio' + 120+ empresas (Cianchino).
**Archivos:**
- `funnel/leads/new/borrador-2026-09-03.jsonl` — 5 leads
- `funnel/reportes/2026-09-03.md` — reporte completo
**Total acumulado borrador:** ~415 leads (83 corridas)
**Hitos:** Pereira & Asociados (53 años, fundada 1971, Villa Mercedes, SMS Latinoamérica, ACCA Silver Learning Partner — lead de mayor calidad en San Luis hasta la fecha); Cianchino & Asociados (120+ empresas clientes, Parque Industrial Norte, posicionamiento tech explícito); Consorcio San Luis/Giannini (sistema cloud propio para consorcios, adoptador temprano confirmado).
**Gotchas nuevos:** CPCESANLUIS.org.ar devuelve 503 intermitente — poco confiable para búsquedas de matrícula directa. San Luis Capital: presencia web menor que plazas grandes; email rate 2ª wave ~40% esperado. boninoyasociados.com.ar: 503 persistente desde corrida 79 hasta hoy. cianchino.com sin email publicado en ningún directorio (solo WhatsApp). curl API requiere `--cacert /root/.ccr/ca-bundle.crt` (confirmado corrida 82, persiste corrida 83).
**Próximas corridas:** Mendoza Capital (mercado grande, no explorado, alta presencia web) / Bahía Blanca 4ª wave (Parrotta-Rossetti pendiente email, Chucair Alsina 184, Giagante Alvarado 234 — vía CPBA Delegación BB físico) / Neuquén Capital 5ª wave (CPCE físico) / Paraná 3ª wave (CPCEER).

## Corrida anterior (2026-09-02)
**Fecha:** 2026-09-02 | **Corrida:** 82 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables/impositivos — **Bahía Blanca (3ª wave)**
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads descartados:** 0 por La Pampa. Descartados durante investigación: Figueras Blanes (contratista eléctrico, no contable), GAM Estudio (CABA no BB), Estudio MC (CABA no BB), APF & Asociados (dominio caído), Estudio Giagante (sin email, ya 5 completos), Estudio Gutierrez B & Trape J P (sin email en web).
**Emails escritos:** 4/5 (80% email rate — pool 3ª wave más escaso que waves 1-2)
**Sin email:** 1 (Parrotta-Rossetti — site 403, teléfono disponible)
**Email status:** 3 verified_domain (Rueda & Asociados, JM&A Contadores, ESTUDIO GL) + 1 found_gmail (ZBS — estudiozbs@gmail.com)
**CRM:** 5/5 × HTTP 200 confirmado (IDs 293–297)
**Disparador:** Automatización de flujos contables — ciclos mensuales repetitivos + caso real Larrañaga y Asociados. Ángulos específicos: trayectoria ~50 años agro+inmobiliario (Rueda), dual jurídico-contable digital-first (ZBS), 50+ años dos sedes BB+CABA (JM&A), 40+ años tres socios multi-sector agropecuario+construcción (GL).
**Archivos:**
- `funnel/leads/new/borrador-2026-09-02.jsonl` — 5 leads
- `funnel/reportes/2026-09-02.md` — reporte completo
**Total acumulado borrador:** ~410 leads (82 corridas)
**Hitos:** JM&A fundada 1968 por Alfredo Irisarri (58 años), dos sedes BB+CABA, dos socios activos; ESTUDIO GL tres socios Lorenzo-Galán 40+ años multi-sector agropecuario+construcción+colegios+sector público; Rueda & Asociados ~50 años Saavedra 39 P11.
**Gotchas nuevos:** curl al API requiere `--cacert /root/.ccr/ca-bundle.crt` (proxy egress) — sin el flag falla con ws_closed_mid_exchange. ZBS: estudio-zbs.com.ar ENOTFOUND pero email Gmail confirmado en múltiples directorios. Pool BB 3ª wave: email rate 4/5 (80%); 4ª wave puede requerir CPBA Delegación BB físico o LinkedIn.
**Próximas corridas:** Bahía Blanca 4ª wave (Parrotta-Rossetti pendiente email, Chucair Alsina 184, Giagante Alvarado 234, Gutierrez-Trape Av Alem 1014 — vía CPBA Delegación BB físico) / San Luis Capital 2ª wave / Neuquén Capital 5ª wave (CPCE físico) / Paraná 3ª wave (CPCEER).

## Corrida anterior (2026-08-25)
**Fecha:** 2026-08-25 | **Corrida:** 74 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables/impositivos — **Córdoba Capital (9ª wave)**
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads descartados:** 0 por La Pampa. Descartados durante investigación: leads ya en base (K&S, Borgarello, Di Pinto, Dominguez, Fussion, Castaño, Peinó, AV Consultora, Bruera, LACLÉ, Pérez Rodríguez, y otros de waves 1-8). Fuera de Córdoba Capital: Pablo Corvalán (Merlo BA), S&G Estudio (CABA), PI & Asociados (General San Martín BA), Piacentini (Villa del Parque CABA), G&G Estudio (Ituzaingó BA), CGC Consultores (CABA), Vega y Asociados (Cruz del Eje interior Córdoba), María Eugenia Giordano (Alta Gracia), Estebenet (Alta Gracia), Tagliavini (Santiago del Estero). Sitios 503 persistente: Estudio Guerrero, BGT y Asociados.
**Emails escritos:** 5/5 ✅ (100% email rate)
**Sin email:** 0
**Email status:** 4 verified_domain (Armando & Asociados, Estevez y Asociados, Estudio Del Boca, Dutto & Asociados) + 1 found_gmail (Mariano Bruzzo — brzasesoriacontable@gmail.com)
**CRM:** 5/5 × HTTP 200 confirmado (IDs 1–5)
**Disparador:** Automatización de flujos contables — ciclos mensuales repetitivos + caso real Larrañaga y Asociados. Ángulos específicos: trayectoria larga (Armando 54 años), tableros de control (Estevez), perfil proactivo autodeclarado (Del Boca), consultoría tecnológica declarada (Dutto), unipersonal tiempo-crítico (Bruzzo).
**Archivos:**
- `funnel/leads/new/borrador-2026-08-25.jsonl` — 5 leads
- `funnel/reportes/2026-08-25.md` — reporte completo
**Total acumulado borrador:** ~370 leads (74 corridas)
**Hitos:** Armando & Asociados (54 años, CPCE mat. 21-00005-0 de los primeros en Córdoba, Av. Colón 172), Estevez y Asociados (30+ años ex-firmas internacionales, tableros de control como servicio, 4 socios), Del Boca (perfil doble contable+productor de bolsa, autodescripción "proactivo y actualizado"), Dutto & Asociados (30+ años, consultoría tecnológica declarada explícita, CUIT sociedad), Bruzzo (unipersonal Av. Colón con Gmail propio).
**Gotchas nuevos:** Dutto & Asociados: ZoomInfo mostraba tel "+44 3424552682" (UK) — posible data quality issue; email administracion@duttoyasociados.com.ar confirmado por patrón de dominio y CUIT 30-70777611-7 en cuitonline.com como "Ciudad De Cordoba". DIFERENTE de "Estudio Dutto SF" (Santa Fe, director Martín Dutto, UNL, documentado 2026-06-16). Pool Córdoba Capital: agotado en fuentes web estándar — próxima corrida requiere CPCE Córdoba directorio matrícula o LinkedIn.
**Próximas corridas:** Córdoba Capital 10ª wave (vía CPCE Córdoba — buscar Weissbein por mat.10-09765-8 directo, Ariccio vía CPCE/LinkedIn, MDV Av. Rafael Núñez 4775) / Mendoza Capital 4ª wave (Codina vía CPCEMZA/tel, Herrera & Ontivero vía CPCEMZA/tel, Rivarola & Rivarola cuando sitio activo) / Tucumán Capital 5ª wave (Moreno San Martín 891 + Comba Salta 78 vía CPCE Tucumán).

## Corrida anterior (2026-08-08)
**Fecha:** 2026-08-08 | **Corrida:** 57 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables/impositivos — **Rosario, Santa Fe (2ª wave)** (~1.4M hab)
**Cupo usado:** 5 leads
**Leads encontrados:** 5 (todos con email)
**Leads descartados:** 0 por La Pampa. La Plata 5ª wave descartada por pool exhausto (sitios caídos, leads ya prospectados, sin email accesible). Pivot a Rosario 2ª wave.
**Emails escritos:** 5/5 ✅
**Sin email:** 0
**Email status:** 4 verified_domain (Addoumie & Tomé, ACIF, LESA, CPB) + 1 found_gmail (Guastella)
**CRM:** 5/5 × HTTP 200 confirmado (IDs 189–193)
**Disparador:** Automatización de flujos contables — casos reales en producción (Larrañaga y Asociados).
**Archivos:**
- `funnel/leads/new/borrador-2026-08-08.jsonl` — 5 leads
- `funnel/reportes/2026-08-08.md` — reporte completo
- `funnel/estrategia/2026-08-08.md` — briefing COO
**Total acumulado borrador:** ~285 leads (57 corridas)
**Hitos:** Rosario 2ª wave completada. Guastella & Asoc. pre-identificado (17/06/2026) finalmente prospectado. La Plata pausada (pool exhausto).
**Próximas corridas:** Rosario 3ª wave (8–10 corridas disponibles) / Córdoba Capital 5ª wave (Macario, MDV, Castaño via CPCE) / MdP 5ª wave (cuando Terreu/BC/CIR activos).

## Corrida anterior (2026-08-07)
**Fecha:** 2026-08-07 | **Corrida:** 56 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables/impositivos — **Córdoba Capital (4ª wave)**
**Cupo usado:** 5 leads. **Emails escritos:** 4/5. **Total acumulado:** ~280 leads (56 corridas).

## Corrida anterior (2026-08-06)
**Fecha:** 2026-08-06 | **Corrida:** 55 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables/impositivos — **Córdoba Capital (3ª wave)**
**Cupo usado:** 5 leads. **Emails escritos:** 5/5. **Total acumulado:** ~275 leads (55 corridas).

## Corrida anterior (2026-08-05)
**Fecha:** 2026-08-05 | **Corrida:** 54 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables/impositivos — **La Plata (4ª wave)**
**Cupo usado:** 5 leads. **Emails escritos:** 3/5. **Total acumulado:** ~270 leads (54 corridas).

## Corrida anterior (2026-08-04)
**Fecha:** 2026-08-04 | **Corrida:** 53 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables/impositivos — **Mar del Plata (4ª wave)**
**Cupo usado:** 5 leads. **Emails escritos:** 5/5. **Total acumulado:** ~265 leads (53 corridas).

## Corrida anterior (2026-08-03)
**Fecha:** 2026-08-03 | **Corrida:** 52 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables/impositivos — **La Plata (3ª wave)**
**Cupo usado:** 5 leads. **Emails escritos:** 5/5. **Total acumulado:** ~260 leads (52 corridas).

## Corrida anterior (2026-08-01)
**Fecha:** 2026-08-01 | **Corrida:** 51 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables/impositivos — **La Plata (2ª wave)**
**Cupo usado:** 5 leads. **Emails escritos:** 5/5. **Total acumulado:** ~255 leads (51 corridas).

## Corrida anterior (2026-07-31)
**Fecha:** 2026-07-31 | **Corrida:** 50 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables/impositivos — **Mar del Plata (3ª wave)**
**Cupo usado:** 5 leads. **Emails escritos:** 5/5. **Total acumulado:** ~250 leads (50 corridas).

## Corrida anterior (2026-07-21)
**Fecha:** 2026-07-21 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables/impositivos — **Mar del Plata (2ª wave, Buenos Aires)** (~650k hab)
**Leads cargados:** 5/5 × HTTP 200. **Emails escritos:** 5/5. **Total acumulado:** 205 leads (41 corridas).

## Corrida anterior (2026-07-19)
**Fecha:** 2026-07-19 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables/impositivos — **Mercedes (Buenos Aires, PBA Oeste)** (primera incursión — ~75k hab) + **Reconquista (Santa Fe, norte santafesino)** (primera incursión — ~80k hab)
**Cupo usado:** 5 leads
**Leads encontrados:** 7 (candidatos evaluados)
**Leads descartados:** 2 (SAIPE Reconquista — misma empresa ya en Contactos desde 06-28; García Víctor — inferred + sitio 503)
**Emails escritos:** 3 (Virili ✅ dominio, Gianneschi ✅ Hotmail/Gmail, Vallese ✅ inferred)
**Sin email:** 2 (Gorosterrazú y Lagos → cargados como 'nuevo')
**Email status:** 1 verified_domain (Virili contable-rqta@estudionortevirili.com.ar), 1 verified_gmail (Gianneschi anagianneschi@hotmail.com), 1 inferred (Vallese info@estudiovallese.com.ar)
**Disparador:** Prórroga DDJJ Ganancias/Bienes Personales período 2025 hasta 27/07/2026 (RG ARCA 5851/2026) — quedan **8 días**.
**Archivos:**
- `funnel/leads/new/borrador-2026-07-19.jsonl` — 5 leads
- `funnel/reportes/2026-07-19.md` — reporte completo
**Total acumulado borrador:** 195 leads (39 corridas)
**Hitos:** Mercedes (BA, PBA Oeste) inaugurada ✓. Reconquista (SF norte) inaugurada ✓. SF interior norte abierto (Rafaela ✓, Venado Tuerto ✓, Reconquista ✓). Candidatos ⭐: Virili (multi-sede Reconquista+Calchaquí), Vallese (50 años+multi-sede Mercedes/CABA). Pendientes Mercedes: Gorosterrazú + Lagos (CPBA dlgmercedes@cpba.com.ar para emails). Pendientes Reconquista: García Víctor (vgarciayasociados.com.ar, cuando el sitio vuelva), otros en licuo.com.ar/reconquista.
**Próximo bloqueante:** Activar `OUTREACH_ENABLED=true` + warm-up. **ALERTA TIMING CRÍTICA:** quedan 8 días para el 27/07/2026. Con 195 leads en Contactos (≥165 con email válido).

## Corrida anterior (2026-07-18)
**Fecha:** 2026-07-18 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables/impositivos — **Azul (Buenos Aires, PBA centro-sur)** (primera incursión — ~65k hab) + **Chascomús (Buenos Aires, PBA)** (primera incursión — ~45k hab)
**Cupo usado:** 5 leads
**Leads encontrados:** 7 (candidatos evaluados)
**Leads descartados:** 2 (Chiacchio y Gil Chascomús — sin email ni web; Bianchini Azul — solo Facebook, sin email accesible)
**Emails escritos:** 3 (López ✅ dominio, Tártara ✅ Gmail, Benítez & Cacciabue ✅ Gmail)
**Sin email:** 2 (Wilson & Marina y Humarán → cargados como 'nuevo')
**Email status:** 1 verified_domain (López info@estudiocontablelopez.com.ar), 2 verified_gmail (Tártara jorgetartara@gmail.com, Benítez & Cacciabue estudiocontable.2019@gmail.com)
**Disparador:** Prórroga DDJJ Ganancias/Bienes Personales período 2025 hasta 27/07/2026 (RG ARCA 5851/2026) — quedan **9 días**.
**Archivos:**
- `funnel/leads/new/borrador-2026-07-18.jsonl` — 5 leads
- `funnel/reportes/2026-07-18.md` — reporte completo
**Total acumulado borrador:** 190 leads (38 corridas)
**Hitos:** Azul (PBA centro-sur) inaugurado ✓. Chascomús (PBA, zona turístico-agro) inaugurado ✓. Candidatos ⭐: López (multi-sede Azul+Tandil+CABA, ángulo multiplicador). Pendientes Azul: Ferreyra-Schwerdt, Bianchini, Mayer, Frangi — CPBA delegación Azul para emails. Pendientes Chascomús: Humarán (WhatsApp +54 2241534650, sin email), Wilson & Marina (@estudio_wilsonmarina), Chiacchio y Gil — CPBA Chascomús dlgchascomus@cpba.com.ar.
**Próximo bloqueante:** Activar `OUTREACH_ENABLED=true` + warm-up. **ALERTA TIMING CRÍTICA:** quedan 9 días para el 27/07/2026. Con 190 leads en Contactos (≥163 con email válido).

## Corrida anterior (2026-07-17)
**Fecha:** 2026-07-17 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables/impositivos — **Villa Carlos Paz (Córdoba, Valle de Punilla)** (primera incursión — ~80k hab) + **Tres Arroyos (Buenos Aires, PBA Sur)** (primera incursión — ~60k hab)
**Cupo usado:** 5 leads
**Leads encontrados:** 7 (candidatos evaluados)
**Leads descartados:** 2 (Ferrari Tres Arroyos — DNS caído + sin email; Prado Tres Arroyos — sitio 503 + sin email)
**Emails escritos:** 3 (Costas ✅ dominio, Di Giácomo ✅ dominio, Colombo ✅ Gmail)
**Sin email:** 2 (Gallara y Penci → cargados como 'nuevo')
**Email status:** 2 verified_domain (Costas consultas@estudiocostas.com, Di Giácomo administracion@estudiodigiacomo.com), 1 verified_gmail (Colombo estudiocontable.colomboji@gmail.com)
**Disparador:** Prórroga DDJJ Ganancias/Bienes Personales período 2025 hasta 27/07/2026 (RG ARCA 5851/2026) — quedan 10 días.
**Archivos:**
- `funnel/leads/new/borrador-2026-07-17.jsonl` — 5 leads
- `funnel/reportes/2026-07-17.md` — reporte completo
**Total acumulado borrador:** 185 leads (37 corridas)
**Hitos:** Villa Carlos Paz (Córdoba, Valle de Punilla) inaugurado ✓. Tres Arroyos (PBA Sur, zona agro) inaugurado ✓.

## Corrida anterior (2026-07-16)
**Fecha:** 2026-07-16 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables/impositivos — **Chivilcoy (PBA Oeste)** (primera incursión — ~75k hab) + **San Francisco, Córdoba** (primera incursión — ~65k hab)
**Cupo usado:** 5 leads
**Leads encontrados:** 7 (candidatos)
**Leads descartados:** 2 (Giaccone Chivilcoy — Gmail + negocio dual; Novara San Francisco — sin nombre titular)
**Emails escritos:** 5 (Silvina Ruaro ✅ dominio, Quintana ✅ dominio, Deusebio & Ferreyra ✅ dominio, Amé & Cravero ✅ dominio, Anit & Asociados ✅ dominio)
**Sin email:** 0
**Email status:** 5 verified_domain (Ruaro contacto@silvinaruaroyasociados.com.ar, Quintana estudio@jquintana.com.ar, Deusebio info@ccontable.com.ar, Amé & Cravero hola@ameycravero.com.ar, Anit info@anityasociados.com)
**Disparador:** Prórroga DDJJ Ganancias/Bienes Personales período 2025 hasta 27/07/2026 (RG ARCA 5851/2026) — quedan **11 días**.
**Archivos:**
- `funnel/leads/new/borrador-2026-07-16.jsonl` — 5 leads
- `funnel/reportes/2026-07-16.md` — reporte completo
**Total acumulado borrador:** 180 leads (36 corridas)
**Hitos:** Chivilcoy (PBA Oeste) inaugurado ✓. San Francisco (Córdoba interior) inaugurado ✓. Candidatos ⭐: Silvina Ruaro (3 sedes, ángulo multi-sede), Anit & Asociados (150+ clientes, 2 ciudades, bureau dual), Amé & Cravero (40+ años, ~10 empleados). Pendientes Chivilcoy: Giaccone (Gmail, corrida futura), otros en licuo.com.ar/chivilcoy. Pendientes San Francisco: Novara (administracion@estudionovara.com), Caula (DNS caído hoy, 30+ años, Bv. Buenos Aires 143).
**Próximo bloqueante:** Activar `OUTREACH_ENABLED=true` + warm-up. **ALERTA TIMING CRÍTICA:** quedan 11 días para el 27/07/2026. Con 180 leads en Contactos (≥160 con email válido).

## Corrida anterior (2026-07-15)
**Fecha:** 2026-07-15 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables/impositivos — **Luján (PBA Oeste)** (primera incursión — ~100k hab) + **San Pedro (PBA Norte)** (primera incursión — ~65k hab)
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads descartados:** 1 (Brady Luján — email solo vía LinkedIn, sitio caído; 2ª vuelta pendiente); 1 (Geoghegan & Solimano San Pedro — caso judicial lavado de activos)
**Emails escritos:** 5 (Chiaramonte & Sánchez ✅ dominio, Fabián Martínez ✅ dominio, Zucchi ✅ dominio nominativo, Daniel Pereyra ✅ dominio, Mora & Peirano ✅ Gmail)
**Sin email:** 0
**Email status:** 4 verified_domain (Chiaramonte info@chiaramontesanchez.com.ar, Martínez oficina@fabianmartinez.com.ar, Zucchi mzucchi@zucchiasociados.com.ar, Pereyra contacto@estudiopereyra.com), 1 verified_gmail (Mora & Peirano morapeirano.contadores@gmail.com)
**Disparador:** Prórroga DDJJ Ganancias/Bienes Personales período 2025 hasta 27/07/2026 (RG ARCA 5851/2026) — quedan **12 días**.
**Archivos:**
- `funnel/leads/new/borrador-2026-07-15.jsonl` — 5 leads
- `funnel/reportes/2026-07-15.md` — reporte completo
**Total acumulado borrador:** 175 leads (35 corridas)
**Hitos:** Luján (PBA Oeste) inaugurado ✓. San Pedro (PBA Norte) inaugurado ✓. Candidatos ⭐: Zucchi & Asociados (Luján, MercadoLibre Certified Partner, tech adopter), Mora & Peirano (San Pedro, Xubio implementadora = ángulo "ya usás Xubio, OPTIMIZAR es lo que viene"). Pendientes Luján: Brady (2ª vuelta cuando sitio vuelva), Bertaina (503), Castiglia (503). Pendientes San Pedro: Brady (2ª vuelta), Pelluchon (Instagram), Martínez-Cortasa (sin email).
**Próximo bloqueante:** Activar `OUTREACH_ENABLED=true` + warm-up. **ALERTA TIMING CRÍTICA:** quedan 12 días para el 27/07/2026. Con 175 leads en Contactos (≥155 con email válido).

## Corrida anterior (2026-07-14)
**Fecha:** 2026-07-14 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables/impositivos — **Ituzaingó (GBA Oeste)** (primera incursión — ~170k hab) + **Zárate (BA Norte)** (primera incursión — ~120k hab) + **Campana (BA Norte)** (primera incursión — ~110k hab)
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads descartados:** 1 (CUSANO — dominio no resuelve, email inválido); 1 (Morales & Asoc. — La Matanza ya cubierta)
**Emails escritos:** 5 (G&G ✅ dominio, Alba ✅ dominio, Losinno ✅ dominio nominativo, Romano ✅ Arnet, Croca ✅ dominio)
**Sin email:** 0
**Email status:** 4 verified_domain (G&G contacto@gyg-estudiocontable.com.ar, Alba info@estudiocontablealba.com.ar, Losinno mlosinno@lbycia.com.ar, Croca info@croca-consultores.com), 1 verified_arnet (Romano estudiocontable.romano@arnet.com.ar)
**Disparador:** Prórroga DDJJ Ganancias/Bienes Personales período 2025 hasta 27/07/2026 (RG ARCA 5851/2026) — quedan **13 días**.
**Archivos:**
- `funnel/leads/new/borrador-2026-07-14.jsonl` — 5 leads
- `funnel/reportes/2026-07-14.md` — reporte completo
**Total acumulado borrador:** 170 leads (34 corridas)
**Hitos:** Ituzaingó (GBA Oeste) inaugurado ✓. Zárate (BA Norte) inaugurado ✓. Campana (BA Norte) inaugurado ✓. GBA: 25 municipios cubiertos. Candidatos ⭐: Losinno Blanco y Cía (Zárate, 47 años, red 4 ciudades, email nominativo socio), Croca Consultores (Campana, 30 años, triple especialización tributaria UBA). Pendientes Ituzaingó: INGO Contable (tel only), RR Estudio (Facebook). Pendientes Zárate: Tuculet, Bondari, Almada (sitio caído). Pendientes Campana: Barutta, Rodriguez (arnet), Paniagua (arnet).
**Próximo bloqueante:** Activar `OUTREACH_ENABLED=true` + warm-up. **ALERTA TIMING CRÍTICA:** quedan 13 días para el 27/07/2026. Con 170 leads en Contactos (≥150 con email válido).

## Gotchas descubiertos (continuación — 2026-07-16)
- [2026-07-16] Silvina Ruaro & Asociados (Chivilcoy, 20+ años, 3 sedes): Silvina Ruaro, titular. contacto@silvinaruaroyasociados.com.ar (dominio propio, verificado). Único estudio del programa con 3 sedes activas simultáneas en mercados distintos (Chivilcoy, Moquehuá, CABA). Cartera: agropecuarias, exportadoras, metalúrgicas, lácteas, construcción. Ángulo multi-sede diferenciado ⭐⭐. Candidata prioritaria para primer envío en Chivilcoy.
- [2026-07-16] Quintana & Asociados (Chivilcoy, Alvear 167): inicial J. Quintana, nombre completo no publicado. estudio@jquintana.com.ar (dominio propio — email consistente en 2 fuentes; sitio DNS caído hoy). Activo en redes (@estudio_contable_quintana). Investigar nombre completo vía CPBA delegación Chivilcoy en corrida futura.
- [2026-07-16] Giaccone Contadores y Seguros (Chivilcoy, 25 de Mayo 75): Manuel S. Giaccone. giacconecontadores@gmail.com (Gmail, verificado en blogspot). Operación dual contable + seguros ATM. Descartado hoy por Gmail + menor fit ICP. Candidato para corrida futura si se confirma nombre de socio y se busca email de dominio.
- [2026-07-16] Consultora Contable / Deusebio & Ferreyra (San Francisco, Córdoba, 20+ años): Cr. Gabriel Néstor Deusebio + Cr. Matías Néstor Ferreyra. info@ccontable.com.ar (dominio propio, verificado). Oficinas en Cabrera 1820 PA y Colón 772. Cartera: agropecuario, industrial, comercial. Primer estudio de San Francisco con socios completamente identificados. Candidato ⭐ primer envío en San Francisco.
- [2026-07-16] Amé & Cravero Consultores (San Francisco, 40+ años, ~10 empleados): socios fundadores no publican nombres en web. hola@ameycravero.com.ar (dominio propio, verificado). Pje. Zanichelli 1871. Una de las firmas más consolidadas de SF. Perfil ROI exacto para OPTIMIZAR: volumen suficiente sin IT corporativo. Investigar nombres de socios en corrida futura.
- [2026-07-16] Anit & Asociados / Bureau Jurídico Contable (San Francisco + Rafaela): Dr. Rafael Anit (fundador). info@anityasociados.com (dominio propio, verificado). 150+ clientes activos, 2 ciudades, 4.000+ casos legales resueltos. Primer bureau jurídico-contable bi-ciudad del programa fuera de GBA. Perfil cercano a Simesen de Bielke (Salta). Candidato ⭐⭐ para primer envío en San Francisco.
- [2026-07-16] Estudio Novara (San Francisco, General Paz 304): administracion@estudionovara.com (dominio propio, verificado). Sin nombre de titular publicado. Descartado hoy — candidato para corrida futura cuando se identifique el titular (CPCE Córdoba delegación San Francisco o LinkedIn).
- [2026-07-16] Estudio Caula (San Francisco, Bv. Buenos Aires 143, 30+ años): estudiocontablecaula.com — DNS no resolvió durante la corrida. Candidato ⭐ para corrida futura cuando el sitio esté accesible.
- [2026-07-16] **Chivilcoy (PBA Oeste, ~75k hab):** primera incursión exitosa. Hub agroindustrial con buena presencia digital de estudios contables. Fuentes efectivas: Google + sitios propios + Facebook. Capacidad 5+ corridas adicionales. Candidatos pendientes: Giaccone (Gmail — buscar dominio propio), otros en licuo.com.ar/chivilcoy, CPBA delegación Chivilcoy para nombres de socios.
- [2026-07-16] **San Francisco, Córdoba (~65k hab):** primera incursión muy rica — 4 estudios con dominio propio verificado en una sola corrida. Pool adicional para 3-4 corridas más sin repetir. Hub industrial y agroindustrial con baja exposición a propuestas tech.
- [2026-07-16] **HITO: 180 leads en borrador (36 corridas).** Chivilcoy (PBA Oeste) inaugurado ✓. San Francisco (Córdoba interior) inaugurado ✓. Córdoba interior: Río Cuarto ✓, Villa María ✓, San Francisco ✓.
- [2026-07-16] **ALERTA TIMING MÁXIMA (11 días):** el vencimiento RG ARCA 5851/2026 (27/07/2026) está a 11 días. Con 180 leads en Contactos (≥160 con email válido), urgencia máxima para activar `OUTREACH_ENABLED=true`.

## Gotchas descubiertos (continuación — 2026-07-15)
- [2026-07-15] Chiaramonte & Sánchez (Luján, Lamadrid 766): socios Chiaramonte y Sánchez (nombres no publicados). Email info@chiaramontesanchez.com.ar (dominio propio, verificado). Servicio inusual: "tecnología aplicada a la gestión" y capacitación in-company. Candidato ⭐ por sensibilidad tech. Investigar nombres de socios vía CPBA delegación Luján en corrida futura.
- [2026-07-15] Fabián Martínez (Luján, fundado 1994, 30 años): Cr. Fabián Martínez, Las Catalpas 1798, Jauregui – Luján (CP 6706). Email oficina@fabianmartinez.com.ar (dominio propio, verificado). Cartera diversa: fideicomisos, comercio exterior, reintegros IVA exportación, consorcios — alta complejidad manual. 30 años de trayectoria.
- [2026-07-15] Zucchi & Asociados (Luján, Rawson 1285): Raúl Osvaldo Zucchi. Email nominativo mzucchi@zucchiasociados.com.ar (dominio propio, verificado). MercadoLibre Certified Partner + consultoría para empresas de logística = perfil tech-forward único en el programa hasta ahora. Candidato ⭐⭐ — adoptador temprano ideal para OPTIMIZAR. Ángulo: "ya asesorás ecommerce y logística, automatizar el propio estudio es el paso obvio".
- [2026-07-15] Estudio Brady (Luján, fundado 1971 — 45 años): Edmundo Brady (fundador) + Federico Brady + José Francisco Brady (multigeneracional). Lavalle 316, Luján. Email info@estudiobrady.com verificado solo en LinkedIn oficial (sitio web propio caído hoy). PENDIENTE para 2ª vuelta — verificar sitio antes del envío real. Candidato ⭐ cuando sitio vuelva.
- [2026-07-15] Bertaina & Asociados (Luján, Ituzaingó 304, 50+ años): sitio estudiobertaina.com.ar devuelve 503 hoy. Email no verificado. Candidato ⭐ para corrida futura — 50+ años = cartera muy madura. Investigar email vía CPBA delegación Luján.
- [2026-07-15] Estudio Castiglia (Luján, Mariano Moreno 769): Miguel Ángel Castiglia (CP). Sitio estudiocastiglia.com.ar caído 503 hoy. Tel: (02323) 42-6110. Candidato para corrida futura.
- [2026-07-15] **Luján (PBA Oeste, ~100k hab):** primera incursión exitosa. Hub religioso-turístico-comercial con buena presencia digital de estudios. Fuentes efectivas: búsqueda Google + LinkedIn + sitios propios. Capacidad 5+ corridas adicionales. Fuentes para próximas corridas: licuo.com.ar/lujan, CPBA delegación Luján.
- [2026-07-15] Estudio Daniel Pereyra (San Pedro, fundado 1989 — 37 años): Cr. Daniel R. Pereyra + Cr. Daniel Pereyra (h). Uruguay 945, San Pedro (B2930). Email contacto@estudiopereyra.com (dominio propio, verificado vía Google index — sitio 503 intermitente pero activo). Multigeneracional. Primer estudio de San Pedro en el programa. Candidato ⭐ primer envío en San Pedro.
- [2026-07-15] Mora & Peirano Contadores (San Pedro, Quiroga 495): Cr. Lucía Soledad Mora + Peirano. Email morapeirano.contadores@gmail.com (Gmail, verificado en perfil Xubio y directorios múltiples). Lucía Mora es implementadora certificada Xubio. Candidata ⭐⭐ — perfil de adoptadora temprana idéntico a Rojas Naser (Jujuy). Ángulo diferenciado: "ya usás Xubio, OPTIMIZAR es la capa de automatización que le sigue".
- [2026-07-15] Geoghegan & Solimano (San Pedro, Rivadavia 710): DESCARTADO por riesgo reputacional. Socios Pablo Geoghegan y Rodolfo Solimano procesados judicialmente por lavado de activos (caso Solmi, según La Opinión Semanario de San Pedro). Sitio estgeoso.com.ar no resuelve. NO contactar.
- [2026-07-15] **San Pedro (PBA Norte, ~65k hab):** primera incursión exitosa. Ciudad agroindustrial sobre el río Paraná (BA Norte). Baja exposición tech = diferenciador real. Candidatos pendientes: PELLUCHON & Asociados (Mario Pelluchon, Mitre 1260/1262 — solo Instagram @pelluchon_y_asociados), Fariña María Guadalupe (Mitre 331, tel (03329) 42-5444), Sposito Silvia (Sarmiento 662), Martínez-Cortasa (Obligado 360). Fuentes: puntoclick.com.ar/san-pedro, licuo.com.ar/san-pedro, CPBA delegación San Pedro. Capacidad 5+ corridas.
- [2026-07-15] **HITO: 175 leads en borrador (35 corridas).** Luján (PBA Oeste) inaugurado ✓. San Pedro (PBA Norte) inaugurado ✓.
- [2026-07-15] **ALERTA TIMING MÁXIMA (12 días):** el vencimiento RG ARCA 5851/2026 (27/07/2026) está a 12 días. Con 175 leads en Contactos (≥155 con email válido), urgencia máxima para activar `OUTREACH_ENABLED=true`.
- [2026-07-15] Corridas borrador completadas: actualización en sistema — **35 corridas, 175 leads**. Estado del sistema: se agrega a la lista 15/07 (Luján PBA Oeste / San Pedro PBA Norte).

## Gotchas descubiertos (continuación — 2026-07-14)
- [2026-07-14] G&G Estudio Contable (Ituzaingó, 15+ años): Cdra. Sonia Elena Gimenez + Lic. Marcelo Giles (Comercio Internacional) + Lic. Camila Gimenez (RRHH). Costa Rica 682, Ituzaingó. Email contacto@gyg-estudiocontable.com.ar (dominio propio, verificado vía sitio). Equipo interdisciplinario poco común → ángulo "tu cartera tiene liquidaciones más complejas que el estudio promedio". Candidata ⭐ primera incursión Ituzaingó.
- [2026-07-14] Estudio Contable Alba (Castelar/Ituzaingó): info@estudiocontablealba.com.ar (dominio propio, verificado). Álvarez Jonte 2095, Castelar. Especialización en fideicomisos inmobiliarios y constructoras. Cubre Ituzaingó, Morón, Merlo, Moreno, San Antonio de Padua. Nombre del titular no publicado.
- [2026-07-14] CUSANO (Ituzaingó): DESCARTADO. Dominio estudiocusano.com no resuelve (NXDOMAIN verificado). Email info@estudiocusano.com que aparecía en snippets de Google era inferido por motores de directorios, no verificado. Webnode original caído.
- [2026-07-14] Losinno Blanco y Cía (Zárate, desde mayo 1978 — 47 años): Dr. Mario A. Losinno + Dr. Roberto J. Blanco + Dr. Rodrigo H. Blanco. Bolívar 691, Zárate. Email nominativo mlosinno@lbycia.com.ar (dominio propio, verificado vía página de contactos del estudio). Red de corresponsales: San Isidro, Mercedes, La Plata, CABA. Sindicatura concursal. Candidato ⭐⭐ primera incursión Zárate.
- [2026-07-14] Croca Consultores (Campana, fundado 1994 — 30 años): Dr. Carlos Roca, triple especialización UBA (Tributación, Derecho Tributario, Derecho Penal Tributario), docente y autor. info@croca-consultores.com (dominio propio, verificado). Belgrano 545 Piso 1, Campana + segunda sede Arenales 3435, CABA. Perfil tributario diferenciado. Candidato ⭐ primera incursión Campana.
- [2026-07-14] Estudio Romano (Campana): Mónica Romano, Pueyrredón 422, Campana. Email Arnet: estudiocontable.romano@arnet.com.ar (verificado en encampana.com). Arnet = ISP Telecom Argentina, frecuente en profesionales establecidos del interior desde los 2000s. Buena deliverability histórica.
- [2026-07-14] **encampana.com/guia.php?mw=listar_items&gid=6:** Directorio oficial de la ciudad de Campana con nombre del titular, dirección, teléfono y EMAIL publicados para cada contador. Fuente de alta confiabilidad para corridas futuras en Campana. Tiene 9 registros totales (muestra 5 por página).
- [2026-07-14] **Ituzaingó (GBA Oeste, ~170k hab):** primera incursión. Capacidad 5+ corridas adicionales. Candidatos pendientes: INGO CONTABLE (Avellaneda 1264 — solo tel 1156986941), RR Estudio Contable (@rodriguezramirezestudio Facebook), Cámpora y Asoc. (Bartolomé Mitre 1712, Castelar). CPBA delegación Morón es la fuente para estudios sin web.
- [2026-07-14] **Zárate (BA Norte, ~120k hab):** primera incursión exitosa con lead estrella (Losinno). Candidatos pendientes: Tuculet & Asoc. (Gral. Roca 15, sin email), Bondari y Asoc. (Lavalle 90, sin email), Almada Jorge (San Martín 338 — sitio caído). CPBA delegación Zárate como fuente. Capacidad 5+ corridas.
- [2026-07-14] **Campana (BA Norte, ~110k hab):** primera incursión exitosa con dos leads de calidad. Corredor petroquímico = ángulo diferencial (TecPetrol, Tenaris, Esso → PyMEs proveedoras con cartera fiscal compleja). Candidatos pendientes: Dr. Gustavo Barutta (Av. Mitre 917, sin email verificado), Victor Hugo Rodriguez (Sarmiento 319, v.rodriguez@arnet.com.ar — directorio), Paniagua (ppaniagua@arnet.com.ar). Capacidad 5+ corridas.
- [2026-07-14] **HITO: 170 leads en borrador (34 corridas).** Ituzaingó (GBA Oeste) inaugurado ✓. Zárate (BA Norte) inaugurado ✓. Campana (BA Norte) inaugurado ✓. GBA: 25 municipios cubiertos.
- [2026-07-14] **ALERTA TIMING MÁXIMA (13 días):** el vencimiento RG ARCA 5851/2026 (27/07/2026) está a 13 días. Con 170 leads en Contactos (≥150 con email válido), urgencia máxima para activar `OUTREACH_ENABLED=true`.

## Corrida anterior (2026-07-13)
**Fecha:** 2026-07-13 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables/impositivos — **Almirante Brown / Adrogué (GBA Sur)** (primera incursión — ~570k hab) + **Esteban Echeverría / Monte Grande + Canning (GBA Sur)** (primera incursión — ~300k hab)
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads descartados:** 0 (ninguno en La Pampa; sin duplicados)
**Emails escritos:** 4 (LGL ✅ dominio propio, Heimer ✅ dominio propio, AEICON ✅ Gmail, Giménez y Barroso ✅ Gmail)
**Sin email:** 1 (Savino y Paradiso — not_found)
**Email status:** 2 verified_domain (LGL contacto@estudiolgl.com.ar, Heimer consultas@heimeryasociados.com.ar), 2 verified_gmail (AEICON estudiocbleimpos@gmail.com, Giménez y Barroso estudiogimenezbarroso@gmail.com), 1 not_found (Savino y Paradiso)
**Disparador:** Prórroga DDJJ Ganancias/Bienes Personales período 2025 hasta 27/07/2026 (RG ARCA 5851/2026) — quedan **14 días**.
**Archivos:**
- `funnel/leads/new/borrador-2026-07-13.jsonl` — 5 leads
- `funnel/reportes/2026-07-13.md` — reporte completo
**Total acumulado borrador:** 165 leads (33 corridas)
**Hitos:** Almirante Brown (GBA Sur) inaugurado ✓ (~570k hab, el más poblado del GBA Sur). Esteban Echeverría (GBA Sur) inaugurado ✓. GBA: 24 municipios cubiertos. Candidata ⭐: Leandra Gabriela Lizondo / Estudio LGL (Adrogué, dominio propio). Pendientes Almirante Brown: Gabiño Falasco (Burzaco), Savino y Paradiso (20+ años multi-sede, buscar email). Pendientes Esteban Echeverría: nombre titular Heimer, nombre AEICON.
**Próximo bloqueante:** Activar `OUTREACH_ENABLED=true` + warm-up. **ALERTA TIMING CRÍTICA:** quedan 14 días para el 27/07/2026. Con 165 leads en Contactos (≥145 con email válido).

## Gotchas descubiertos (continuación — 2026-07-13)
- [2026-07-13] Estudio LGL (Adrogué, Almirante Brown): Cdra. Leandra Gabriela Lizondo. Email contacto@estudiolgl.com.ar (dominio propio, verificado vía página /contable.html). Tel: (11) 4294-7345. Servicios: estados contables RT, auditorías externas, impositivo, previsional, outsourcing. Presencia Facebook @estudiolgl e Instagram @lglestudiocontable. Candidata ⭐ primera incursión Almirante Brown.
- [2026-07-13] Savino y Paradiso Contadores Públicos (Adrogué, 20+ años): Cdra. Cynthia Savino (titular). spcontadorespublicos.com. Multi-sede: Adrogué (Drumond 992, central), CABA, Canning, San Vicente, Mar del Plata. Servicios: impuestos, auditoría, CECO exterior, PyMEs, outsourcing, seguros. 493 reseñas, 4.0 estrellas. Sin email público en web ni directorios. Buscar vía formulario web o LinkedIn en corrida futura. Alta calidad de perfil ⭐ pero sin canal de email disponible hoy.
- [2026-07-13] Heimer y Asociados (Monte Grande, Esteban Echeverría): Email consultas@heimeryasociados.com.ar (dominio propio, verificado vía Cylex). Tel: 11 2627-3913. General Lavalle 273, Monte Grande. Blog técnico activo sobre inversiones financieras y tratamiento impositivo. Nombre del socio "Heimer" no publicado — investigar vía CPBA o LinkedIn en corrida futura. Candidato ⭐ primera incursión Esteban Echeverría.
- [2026-07-13] AEICON Estudio Contable (Monte Grande, San Martín 784): email estudiocbleimpos@gmail.com (Gmail, verificado vía Cylex). Tel: +54 11 4296-6931. Servicios: contable, impositivo, laboral, constitución de sociedades. Facebook @estudioaeicon activo. Nombre del titular no publicado — AEICON probablemente son iniciales del titular. Investigar en corrida futura vía Facebook.
- [2026-07-13] Giménez y Barroso (Canning, Esteban Echeverría): Email estudiogimenezbarroso@gmail.com (Gmail). Mariano Castex 468, 3°B, Canning. Cobertura 30km zona sur (Canning, Ezeiza, Monte Grande, San Vicente, Luis Guillón). Socios: Cdor. Barroso y Lic. Giménez (nombres completos no publicados). Sitio: estudiogimenezybarroso.com.ar. Primer estudio de Canning en el programa.
- [2026-07-13] **Almirante Brown (GBA Sur, ~570k hab):** primera incursión exitosa. Municipio más poblado del GBA Sur. Alta densidad de estudios en Adrogué. Fuentes efectivas: PuntoClick, argentino.com.ar/adrogue, licuo.com.ar/burzaco. Candidatos pendientes: Gabiño Falasco (Facebook @contadorzonasur, buscar email), Estudio Contable MS (Amenedo 1806, Adrogué), Estudio Contable AV (Perón 151, Burzaco), Gonzalo Pereyra (Vigil 2378, Burzaco). CPBA delegación Almirante Brown como fuente para corridas futuras. Capacidad 10+ corridas.
- [2026-07-13] **Esteban Echeverría (GBA Sur, ~300k hab — Monte Grande + Canning + El Jagüel + 9 de Abril):** primera incursión exitosa con 4/5 emails encontrados (2 dominio propio). Fuentes efectivas: infoisinfo-ar.com/monte-grande, todomontegrande.com.ar (directorio local activo), Cylex. Candidatos pendientes: Estudio Contable Valeria Valentín (Monte Grande, Facebook solo), Montemurro y Asoc (Facebook @montemurroyasoc, sin email), Estudio Jurídico Contable MA (@estudiomiriamameri, Monte Grande). Capacidad 10+ corridas.
- [2026-07-13] **GBA Sur: cobertura completa del cinturón sur.** Lomas de Zamora ✓, Quilmes ✓, Avellaneda ✓, Lanús ✓, Berazategui ✓, Florencio Varela ✓, Almirante Brown ✓, Esteban Echeverría ✓. Quedan: Ezeiza (municipio chico, Canning cubre parte), Presidente Perón, San Vicente (rural). GBA: 24 municipios cubiertos.
- [2026-07-13] **HITO: 165 leads en borrador (33 corridas).** Almirante Brown ✓. Esteban Echeverría ✓. Cinturón GBA Sur casi completo.
- [2026-07-13] **ALERTA TIMING MÁXIMA (14 días):** el vencimiento RG ARCA 5851/2026 (27/07/2026) está a 14 días. Con 165 leads en Contactos (≥145 con email válido), urgencia máxima para activar `OUTREACH_ENABLED=true`.

## Corrida anterior (2026-07-12)
**Fecha:** 2026-07-12 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables/impositivos — **Florencio Varela (GBA Sur)** (primera incursión — ~490k hab) + **Berazategui (GBA Sur)** (primera incursión — ~340k hab) + **La Matanza — San Justo y Ramos Mejía (GBA Oeste)** (primera incursión — ~1.9M hab, municipio más populoso del GBA)
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads descartados:** 0 (ninguno en La Pampa; sin duplicados)
**Emails escritos:** 5 (Rosa Martin ✅ dominio propio, Scandella/P&S ✅ dominio propio, Brayotta ✅ dominio propio, Noro-Enriquez ✅ Gmail, BGP ✅ dominio propio)
**Sin email:** 0
**Email status:** 4 verified_domain (Rosa Martin info@rosamartin.com.ar, P&S contacto@estudiocontablepys.com.ar, Brayotta consultas@estudiobrayotta.com, BGP info@estudiocontablebgp.com.ar), 1 verified_gmail (Noro-Enriquez estudiocontablenoroenriquez@gmail.com)
**Disparador:** Prórroga DDJJ Ganancias/Bienes Personales período 2025 hasta 27/07/2026 (RG ARCA 5851/2026) — quedan **15 días**.
**Archivos:**
- `funnel/leads/new/borrador-2026-07-12.jsonl` — 5 leads
- `funnel/reportes/2026-07-12.md` — reporte completo
**Total acumulado borrador:** 160 leads (32 corridas)
**Hitos:** Florencio Varela (GBA Sur) inaugurado ✓. Berazategui (GBA Sur) inaugurado ✓. La Matanza (GBA Oeste) inaugurado ✓ — HITO: el municipio más poblado del GBA. GBA: 22 municipios cubiertos. Candidatos ⭐ nuevos: P&S Scandella (2 socios, 2 sedes, La Matanza), Brayotta (estudio familiar jurídico+contable, Ramos Mejía). Candidatos pendientes La Matanza: SM Estudio (15 años, sin nombre), RCG (email rranieri@ conocido, sitio caído). Pendientes Florencio Varela: Contalex/Diéguez (sitio ESERVFAIL). Pendientes Berazategui: Dr. Fiorentino, Yacopini & Marquez.
**Próximo bloqueante:** Validar calidad de los emails y activar envío real (`OUTREACH_ENABLED=true` + warm-up). **ALERTA TIMING CRÍTICA:** quedan 15 días para el 27/07/2026. Con 160 leads en Contactos (≥140 con email válido), cada día sin envío reduce la efectividad del disparador.

## Corrida anterior (2026-07-11)
**Fecha:** 2026-07-11 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables/impositivos — **San Miguel (GBA Norte)** (primera incursión — ~280k hab, Partido de San Miguel) + **Malvinas Argentinas (GBA Norte)** (primera incursión — ~320k hab, Los Polvorines)
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads descartados:** 0 (ninguno en La Pampa; sin duplicados)
**Emails escritos:** 3 (Paredes ✅ dominio propio, Santarsiero Videla ✅ dominio propio, Constantin ✅ dominio propio)
**Sin email:** 2 (Flores & García — sitio 403; Medvedev — sin email indexado)
**Email status:** 3 verified_domain (Paredes contacto@estudioparedes.com.ar, Santarsiero Videla info@santarsiero-videla.com.ar, Constantin info@estudiodgconstantin.com.ar), 2 not_found (Flores & García, Medvedev)
**Disparador:** Prórroga DDJJ Ganancias/Bienes Personales período 2025 hasta 27/07/2026 (RG ARCA 5851/2026) — quedan **16 días**.
**Archivos:**
- `funnel/leads/new/borrador-2026-07-11.jsonl` — 5 leads
- `funnel/reportes/2026-07-11.md` — reporte completo
**Total acumulado borrador:** 155 leads (31 corridas)
**Hitos:** San Miguel (GBA Norte) inaugurado ✓. Malvinas Argentinas (GBA Norte) inaugurado ✓. GBA: 19 municipios cubiertos.

## Corrida anterior (2026-07-10)
**Fecha:** 2026-07-10 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables/impositivos — **Moreno (GBA Oeste)** (primera incursión — municipio GBA Oeste, ~450k hab) + **José C. Paz (GBA Norte)** (primera incursión — corredor norte, ~300k hab)
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads descartados:** 0 (ninguno en La Pampa; ningún duplicado)
**Emails escritos:** 3 (Mancinella ✅ dominio propio, Sendros ✅ dominio propio, SMA/Arias ✅ nominativo dominio propio)
**Sin email:** 2 (Blanco — sitio 503; Arriegui JC Paz — solo Facebook)
**Email status:** 3 verified_domain (Mancinella info@estudiomancinella.com.ar, Sendros info@estudiosendros.com.ar, SMA sarias@smaestudio.com.ar), 2 not_found (Blanco, Arriegui)
**Disparador:** Prórroga DDJJ Ganancias/Bienes Personales período 2025 hasta 27/07/2026 (RG ARCA 5851/2026) — quedan **17 días**.
**Archivos:**
- `funnel/leads/new/borrador-2026-07-10.jsonl` — 5 leads
- `funnel/reportes/2026-07-10.md` — reporte completo
**Total acumulado borrador:** 150 leads (30 corridas)
**Hitos:** Moreno (GBA Oeste) inaugurado ✓. José C. Paz (GBA Norte) inaugurado ✓. GBA: 17 municipios cubiertos. **HITO: 150 leads en borrador (30 corridas)**. Candidatos pendientes Moreno: cercanooeste.com tiene más estudios, Estudio Blanco (35+ años, buscar email corrida futura). Candidatos pendientes José C. Paz: baja presencia digital, fuente recomendada CPBA delegación JC Paz. Próximos GBA sugeridos: Escobar 2ª vuelta (DAZ + Dr. Rojas + Lamota), San Isidro 2ª vuelta (SGB Contadores + Aguilar), Malvinas Argentinas, San Miguel.
**Próximo bloqueante:** Validar calidad de los emails y activar envío real (`OUTREACH_ENABLED=true` + warm-up). **ALERTA TIMING CRÍTICA:** quedan 17 días para el 27/07/2026. Con 150 leads en Contactos (≥130 con email válido), cada día sin envío reduce la efectividad del disparador.

## Corrida anterior (2026-07-09)
**Fecha:** 2026-07-09 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables/impositivos — **Hurlingham (GBA Oeste)** (primera incursión — municipio GBA Oeste, ~180k hab) + **Belén de Escobar (GBA Norte)** (primera incursión — corredor norte, ~250k hab)
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads descartados:** 0 (ninguno en La Pampa; ningún duplicado)
**Emails escritos:** 4 (Toloza ✅ personal, SNS ✅ dominio propio, Valerga ✅ personal, Bissio ✅ dominio propio)
**Sin email:** 1 (Monica Martinez — solo teléfono)
**Email status:** 2 verified_personal (Toloza tolozar@hotmail.com, Valerga leovalerga@gmail.com), 2 verified_domain (SNS contacto@estudiosns.com.ar, Bissio info@estudiobissio.com.ar), 1 not_found (Martinez)
**Disparador:** Prórroga DDJJ Ganancias/Bienes Personales período 2025 hasta 27/07/2026 (RG ARCA 5851/2026) — quedan **18 días**.
**Archivos:**
- `funnel/leads/new/borrador-2026-07-09.jsonl` — 5 leads
- `funnel/reportes/2026-07-09.md` — reporte completo
**Total acumulado borrador:** 145 leads (29 corridas)
**Hitos:** Hurlingham (GBA Oeste) inaugurado ✓. Escobar/Belén de Escobar (GBA Norte) inaugurado ✓. GBA: 15 municipios cubiertos. Candidato ⭐ nuevo: Bissio & Asociados (30+ años, 3 socios familia, atención personal directa).

## Corrida anterior (2026-07-08)
**Fecha:** 2026-07-08 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables/impositivos — **San Isidro (GBA Norte)** (primera incursión — municipio de mayor renta GBA Norte, ~350k hab) + **Pilar (GBA Norte, corredor Panamericana)** (primera incursión — hub PyMEs norte, ~270k+ hab)
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads descartados:** 0 (ninguno en La Pampa; ningún duplicado)
**Emails escritos:** 5 (todos con email y copy completo)
**Sin email:** 0
**Email status:** 5/5 verified_domain (Ghirardotti info@ggasoc.com, Madero info@estudiomadero.com, Roldán estudio@estudioroldan.net, Mastrocola info@mastrocola.com.ar, Raposo da Silva consultas@estudiordas.com.ar) — mejor corrida de calidad email: 100% dominio propio.
**Disparador:** Prórroga DDJJ Ganancias/Bienes Personales período 2025 hasta 27/07/2026 (RG ARCA 5851/2026) — quedan **19 días**.
**Archivos:**
- `funnel/leads/new/borrador-2026-07-08.jsonl` — 5 leads
- `funnel/reportes/2026-07-08.md` — reporte completo
**Total acumulado borrador:** 140 leads (28 corridas)
**Hitos:** San Isidro (GBA Norte) inaugurado ✓ — municipio de mayor renta del GBA Norte. Pilar (GBA Norte) inaugurado ✓ — corredor Panamericana. GBA: 13 municipios cubiertos. Candidatos ⭐ nuevos: Ghirardotti & Ghirardotti (60 años, 500+ clientes, red BOKS International ⭐⭐), Mastrocola (50+ profesionales, mayor estudio de Pilar ⭐). Próximos GBA sugeridos: Hurlingham (Oeste), Escobar (Norte), José C. Paz (Norte), San Isidro 2ª vuelta (SGB Contadores + Aguilar & Asoc).
**Próximo bloqueante:** Validar calidad de los emails y activar envío real (`OUTREACH_ENABLED=true` + warm-up). **ALERTA TIMING CRÍTICA:** quedan 19 días para el 27/07/2026. Con 140 leads en Contactos (≥120 con email válido), cada día sin envío reduce la efectividad del disparador.

## Gotchas descubiertos (continuación — 2026-07-09)
- [2026-07-09] Suarez Nelson Sulle & Asoc (Hurlingham, 30 años): Nelson Sulle. Delfor Díaz 1651, Hurlingham. Email contacto@estudiosns.com.ar (dominio propio, verificado en página de contacto estudiosns.com.ar). Servicios: impositivo, contable, laboral, IGJ. Cartera PyMEs + autónomos = carga máxima en julio. Candidato ⭐ primer envío en Hurlingham.
- [2026-07-09] Estudio Contable Valerga (Hurlingham, CP UBA unipersonal): Leonardo Valerga. Isabel la Católica 736, Hurlingham. Email leovalerga@gmail.com (personal, indexado en Cylex). Especialidad: impositivo, monotributo, personas físicas. Estudio unipersonal = toda la carga de julio recae sobre él. Tel: 011 5133-3010.
- [2026-07-09] Estudio Bissio & Asociados S.H. (Belén de Escobar, desde 1/3/1994): Jorge Bissio (Propietario) + Darío Bissio + Luis Bissio. Dr. Travi 230, Belén de Escobar. Email info@estudiobissio.com.ar (dominio propio, verificado). Servicios: auditoría, payroll, fiscal/impuestos, asistencia en sistemas informáticos. 30+ años con modelo de atención personal directa de socios. Candidato ⭐ primer envío en Escobar.
- [2026-07-09] **Hurlingham (GBA Oeste):** municipio compacto (~180k hab). Baja presencia digital de estudios (mayoría solo tienen teléfono). Excepciones con email/web: Toloza, SNS, Valerga. Fuentes efectivas: licuo.com.ar/hurlingham + Cylex (da email en snippets de Google aunque 403 directo). Capacidad 5+ corridas adicionales. Candidatos pendientes: Monica Martinez (buscar email CPBA), Beneguen (tel solo), Tinik (tel solo), Pantanetti (tel solo), MCR (@estudio.mcr Instagram).
- [2026-07-09] **Escobar/Belén de Escobar (GBA Norte):** municipio con presencia digital variable. Candidatos ⭐ pendientes: DAZ (info@estudiodaz.com.ar, sin titular), Dr. Alberto Rojas (Ing. Maschwitz, email inferred, web 503 hoy), Lamota (solo WhatsApp, alta calidad de sitio). Fuente valiosa: puntoclick.com.ar/empresa/[nombre] — 21 fichas individuales en Belén de Escobar. Capacidad 10+ corridas.
- [2026-07-09] **HITO: 145 leads en borrador (29 corridas).** Hurlingham (GBA Oeste) inaugurado ✓. Escobar (GBA Norte) inaugurado ✓. GBA: 15 municipios cubiertos.
- [2026-07-09] **ALERTA TIMING MÁXIMA (18 días):** el vencimiento RG ARCA 5851/2026 (27/07/2026) está a 18 días. Con 145 leads en Contactos (≥125 con email válido), urgencia máxima para activar `OUTREACH_ENABLED=true`.

## Gotchas descubiertos (continuación — 2026-07-08)
- [2026-07-08] Ghirardotti & Ghirardotti S.C. (San Isidro, desde 1967): el lead más consolidado encontrado en San Isidro. Mariano Ghirardotti (Socio Director). 500+ clientes activos en agro, tecnología, construcción, minería y energía. Miembro BOKS International (red global de firmas contables). Email info@ggasoc.com (dominio propio verificado). Primer estudio de San Isidro en el programa. Ángulo: escala multiplica ROI de automatización. Candidato ⭐⭐.
- [2026-07-08] Estudio Madero & Asociados (San Isidro, 30+ años): Ignacio A. Madero, Director. 25 de Mayo 574 Piso 2 Of. 12. Sectores: agro, real estate, industria, tecnología. Email info@estudiomadero.com (verificado). Cartera multi-sector = liquidaciones complejas en julio. Candidato ⭐.
- [2026-07-08] SGB Contadores (San Isidro, 15 años): Santiago Hernán González Bonorino (fundador, UCA + posgrado EAE Barcelona, docente UDESA). Email administracion@sgbcontadores.com.ar (dominio propio) o administracionsgb@sgbcontadores.com.ar. Segunda sede en CABA (Montevideo 1012). Perfil boutique sofisticado. Candidato ⭐ para corrida futura en San Isidro.
- [2026-07-08] Mastrocola Contadores Públicos (Pilar, desde 1994): 50+ profesionales — el mayor estudio del corredor Pilar. Andrés A. Mastrocola (fundador). Email info@mastrocola.com.ar (verificado). Outsourcing contable-impositivo-administrativo como servicio central. Escala = máximo impacto de automatización. Candidato ⭐.
- [2026-07-08] Estudio Roldán (Pilar, desde 1996): Dr. Walter Omar Roldán CPN, CPCEPBA Legajo 24194/6. Email estudio@estudioroldan.net (dominio propio nominativo, acceso directo al titular). Pericias judiciales + auditoría + unipersonal = máxima carga en julio. Candidato ⭐.
- [2026-07-08] Estudio Raposo da Silva (Pilar, Paseo Vía Pilar): Cdra. Laura Raposo da Silva, contadora independiente. Email consultas@estudiordas.com.ar. Ubicación premium (centro comercial de alta visibilidad en corredor Panamericana). Experiencia corporativa (Saputo) = comprende ROI de sistemas.
- [2026-07-08] **San Isidro:** municipio de alta renta del GBA Norte (~350k hab). Alta densidad de estudios con web propia y email publicado. Corrida 5/5 verified_domain. Candidatos pendientes: SGB Contadores (⭐, González Bonorino, email verificado), Aguilar & Asociados (estudiocontableaguilar.com.ar, verificar email), otros en licuo.com.ar/san-isidro, PuntoClick, Páginas Amarillas. Capacidad 10+ corridas.
- [2026-07-08] **Pilar:** hub PyMEs del norte GBA (~270k+ hab). Mastrocola es el mayor estudio del corredor. Candidatos adicionales: Robles & Asociados (403 hoy), Organización Pilar (503 hoy), otros en argentino.com.ar/pilar y guiaurbana.com.ar. Fuente efectiva: CPBA delegación Pilar. Capacidad 10+ corridas.
- [2026-07-08] **HITO: 140 leads en borrador (28 corridas).** San Isidro (GBA Norte) inaugurado ✓. Pilar (GBA Norte) inaugurado ✓. GBA: 13 municipios cubiertos. Corrida de mejor calidad email histórica: 5/5 verified_domain.
- [2026-07-08] **ALERTA TIMING MÁXIMA (19 días):** el vencimiento RG ARCA 5851/2026 (27/07/2026) está a 19 días. Urgencia máxima para activar `OUTREACH_ENABLED=true`. Candidatos ⭐⭐ prioritarios para primer lote: Ghirardotti (San Isidro, 500+ clientes, BOKS International), MD (Tigre, digital nativo), Paz (Vicente López, blog activo), Mastrocola (Pilar, 50+ profesionales).

## Corrida anterior (2026-07-07)
**Fecha:** 2026-07-07 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables/impositivos — **Vicente López (GBA Norte)** (primera incursión — municipio de alta renta, ~270k hab) + **Tigre + San Fernando (GBA Norte)** (primera incursión — corredor norte, ~500k hab)
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads descartados:** 0 (ninguno en La Pampa; ningún duplicado)
**Emails escritos:** 5 (todos con email y copy completo)
**Sin email:** 0
**Email status:** 4 verified_domain (Paz info@, Parra consultas@, MD nominativo ignacio.@, Trinchinetti clientes@), 1 verified_personal Gmail (Collado — Gmail oficial padrón municipal Vicente López)
**Disparador:** Prórroga DDJJ Ganancias/Bienes Personales período 2025 hasta 27/07/2026 (RG ARCA 5851/2026) — quedan **20 días**.
**Archivos:**
- `funnel/leads/new/borrador-2026-07-07.jsonl` — 5 leads
- `funnel/reportes/2026-07-07.md` — reporte completo
**Total acumulado borrador:** 135 leads (27 corridas)
**Hitos:** Vicente López (GBA Norte) inaugurada ✓. Tigre (GBA Norte) inaugurada ✓. San Fernando (GBA Norte) inaugurado ✓. GBA desagregado: 11 municipios cubiertos.

## Corrida anterior (2026-07-06)
**Fecha:** 2026-07-06 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables/impositivos — **Merlo (GBA Oeste)** (primera incursión — hub comercial/industrial GBA Oeste, ~500k hab) + **Tres de Febrero / Caseros (GBA Oeste)** (primera incursión — hub comercial GBA Oeste, ~340k hab)
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads descartados:** 0 (ninguno en La Pampa; ningún duplicado)
**Emails escritos:** 5 (todos con email y copy completo)
**Sin email:** 0
**Email status:** 3 verified_domain (Corvalán info@, Bonavota contacto@, Buffoni recepcion@), 2 verified_personal Gmail (Sirota estudiocontablesirota@gmail, Villa/Giménez estudiovillagimenez@gmail)
**Disparador:** Prórroga DDJJ Ganancias/Bienes Personales período 2025 hasta 27/07/2026 (RG ARCA 5851/2026) — quedan 21 días.
**Archivos:**
- `funnel/leads/new/borrador-2026-07-06.jsonl` — 5 leads
- `funnel/reportes/2026-07-06.md` — reporte completo
**Total acumulado borrador:** 130 leads (26 corridas)
**Hitos:** Merlo (GBA Oeste) inaugurada ✓. Tres de Febrero/Caseros (GBA Oeste) inaugurada ✓. GBA desagregado: 10 municipios cubiertos.

## Corrida anterior (2026-07-05)
**Fecha:** 2026-07-05 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables/impositivos — **Lanús (GBA Sur)** (primera incursión — hub industrial/comercial GBA Sur, ~460k hab) + **General San Martín (GBA Norte)** (primera incursión — hub comercial/industrial GBA Norte, ~400k hab)
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads descartados:** 0 (ninguno en La Pampa; ningún duplicado)
**Emails escritos:** 4 (Scholiadis ✅ Yahoo personal, BMS ✅ dominio propio, Grasso & Challier ✅ dominio propio ⭐, EP San Martín ✅ dominio propio)
**Sin email:** 1 (Yusso — not_found, sitio HTTP 503)
**Email status:** 1 verified_personal (Scholiadis Yahoo), 3 verified_domain (BMS consultas@, Grasso info@, EP San Martín contables@), 1 not_found (Yusso)
**Disparador:** Prórroga DDJJ Ganancias/Bienes Personales período 2025 hasta 27/07/2026 (RG ARCA 5851/2026) — quedan 22 días.
**Archivos:**
- `funnel/leads/new/borrador-2026-07-05.jsonl` — 5 leads
- `funnel/reportes/2026-07-05.md` — reporte completo
**Total acumulado borrador:** 125 leads (25 corridas)
**Hitos:** Lanús (GBA Sur) inaugurada ✓. General San Martín (GBA Norte) inaugurada ✓. GBA desagregado: CABA ✓, La Plata ✓, Lomas de Zamora ✓, Morón ✓, Quilmes ✓, Avellaneda ✓, Lanús ✓, General San Martín ✓.

## Corrida anterior (2026-07-04)
**Fecha:** 2026-07-04 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables/impositivos — **Quilmes (GBA Este)** (primera incursión — hub comercial/industrial GBA Este, ~600k hab) + **Avellaneda (GBA Sur)** (primera incursión — hub metalúrgico/industrial, limita con CABA)
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads descartados:** 0 (ninguno en La Pampa; ningún duplicado)
**Emails escritos:** 5 (todos con email y copy completo)
**Sin email:** 0
**Email status:** 4 verified_domain (GQM contacto@, D'Ambrosio info@, Gestión Sur info@, Fulleri jfulleri@), 1 verified_personal (Vitacca ivitacca@yahoo)
**Disparador:** Prórroga DDJJ Ganancias/Bienes Personales período 2025 hasta 27/07/2026 (RG ARCA 5851/2026) — quedan 23 días.
**Archivos:**
- `funnel/leads/new/borrador-2026-07-04.jsonl` — 5 leads
- `funnel/reportes/2026-07-04.md` — reporte completo
**Total acumulado borrador:** 120 leads (24 corridas)
**Hitos:** Quilmes (GBA Este) inaugurada ✓. Avellaneda (GBA Sur) inaugurada ✓. GBA continúa desagregándose por municipio. 120 leads acumulados.

## Corrida anterior (2026-07-03)
**Fecha:** 2026-07-03 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables/impositivos — **Lomas de Zamora (GBA Sur)** (primera incursión — hub comercial/industrial GBA Sur, ~800k hab) + **Morón (GBA Oeste)** (primera incursión — hub comercial GBA Oeste, ~350k hab)
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads descartados:** 0 (ninguno en La Pampa; ningún duplicado)
**Emails escritos:** 5 (todos con email y copy completo)
**Sin email:** 0
**Email status:** 3 verified_domain (Mascheroni info@, Domínguez adm@, Morgado info@), 1 verified_personal (Gattel Gmail sitio), 1 inferred_domain (Robledo contacto@ — sitio 503, email desde snippet Google)
**Disparador:** Prórroga DDJJ Ganancias/Bienes Personales período 2025 hasta 27/07/2026 (RG ARCA 5851/2026) — quedan 24 días.
**Archivos:**
- `funnel/leads/new/borrador-2026-07-03.jsonl` — 5 leads
- `funnel/reportes/2026-07-03.md` — reporte completo
**Total acumulado borrador:** 115 leads (23 corridas)
**Hitos:** Lomas de Zamora (GBA Sur) inaugurada ✓. Morón (GBA Oeste) inaugurada ✓. GBA comienza a desagregarse por municipio. 115 leads acumulados.

## Corrida anterior (2026-07-02)
**Fecha:** 2026-07-02 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables/impositivos — **San Nicolás de los Arroyos (Buenos Aires)** (primera incursión — PBA norte industrial) + **Venado Tuerto (Santa Fe)** (primera incursión — hub sojero SF interior)
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads descartados:** 0 (ninguno en La Pampa; ningún duplicado)
**Emails escritos:** 2 (Gómez & Faldani ✅ dominio propio, Poszler ✅ Gmail personal ⭐⭐)
**Sin email:** 3 (Bettiolo-Parodi-Lázaro, Riccardini, Peláez — not_found)
**Email status:** 1 verified_domain (Gómez & Faldani info@), 1 verified_personal (Poszler Gmail), 3 not_found
**Disparador:** Prórroga DDJJ Ganancias/Bienes Personales período 2025 hasta 27/07/2026 (RG ARCA 5851/2026) — quedan 25 días.
**Archivos:**
- `funnel/leads/new/borrador-2026-07-02.jsonl` — 5 leads
- `funnel/reportes/2026-07-02.md` — reporte completo
**Total acumulado borrador:** 110 leads (22 corridas)
**Hitos:** San Nicolás de los Arroyos (Buenos Aires) inaugurada ✓ (PBA norte industrial). Venado Tuerto (Santa Fe) inaugurada ✓ (hub sojero SF interior). 110 leads acumulados.

## Corrida anterior (2026-07-01)
**Fecha:** 2026-07-01 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables/impositivos — **Ushuaia (Tierra del Fuego)** (primera incursión — provincia entera nunca prospectada) + **Necochea (Buenos Aires)** (primera incursión ciudad costera bonaerense)
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads descartados:** 0 (ninguno en La Pampa; ningún duplicado)
**Emails escritos:** 5 (CVM ✅ Gmail personal, Rivero ✅ dominio propio, Ushuaia Contable ✅ dominio propio, HAE Dotonianes ✅ dominio propio, Laboranti ✅ email personal)
**Sin email:** 0
**Email status:** 2 verified_personal (CVM Gmail, Laboranti personal), 3 verified_domain (Rivero, Ushuaia Contable, HAE Dotonianes)
**Archivos:**
- `funnel/leads/new/borrador-2026-07-01.jsonl` — 5 leads
- `funnel/reportes/2026-07-01.md` — reporte completo
**Total acumulado borrador:** 105 leads (21 corridas)

## Gotchas descubiertos (continuación — 2026-07-06)
- [2026-07-06] Estudio Contable Pablo Corvalán (Merlo GBA Oeste): Pablo Corvalán CPN, matriculado 2012. Dirección Suipacha 904, Merlo. Email info@estudiocontablecorvalan.com.ar (dominio propio, verificado). Orientado a PyMEs y profesionales: liquidaciones impositivas, sueldos, auditoría, estados contables. El único lead de la corrida con nombre de titular + dominio propio. Candidato ⭐ para primer envío en Merlo.
- [2026-07-06] Estudio Contable Impositivo Sirota (Merlo GBA Oeste, 45+ años): estudio integral con asesoramiento contable, impositivo, laboral, financiero, comercial y societario. Güemes 2132, Merlo. Email estudiocontablesirota@gmail.com (Gmail publicado en sitio oficial). 45+ años de trayectoria = alta cartera. Titular no publicado en web.
- [2026-07-06] Villa / Giménez Estudio Contable (Merlo GBA Oeste): estudio impositivo-contable con asesoramiento jurídico. Bolívar 621 Piso 2 Of. B, Merlo. Email estudiovillagimenez@gmail.com (Gmail publicado en Wix). Nombres de socios no publicados.
- [2026-07-06] Estudio Bonavota (Caseros, Tres de Febrero GBA Oeste): Dra. Patricia Bonavota, fundadora 2013. Especializada en planificación impositiva y liquidación de haberes para PyMEs y unipersonales de CABA y PBA. Av. San Martín 4447, Caseros. Email contacto@estudiobonavota.com.ar (dominio propio, verificado). Candidato ⭐ para primer envío en Tres de Febrero. Ángulo doble carga: SAC + vencimientos Ganancias/BP en simultáneo.
- [2026-07-06] Estudio Buffoni (Caseros, Tres de Febrero GBA Oeste, 40+ años): fundado 1983 por Herbert Buffoni y Nidia Secondini; segunda generación activa: Julieta y Camila Buffoni. Servicios: laboral, societario, impositivo, contable, financiero. Mariano Moreno 4745, Caseros. Email recepcion@estudiobuffoni.com.ar (dominio propio, verificado). Candidato ⭐ para primer envío en Tres de Febrero. Estudio multi-servicio con cartera consolidada.
- [2026-07-06] **Merlo, GBA Oeste:** buen nivel de presencia digital. Varios estudios con sitio web propio y email publicado. Cuidado: "Merlo" devuelve resultados de Villa de Merlo (San Luis) y Morteros (Córdoba) — filtrar por dirección. Fuentes efectivas: licuo.com.ar/merlo, infoisinfo Merlo. Candidatos pendientes para corridas futuras: Estudio Misson (Santos Lugares, info@estudio-misson.com.ar ✓ verificado), otros en CPBA delegación Merlo. Capacidad 10+ corridas.
- [2026-07-06] **Tres de Febrero / Caseros, GBA Oeste:** densidad media de estudios con web propia. Caseros es la cabecera del partido. Otras localidades: Ciudadela, Pablo Podestá, Villa del Parque, Santos Lugares. Candidatos pendientes: Estudio Misson (Santos Lugares, info@estudio-misson.com.ar ✓ verificado). Capacidad 5+ corridas. Fuente: CPBA delegación Tres de Febrero.
- [2026-07-06] **Estudio Misson (Santos Lugares, Tres de Febrero):** email info@estudio-misson.com.ar verificado por agente de búsqueda paralelo. Candidato ⭐ confirmado para próxima corrida en Tres de Febrero.
- [2026-07-06] **HITO: 130 leads en borrador (26 corridas).** Merlo (GBA Oeste) inaugurada ✓. Tres de Febrero/Caseros (GBA Oeste) inaugurada ✓. GBA desagregado: 10 municipios cubiertos. Próximos GBA sugeridos: Tigre/San Fernando (Norte), Pilar (Panamericana Norte), Hurlingham (Oeste), San Isidro (Norte).
- [2026-07-06] **ALERTA TIMING (21 días):** el vencimiento RG ARCA 5851/2026 (27/07/2026) está a 3 semanas. Con 130 leads en Contactos (≥105 con email válido), el warm-up debe iniciarse urgente. Recomendación: flip `OUTREACH_ENABLED=true` inmediatamente + arrancar con los 10 candidatos ⭐ de mayor calidad (Corvalán, Bonavota, Buffoni, Scholiadis, Grasso-Challier, Fulleri, GQM, FCM ISO 9001, Bocco, SAIPE).

## Gotchas descubiertos (continuación — 2026-07-05)
- [2026-07-05] Estudio Contable Scholiadis (Lanús, 40 años, Alberto Scholiadis CPN UBA): email personal Yahoo verificado en sitio propio (scholiadis@yahoo.com.ar). Especialización única del programa: exportación de servicios para artistas y profesionales independientes (Registro de Exportadores de Servicios AFIP, tipo de cambio, monotributo mixto) → doble carga operativa en julio. Candidato ⭐ para primer envío en Lanús.
- [2026-07-05] BMS Contadores Públicos (Lanús Oeste): posicionamiento en outsourcing contable para empresas medianas. Email consultas@ de dominio propio verificado. Nombre de titular no publicado. Servicios: outsourcing, auditoría, impuestos, previsional-laboral, societario. Dirección: Ministro Brin 3039 1° Piso. Ángulo outsourcing = múltiples cierres simultáneos en julio.
- [2026-07-05] Grasso & Challier Asociados (San Andrés, Partido General San Martín, desde 2005): socios Dr. Mariano Martín Grasso + Dr. Pablo Emiliano Challier, ambos en web. Grasso en LinkedIn. Email info@gycasociados.com.ar verificado. Servicio de cálculo de costos y consultoría financiera para PyMEs — diferenciador para el ángulo de automatización. Candidato ⭐ primer envío en General San Martín.
- [2026-07-05] Estudio Profesional San Martín: práctica integral contable-legal con tres áreas diferenciadas (contables@, legales@, consumidor@). Email contables@ verificado. Nombre de titular no publicado. Ángulo único: coordinación simultánea de vencimientos fiscales + plazos judiciales en julio.
- [2026-07-05] Estudio Yusso S.A. (Gerli, Lanús, 40+ años): sitio HTTP 503 durante toda la corrida. Email no extraíble. Estructura societaria con larga trayectoria = cartera consolidada. Candidato para corrida futura (recuperar email vía sitio web cuando vuelva, o CPBA Lanús delegación). Tel: 011 4240-7960.
- [2026-07-05] Alloni, Mica y Asociados (San Martín, CUIT 30-70922439-1 verificado): sin email publicado ni nombre de titular. Dirección: Mitre 3279, San Martín. En múltiples directorios. Candidato para corrida futura vía CPBA General San Martín. Capacidad 5+ corridas adicionales en San Martín.
- [2026-07-05] **Lanús:** buena densidad digital — estudios con sitio web propio y email publicado. Candidatos pendientes: Estudio Yusso (recuperar email), otros en licuo.com.ar/lanus y infoisinfo Lanús. Capacidad 10+ corridas.
- [2026-07-05] **General San Martín:** densidad media — hay estudios con sitio propio pero varios sin email publicado. Fuente efectiva: licuo.com.ar/san-martin + Google. CPBA General San Martín para candidatos sin email. Capacidad 5+ corridas adicionales.
- [2026-07-05] **HITO: 125 leads en borrador (25 corridas).** Lanús (GBA Sur) inaugurada ✓. General San Martín (GBA Norte) inaugurada ✓. GBA desagregado por municipio: 8 municipios cubiertos. Próximos GBA: Merlo (Oeste), Tres de Febrero (Oeste), Tigre/San Fernando (Norte), Pilar (Panamericana Norte).
- [2026-07-05] **Alerta de timing CRÍTICA (semana decisiva):** quedan 22 días para el vencimiento RG ARCA 5851/2026 (27/07/2026). Con 125 leads en Contactos (≥100 con email válido), el warm-up debe iniciarse esta semana. La ventana de máxima urgencia del disparador se cierra en ~2 semanas. Recomendación: flip `OUTREACH_ENABLED=true` + iniciar con los 10 candidatos ⭐ de mayor calidad (Scholiadis, Grasso-Challier, Fulleri, GQM, FCM ISO 9001, Mascheroni, Domínguez, Bocco, SAIPE, Poszler).

## Gotchas descubiertos (continuación — 2026-07-04)
- [2026-07-04] Estudio Fulleri (Avellaneda, 45 años, Dr. Juan Carlos Fulleri): el mejor lead de la corrida ⭐. Email nominativo jfulleri@estudiofulleri.com.ar va directo al Dr. Fulleri (UBA). Servicios: impositivo, auditoría, laboral/previsional, societario, gestión PyMES. Hijo Juan Francisco también activo. Con 45 años + PyMES + auditoría = alta exposición DDJJ julio. Candidato prioritario para primer envío en Avellaneda.
- [2026-07-04] Estudio GQM (Quilmes Oeste): interdisciplinario CPN Hernando Quiñonez Meza + Dra. Ivana Giménez (laboral). 200+ clientes activos. Email contacto@ verificado en sitio propio. Doble perfil contable+jurídico = cartera diversa. Candidato ⭐ para primer envío en Quilmes.
- [2026-07-04] Estudio D'Ambrosio (Quilmes Oeste + Puerto Madero): titular Bernardo D'Ambrosio confirmado en LinkedIn. Doble sede activa. Servicios tributarios, administrativos y auditorías. Email info@ verificado en sitio propio. Ángulo diferenciado: coordinación multi-oficina en pico fiscal.
- [2026-07-04] Gestión Sur (Quilmes Centro): email info@gestionsur.com.ar verificado. Nombre del titular NO publicado en sitio. Llamar al 11-4164-2531 para identificarlo antes del envío real. Especialización en RI + Monotributistas = cartera masiva de vencimientos julio.
- [2026-07-04] Estudio Vitacca y Asociados (Avellaneda, 45 años): email personal Yahoo ivitacca@yahoo.com.ar verificado en sitio propio. Nombre de pila no confirmado (inicial "I"). Llamar al 011-42704478 para confirmar nombre antes del envío real. Especialización agropecuaria = alta exposición DDJJ Ganancias.
- [2026-07-04] Quilmes: alta densidad digital — múltiples estudios con sitio web propio y email publicado. Candidatos pendientes: Estudio Lomazzi (info@estudiolomazzi.com, Rivadavia 25 P4, tel 11-4947-2324), Tambosco Figueroa CP (Almirante Brown 1300), Estudio Santoianni (General Lavalle 865 P1), Estudio Robles (estudiocontablerobles.com.ar), EstudioIlab (Almirante Brown 1405). Capacidad 10+ corridas. Fuentes: infoisinfo-ar.com/quilmes, argentino.com.ar/quilmes.
- [2026-07-04] Avellaneda: buena densidad digital. Candidatos adicionales: Estudio Suárez y Asociados (estudiosuarezyasociados.com — 20+ años), argentino.com.ar/avellaneda lista más estudios. Capacidad 5+ corridas.
- [2026-07-04] **HITO: 120 leads en borrador (24 corridas).** Quilmes (GBA Este) inaugurada ✓. Avellaneda (GBA Sur) inaugurada ✓. GBA desagregado: CABA ✓, La Plata ✓, Lomas de Zamora ✓, Morón ✓, Quilmes ✓, Avellaneda ✓. Próximos GBA sugeridos: Lanús (Sur), Merlo (Oeste), Tres de Febrero (Oeste), San Martín (Norte), Tigre/San Fernando (Norte), Pilar (Norte corredor Panamericana).
- [2026-07-04] **Alerta de timing CRÍTICA:** quedan 23 días para el vencimiento RG ARCA 5851/2026 (27/07/2026). Esta es la última semana de ventana óptima para activar envío real. Con 120 leads en Contactos (≥90 con email válido), el warm-up puede iniciarse hoy con los 10 candidatos ⭐ de mayor calidad. Recomendación urgente: flip `OUTREACH_ENABLED=true` + iniciar con Fulleri, GQM, FCM (ISO 9001), Mascheroni, Domínguez, Bocco, SAIPE.

## Gotchas descubiertos (continuación — 2026-07-03)
- [2026-07-03] Mascheroni & Asociados / Estudio MM (Lomas de Zamora): Marcela Mascheroni, CPN y Lic. en Administración, Técnica en PyMEs. Email info@estudiocontablemm.com.ar verificado en sitio propio. Primer lead de Lomas de Zamora. Ángulo: cartera PyME + pico julio.
- [2026-07-03] Estudio Gattel (Lomas de Zamora, 35 años): Marcela Gattel, email estudiogattel@gmail.com verificado en sitio propio. Servicios societarios, impositivos, sueldos, auditoría. Ángulo: 35 años = cartera consolidada + vencimiento DDJJ julio = pico máximo.
- [2026-07-03] Domínguez & Asociados (Morón): Hernán Domínguez (verificado LinkedIn). Email adm@estudiocontabledominguez.com.ar verificado en página de contacto del sitio. Primer lead de Morón con nombre propio confirmado. Candidato ⭐.
- [2026-07-03] Morgado & Asociados (Morón/CABA/Tandil, fundado 1987): Fernando Morgado (nombre en sección "Nosotros" del sitio). Email info@estudiomorgado.com.ar verificado en sitio propio. Tres sedes: Morón, CABA (Suipacha 280), Tandil (San Martín 348). Especialización agropecuaria. Nota: la sede de Tandil fue identificada como candidata en la corrida 26/06 pero NUNCA se prospectó este estudio — lead válido nuevo. Candidato ⭐ por multi-sede y agro.
- [2026-07-03] Estudio Robledo & Asociados (Morón, fundado 1989, 37 años): especialización diferenciada en agropecuario, cámaras empresariales, cadena cárnica y gestión aduanera. Email contacto@estudiorobledo.com.ar inferido desde snippet Google (sitio 503 al momento de la corrida). Validar antes del envío real. Candidato corrida futura si el sitio vuelve a estar activo.
- [2026-07-03] Lomas de Zamora: mercado de alta densidad digital — múltiples estudios con sitio propio y email publicado. Candidatos pendientes para próximas corridas: Asociados Contables (Azara 597, "3 generaciones", info@asociadoscontables.com.ar, buscar nombre socio vía CPBA Lomas), LAR Estudio Contable (Hipolito Yrigoyen 9792, lar.estudiocontable1@gmail.com), Estudio Zurano (Loria 92 Of. 14, estudiozurano@gmail.com), Estudio Marchesano (sitio propio), Estudio SGN (sitio propio), Lapasset & Asoc (sitio propio). Capacidad 10+ corridas.
- [2026-07-03] Morón: buena densidad de estudios. Candidatos pendientes: Morales y Asociados (WhatsApp, sin email web), Domínguez & Asociados Lorenzo (otro Domínguez, verificar distinción), Estudio Romero Iorio (estudiocontableiorioromero@gmail.com, nombre de socios no publicado). Capacidad 5+ corridas adicionales.
- [2026-07-03] GBA: estrategia de desagregación municipal funciona bien. Próximos municipios sugeridos para corridas futuras: Quilmes (GBA Este), Lanús (GBA Sur), Avellaneda (GBA Sur), Merlo (GBA Oeste), Tres de Febrero (GBA Oeste), San Martín (GBA Norte), Tigre/San Fernando (GBA Norte), Pilar (GBA Norte corredor Panamericana). Cada uno tiene 10+ estudios con sitio web propio.
- [2026-07-03] **Alerta de timing:** quedan 24 días para el vencimiento RG ARCA 5851/2026 (27/07/2026). Esta semana es la ventana ideal para activar el envío real — el disparador está en su punto de máxima urgencia. Recomendación: flip `OUTREACH_ENABLED=true` + iniciar warm-up con los 5-10 candidatos ⭐ de mayor calidad de email.

## Gotchas descubiertos (continuación — 2026-07-02)
- [2026-07-02] Gómez & Faldani (San Nicolás de los Arroyos): dominio propio verificado (gomezfaldani.com.ar), email info@ institucional. Perfil industrial/agro del norte bonaerense — fit perfecto con el disparador de julio. Nombre de pila de socios no publicado en el sitio (investigar LinkedIn o CPBA). Candidato ⭐ para primer envío en San Nicolás.
- [2026-07-02] Bettiolo, Parodi y Lázaro CP (San Nicolás): firma multi-socio en Las Heras 93, presencia web activa, email bloqueado por Cloudflare. Alcance alternativo: guiaurbana.com.ar formulario / tel (0336) 442-5345. Candidato ⭐ para corrida futura con email.
- [2026-07-02] María Cecilia Riccardini (San Nicolás): nombre completo verificado vía TeleXplorer. Don Bosco 361. Tel: (336) 445-4053. Sin email publicado. Candidata corrida futura.
- [2026-07-02] Susana Poszler / Estudio Contable Del Sur (Venado Tuerto): el mejor lead de la corrida ⭐⭐. Email personal Gmail verificado (susanposzler@gmail.com). Sitio propio (estudiocontabledelsur.com) lista activamente los vencimientos de Ganancias, Bienes Personales y Balances — fit perfecto con el disparador. Candidata prioritaria para primer envío en Venado Tuerto. Ángulo: "tu propio sitio publica los mismos vencimientos que motivan este mensaje".
- [2026-07-02] Sandra Edit Peláez (Venado Tuerto): nombre completo + matrícula CPCESF 9.385 verificados, listing Yelp actualizado mayo 2026. Sin email publicado. Alcance alternativo: CPCE Santa Fe delegación Venado Tuerto / tel 034 6243-7846. Candidata corrida futura.
- [2026-07-02] San Nicolás de los Arroyos: primera incursión exitosa. Hub industrial norte bonaerense (~150k hab, Ternium acero + agro). Cloudflare bloquea emails en varios sitios. Fuentes para próximas corridas: guiaurbana.com.ar, telexplorer.com.ar, Páginas Amarillas San Nicolás, CPBA delegación San Nicolás. Capacidad 5+ corridas.
- [2026-07-02] Venado Tuerto (Santa Fe): primera incursión exitosa. Epicentro sojero del sur santafecino (~75k hab). Baja densidad web de estudios contables. Fuentes para próximas corridas: CPCE Santa Fe delegación Venado Tuerto (CPCESF.org.ar), Yelp local, telexplorer.com.ar, argentina.com/venado-tuerto. Capacidad 5+ corridas.
- [2026-07-02] **HITO: 110 leads en borrador (22 corridas).** San Nicolás de los Arroyos (Buenos Aires) inaugurada ✓ (PBA norte industrial). Venado Tuerto (Santa Fe) inaugurada ✓ (hub sojero SF interior). Santa Fe interior: Rafaela ✓, Venado Tuerto ✓, Reconquista ✓ (SF norte).

## Gotchas descubiertos (continuación — 2026-07-01)
- [2026-07-01] Tierra del Fuego (Ushuaia): primera incursión exitosa — provincia completamente virgen para propuestas tech. Ángulo diferencial único: régimen promocional Ley 19.640 (zona franca industrial) = doble complejidad impositiva para los estudios fueguinos (DDJJ nacionales + exenciones/alícuotas diferenciales TdF + clientes con facturación en divisas). Baja saturación de propuestas digitales = diferenciador real. Capacidad para 10+ corridas (Ushuaia + Río Grande).
- [2026-07-01] Rivero y Asociados (Ushuaia): estudio con especialización explícita en tokenización y facturación en moneda extranjera. Email info@riveroyasociados.com.ar verified. Fundador: Alejandro Rivero (UNPSJB). Ángulo tech-adjacent: "ya asesorás en cripto, OPTIMIZAR es la automatización que le sigue". Candidato ⭐ para primer envío en TdF.
- [2026-07-01] Estudio Contable CVM (Ushuaia): unipersonal, 13 años. CP. Cecilia Von Mundhardt. Email cvmestudio@gmail.com verified. Candidato ⭐ para primer envío en TdF (ángulo unipersonal = máxima urgencia en julio).
- [2026-07-01] Ushuaia Contable: fundada 2009, equipo de 4 (Dalila, Eliana, Esteban, Ignacio). Apellido de Eliana (socia fundadora) no publicado — investigar vía CPCE TdF (cpce-tf.org.ar) o LinkedIn. Email info@ushuaiacontable.com.
- [2026-07-01] Estudio Laboranti (Necochea): perfil multidisciplinario (contable + tributario + legal + comunicación). Andrea Laboranti, email andrea@laboranti.com.ar verified personal. Primera Necochea del programa.
- [2026-07-01] HAE Dotonianes (Necochea): estudio orientado a planificación tributaria PyMEs. Email estudio@haedotonianes.com. Nombre de titular no publicado — investigar vía CPBA Necochea (dlgnecochea@cpba.com.ar / Calle 57 Nº 2745).
- [2026-07-01] Río Grande (TdF): no se encontraron emails verificados esta corrida. Candidatos para próximas corridas: Estudio Contable Lanza (B de O'Higgins 156), Estudio Santa Cruz (Alberdi 1019), Vidal M & Orlando R (9 de Julio 790), Edgardo Benvenuto (Alberdi 883), Dragani Nora E (L Rosales 256), Cr. Luis Luciuk. Fuente: guia-tierra-del-fuego.miguiaargentina.com.ar.
- [2026-07-01] Necochea: hub pesquero-agroindustrial bonaerense (~90k hab). Primera incursión exitosa. Otros candidatos: Estudio Crasso (Lucio Crasso, 40+ años, email en estudiocrasso.com.ar — bloqueado hoy), C y D Estudio (recepcion@cydestudio.com — sitio 503), Jorge Balbi (Calle 44 2795), Dr. Laguezza (Calle 63 2748). Fuente: necochea.licuo.com.ar (8 resultados).
- [2026-07-01] CPCE Tierra del Fuego: cpce-tf.org.ar — fuente para corridas futuras en Ushuaia y Río Grande. Presidente: Dr. Heraclio J. Lanza (Río Grande, O'Higgins 133, tel 02964 422061, cpce@cpce-tdf.org.ar).

## Corrida anterior (2026-06-30)
**Fecha:** 2026-06-30 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables/impositivos — **San Rafael (Mendoza)** (primera incursión Mendoza interior, hub vitivinícola/agro) + **Olavarría (Buenos Aires)** (primera incursión PBA centrosur agroindustrial)
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads descartados:** 0 (ninguno en La Pampa; ningún duplicado)
**Emails escritos:** 4 (Pagliano ✅ Gmail verificado CUIT, Estudio AG ✅ dominio propio inferred, ECOAG ✅ Gmail inferred, Ibarlucía ✅ Gmail verificado sitio)
**Sin email:** 1 (Secondi — not_found; clientes corporativos Arcor/Loma Negra/La Serenísima ⭐)
**Email status:** 2 verified_personal (Pagliano Gmail CUIT ✓, Ibarlucía Gmail sitio ✓), 1 inferred_domain (Estudio AG info@), 1 inferred_personal (ECOAG Gmail visible en sitio), 1 not_found
**Disparador:** Prórroga DDJJ Ganancias/Bienes Personales período 2025 hasta 27/07/2026 (RG ARCA 5851/2026) — quedan 27 días
**Archivos:**
- `funnel/leads/new/borrador-2026-06-30.jsonl` — 5 leads
- `funnel/reportes/2026-06-30.md` — reporte completo
**Total acumulado borrador:** 100 leads (20 corridas) — **HITO: 100 LEADS**
**Hitos:** San Rafael (Mendoza) inaugurada ✓. Olavarría (Buenos Aires) inaugurada ✓. Mendoza interior abierto ✓. PBA centrosur abierto ✓. **Hito 100 leads (20 corridas).**
**Próximo bloqueante:** Validar calidad de los emails y activar envío real (`OUTREACH_ENABLED=true` + warm-up). Candidatos prioritarios ⭐: Bocco (Villa María, dominio propio, agro), SAIPE (multi-sucursal, email personal alfiore@), LS S.A. (José Sasia, 70 años), Marturet (Concordia), Carnevale (Pergamino), Fernández Carrera Molejón (ISO 9001, General Roca ⭐⭐), Pagliano (San Rafael, Gmail CUIT verificado). Candidatos sin email para corrida futura: Secondi ⭐ (Olavarría, corporativo, CPBA), Fernandez Tesone ⭐ (Gualeguaychú, +200 empresas, CPCE ER), Alvarez & Asociados ⭐ (Villa María, 40 años, CPCE Córdoba), Massari ⭐ (Junín, CPBA).

## Corrida anterior (2026-06-29)
**Fecha:** 2026-06-29 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables/impositivos — **Villa María (Córdoba)** (primera incursión Córdoba interior 2ª ciudad) + **Gualeguaychú (Entre Ríos)** (primera incursión — completa Entre Ríos)
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads descartados:** 0 (ninguno en La Pampa; ningún duplicado)
**Emails escritos:** 3 (Barceló ✅ personal Yahoo, Bocco ✅ dominio propio ⭐, Ronconi ✅ Gmail verificado)
**Sin email:** 2 (Alvarez & Asociados — not_found, sitio 503; Fernandez Tesone — not_found ⭐, +200 empresas)
**Email status:** 1 verified_domain (Bocco ⭐), 2 verified_personal (Barceló Yahoo, Ronconi Gmail), 2 not_found
**Disparador:** Prórroga DDJJ Ganancias/Bienes Personales período 2025 hasta 27/07/2026 (RG ARCA 5851/2026) — quedan 28 días
**Archivos:**
- `funnel/leads/new/borrador-2026-06-29.jsonl` — 5 leads
- `funnel/reportes/2026-06-29.md` — reporte completo
**Total acumulado borrador:** 95 leads (19 corridas)
**Hitos:** Villa María (Córdoba) inaugurada ✓. Gualeguaychú (Entre Ríos) inaugurada ✓. Entre Ríos completa: Paraná ✓, Concordia ✓, Gualeguaychú ✓. Córdoba interior: Río Cuarto ✓, Villa María ✓.

## Corrida anterior (2026-06-28)
**Fecha:** 2026-06-28 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables/impositivos — **Rafaela (Santa Fe)** (primera incursión) + **Junín (Buenos Aires)** (primera incursión PBA noroeste agroindustrial)
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads descartados:** 0 (ninguno en La Pampa; ningún duplicado)
**Emails escritos:** 3 (SAIPE ✅ dominio propio ⭐, LS S.A. ✅ dominio propio ⭐, Ayuste ✅ dominio propio personal)
**Sin email:** 2 (Massari — not_found, Balbi-Bergamini — not_found; Junín tiene baja presencia digital — investigar vía CPBA Junín)
**Email status:** 3 verified dominio propio (SAIPE, LS S.A., Ayuste), 2 not_found (Massari, Balbi-Bergamini)
**Disparador:** Prórroga DDJJ Ganancias/Bienes Personales período 2025 hasta 27/07/2026 (RG ARCA 5851/2026) — quedan 29 días
**Archivos:**
- `funnel/leads/new/borrador-2026-06-28.jsonl` — 5 leads
- `funnel/reportes/2026-06-28.md` — reporte completo
**Total acumulado borrador:** 90 leads (18 corridas)
**Hitos:** Rafaela Santa Fe inaugurado ✓. Junín Buenos Aires inaugurado ✓ (mercado de baja presencia digital — estrategia CPBA para próximas corridas). Hito 90 leads (18 corridas).

## Corrida anterior (2026-06-27)
**Fecha:** 2026-06-27 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables/impositivos — **Concordia (Entre Ríos)** (primera incursión Entre Ríos interior) + **Pergamino (Buenos Aires)** (primera incursión PBA agrícola norte)
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads descartados:** 0 (ninguno en La Pampa; ningún duplicado)
**Emails escritos:** 4 (Narbais ✅ arnetbiz ISP, Azambuya ✅ Gmail, Marturet ✅ dominio propio ⭐, Carnevale ✅ dominio propio ⭐)
**Sin email:** 1 (Selmi — not_found; sin nombre socio publicado; investigar CPCE PBA Pergamino o LinkedIn)
**Email status:** 2 verified dominio propio (Marturet, Carnevale), 1 ISP (Narbais arnetbiz), 1 Gmail (Azambuya), 1 not_found (Selmi)
**Disparador:** Prórroga DDJJ Ganancias/Bienes Personales período 2025 hasta 27/07/2026 (RG ARCA 5851/2026) — quedan 30 días
**Archivos:**
- `funnel/leads/new/borrador-2026-06-27.jsonl` — 5 leads
- `funnel/reportes/2026-06-27.md` — reporte completo
**Total acumulado borrador:** 85 leads (17 corridas)
**Hitos:** Entre Ríos interior inaugurado (Concordia ✓). PBA agrícola norte inaugurado (Pergamino ✓).
**Próximo bloqueante:** Validar calidad de los emails y activar envío real (`OUTREACH_ENABLED=true` + warm-up). Candidatos prioritarios ⭐: Marturet (Concordia, 14 profes, dominio propio), Carnevale (Pergamino, 50 años, dominio propio), Fernández Carrera Molejón (ISO 9001, General Roca, verified ⭐⭐), Toloza (Formosa, verified), CILS/Chinellato (Bariloche, verified). Candidatos sin email para corrida futura: Selmi ⭐ (Pergamino, CPCE PBA), López Madina ⭐ (Tandil, CPCE PBA), Símaro Torchelli ⭐⭐ (Tandil, site 503), García ⭐ (SdE, CPCE), Bonino ⭐ (San Luis, CPCE), Melnik ⭐⭐ (Catamarca, CPCE), Rojas Naser ⭐⭐ (Jujuy, CPCE), Magnago ⭐ (Río Cuarto, CPCE Córdoba).

## Corrida anterior (2026-06-26)
**Fecha:** 2026-06-26 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables/impositivos — **Tandil (Buenos Aires)** (primera incursión PBA interior) + **General Roca (Río Negro)** (primera incursión Patagonia Centro-Norte / Alto Valle)
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads descartados:** 0 (ninguno en La Pampa; ningún duplicado) | Sitios caídos descartados: Símaro Torchelli (503), Robles & Asociados (403), RGA (resultó ser CABA)
**Emails escritos:** 4 (ARHEX ✅ dominio propio, Gustavo López ✅ dominio propio, Fernández Carrera Molejón ✅ dominio propio ⭐⭐, Wendy Apcarian ✅ dominio propio)
**Sin email:** 1 (López Madina — not_found; sitio 503 durante la corrida; investigar CPCE PBA Tandil)
**Email status:** 4 verified dominio propio, 1 not_found
**Disparador:** Prórroga DDJJ Ganancias/Bienes Personales período 2025 hasta 27/07/2026 (RG ARCA 5851/2026)
**Archivos:**
- `funnel/leads/new/borrador-2026-06-26.jsonl` — 5 leads
- `funnel/reportes/2026-06-26.md` — reporte completo
**Total acumulado borrador:** 80 leads (16 corridas)
**Hitos:** PBA interior inaugurado (Tandil ✓). Patagonia Centro-Norte inaugurada (General Roca/Alto Valle ✓). 80 leads = hito de escala.

## Gotchas descubiertos (continuación — 2026-06-27)
- [2026-06-27] Consultora Marturet (Concordia, ER, desde 1982, 14 profesionales): mayor equipo de la corrida. Email contacto@consultoramarturet.com.ar verified. Ángulo multiplicador: cada hora automatizada se multiplica por 14. Candidato ⭐ para primer envío en Concordia.
- [2026-06-27] Estudio Carnevale (Pergamino, BA, desde 1975): primer estudio del programa en Pergamino. Email info@estudiocarnevale.com verified. 50 años de trayectoria = alto volumen de clientes PyME = muchos procesos optimizables. Candidato ⭐ para primer envío en Pergamino.
- [2026-06-27] Narbais & Asociados (Concordia, ER, 30+ años): especializado en PyMEs y sociedades agrarias. Email estudionarbais@arnetbiz.com.ar (arnetbiz = ISP Telecom/Arnet, similar deliverability a dominio propio). Validar mailbox activo antes del envío real.
- [2026-06-27] Morera-Azambuya & Asociados (Concordia): perfil triple contable+jurídico+laboral, tres socios (Morera, Azambuya, Zalisñak). Email Gmail — deliverability estándar. Ayelén Azambuya es la contacto más accesible web.
- [2026-06-27] Selmi & Asociados (Pergamino): 20+ años, sin nombre de socio ni email públicos. Fuente solo Páginas Amarillas. Investigar vía CPCE Buenos Aires delegación Pergamino o LinkedIn para corrida futura.
- [2026-06-27] Concordia, Entre Ríos: primera incursión exitosa. Segunda ciudad de ER (~150k hab), hub citrícola-agrícola. Baja exposición tech = diferenciador real. Capacidad para 5+ corridas adicionales. Candidatos pendientes: otros estudios del directorio licuo.com.ar/concordia, CPCE ER delegación Concordia.
- [2026-06-27] Pergamino, Buenos Aires: primera incursión exitosa. Hub agrícola norte bonaerense (~100k hab). Ángulo DDJJ + Bienes Personales es especialmente potente en zonas agropecuarias (muchos clientes con campo/acciones). Capacidad para 5+ corridas adicionales.
- [2026-06-27] Hito: 85 leads en borrador (17 corridas). Entre Ríos interior inaugurado (Concordia ✓). PBA agrícola norte inaugurado (Pergamino ✓).

## Gotchas descubiertos (continuación — 2026-06-26)
- [2026-06-26] Fernández Carrera Molejón (General Roca, ISO 9001): segundo estudio con certificación ISO del programa (el primero fue Contadores Rosario). Eduardo Fernández Carrera (UNComahue + Master EIN) y Andrea Molejón (UNQuilmes + Coach Ontológico). Email fcm@fernandezcarreramolejon.com.ar verified. Ángulo diferenciado único: "ISO 9001 = procesos documentados → OPTIMIZAR los automatiza". Candidato ⭐⭐ para primer envío real en General Roca.
- [2026-06-26] ARHEX (Tandil, desde 1973): 51 años de trayectoria + servicios de criptomonedas. Doble matrícula CPCECABA y CPCEPBA. Primer estudio del programa que ofrece criptomonedas explícitamente. Ángulo complementario: "la automatización que va por encima del accounting de cripto". Email info@estudioarhex.com.ar verified.
- [2026-06-26] Símaro Torchelli (Tandil, desde 1992): el estudio más consolidado de Tandil (multi-sucursal: Tandil, Buenos Aires, Azul, Olavarría, Bolívar, Juárez). Sitio 503 durante toda la corrida. Nombre completo: Othar Símaro + Torchelli. CUIT: 30-71749744-5. Candidato ⭐⭐ para corrida futura.
- [2026-06-26] López Madina SRL (Tandil): Patricio López Madina CPN, clientes en agro/industria del centro bonaerense (Grupo Ceres Tolvas). Sitio 503, email no publicado. Candidato ⭐ para corrida futura vía CPCE PBA Tandil o LinkedIn.
- [2026-06-26] Tandil tiene capacidad para 5+ corridas adicionales: Símaro Torchelli ⭐⭐, López Madina ⭐, AD Estudio (ENOTFOUND), Morgado branch (San Martín 348), Estudio LMA (tres contadoras, tel +54 9 249 462 4664, sin email web), Estudio Rosales & Asoc (Facebook).
- [2026-06-26] General Roca tiene 49+ estudios en directorio SoyCiudad. Capacidad para 10+ corridas. Candidatos inmediatos: Ariel Lodosky (Canada 703, tel 0298-4421433), Neiman Fernández (Mendoza 1119, tel 0298-442-6702), N&M Contadores Públicos (JF Kennedy 1765), Robles & Asociados (403 hoy), Eduardo Roca (30+ años, sin email web).
- [2026-06-26] Wendy Apcarian: email alternativo de Franco Ghirardelli (jefe contable): contable@estudiowendy.com.ar. Usar si recepcion@ no responde.
- [2026-06-26] Hito: 80 leads en borrador (16 corridas). PBA interior inaugurado (Tandil ✓). Patagonia Centro-Norte inaugurada (General Roca/Alto Valle ✓).

## Corrida anterior (2026-06-25)
**Fecha:** 2026-06-25 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables/impositivos — **Río Cuarto (Córdoba)** (primera incursión Córdoba interior) + **Río Gallegos (Santa Cruz)** (primera incursión Patagonia Sur)
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads descartados:** 0 (ninguno en La Pampa; ningún duplicado) | 1 descartado de la búsqueda: Manzanares Montane Pombo (Río Gallegos, riesgo reputacional — contador Kirchner)
**Emails escritos:** 4 (Scapin ✅, Dalio ✅, Borquez ⚠️ Gmail, Van Thienen ✅)
**Sin email:** 1 (Magnago — not_found; investigar CPCE Córdoba)
**Email status:** 2 verified dominio propio (Scapin, Van Thienen), 1 verified dominio propio (Dalio), 1 inferred Gmail (Borquez), 1 not_found (Magnago)
**Disparador:** Prórroga DDJJ Ganancias/Bienes Personales período 2025 hasta 27/07/2026 (RG ARCA 5851/2026)
**Archivos:**
- `funnel/leads/new/borrador-2026-06-25.jsonl` — 5 leads
- `funnel/reportes/2026-06-25.md` — reporte completo
**Total acumulado borrador:** 75 leads (15 corridas)
**Hitos:** Patagonia Sur inaugurada (Río Gallegos/Santa Cruz ✓). Córdoba interior inaugurado (Río Cuarto ✓).
**Próximo bloqueante:** Validar calidad de los emails y activar envío real (`OUTREACH_ENABLED=true` + warm-up). Candidatos prioritarios ⭐⭐: Toloza (Formosa, verified, contenido fiscal propio), CILS/Chinellato (Bariloche, verified, perfil tech-adjacent PIT). Candidatos sin email para corrida futura: García ⭐ (SdE, CPCE), Bonino ⭐ (San Luis, CPCE), Melnik ⭐⭐ (Catamarca, CPCE), Rojas Naser ⭐⭐ (Jujuy, CPCE), Magnago ⭐ (Río Cuarto, CPCE Córdoba).

## Gotchas descubiertos (continuación — 2026-06-25)
- [2026-06-25] Scapin & Asociados (Río Cuarto): software contable propio para agro/industria/servicios. Ángulo diferenciado: "la automatización que va por encima del software que ya usan". Email dominio propio verificado. Candidato ⭐.
- [2026-06-25] Río Cuarto (Córdoba): segunda ciudad de la provincia, capacidad para 10+ corridas. Candidatos pendientes: Magnago (email pendiente CPCE Córdoba ⭐), Battaglino (agropecuario, Facebook), Rambaldi, Boccolini (Paunero 481), SM & Asociados (María Olguín 739). Fuente: telexplorer.com.ar, argentino.com.ar.
- [2026-06-25] Río Gallegos (Santa Cruz): mercado poco saturado de propuestas tech. Primera incursión exitosa. Candidatos adicionales: Ovando (Sarmiento 143), A Y S Soc (Estrada 140), Luigi Braim CPN (9 de Julio 370), Palicio-Spitaleri (Gdor. Lista 436). Fuente: licuo.com.ar/santa-cruz, infoisinfo rio-gallegos.
- [2026-06-25] Van Thienen (Río Gallegos): allanado en 2023 por causa binacional Argentina-Chile (lavado/contrabando/drogas). Titular declaró inocencia. Verificar resolución de la causa antes del envío real.
- [2026-06-25] Manzanares Montane Pombo (Río Gallegos): DESCARTADO permanentemente — Víctor Manzanares es contador de la familia Kirchner, detuvo 2017. Riesgo reputacional inaceptable.
- [2026-06-25] Hito: 75 leads en borrador (15 corridas). Patagonia Sur inaugurada (Río Gallegos/Santa Cruz ✓).

## Gotchas descubiertos (continuación — 2026-06-24)
- [2026-06-24] Toloza (Formosa Capital): perfil de adoptador temprano — publica contenido propio de actualización fiscal (SAS, reforma laboral, wallets digitales 2026). Email hugotoloza@yahoo.com.ar verified en su web Wix. Candidato ⭐ para primer envío real en Formosa. Ángulo: "ya publicás sobre wallets y SAS — OPTIMIZAR es la automatización que le sigue".
- [2026-06-24] CILS / Javier Chinellato (Bariloche): figura en el Parque Productivo Tecnológico Industrial de Bariloche (PIT) — sugiere clientela tech/industrial. Socio Gerente confirmado en LinkedIn. Email info@estudiocils.com.ar verified. Candidato ⭐⭐ — mejor lead de Bariloche. Ángulo diferenciado: "la automatización que usan tus clientes tech, ahora para tu propio estudio".
- [2026-06-24] CGD - Cremer, González, Deza (Bariloche, desde 2005): 20 años, equipo diverso, servicios de auditoría/impuestos/laboral/finanzas. Email info@estudiocgd.com.ar verified. Activo en RRSS. Candidato ⭐ sólido.
- [2026-06-24] Formosa Capital: baja densidad de estudios con web propia (mercado poco saturado por propuestas tech — igual que La Rioja y SdE). Candidatos para corridas futuras: Estudio Álvarez (alvarez_estudio@hotmail.com verified, buscar nombre socio vía CPCE Formosa o LinkedIn), Estudio Eunise Aranda (J.J. Castelli 944, sin email), Estudio H&G (Junín 36, sin email). Fuente: licuo.com.ar/formosa + infoisinfo-ar.com.
- [2026-06-24] Bariloche: mercado con capacidad para 10+ corridas adicionales. Candidatos: Estudio MG (Neuquén 1060), Martínez González y Asociados. Fuentes: licuo.com.ar, soyciudad, guiamaster Bariloche.
- [2026-06-24] Hito: 70 leads en borrador (14 corridas). NEA completo: Chaco ✓, Misiones ✓, Corrientes ✓, Formosa ✓. Patagonia Norte inaugurada: Bariloche/Río Negro ✓.

## Gotchas descubiertos (continuación — 2026-06-23)
- [2026-06-23] Corrientes Capital: primera incursión exitosa tras dos intentos fallidos (06-18 y 06-19 — postergado). Fuente clave que funcionó: ciudad-de-corrientes.licuo.com.ar + az-argentina.com + búsquedas de webs propias. Los 3 emails son inferred (sitios web caídos al momento de la corrida).
- [2026-06-23] Estudio Leiva (Corrientes, H. Yrigoyen 1364): Cr. Humberto Ariel Leiva, MP 2658, 15+ años de experiencia, servicios contable/impositivo/laboral para PyMEs. Email contabilidad@estudioleiva.com (inferred, sitio 503). Primer candidato de Corrientes.
- [2026-06-23] Estudio Pizzichini (Corrientes, 9 de Julio 1691): Cr. José Luis Pizzichini, email luis_pizzi@hotmail.com (inferred desde estudiopizzichini.com, ECONNREFUSED). Segundo Corrientes.
- [2026-06-23] Estudio Contable San Martin (Corrientes): email sanmartin2130@gmail.com (Gmail, inferred), tel +54 379 477-9289. Nombre del titular no encontrado — corrida futura via CPCE Corrientes o LinkedIn.
- [2026-06-23] Santiago del Estero Capital: segunda ciudad del programa con muy baja presencia web (similar a La Rioja). La mayoría de estudios no tiene sitio propio ni email publicado. Fuente más prometedora: CPCE SE (cpcese.org.ar/matriculados/padron — público, sin login). Candidato prioritario: Cr. Mario Nicolás García ⭐ (60+ clientes, doble titulación UNC+UNT, Congreso 10 esq. Belgrano).
- [2026-06-23] Estudio Facello Palavecino y Asociados (SdE, San Martín 209): estudio contable + jurídico. Sin email publicado. Candidato para corrida futura vía CPCE SdE o LinkedIn.
- [2026-06-23] CPCE Santiago del Estero: presidente Cp. Jorge NEME. El padrón de matriculados es público (cpcese.org.ar/matriculados/padron) — tiene centenas de entradas alfabéticas. Fuente para corridas futuras en SdE.
- [2026-06-23] Corrientes Capital tiene capacidad para 5+ corridas adicionales. Candidatos: Menegaz-Urbani (Av. Gdor. Ruiz), Spessot Gilberto (Salta 648), Estudio Leiva (email inferred, validar), Estudio Franco (Pje A González 1009), Estudio Olivarez y Asoc (La Rioja 840). Fuente: licuo + telexplorer Corrientes.
- [2026-06-23] Santiago del Estero Capital tiene capacidad para 5+ corridas. Candidatos: Estudio Nasif Rodríguez (Moreno Sur 211), Estudio Arce & Asociados (Libertad 761), Estudio Díaz Yocca (24 de Septiembre 257), Estudio Simonetti (24 de Septiembre 262, simonetti-net.com.ar 503), Estudio Bravo (Avellaneda 292, estudiojdbravo.com.ar ECONNREFUSED). Fuente: telexplorer.com.ar.
- [2026-06-23] Hito: 65 leads en borrador (13 corridas). Corrientes inaugurada ✓. Santiago del Estero inaugurada ✓.

## Corrida anterior (2026-06-22)
**Fecha:** 2026-06-22 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables/impositivos — **Córdoba Capital (segundo lote)** + **Comodoro Rivadavia, Chubut (primera incursión Patagonia Sur)**
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads descartados:** 0 (ninguno en La Pampa; ningún duplicado)
**Emails escritos:** 4 (OCAR: dominio propio ✅, Estudio Contable Córdoba: dominio propio ✅, Koroluk: dominio propio ✅ ⭐⭐, Barria&Perea: dominio propio ✅)
**Sin email:** 1 (Peinó — modelo remoto, candidato ⭐ corrida futura vía LinkedIn)
**Email status:** 4 verificados dominio propio (OCAR, Estudio Contable Córdoba, Koroluk, Barria&Perea), 1 not_found (Peinó)
**Disparador:** Prórroga DDJJ Ganancias/Bienes Personales período 2025 hasta 27/07/2026 (RG ARCA 5851/2026) + ángulo Oil & Gas / Patagonia para Koroluk (65+ clientes energéticos)
**Archivos:**
- `funnel/leads/new/borrador-2026-06-22.jsonl` — 5 leads
- `funnel/reportes/2026-06-22.md` — reporte completo
**Total acumulado borrador:** 60 leads (12 corridas)
**Próximo bloqueante:** Validar calidad de emails y activar envío real (`OUTREACH_ENABLED=true` + warm-up). Prioridad emails personales verificados: Libran ⭐⭐ (La Plata, dominio propio), Bisonni ⭐⭐, Herusa, Pereiro (06-17), Betique (06-16), Torre-Pulisich (06-13), Farina (06-13). Candidatos sin email para corrida futura: Peinó ⭐ (Córdoba, LinkedIn), Bonino ⭐ (San Luis, CPCE), Melnik ⭐⭐ (Catamarca, CPCE), Rojas Naser ⭐⭐ (Jujuy, CPCE).

## Gotchas descubiertos (continuación — 2026-06-22)
- [2026-06-22] OCAR (Córdoba, desde 1942): estudio con 80+ años, cartera empresarial de élite, email ocar@ocar.com.ar (dominio propio). Socios: Gustavo Bagur (UNC) + Ricardo Viano (UCC). Servicios de alto nivel: due diligence, valuación, fusiones. También outsourcing + payroll → ángulo de automatización de procesos propios. Candidato ⭐ para primer envío en Córdoba 2° lote.
- [2026-06-22] Koroluk, García Gavuzzo y Asociados (Comodoro Rivadavia): 4 profesionales, 65+ empresas clientes en Oil & Gas, transporte y retail. Email impuestos@estudiokg.com.ar (dominio propio). Ángulo diferenciado: el volumen de liquidaciones impositivas en plaza petrolera es significativamente mayor que en estudios de servicios estándar. Candidato ⭐⭐ — mejor lead de Comodoro.
- [2026-06-22] Fernando Peinó (Córdoba): CPN + Master Dirección de Negocios UNC, modelo 100% remoto, SAS, tax planning estratégico. Sin email publicado (solo WhatsApp/Instagram). Perfil tech-adjacent muy similar a Bisonni ⭐⭐ y Dutto. Buscar email vía LinkedIn o formulario en corrida futura.
- [2026-06-22] Estudio Guerrero (Córdoba, Raymond Poincaré 7154): socios publicados (Santiago Guerrero, Lucía Lopez, Gianna Fontana, Carla Keuchguerian, Lucila Veliz). Sitio 503 durante la corrida. Candidato para corrida futura cuando el sitio esté accesible.
- [2026-06-22] Comodoro Rivadavia: primera incursión completada. Mercado con perfil Oil & Gas → ángulo diferenciado (volumen + complejidad de clientes energéticos). Candidatos para próximas corridas: Ferreyra (soluciones@estudiocontableferreyra.com.ar), Rayleff (Daniel Rayleff, Gmail), GM Estudio Contable (gmestudiocontable.com). Fuentes: licuo.com.ar/comodoro-rivadavia, telexplorer.com.ar.
- [2026-06-22] Barria & Perea (Comodoro): email estudio@barriayperea.com.ar (dominio propio). Nombre de socios no publicado. Investigar via CPCE Chubut o LinkedIn antes del envío real para personalizar.
- [2026-06-22] Córdoba Capital: ahora con 10 leads (corridas 11/06 y 22/06). Capacidad para 15+ corridas adicionales. Próximas fuentes: Estudio Guerrero (cuando el sitio esté accesible), Dominguez y Asoc (ECONNREFUSED hoy), CPCE Córdoba directorio.
- [2026-06-22] Hito: 60 leads en borrador (12 corridas). Patagonia Sur inaugurada (Comodoro Rivadavia ✓).

## Corrida anterior (2026-06-21)
**Fecha:** 2026-06-21 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables/impositivos — **La Plata** (capital PBA — primera incursión) + **San Luis Capital** (primera incursión — completa cinturón Cuyo)
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads descartados:** 0 (ninguno en La Pampa; ningún duplicado)
**Emails escritos:** 4 (Castaños: dominio propio ✅, Libran: personal ⭐⭐, Enfoque: Gmail, Moreno Chediack: dominio propio ✅)
**Sin email:** 1 (Bonino ⭐ — Vocal CPCE San Luis, candidata prioritaria)
**Archivos:**
- `funnel/leads/new/borrador-2026-06-21.jsonl` — 5 leads
- `funnel/reportes/2026-06-21.md` — reporte completo
**Total acumulado borrador:** 55 leads (11 corridas)

## Gotchas descubiertos (continuación — 2026-06-21)
- [2026-06-21] Estudio Contable Libran (La Plata): Cra. Liliana Patricia Libran, en ejercicio desde 1982, email personal en dominio propio (liliana@estudiolibran.com.ar). Mejor candidata de esta corrida ⭐⭐. Monotributistas, autónomos, PyMEs → base de clientes amplia.
- [2026-06-21] Enfoque Contable (La Plata): único estudio del programa que vende CFO Fraccionado como servicio. Fundadores UNLP (Rodríguez + Bizet). Perfil tech-adjacent similar a Bisonni (BI) y Dutto (servicios informáticos). Ángulo recomendado: "la automatización es lo que viene después del CFO Fraccionado". Email Gmail.
- [2026-06-21] Eleonora Bonino (San Luis): tercer candidato con perfil CPCE Vocal de todo el programa (Rojas Naser ⭐⭐ Jujuy, Melnik ⭐⭐ Catamarca). Patrón confirmado: Vocales de CPCE = adoptadores tempranos de alta probabilidad. Investigar email en corrida futura vía cpcesanluis.org.ar/Matriculados.
- [2026-06-21] San Luis Capital: baja presencia web de estudios (similar a La Rioja). CPCE San Luis (cpcesanluis.org.ar) devolvió 503 durante la corrida. Para corridas futuras: Estudio San Blas (9 de Julio y San Martín), Estudio Bustos & Asociados, Villegas-Temoli (Anacleto Toesca 1889), Dra. Reinaldo (Rivadavia 1305).
- [2026-06-21] La Plata tiene capacidad para 10+ corridas adicionales. Candidatos: Bordagaray y Asociados (20+ años), CSD y Asociados (40+ años, 403), Estudio García (25+ años, La Plata + CABA), Andrea Ducar Contadora, Estudio Paredes.
- [2026-06-21] Cuyo completo: Mendoza ✓, San Juan ✓, San Luis ✓. Hito geográfico.
- [2026-06-21] Decisiones tomadas: La Plata (primera incursión PBA capital provincial) + San Luis Capital (completa Cuyo). 5/5 × 200 al CRM. Total: 55 leads (11 corridas).

## Corrida anterior (2026-06-20)
**Fecha:** 2026-06-20 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables/impositivos — **La Rioja Capital** (primera incursión) + **San Fernando del Valle de Catamarca** (primera incursión)
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads descartados:** 0 (ninguno en La Pampa; ningún duplicado)
**Emails escritos:** 2 (Marnetto: dominio propio ✅, M&S: Gmail)
**Sin email:** 3 (Rivera Michea, Melnik ⭐⭐, Boggio)
**Email status:** 1 verificado dominio propio (Marnetto ⭐), 1 Gmail (M&S), 3 not_found
**Disparador:** Prórroga DDJJ Ganancias/Bienes Personales período 2025 hasta 27/07/2026 (RG ARCA 5851/2026)
**Archivos:**
- `funnel/leads/new/borrador-2026-06-20.jsonl` — 5 leads
- `funnel/reportes/2026-06-20.md` — reporte completo
**Total acumulado borrador:** 50 leads (10 corridas)

## Corrida anterior (2026-06-19)
**Fecha:** 2026-06-19 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables/impositivos — **San Salvador de Jujuy** (NOA — primera incursión en la provincia) + **Posadas, Misiones** (NEA — primera incursión en Misiones)
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads descartados:** 0 (ninguno en La Pampa; ningún duplicado)
**Emails escritos:** 5 (todos con email y copy completo)
**Email status:** 3 verificados de dominio propio (Lasquera, Rojas Naser ⭐⭐, Alvarenga ⭐), 1 Gmail (Zampini), 1 inferido (Grosso Juárez — arnet.com.ar, validar antes de envío)
**Disparador:** Prórroga DDJJ Ganancias/Bienes Personales período 2025 hasta 27/07/2026 (RG ARCA 5851/2026)
**Archivos:**
- `funnel/leads/new/borrador-2026-06-19.jsonl` — 5 leads
- `funnel/reportes/2026-06-19.md` — reporte completo
**Total acumulado borrador:** 45 leads (9 corridas)

## Corrida anterior (2026-06-18)
**Fecha:** 2026-06-18 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables/impositivos — **San Juan Capital** (Cuyo) + **Resistencia, Chaco** (NEA — primera incursión)
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads descartados:** 0 (ninguno en La Pampa; ningún duplicado)
**Emails escritos:** 5 (todos con email y copy completo)
**Email status:** 5 emails de dominio/estudio (0 personales esta corrida); Pronea ⭐ y San Cristóbal ⭐ como candidatos para primer envío en el NEA
**Disparador:** Prórroga DDJJ Ganancias/Bienes Personales período 2025 hasta 27/07/2026 (RG ARCA 5851/2026)
**Archivos:**
- `funnel/leads/new/borrador-2026-06-18.jsonl` — 5 leads
- `funnel/reportes/2026-06-18.md` — reporte completo
**Total acumulado borrador:** 40 leads (8 corridas)

## Corrida anterior (2026-06-17)
**Fecha:** 2026-06-17 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables/impositivos — **Rosario expansión** (Gran Rosario)
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads descartados:** 0 (ninguno en La Pampa; ningún duplicado)
**Emails escritos:** 5 (todos con email y copy completo)
**Email status:** 3 personales verificados (Bisonni: daniel.bisonni@hotmail.com.ar ⭐⭐, Herusa: cpnsamuel@outlook.com ⭐, Pereiro: gustavopereiro@hotmail.com ⭐), 2 genéricos de dominio
**Disparador:** Prórroga DDJJ Ganancias/Bienes Personales período 2025 hasta 27/07/2026 (RG ARCA 5851/2026)
**Archivos:**
- `funnel/leads/new/borrador-2026-06-17.jsonl` — 5 leads
- `funnel/reportes/2026-06-17.md` — reporte completo
**Total acumulado borrador:** 35 leads (7 corridas)

## Corrida anterior (2026-06-16)
**Fecha:** 2026-06-16 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables/impositivos — Santa Fe Capital + Paraná (Entre Ríos) — Corredor Litoral
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads descartados:** 0 (ninguno en La Pampa; ningún duplicado)
**Emails escritos:** 5 (todos con email y copy completo)
**Email status:** 1 personal verificado (Betique: slbetique@outlook.com ⭐), 4 genéricos/de estudio
**Disparador:** Prórroga DDJJ Ganancias/Bienes Personales período 2025 hasta 27/07/2026 (RG ARCA 5851/2026)
**Archivos:**
- `funnel/leads/new/borrador-2026-06-16.jsonl` — 5 leads
- `funnel/reportes/2026-06-16.md` — reporte completo
**Total acumulado borrador:** 30 leads (6 corridas)

## Corrida anterior (2026-06-15)
**Fecha:** 2026-06-15 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables/impositivos — Bahía Blanca (PBA sur) + Neuquén Capital (Patagonia)
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads descartados:** 1 (Lorenzo y Asociados red nacional — precaución La Pampa, mismo caso 11/06)
**Emails escritos:** 5 (todos con email y copy)
**Email status:** 5 genéricos (ningún email personal verificado esta corrida)
**Disparador:** Prórroga DDJJ Ganancias/Bienes Personales período 2025 hasta 27/07/2026 (RG ARCA 5851/2026) + ángulo Oil & Gas / Vaca Muerta para Neuquén
**Archivos:**
- `funnel/leads/new/borrador-2026-06-15.jsonl` — 5 leads
- `funnel/reportes/2026-06-15.md` — reporte completo
**Total acumulado borrador:** 25 leads (5 corridas)
**Próximo bloqueante:** Backend/n8n para envío real. Validar emails antes de activar.

## Corrida anterior (2026-06-14)
**Fecha:** 2026-06-14 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables/impositivos — Salta Capital + Mar del Plata (PBA interior)
**Cupo usado:** 5 leads
**Leads encontrados:** 5
**Leads descartados:** 0 (ninguno en La Pampa; ningún duplicado)
**Emails escritos:** 3
**Emails con copia escrita:** 3 (Diéguez/inferred, Simesen-Bielke/genérico de dominio, Posadas/personal verificado)
**Sin email o sin nombre:** 2 (Apphatie sin email; B&R sin nombre de socio)
**Disparador:** Prórroga DDJJ Ganancias/Bienes Personales período 2025 hasta 27/07/2026 (RG ARCA 5851/2026)
**Archivos:**
- `funnel/leads/new/borrador-2026-06-14.jsonl` — 5 leads
- `funnel/reportes/2026-06-14.md` — reporte completo
**Total acumulado borrador:** 20 leads (4 corridas)
**Próximo bloqueante:** Backend/n8n para envío real. Validar emails antes de activar.

## Decisiones tomadas (continuación)
- [2026-06-17] Corrida de expansión profunda en Rosario (3ª ciudad del país, sub-prospectada). 3 emails personales verificados (Bisonni, Herusa, Pereiro) — mejor tasa de emails personales de todo el programa hasta ahora. Nuevos ángulos: BI/tableros (Bisonni), recupero IVA comex (Pereiro), ISO 9001 (Contadores Rosario). CRM 5/5 × 200.
- [2026-06-16] Corrida expandida al Corredor Litoral: Santa Fe Capital + Paraná (Entre Ríos). Primer lead de Paraná (Borré & Asociados). Nuevo ángulo tech-adjacent para Dutto (único estudio que declara servicios informáticos). 5 emails escritos, 1 email personal verificado (Betique). CRM 5/5 × 200.
- [2026-06-15] Corrida expandida a Bahía Blanca (hub agroindustrial PBA sur) + Neuquén Capital (Oil & Gas / Vaca Muerta). Nuevo ángulo Oil & Gas para Carnicero (Neuquén). 5 emails escritos, todos genéricos. CRM 5/5 × 200.

## Corrida anterior (2026-06-13)
**Fecha:** 2026-06-13 | **Modo:** BORRADOR (sin envíos reales)
**Segmento:** Estudios contables/impositivos — Mendoza Capital + Gran Mendoza + Tucumán (NOA)
**Cupo usado:** 5 leads
**Leads encontrados:** 5 | **Descartados:** 0
**Archivos:** `borrador-2026-06-13.jsonl` / `reportes/2026-06-13.md`

## Corrida anterior (2026-06-12)
**Segmento:** Estudios contables/impositivos — CABA + GBA (Buenos Aires)
**Cupo usado:** 5 leads (lote de expansión metropolitana)
**Leads encontrados:** 5 | **Descartados:** 0
**Archivos:** `borrador-2026-06-12.jsonl` / `reportes/2026-06-12.md`

## Corrida anterior (2026-06-11)
**Segmento:** Estudios contables/impositivos — Córdoba Capital + Rosario (Santa Fe)
**Cupo usado:** 5 leads (lote chico, primera corrida)
**Leads encontrados:** 5 | **Descartados:** 1 (Lorenzo y Asociados — precaución La Pampa)
**Archivos:** `borrador-2026-06-11.jsonl` / `reportes/2026-06-11.md`

## Decisiones tomadas (continuación 2)
- [2027-01-02] Corrida 203: agencias de marketing/comunicación vía directorio Argentina Creativa (fichas con email). Lote 5/5, 5/5 con email, 5/5 cargados (200). Fuente con más páginas sin explotar. Ver reportes/2027-01-02.md.
- [2027-01-01] Corrida 202: seguridad privada/limpieza (seg01). Lote 5/5, 2/5 con email (SSP, Segrup), 5/5 cargados (200). Ver reportes/2027-01-01.md.
- [2026-12-31] Corrida 201: comercio exterior/logística (com01). Lote parcial 4/5, 3/4 con email, 4/4 cargados (200). Escribanías/agencias/inmobiliarias sin emails verificables. Ver reportes/2026-12-31.md.
