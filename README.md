# Proyecto 5: Dashboard operacional de citas médicas ambulatorias (Power BI & Power Query).

Dashboard de 4 páginas en Power BI para monitorear la inasistencia a citas médicas, entender qué factores se asocian a ella y priorizar dónde actuar. l Fuente: dataset público correspondiente al sistema de salud de Brasil del 2016. Incluye indicadores de gestión, alertas frente a una meta y recomendaciones de mejora.

Resumen ejecutivo:

Preguntas que responde:
-¿Cuánta inasistencia hay y cómo evoluciona día a día frente a la meta?
-¿Qué factores se asocian a que un paciente no asista: espera, día de la semana, edad, recordatorio?
-¿En qué barrios conviene actuar primero?
-¿Qué acciones de mejora se pueden proponer y cómo monitorearlas?

Resultados clave:

- Citas analizadas	110.521
- Tasa de inasistencia global	20,2 % (meta definida: 15 %)
- Espera promedio	10,2 días
- Citas agendadas para el mismo día	34,9 %
- Pacientes únicos	~62 mil
- Barrios críticos (de 74 evaluados)	35

Hallazgos:

- La espera es el factor más fuerte: la inasistencia pasa de 4,6 % (cita el mismo día) a 24 % con 1 a 7 días de espera, y supera el 30 % desde los 8 días.
- El 36 % de las citas se agenda con más de 7 días de espera: ahí se concentra el problema.
- El día de la semana pesa poco: de lunes a viernes la tasa se mueve entre 19 % y 21 %.
- La inasistencia baja con la edad: 23,3 % entre 18 y 39 años y 15,5 % en mayores de 65.
- Con igual tiempo de espera, las citas con recordatorio por SMS tienen entre 6 y 7 puntos menos de inasistencia a partir de los 8 días de espera (por ejemplo, 28,1 % frente a 33,8 % entre 8 y 14 días). Entre 1 y 7 días casi no hay diferencia.

Recomendaciones propuestas:

- Reducir los tiempos de espera, empezando por las citas agendadas a más de 7 días.
-Extender el recordatorio por SMS a las ~16 mil citas con espera mayor a 7 días que hoy no lo reciben.
- Reforzar el contacto con recordatorios adicionales en pacientes menores de 40 años.
- Priorizar la gestión en los barrios críticos de mayor volumen: Maria Ortiz, Resistência, Itararé, Centro y Jesus de Nazareth.
- Probar el efecto del recordatorio con un piloto controlado antes de ampliarlo.
- Monitorear semanalmente la tasa frente a la meta con este tablero.

Estructura del dashboard:

Página 1: Resumen ejecutivo	KPIs, estado frente a la meta, tendencia diaria de citas e inasistencia, filtros por fecha, barrio, sexo y tramo de edad.
Página 2: Desempeño operacional	Tasa de inasistencia según días de espera, día de la semana, tramo de edad y recordatorio SMS (misma escala 0-40 % y línea de meta en los cuatro gráficos).
Página 3: Alertas y plan de acción	Indicadores de priorización y tabla de barrios con semáforo (solo barrios con 100 o más citas).
Página 4: Hallazgos y recomendaciones	Conclusiones, acciones propuestas y limitaciones.

Fuente de datos: 

Dataset: Medical Appointment No Shows (Kaggle).
Tamaño original: 110.527 citas, 14 variables.
Período de las citas: 29 de abril al 8 de junio de 2016.
Variables: fecha de agendamiento, fecha de la cita, edad, sexo, barrio, recordatorio por SMS, condiciones de salud e inasistencia
Limpieza y preparación (Power Query).

Problemas detectados y qué hice.

- Columnas en inglés y con errores de tipeo: renombré todas las columnas al español.
- Las fechas venían en UTC y Power Query las corría un día hacia atrás al convertirlas: eliminé la zona horaria antes de convertir (DateTimeZone.RemoveZone); así la fecha de la cita queda correcta.
- 5 citas con fecha anterior a la de agendamiento: las excluí por ser errores de registro.
- 1 registro con edad negativa: lo excluí.
- No-show usa "Yes" para quien no asistió: creé una columna numérica Inasistencia_Num (1 = no asistió) para evitar confusiones
Modelo y medidas (DAX)

Columnas calculadas: Dias_Espera, Inasistencia_Num, Dia_Semana, Tramo_Edad, Tramo_Espera, Recordatorio.

Medidas principales: Total Citas, Citas No Asistidas, Tasa Inasistencia, Espera Promedio, % Citas Mismo Día, Pacientes Únicos, Meta Inasistencia, Brecha vs Meta, Estado Alerta.

Medidas "válidas" para barrios: Tasa Barrio Válida, Brecha Válida y Estado Alerta Válido calculan solo con 100 o más citas. Las usé porque con pocas citas la tasa es muy inestable (por ejemplo, un barrio con 8 citas marcaba "en meta" sin base suficiente).

Criterio de alertas (supuesto definido para este análisis):

🟢 En meta: hasta 15 %
🟡 Alerta: entre 15 % y 20 %
🔴 Crítico: sobre 20 % (meta + 5 puntos)

Decisiones de diseño.

- Títulos de los gráficos redactados como conclusión, no como descripción.
- Misma escala y línea de meta en los gráficos comparables, para que se puedan leer entre sí.
- Una sola paleta (azul y naranja) y los colores de semáforo reservados para las alertas.
- Filtros sincronizados entre páginas.
  
Limitaciones.

- Los resultados muestran asociaciones, no causas comprobadas.
- Datos públicos de otro sistema de salud (Brasil, 2016), usados como caso de práctica.
- La meta de 15 %, los umbrales de alerta y el mínimo de 100 citas por barrio son supuestos definidos para este análisis.
- No hay información sobre el motivo de consulta ni la urgencia de cada cita, que podrían explicar parte de las diferencias.
- Solo hay datos de asistencia, no de cancelaciones ni reprogramaciones.
