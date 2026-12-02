# holamundo

## Proyecto Integrador Anual — Laboratorio de Programación (LPR) 2026

**Institución:** E.E.S.T. N.° 1 «Eduardo Ader» — Vicente López
**Curso:** 5.° año, división 3.ª
**Materia:** Laboratorio de Programación (LPR)
**Docentes:** Prof. York Mansilla y Prof. Yamil Ganduglia
**Actividad:** Actividad 2 — El taller del programador (glosario técnico y entorno C++)

---

## Descripción del proyecto

Este repositorio corresponde a la **Actividad 2** del Laboratorio de Programación. El trabajo consistió en configurar un entorno de desarrollo profesional para programación estructurada en C++, verificar la correcta instalación del compilador **MinGW (GCC/G++)** sobre Windows y validar el funcionamiento del entorno mediante un programa clásico de prueba «Hola Mundo», adaptado con los datos del equipo.

Como complemento, se elaboró un glosario técnico con los conceptos centrales del taller (código fuente, compilador, depurador, terminal y variables de entorno) y un informe con formato **APA v7** disponible en la carpeta `docs/`.

## Integrantes (Grupo N.° 3)

| Integrante | Rol / tarea asignada |
| --- | --- |
| Gabriel Zacarias | Configuración del entorno base, instalación de MSYS2 y despliegue del compilador MinGW (GCC/G++). |
| Sofia Mojica | Modificación del código fuente en `src/main.cpp` con los datos del equipo y pruebas de compilación. |
| Mateo Roberts | Gestión de evidencias visuales, capturas de pantalla y actualización del `README.md`. |
| Leonel De Armas | Redacción del glosario técnico, diseño del informe bajo normativa APA v7 y documentación. |

## Requisitos previos

1. **Git** instalado.
2. **Visual Studio Code** con las extensiones esenciales:
   - `C/C++` (Microsoft)
   - `Code Runner`
3. **Compilador MinGW (GCC/G++)** instalado mediante **MSYS2** y agregado a la variable de entorno `PATH` del sistema.
4. Verificar la instalación del compilador:

   ```bash
   g++ --version
   ```

## Instalación

1. Clonar el repositorio:

   ```bash
   git clone https://github.com/matuteXEN6/holamundo.git
   ```

2. Ingresar a la carpeta del proyecto:

   ```bash
   cd holamundo
   ```

## Estructura del repositorio

```text
holamundo/
├── .gitignore                  # Archivos y carpetas ignoradas por Git
├── README.md                   # Portada técnica del proyecto (este archivo)
├── LICENSE                     # Licencia del proyecto (MIT)
├── docs/                       # Documentación
│   └── InformeProyectoHOLAMUNDO.pdf   # Entregable en formato APA v7
├── src/                        # Códigos fuente
│   └── main.cpp                # Programa de prueba en C++
└── capturas/                   # Evidencias en imágenes
    ├── gpp_version.png         # Verificación del compilador (g++ --version)
    ├── extensiones_vscode.PNG  # Extensiones C/C++ instaladas
    └── ejecucion  hola mundo.png   # Compilación y ejecución del programa
```

## Compilación y ejecución

Ubicado en la raíz del proyecto, ejecutar en la terminal integrada de VS Code (PowerShell):

### 1. Compilación

```bash
g++ src/main.cpp -o src/holamundo.exe
```

### 2. Ejecución

```bash
.\src\holamundo.exe
```

La salida esperada en consola es:

```text
=====================================================
  Hola Mundo! Bienvenido al Taller de LPR 2026.
  Estudiante: Leonel De Armas
=====================================================
```

## Evidencias

Las capturas de pantalla reglamentarias se encuentran en la carpeta [`capturas/`](capturas/):

- Verificación de la versión del compilador con `g++ --version`.
- Extensiones de Visual Studio Code instaladas.
- Compilación y ejecución exitosa del programa «Hola Mundo».

## Informe

El informe técnico completo, con estructura formal **APA v7**, se encuentra en:

[`docs/InformeProyectoHOLAMUNDO.pdf`](docs/InformeProyectoHOLAMUNDO.pdf)

## Licencia

Este proyecto se distribuye bajo la licencia **MIT**. Consultar el archivo [`LICENSE`](LICENSE) para más información.
