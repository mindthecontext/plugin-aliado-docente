# Cambios · Aliado Docente

<!-- Generado al derivar el paquete desde cambios.yaml. No editar a mano. -->

Qué cambia para quien usa este saber, versión por versión. Lo que corre de verdad el servicio lo dice su herramienta `ver_cambios`; esto es la copia del paquete.

## v0.16.0 · 2026-12-12

`ver_articulo` y `buscar` dicen ahora a quién aplica cada norma: a qué tipo de establecimiento (municipal o de un Servicio Local, particular subvencionado, particular pagado), a qué nivel (parvularia, básica, media) y a qué modalidad (regular, especial, adultos). Antes se citaba una norma sin decir si regía en el colegio de quien preguntaba: el Decreto 67 de evaluación se podía aplicar a kínder, donde no rige, o el Decreto 83 de 2015 a la educación media. Cada norma trae `aplica_a` con la frase de su propio texto que lo sostiene, y donde el texto no lo zanja dice `no_derivable` en vez de suponerlo. Algunas partes difieren de su norma y lo dicen: los títulos del Estatuto Docente (el IV es del sector municipal, el V del particular), el coordinador de convivencia del art. 15 de la LGE, que no se exige en los establecimientos rurales ni en los de menos de 150 estudiantes, y el art. 6 del DFL 2 de 1998, cuyas causales de Aula Segura rigen también en el particular pagado. Si la consulta dice el tipo de establecimiento, el nivel o la modalidad, se pueden pasar como filtros: `ver_articulo` advierte antes que nada si la norma no rige ahí, y `buscar` aparta esos artículos en `no_aplican_a_este_establecimiento`. Si no los dice, la respuesta avisa cuando depende de ellos. `listar_cobertura` muestra el alcance de cada norma. Siguen siendo 28 normas.

- Herramientas: `buscar`, `buscar_objetivos`, `fundamentar`, `listar_cobertura`, `obtener_adaptaciones`, `obtener_criterio`, `obtener_didactica`, `obtener_secuencia`, `preparar_respuesta_docente`, `ver_articulo`, `ver_cambios`
- Skills: `adaptar-para-la-diversidad`, `anticipar-dificultades`, `armar-un-material`, `comparar-rutas-de-datos`, `comunicar-a-familias`, `disenar-evaluacion-formativa`, `empezar-aqui`, `ensenar-a-aprender`, `evaluar-recuperacion`, `fundamentar-una-decision`, `ia-en-el-aula`, `ordenar-la-progresion`, `preparar-una-clase`
- Datos: sin manifiesto

## v0.15.0 · 2026-12-11

`ver_articulo` advierte un caso que antes pasaba en silencio: artículos que la BCN sirve ya cambiados por la Ley 21.040 para los Servicios Locales, aunque esa ley dice que esos cambios rigen solo desde el traspaso y no donde el municipio sigue a cargo. Son cinco: los arts. 20, 31 bis, 47 y 64 del Estatuto Docente (la dotación, la comisión que selecciona directores, las asignaciones y la planilla complementaria) y el 92 de la Ley 20.529 (el administrador provisional). A un liceo municipal se le citaba, por ejemplo, que su comisión de selección la integra un representante del Servicio Local. Ahora viene el aviso y, en los cuatro del Estatuto, el texto que rige en un colegio municipal, en `texto_sin_traspaso`, leído en Ley Chile (BCN) en su versión anterior al 24-11-2017. En el 92 no hay texto, porque cambió otra vez en 2019, y la respuesta remite a Ley Chile. Además, los arts. 18 M, 18 N, 18 Ñ y 18 S del Estatuto dicen ahora lo que se encontró sobre el Decreto 142 de 2025, que la BCN nombra como el reglamento del que dependen: modifica la Red Maestros de Maestros y no habla de la inducción que regulan esos artículos. Por eso sigue sin afirmarse cuál de los dos textos rige. Siguen siendo 28 normas.

- Herramientas: `buscar`, `buscar_objetivos`, `fundamentar`, `listar_cobertura`, `obtener_adaptaciones`, `obtener_criterio`, `obtener_didactica`, `obtener_secuencia`, `preparar_respuesta_docente`, `ver_articulo`, `ver_cambios`
- Skills: `adaptar-para-la-diversidad`, `anticipar-dificultades`, `armar-un-material`, `comparar-rutas-de-datos`, `comunicar-a-familias`, `disenar-evaluacion-formativa`, `empezar-aqui`, `ensenar-a-aprender`, `evaluar-recuperacion`, `fundamentar-una-decision`, `ia-en-el-aula`, `ordenar-la-progresion`, `preparar-una-clase`
- Datos: sin manifiesto

## v0.14.0 · 2026-12-11

`ver_articulo` trae ahora el texto que rige cuando ocurre el evento de un cambio pendiente, en `texto_diferido`. Son 79 artículos, casi todos del Estatuto Docente, la Ley 20.529, la Ley SEP y la LGE, que la Ley 21.040 cambió para los colegios que pasan a un Servicio Local de Educación Pública. Hasta ahora se citaba solo el texto anterior al traspaso, con un enlace al modificado: a un liceo ya traspasado se le podía citar, por ejemplo, que su dotación docente la fija el municipio. Ahora vienen los dos, cada uno diciendo a quién rige, y el aviso pide preguntar en qué caso está el colegio o dar los dos. El texto diferido se leyó en Ley Chile (BCN) y lleva su enlace y sus anotaciones. En los arts. 18 M, 18 N, 18 Ñ y 18 S del Estatuto el cambio espera un reglamento, no un traspaso: la respuesta dice lo que anota la BCN y no afirma cuál de los dos textos rige. `buscar` no cambia: avisa que el texto diferido está en `ver_articulo`. Siguen siendo 28 normas.

- Herramientas: `buscar`, `buscar_objetivos`, `fundamentar`, `listar_cobertura`, `obtener_adaptaciones`, `obtener_criterio`, `obtener_didactica`, `obtener_secuencia`, `preparar_respuesta_docente`, `ver_articulo`, `ver_cambios`
- Skills: `adaptar-para-la-diversidad`, `anticipar-dificultades`, `armar-un-material`, `comparar-rutas-de-datos`, `comunicar-a-familias`, `disenar-evaluacion-formativa`, `empezar-aqui`, `ensenar-a-aprender`, `evaluar-recuperacion`, `fundamentar-una-decision`, `ia-en-el-aula`, `ordenar-la-progresion`, `preparar-una-clase`
- Datos: sin manifiesto

## v0.13.5 · 2026-12-11

Corrige el texto de la 0.13.4 en `ver_cambios`: contaba una norma menos de las que entrega `listar_cobertura`, que son 28 normas. La lista ya las traía todas; solo el texto estaba mal. Nada más cambia.

- Herramientas: `buscar`, `buscar_objetivos`, `fundamentar`, `listar_cobertura`, `obtener_adaptaciones`, `obtener_criterio`, `obtener_didactica`, `obtener_secuencia`, `preparar_respuesta_docente`, `ver_articulo`, `ver_cambios`
- Skills: `adaptar-para-la-diversidad`, `anticipar-dificultades`, `armar-un-material`, `comparar-rutas-de-datos`, `comunicar-a-familias`, `disenar-evaluacion-formativa`, `empezar-aqui`, `ensenar-a-aprender`, `evaluar-recuperacion`, `fundamentar-una-decision`, `ia-en-el-aula`, `ordenar-la-progresion`, `preparar-una-clase`
- Datos: sin manifiesto

## v0.13.4 · 2026-12-10

`listar_cobertura` dice ahora qué normas escolares trae el saber. Antes no había una lista oficial: para responder «¿qué leyes tienes?», el modelo la armaba con la descripción de `ver_articulo` y con lo que había visto en la conversación. Ahora la respuesta trae, en `normas`, las 28 normas con su vigencia: vigente, aún no vigente (desde cuándo rige) o derogada (y por cuál). También dice si `buscar` encuentra la norma entera o solo algunos artículos, como el art. 288 bis del Código Penal, y da el enlace a la BCN. La lista sale del mismo registro que sirve los artículos, así que no puede quedar atrás cuando se sumen normas. Además, `ver_articulo` suma la Ley 19.628 de datos personales, que es la que rige hoy. Ahora son 28 normas y 2.718 artículos. Hasta ahora el saber decía que regía la 19.628 pero no la traía. Llega con un aviso: su texto rige hasta el 14-10-2027, y desde el 15-10-2027 la Ley 21.719 lo reemplaza. «Datos personales» a secas lleva a la 19.628; la 21.719 se pide por su número o como «nueva ley de datos personales». `buscar` la encuentra entera. Los artículos de la 21.719 que modifican la 19.628 ahora apuntan a su texto vigente y avisan que esos cambios todavía no rigen.

- Herramientas: `buscar`, `buscar_objetivos`, `fundamentar`, `listar_cobertura`, `obtener_adaptaciones`, `obtener_criterio`, `obtener_didactica`, `obtener_secuencia`, `preparar_respuesta_docente`, `ver_articulo`, `ver_cambios`
- Skills: `adaptar-para-la-diversidad`, `anticipar-dificultades`, `armar-un-material`, `comparar-rutas-de-datos`, `comunicar-a-familias`, `disenar-evaluacion-formativa`, `empezar-aqui`, `ensenar-a-aprender`, `evaluar-recuperacion`, `fundamentar-una-decision`, `ia-en-el-aula`, `ordenar-la-progresion`, `preparar-una-clase`
- Datos: sin manifiesto

## v0.13.3 · 2026-12-10

Corrige un aviso de `buscar`. En `antes_de_concluir_que_no_esta`, la 0.13.2 decía que el saber no trae «toda norma fuera de las 25», cuando ya eran 27. Con eso, el Código Penal y la Ley 20.422, recién sumados, podían darse por ausentes. Ahora la cifra sale del registro de normas, así que no puede volver a quedar atrás. Nada más cambia.

- Herramientas: `buscar`, `buscar_objetivos`, `fundamentar`, `listar_cobertura`, `obtener_adaptaciones`, `obtener_criterio`, `obtener_didactica`, `obtener_secuencia`, `preparar_respuesta_docente`, `ver_articulo`, `ver_cambios`
- Skills: `adaptar-para-la-diversidad`, `anticipar-dificultades`, `armar-un-material`, `comparar-rutas-de-datos`, `comunicar-a-familias`, `disenar-evaluacion-formativa`, `empezar-aqui`, `ensenar-a-aprender`, `evaluar-recuperacion`, `fundamentar-una-decision`, `ia-en-el-aula`, `ordenar-la-progresion`, `preparar-una-clase`
- Datos: sin manifiesto

## v0.13.2 · 2026-12-10

`ver_articulo` suma dos normas, que antes se citaban de memoria: el Código Penal, por su art. 288 bis (portar armas cortantes o punzantes en un establecimiento de enseñanza sin poder justificarlo), y la Ley 20.422 sobre inclusión social de personas con discapacidad, cuyos arts. 34 a 42 obligan a los colegios a hacer las adecuaciones que necesiten los alumnos con discapacidad. Ahora son 27 normas y 2.691 artículos, y las dos llegan con su vigencia verificada en la BCN. Se piden por su nombre («Código Penal», «Ley 20.422», «ley de discapacidad»). `buscar` encuentra solo esas partes: el 288 bis y los arts. 34 a 42. El resto del Código Penal y de la Ley 20.422 se abre con `ver_articulo`, pero no aparece en una búsqueda.

- Herramientas: `buscar`, `buscar_objetivos`, `fundamentar`, `listar_cobertura`, `obtener_adaptaciones`, `obtener_criterio`, `obtener_didactica`, `obtener_secuencia`, `preparar_respuesta_docente`, `ver_articulo`, `ver_cambios`
- Skills: `adaptar-para-la-diversidad`, `anticipar-dificultades`, `armar-un-material`, `comparar-rutas-de-datos`, `comunicar-a-familias`, `disenar-evaluacion-formativa`, `empezar-aqui`, `ensenar-a-aprender`, `evaluar-recuperacion`, `fundamentar-una-decision`, `ia-en-el-aula`, `ordenar-la-progresion`, `preparar-una-clase`
- Datos: sin manifiesto

## v0.13.1 · 2026-12-10

`fundamentar` ya no se corta en el cliente. Con los valores por defecto la respuesta pesaba entre 45 y 57 mil caracteres, y en una prueba con preguntas de docentes el cliente cortó 18 de 48 llamadas: el modelo recibía un aviso de «demasiado grande» en vez de los fragmentos. Ahora la respuesta no pasa de 40.000 caracteres. Los fragmentos que no caben llegan al final sin su texto, con `texto_omitido`, su título, su institución, su nivel de autoridad, su resumen y sus cautelas: sirven para saber que existen y qué advierten, no para citarlos. La respuesta dice cuántos se omitieron y cómo leerlos, con una consulta más acotada o un `limite` menor. Con los valores por defecto llegan enteros 3 o 4 de los 6. Qué fragmentos se recuperan y en qué orden no cambia.

- Herramientas: `buscar`, `buscar_objetivos`, `fundamentar`, `listar_cobertura`, `obtener_adaptaciones`, `obtener_criterio`, `obtener_didactica`, `obtener_secuencia`, `preparar_respuesta_docente`, `ver_articulo`, `ver_cambios`
- Skills: `adaptar-para-la-diversidad`, `anticipar-dificultades`, `armar-un-material`, `comparar-rutas-de-datos`, `comunicar-a-familias`, `disenar-evaluacion-formativa`, `empezar-aqui`, `ensenar-a-aprender`, `evaluar-recuperacion`, `fundamentar-una-decision`, `ia-en-el-aula`, `ordenar-la-progresion`, `preparar-una-clase`
- Datos: sin manifiesto

## v0.13.0 · 2026-12-09

Nueva herramienta `ver_articulo`: el texto vigente de un artículo de 25 normas escolares, tal como lo trae la BCN, para citarlo con su letra exacta en vez de recordarlo. Trae la LGE, el Estatuto Docente, el DFL 2/1998 de subvenciones, los decretos 67/2018, 170/2009, 83/2015, 24/2005 y 79/2004, las leyes 20.903, 20.845, 21.128, 20.536, 19.979, 20.248 (SEP), 21.040, 21.545, 21.809, 21.827, 21.719, 21.430 y 20.529, el Código Procesal Penal y, como históricos derogados, los decretos 511/1997, 112/1999 y 83/2001 (1.921 artículos). Cada artículo viene con la vigencia de su norma, verificada a mano: vigente, derogada (y por cuál) o aún no vigente (la Ley 21.719 no rige hasta el 15-10-2027), y lo advierte antes que nada. Acepta los nombres de uso («LGE», «Ley SEP», «Aula Segura»); si el número es ambiguo («Decreto 83», que hay de 2001 y de 2015) devuelve las dos y no elige. Los 67 artículos que solo modifican otra norma (como el 2 de la Ley 20.845) lo dicen antes de su texto y apuntan al artículo que rige, en `modifica`; las reglas propias de esas mismas leyes se sirven sin ese aviso. En 16 artículos (entre ellos el 10 de la LGE) el archivo de la BCN trae el texto cortado: se completaron desde la ficha de la misma norma en Ley Chile. En otros 9 falta una tabla que la BCN publica como imagen, y se advierte. Las notas de la BCN que dicen cómo o desde cuándo rige un artículo viajan con él, separadas del texto legal: el 13 de la LGE dice que el cupo prioritario en particulares pagados es uno por nivel en 2026 y uno por curso en 2027. En 80 artículos hay un cambio que espera un evento, casi siempre el traspaso del colegio a un Servicio Local: el texto es el anterior al cambio, y se advierte con el enlace al modificado cuando la BCN lo ofrece. Nueva herramienta `buscar`: recibe una situación en palabras de la persona («quieren echar a mi hijo por una pelea») y devuelve los artículos candidatos que rigen, con un extracto y sus avisos. Lo derogado, lo que aún no rige y lo que solo modifica otra norma viene aparte, igual que las orientaciones. Trae `antes_de_concluir_que_no_esta`, con las materias que resuelve otro organismo. En 30 preguntas de prueba trajo el artículo esperado entre los diez primeros en 22; `fundamentar`, en 3. Busca por palabras, no por significado: son candidatos, y el que se cite se abre con `ver_articulo`. Los skills que responden normativa (fundamentar una decisión, adaptar para la diversidad y comunicar a familias) parten ahora por `buscar` y abren con `ver_articulo` lo que citan. `fundamentar` queda para respaldo pedagógico: orientaciones, evidencia y anexos de decretos; recupera igual que antes. Se corrigieron además las síntesis que usan esos skills, que repetían la causal de expulsión anterior: cada línea que cita un artículo se contrastó con su texto y la revisó una persona. Además, `fundamentar` avisa cuando un fragmento dice algo que ya no rige. Son 27 fragmentos, verificados a mano en la BCN y en ayudamineduc.cl: la guía del Mineduc sobre IA, que da por vigente la Ley 21.719 desde el 1-12-2026 (la Ley 21.855 la postergó al 15-10-2027); los 18 fragmentos de la Ley 20.845, que es una ley modificatoria y no el texto vigente del DFL 2/1998; y 8 fragmentos sobre la priorización curricular, que rigió hasta 2025. Cada uno trae `aviso_vigencia` y la respuesta lo advierte. Se retiraron dos afirmaciones de la curaduría automática que repetían la fecha antigua de la Ley 21.719. El corpus (v0.1) no cambia. También la priorización curricular deja de servirse como si rigiera: los objetivos traían «basal», «complementario» o «transversal» de la Priorización Curricular 2023-2025, que rigió hasta 2025, y «basal» se leía como «no se puede omitir». Ahora viene como `priorizacion_historica`, con la nota de que ya no rige y de que hoy todos los objetivos de las Bases Curriculares son obligatorios, y con su fuente. El campo `priorizacion` desaparece de las respuestas; el grafo (v1.3) no cambia.

- Herramientas: `buscar`, `buscar_objetivos`, `fundamentar`, `listar_cobertura`, `obtener_adaptaciones`, `obtener_criterio`, `obtener_didactica`, `obtener_secuencia`, `preparar_respuesta_docente`, `ver_articulo`, `ver_cambios` · aparece `buscar`, `ver_articulo`
- Skills: `adaptar-para-la-diversidad`, `anticipar-dificultades`, `armar-un-material`, `comparar-rutas-de-datos`, `comunicar-a-familias`, `disenar-evaluacion-formativa`, `empezar-aqui`, `ensenar-a-aprender`, `evaluar-recuperacion`, `fundamentar-una-decision`, `ia-en-el-aula`, `ordenar-la-progresion`, `preparar-una-clase`
- Datos: sin manifiesto

## v0.12.5 · 2026-11-11

Sin cambios en lo que responde. El paquete trae una carpeta nueva que se instala igual en Claude y en un espacio de trabajo de ChatGPT, desde una sola entrada del catálogo: antes el espacio de trabajo de ChatGPT rechazaba la versión de Claude porque sus skills no declaraban su nombre.

- Herramientas: `buscar_objetivos`, `fundamentar`, `listar_cobertura`, `obtener_adaptaciones`, `obtener_criterio`, `obtener_didactica`, `obtener_secuencia`, `preparar_respuesta_docente`, `ver_cambios`
- Skills: `adaptar-para-la-diversidad`, `anticipar-dificultades`, `armar-un-material`, `comparar-rutas-de-datos`, `comunicar-a-familias`, `disenar-evaluacion-formativa`, `empezar-aqui`, `ensenar-a-aprender`, `evaluar-recuperacion`, `fundamentar-una-decision`, `ia-en-el-aula`, `ordenar-la-progresion`, `preparar-una-clase`
- Datos: sin manifiesto

## v0.12.4 · 2026-09-18

Sin cambios para quien lo usa. Por dentro, el servicio ahora comprueba al arrancar que puede leer el registro de contratos y lo declara en su chequeo de salud: si no puede, el despliegue queda en rojo en vez de pasar en verde con el servicio rechazando a todo el mundo.

- Herramientas: `buscar_objetivos`, `fundamentar`, `listar_cobertura`, `obtener_adaptaciones`, `obtener_criterio`, `obtener_didactica`, `obtener_secuencia`, `preparar_respuesta_docente`, `ver_cambios`
- Skills: `adaptar-para-la-diversidad`, `anticipar-dificultades`, `armar-un-material`, `comparar-rutas-de-datos`, `comunicar-a-familias`, `disenar-evaluacion-formativa`, `empezar-aqui`, `ensenar-a-aprender`, `evaluar-recuperacion`, `fundamentar-una-decision`, `ia-en-el-aula`, `ordenar-la-progresion`, `preparar-una-clase`
- Datos: sin manifiesto

## v0.12.3 · 2026-09-15

Si tu cuenta está autenticada pero no tiene habilitado este servicio, ahora te lo dice: el conector aparece conectado, y al usarlo recibes el motivo y a quién pedir la habilitación. Antes aparecía como si faltara autorizar, y volver a autorizar no lo arreglaba.

- Herramientas: `buscar_objetivos`, `fundamentar`, `listar_cobertura`, `obtener_adaptaciones`, `obtener_criterio`, `obtener_didactica`, `obtener_secuencia`, `preparar_respuesta_docente`, `ver_cambios`
- Skills: `adaptar-para-la-diversidad`, `anticipar-dificultades`, `armar-un-material`, `comparar-rutas-de-datos`, `comunicar-a-familias`, `disenar-evaluacion-formativa`, `empezar-aqui`, `ensenar-a-aprender`, `evaluar-recuperacion`, `fundamentar-una-decision`, `ia-en-el-aula`, `ordenar-la-progresion`, `preparar-una-clase`
- Datos: sin manifiesto

## v0.12.2 · 2026-09-15

El saber dice qué cambió de una versión a otra y en qué versión está corriendo: aparece `ver_cambios`. Y si es la primera vez que te conectas —o te conectas desde una cuenta que el servicio todavía no conoce, con tu mismo correo—, tu cuenta queda reconocida en la primera consulta también cuando el servicio acaba de arrancar. Lo que ya respondía sigue igual.

- Herramientas: `buscar_objetivos`, `fundamentar`, `listar_cobertura`, `obtener_adaptaciones`, `obtener_criterio`, `obtener_didactica`, `obtener_secuencia`, `preparar_respuesta_docente`, `ver_cambios`
- Skills: `adaptar-para-la-diversidad`, `anticipar-dificultades`, `armar-un-material`, `comparar-rutas-de-datos`, `comunicar-a-familias`, `disenar-evaluacion-formativa`, `empezar-aqui`, `ensenar-a-aprender`, `evaluar-recuperacion`, `fundamentar-una-decision`, `ia-en-el-aula`, `ordenar-la-progresion`, `preparar-una-clase`
- Datos: sin manifiesto

## Línea base · v0.12.1 · 2026-09-15

Así está el saber cuando empieza este registro. Acompaña a docentes de Matemática y de Lenguaje y Comunicación, de 1° básico a II° medio, sobre el currículum chileno: qué cubre y qué no (`listar_cobertura`), qué objetivos de aprendizaje hay por asignatura, nivel, eje o tema (`buscar_objetivos`), sus errores comunes, remediaciones, contextos e indicadores (`obtener_didactica`), sus adecuaciones y estrategias para estudiantes con necesidades educativas especiales (`obtener_adaptaciones`), qué viene antes y después (`obtener_secuencia`), el criterio pedagógico curado por ámbito (`obtener_criterio`), fragmentos citables de normativa, orientaciones oficiales y evidencia (`fundamentar`) y un expediente listo para responder a una docente (`preparar_respuesta_docente`). Responde contra el grafo v1.3 (619 objetivos) y el corpus v0.1 (1167 fragmentos de 37 fuentes), y cada respuesta dice contra qué versión respondió.

- Herramientas: no derivable
- Skills: `adaptar-para-la-diversidad`, `anticipar-dificultades`, `armar-un-material`, `comparar-rutas-de-datos`, `comunicar-a-familias`, `disenar-evaluacion-formativa`, `empezar-aqui`, `ensenar-a-aprender`, `evaluar-recuperacion`, `fundamentar-una-decision`, `ia-en-el-aula`, `ordenar-la-progresion`, `preparar-una-clase`
- Datos: sin manifiesto

Antes de v0.12.1 no hay registro de cambios.
