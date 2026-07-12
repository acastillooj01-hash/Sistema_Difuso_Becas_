## Preguntas de análisis
# 1. ¿Qué diferencia existe entre lógica clásica y lógica difusa?

La lógica clásica trabaja con valores absolutos, donde algo puede ser verdadero o falso. En cambio, la lógica difusa permite valores intermedios, utilizando grados de pertenencia entre 0 y 1 para representar situaciones más cercanas al razonamiento humano.

# 2. ¿Qué es un grado de pertenencia?

Es un valor que indica qué tanto un elemento pertenece a un conjunto difuso. Puede tomar valores entre 0 y 1, donde 0 significa que no pertenece y 1 que pertenece completamente.

# 3. ¿Por qué un estudiante puede pertenecer parcialmente a dos conjuntos al mismo tiempo?

Porque en la lógica difusa los límites no son estrictos. Por ejemplo, un estudiante con promedio 15 puede pertenecer parcialmente al conjunto "medio" y también al conjunto "alto".

# 4. ¿Qué representa la fuzzificación?

La fuzzificación transforma valores numéricos reales en valores difusos, asignándoles grados de pertenencia dentro de categorías como bajo, medio o alto.

# 5. ¿Qué representa la defuzzificación?

La defuzzificación convierte el resultado difuso obtenido por las reglas en un valor numérico final que puede ser interpretado para tomar una decisión.

# 6. ¿Qué regla difusa considera más importante en este laboratorio?

La regla que considera más importante es la que combina un alto rendimiento académico y una alta asistencia para asignar una alta prioridad de beca, ya que representa un perfil con buen desempeño.

# 7. ¿Qué diferencia encontró entre la lógica difusa y la regla rígida?

La lógica difusa permite evaluar casos intermedios y considerar diferentes grados de cumplimiento, mientras que la regla rígida solo acepta condiciones exactas y puede descartar estudiantes que tienen características similares.

# 8. ¿Qué riesgos tendría usar este sistema para asignar becas reales?

El principal riesgo sería generar decisiones injustas si las reglas o funciones de pertenencia están mal definidas. También podría introducir sesgos si no se consideran suficientes variables.

# 9. ¿Qué variables adicionales agregaría para mejorar el sistema?

Agregaría variables como situación económica familiar, número de integrantes del hogar, rendimiento histórico, discapacidad o situaciones especiales del estudiante.

# 10. ¿En qué otros contextos se podría aplicar un sistema difuso?

Podría aplicarse en selección de personal, diagnóstico médico, sistemas de recomendación, evaluación crediticia, control industrial y toma de decisiones donde existan factores variables.

# ¿El sistema se volvió más justo al considerar la situación económica? Justifique técnica y éticamente.

Sí, el sistema se volvió más justo porque ahora considera una variable adicional que representa la necesidad económica del estudiante. Técnicamente, la lógica difusa permite combinar esta información con el rendimiento académico mediante reglas más flexibles. Éticamente, ayuda a evitar que la beca sea asignada únicamente por mérito académico, considerando también las condiciones del estudiante.

## Conclusión

En este laboratorio se desarrolló un sistema difuso para evaluar la prioridad de becas considerando variables como promedio académico, asistencia y participación. Se implementaron funciones de pertenencia, reglas difusas e inferencia para obtener una recomendación numérica. Además, se agregó la variable situación económica, permitiendo que el sistema considere factores sociales junto con el desempeño académico. Los resultados demostraron que la lógica difusa permite tomar decisiones más flexibles que una regla rígida, ya que puede trabajar con valores intermedios y diferentes escenarios. Este enfoque puede ser útil para sistemas de apoyo a decisiones donde intervienen factores humanos y no existe una clasificación completamente exacta.