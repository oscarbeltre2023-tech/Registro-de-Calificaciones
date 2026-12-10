# Registro-de-Calificaciones

- Nombre: Oscar Beltre
- Matrícula: 2025-1651

Descripción
Aplicación de escritorio en C# (Windows Forms) desarrollada en un solo formulario (`frmNotas`) para calcular el promedio de tres calificaciones por estudiante, determinar si aprueba o reprueba, validar campos con `ErrorProvider` y mostrar alertas con `MessageBox`.

Datos de entrada
- `txtMatricula`: matrícula del estudiante (no puede estar vacía).
- `txtNombre`: nombre del estudiante (no puede estar vacío ni contener números o símbolos).
- `txtNota1`, `txtNota2`, `txtNota3`: tres calificaciones numéricas entre `0` y `100`.

Proceso
1. Se validan los campos con `ErrorProvider`. Si hay errores, se muestra una alerta `MessageBoxIcon.Error`.
2. Se calcula el promedio: `promedio = (nota1 + nota2 + nota3) / 3`.
3. Se determina el estado: **Aprobado** si el promedio es `>= 70`; **Reprobado** si es `< 70` (mostrando una alerta `MessageBoxIcon.Warning`).
4. Se actualizan los contadores y acumuladores (`estudiantes`, `aprobados`, `reprobados`, `sumaPromedios` y `promedioMayor`) y se desactiva el botón **Registrar** hasta presionar **Nuevo**.

Salida
- En pantalla: promedio, estado del estudiante y resumen acumulado del curso (aprobados, reprobados, promedio del curso y promedio mayor).
- En `MessageBox`: resumen general del curso (`MessageBoxIcon.Information`), advertencia si no hay estudiantes o si el promedio es menor de 70 (`MessageBoxIcon.Warning`) y confirmación de salida (`MessageBoxIcon.Question`).

