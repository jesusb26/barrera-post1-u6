# Refactoring Lab: Biblioteca - Aplicación del Patrón SRP

## 📋 Descripción General

Este proyecto es un laboratorio de refactorización que demuestra la identificación y corrección de un **antipatrón de diseño** en una aplicación de gestión de biblioteca. Se identificó una clase monolítica ("God Object") que concentraba múltiples responsabilidades y fue refactorizada aplicando el **Single Responsibility Principle (SRP)**.

---

## 🔴 Antipatrón Identificado: GOD OBJECT

### ¿Qué es el God Object?

Un **God Object** es una clase que sabe demasiado y hace demasiadas cosas. Concentra múltiples responsabilidades de diferentes dominios de negocio en una sola clase, lo que hace que sea:

- **Difícil de mantener**: cambios en un dominio afectan toda la clase
- **Difícil de probar**: requiere moclear múltiples comportamientos
- **Difícil de reutilizar**: está acoplada a múltiples dominios
- **Propenso a errores**: cambios en un área afectan otras

### Clase Original: `GestorBiblioteca`

La clase `GestorBiblioteca` era el God Object de este proyecto, concentrando 4 dominios completamente diferentes.

---

## 🎯 Las 4 Responsabilidades Encontradas

Se identificaron **4 razones distintas para cambiar** la clase original:

### 1️⃣ **Gestión del Catálogo de Libros**
   - Agregar nuevos libros al sistema
   - Buscar libros por ID
   - Listar libros disponibles
   - Mantener la disponibilidad de cada libro

### 2️⃣ **Gestión de Socios**
   - Registrar nuevos socios en la biblioteca
   - Validar datos de socios (ej: email válido)
   - Verificar si un socio existe
   - Mantener información de socios

### 3️⃣ **Gestión de Préstamos**
   - Realizar préstamos de libros a socios
   - Devolver libros prestados
   - Validar que el libro esté disponible
   - Registrar el historial de préstamos

### 4️⃣ **Generación de Reportes**
   - Generar reportes completos del sistema
   - Calcular estadísticas (libros totales, disponibles, socios, préstamos activos)
   - Mostrar información consolidada

---

## ✅ Patrón de Diseño Aplicado: Single Responsibility Principle (SRP)

### ¿Qué es el SRP?

El **Single Responsibility Principle** (Principio de Responsabilidad Única) es parte de los principios SOLID. Establece que:

> **Una clase debe tener una única razón para cambiar**, es decir, debe tener una única responsabilidad.

### Solución Implementada

Se refactorizó el God Object en **4 clases especializadas**, cada una con una única responsabilidad:

#### 📚 **CatalogoLibros**
```
Responsabilidad: Gestionar el catálogo de libros
Métodos:
  - agregar(Libro)
  - buscarPorId(String)
  - listarDisponibles()
  - totalLibros()
```

#### 👥 **RegistroSocios**
```
Responsabilidad: Gestionar el registro de socios
Métodos:
  - registrar(Socio)
  - existe(String)
  - obtenerSocio(String)
  - totalSocios()
```

#### 📤 **ServicioPrestamos**
```
Responsabilidad: Gestionar los préstamos de libros
Métodos:
  - prestar(String, String)
  - devolver(String)
  - obtenerPrestamosActivos()
  - totalPrestamos()
Dependencias:
  - CatalogoLibros (para validar disponibilidad)
  - RegistroSocios (para validar socios)
```

#### 📊 **GeneradorReportes**
```
Responsabilidad: Generar reportes del sistema
Métodos:
  - imprimirReporteCompleto()
  - obtenerEstadisticas()
Dependencias:
  - CatalogoLibros (para datos de libros)
  - RegistroSocios (para datos de socios)
  - ServicioPrestamos (para datos de préstamos)
```

#### 📕 **Libro** (Entity)
```
Responsabilidad: Representar una entidad Libro
Atributos: id, titulo, autor, disponible
```

#### 👤 **Socio** (Entity)
```
Responsabilidad: Representar una entidad Socio
Atributos: id, nombre, email
```

---

## 🏗️ Arquitectura del Refactor

```
┌─────────────────────────────────────────┐
│           Main (Orquestador)            │
├─────────────────────────────────────────┤
│                                         │
│  ┌──────────────────────────────────┐  │
│  │  CatalogoLibros                  │  │
│  │  - Gestiona libros               │  │
│  └──────────────────────────────────┘  │
│                                         │
│  ┌──────────────────────────────────┐  │
│  │  RegistroSocios                  │  │
│  │  - Gestiona socios               │  │
│  └──────────────────────────────────┘  │
│                                         │
│  ┌──────────────────────────────────┐  │
│  │  ServicioPrestamos               │  │
│  │  - Gestiona préstamos            │  │
│  │  - Depende de: Catalogo, Registro│  │
│  └──────────────────────────────────┘  │
│                                         │
│  ┌──────────────────────────────────┐  │
│  │  GeneradorReportes               │  │
│  │  - Genera reportes               │  │
│  │  - Depende de: todas las clases  │  │
│  └──────────────────────────────────┘  │
│                                         │
└─────────────────────────────────────────┘
```

### Beneficios de la Arquitectura

✅ **Modularidad**: Cada clase tiene una responsabilidad clara  
✅ **Testabilidad**: Cada clase puede probarse independientemente  
✅ **Mantenibilidad**: Cambios en un dominio no afectan otros  
✅ **Reutilización**: Las clases pueden usarse en otros contextos  
✅ **Escalabilidad**: Fácil agregar nuevas funcionalidades  

---

## 🚀 Cómo Ejecutar el Proyecto

### Requisitos Previos

- **Java 21** o superior
- **Maven 3.8.1** o superior

### Compilación

```bash
mvn clean compile
```

### Ejecución

#### Opción 1: Usando Maven Exec Plugin

```bash
mvn exec:java
```

#### Opción 2: Crear un JAR y ejecutarlo

```bash
mvn clean package
java -cp target/refactoring-lab-1.0-SNAPSHOT.jar com.universidad.antipatrones.Main
```

#### Opción 3: Desde el IDE

1. Abrir la clase `Main.java`
2. Click derecho → "Run" o presionar `Shift+F10` (IntelliJ) / `Alt+Shift+X, J` (Eclipse)

### Pruebas

```bash
mvn test
```

---

## 📁 Estructura del Proyecto

```
refactoring-lab/
├── src/
│   ├── main/java/com/universidad/antipatrones/
│   │   ├── App.java                 # Clase de demostración inicial
│   │   ├── Main.java                # Punto de entrada (orquestador)
│   │   ├── GestorBiblioteca.java    # ❌ God Object (antes del refactor)
│   │   ├── CatalogoLibros.java      # ✅ Gestión de libros
│   │   ├── RegistroSocios.java      # ✅ Gestión de socios
│   │   ├── ServicioPrestamos.java   # ✅ Gestión de préstamos
│   │   ├── GeneradorReportes.java   # ✅ Generación de reportes
│   │   ├── Libro.java               # Entity: Libro
│   │   └── Socio.java               # Entity: Socio
│   └── test/java/...
├── pom.xml                          # Configuración de Maven
└── README.md                        # Este archivo
```

---

## Evidencias de ejecución

### Ejecución antes de la refactorizacion
![alt text](image.png)

### Ejecución despues de la refactorizacion
![alt text](image-1.png)