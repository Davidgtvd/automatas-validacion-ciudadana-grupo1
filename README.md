# Validación de Datos Ciudadanos mediante Lenguajes Formales

**Asignatura:** Teoría de Autómatas y Computabilidad Avanzada (Ciclo 6)  
**Docente:** Ing. Genoveva Suing Albito  
**Institución:** Universidad Nacional de Loja (UNL)  

## Integrantes y Roles (Grupo 1)
* **Jorge Luzuriaga:** Coordinación
* **Emilio Jaramillo:** Nivel léxico (Expresiones Regulares)
* **Mateo Chamba:** Nivel de estados (Autómatas Finitos en JFLAP)
* **María Chuico:** Nivel sintáctico (Gramática Libre de Contexto)
* **David Toledo:** Implementación del prototipo en Python y pruebas unitarias

## Estructura del Repositorio
```text
├── prototipo_ciudadano/
│   ├── prototipo_ciudadano.py      # Código fuente principal (ER + Módulo 10, AFD, GLC y unittest)
│   └── prototipo_ciudadano.ipynb   # Cuaderno ejecutable de Google Colab con salidas
├── Archivos jff/
│   ├── 1_afd_placa_min.jff         # AFD mínimo de la placa vehicular (JFLAP 7.1)
│   ├── 2_afd_celular_min.jff       # AFD mínimo del teléfono celular (JFLAP 7.1)
│   ├── 3_afd_estados.jff           # AFD del ciclo de vida del trámite (JFLAP 7.1)
│   ├── 4_registro_GLC.jff          # Gramática libre de contexto del registro JSON anidado (JFLAP 7.1)
│   └── *.png                       # Capturas de cada modelo en JFLAP
└── README.md                       # Documentación del proyecto
```

## Ejecución
```bash
python prototipo_ciudadano/prototipo_ciudadano.py
```
El script muestra la demostración por niveles y ejecuta las 4 pruebas unitarias.
