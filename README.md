# Tipos-de-datos
"""
Programa: Calculadora de Promedio y Estado Académico
Descripción: Este programa solicita datos al usuario (nombre, asistencia y calificaciones),
calcula el promedio final y determina mediante lógica booleana si el estudiante aprueba
o reprueba basándose en su rendimiento y asistencia.
Autor: Alison Chilan
Fecha: 2026-01-11
"""


def gestionar_calificaciones():
    print("--- SISTEMA DE GESTIÓN ACADÉMICA ---")

    # --- Entrada de Datos (Inputs) ---

    # STRING: Ingreso de texto para el nombre
    nombre_estudiante = input("Ingrese el nombre del estudiante: ")

    # STRING: Nombre de la materia
    materia = input("Ingrese la materia: ")

    # INTEGER: Ingreso de número entero para la asistencia (0-100)
    porcentaje_asistencia = int(input("Ingrese el % de asistencia total (ej. 85): "))

    # FLOAT: Ingreso de números decimales para las notas
    nota_parcial_1 = float(input("Ingrese nota del Parcial 1 (0-10): "))
    nota_parcial_2 = float(input("Ingrese nota del Parcial 2 (0-10): "))

    # --- Procesamiento (Lógica) ---

    # Calculamos el promedio (Float)
    promedio_final = (nota_parcial_1 + nota_parcial_2) / 2

    # Constantes de requisitos
    ASISTENCIA_MINIMA = 75
    NOTA_MINIMA = 7.0

    # BOOLEAN: Evaluación lógica compuesta (Debe cumplir AMBAS condiciones)
    # El estudiante aprueba si su promedio es >= 7.0 Y su asistencia >= 75%
    es_aprobado = (promedio_final >= NOTA_MINIMA) and (porcentaje_asistencia >= ASISTENCIA_MINIMA)

    # --- Salida de Resultados (Output) ---

    print("\n" + "=" * 30)
    print(f"REPORTE FINAL: {materia.upper()}")
    print("=" * 30)
    print(f"Estudiante: {nombre_estudiante}")
    print(f"Asistencia: {porcentaje_asistencia}%")
    print(f"Promedio  : {promedio_final:.2f}")  # .2f limita a 2 decimales
    print("-" * 30)
    print(f"Estado Aprobado: {es_aprobado}")  # Imprimirá True o False
    print("=" * 30)


# Punto de entrada del script
if __name__ == "__main__":
    gestionar_calificaciones()
