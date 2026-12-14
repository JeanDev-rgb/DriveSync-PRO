# 🚀 DriveSync PRO v2026.2.3

> **Motor de Extracción Concurrente · Arquitectura Cloud Distribuida · Núcleo Binario Optimizado · Lanzador Nativo**

<p align="center">
  <a href="https://github.com/JeanDev-rgb/DriveSync-PRO/releases/tag/v2026.2.3">
    <img src="https://img.shields.io/github/v/release/JeanDev-rgb/DriveSync-PRO?display_name=tag&style=for-the-badge&logo=github&label=Release" alt="Latest Release">
  </a>
  <img src="https://img.shields.io/badge/Windows-x64-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows x64">
  <img src="https://img.shields.io/badge/Native%20Core-Optimized-6f42c1?style=for-the-badge&logo=windows-terminal&logoColor=white" alt="Native Core">
  <img src="https://img.shields.io/badge/Google%20Drive-Required%20for%20Drive%20features-4285F4?style=for-the-badge&logo=googledrive&logoColor=white" alt="Google Drive">
</p>

<p align="center">
  <strong>DriveSync PRO v2026.2.3</strong><br>
  Extracción masiva · Resolución de perfiles TikTok mediante Edge/CDP · Licencias Cloud · Núcleo nativo
</p>

---

## ✨ ¿Qué es DriveSync PRO?

**DriveSync PRO** es una plataforma para la gestión, sincronización, clonación y procesamiento de contenido, con herramientas de automatización para flujos de trabajo locales y multimedia.

La versión **v2026.2** incorpora un motor de extracción masiva con procesamiento concurrente, administración de licencias conectada a infraestructura cloud, reactivación transparente **Zero-Prompt**, componentes binarios nativos y un nuevo lanzador ejecutable. La versión **v2026.2.3** mejora la resolución de perfiles de TikTok mediante Microsoft Edge y Chrome DevTools Protocol (CDP), además de incorporar pruebas específicas para ese flujo.

> **Desarrollado por JeanDev bajo Streamify+.**

---

## 🆕 Novedades de v2026.2.3

### 🎵 Resolución mejorada de perfiles TikTok

- 🌐 **Integración con Microsoft Edge:** utiliza Edge como alternativa para resolver perfiles cuando la extracción directa no obtiene los identificadores necesarios.
- 🔌 **Comunicación local mediante CDP:** consulta una instancia de Edge a través de Chrome DevTools Protocol y un WebSocket local.
- 🧩 **Obtención y validación de identificadores:** extrae y valida `secUid` y `uniqueId` para continuar el flujo de resolución del perfil.
- 🗂️ **Perfil de navegador separado:** cuando DriveSync inicia su propia instancia de Edge, utiliza un perfil aislado en `%LOCALAPPDATA%\\DriveSyncPro\\TikTokEdgeCDP`.
- 🧪 **Pruebas automatizadas:** incorpora `tests/test_tiktok_cdp.py` para cubrir el cliente CDP, la resolución de perfiles y la validación de respuestas.

> La integración CDP es una vía alternativa de resolución. En el módulo TikTok revisado para v2026.2.3 no se encontró el uso de `--cookies-from-browser` ni lectura directa de bases de datos de cookies. Si se reutiliza una instancia Edge ya abierta, la página puede reflejar la sesión activa de ese navegador.

### ⚙️ Dependencias

- Se incorpora `websocket-client>=1.9.2` a las dependencias declaradas del proyecto.
- Se mantienen los componentes y el runtime necesarios para la distribución Windows x64.

---

## 🆕 Novedades de v2026.2

### ⚡ Motor de Extracción y Procesamiento Masivo

Nuevo módulo orientado al procesamiento intensivo de contenido audiovisual:

- 🎯 **Extracción por lotes:** procesamiento de colecciones completas en alta definición y sin marcas de agua, según las capacidades de la fuente y la conexión.
- 🧵 **Pipeline concurrente:** tareas paralelas con gestión dinámica para aprovechar los recursos disponibles y reducir bloqueos.
- 💾 **Indexación y caché inteligente:** detección de archivos ya procesados para evitar descargas repetidas y reducir el tráfico de red.
- ⚙️ **Dependencias multimedia automatizadas:** detección y configuración de componentes necesarios en segundo plano, reduciendo los pasos manuales.
- ⏱️ **Pases temporales:** opciones de acceso de 1 día, 3 días y 1 semana. La vigencia comienza cuando se utiliza la clave por primera vez.

### ☁️ Licenciamiento Cloud y reactivación Zero-Prompt

El sistema de licencias se integra con una infraestructura de servidores remotos para simplificar la activación y recuperación del acceso:

- 🔑 **Activación inmediata:** claves con formato `DS-XXXX-XXXX`; la vinculación del equipo se realiza durante el primer inicio, según la licencia.
- 🔄 **Reactivación Zero-Prompt:** diseñada para recuperar el acceso tras reinstalar Windows o formatear el equipo compatible, sin volver a introducir manualmente la clave cuando la validación del servidor permite reconocer la licencia.
- 🛡️ **Validación criptográfica reforzada:** uso de firmas digitales para comprobar la autenticidad e integridad de las licencias.
- 🤝 **Compatibilidad con licencias anteriores:** las claves emitidas en versiones previas siguen siendo compatibles con el sistema de validación de la nueva versión.
- 🌐 **Gestión centralizada:** administración remota del estado de las claves para facilitar el control y el soporte.

> La activación y la recuperación de licencias requieren conectividad con el servicio de licenciamiento cuando se realiza la validación.

### 🛡️ Núcleo binario nativo optimizado

Los componentes clave se distribuyen como binarios nativos precompilados:

- ⚙️ **Componentes compilados:** partes del núcleo se distribuyen como librerías dinámicas nativas.
- 📉 **Distribución más ligera:** el tamaño indicado para el instalador pasa de aproximadamente **23 MB a 4,4 MB** (reducción aproximada del **81 %**).
- ⚡ **Uso eficiente de recursos:** optimizaciones orientadas a reducir la sobrecarga de ejecución y acelerar el arranque.

### 🖥️ Nuevo lanzador nativo — `DRIVESYNC PRO.exe`

- 💎 **Icono integrado:** identidad visual incorporada al ejecutable.
- 🚀 **Ejecución directa:** lanzador optimizado para iniciar la aplicación con menos sobrecarga.
- 🛡️ **Distribución mejorada:** estructura de ejecución adaptada a los componentes nativos de esta versión.

### 🎨 Experiencia de usuario y control de terminal

- ↩️ **Navegación rápida:** atajos `Esc` y `V` para regresar a menús anteriores en los contextos compatibles.
- 🛑 **Cancelación controlada:** manejo de `Ctrl+C` para interrumpir operaciones procurando preservar bases de datos y archivos procesados.
- 📌 **Estados más claros:** paneles con información de transferencias, rutas asignadas y tiempos estimados cuando están disponibles.

---

## 🆕 Novedades de v2026.2.2 — TikTok, licencias y sincronización de cuotas

Esta actualización mejora la extracción de perfiles de TikTok y consolida correcciones del sistema de licenciamiento, cuotas y métricas de progreso.

- 🎵 **Extracción de perfiles de TikTok:** mejora la obtención de URLs de vídeos desde perfiles y el manejo de perfiles restringidos.
- 🍪 **Gestión de cookies (v2026.2.2):** la versión anterior incluía mejoras relacionadas con perfiles de cookies compatibles. Este punto describe únicamente el comportamiento documentado para esa versión; no debe interpretarse como una función vigente de v2026.2.3.
- 📊 **Progreso y métricas:** amplía los eventos de progreso con información más detallada y optimiza la gestión de workers.
- 🧾 **Logging por hilo:** mejora el registro de operaciones concurrentes y la trazabilidad de errores.
- 🔐 **Normalización de HWID:** estandariza la representación del identificador del dispositivo para reducir inconsistencias al registrar o comparar equipos.
- 🗃️ **Registro maestro de dispositivos:** centraliza la referencia del HWID y permite que los registros relacionados utilicen una fuente común.
- 🧾 **Migración y preservación histórica:** incorpora ajustes para mantener los datos existentes durante la reconsolidación y migración de registros, evitando perder el historial ya registrado.
- ☁️ **Sincronización con Cloudflare:** los incrementos de cuotas sincronizan los cambios inmediatamente con el servicio remoto.
- 🧹 **Lógica de cuotas simplificada:** elimina lógica de reembolso que ya no se utiliza y reduce rutas redundantes de actualización.
- 🧭 **Manejo de errores:** mejora los mensajes de diagnóstico para los casos de extracción de perfiles y restricciones de TikTok.
- 🛠️ **Mantenimiento del repositorio:** actualiza reglas de exclusión para evitar incluir archivos que no deben formar parte del control de versiones.

> Estas notas describen los cambios registrados en el repositorio de desarrollo. El comportamiento final depende de la versión empaquetada en el ZIP de la release.

---

## 🧰 Funciones que se mantienen

### 🎬 Modo Anti-Duplicados y procesamiento local

- 📂 Selección de directorios de entrada y salida.
- 🎞️ Procesamiento recursivo de colecciones de vídeo.
- 🏷️ Aplicación de marcas de agua para trazabilidad.
- 🧹 Limpieza y optimización de metadatos.
- 📱 Preparación de contenido para TikTok, Reels y Shorts.
- ⚙️ Procesamiento automatizado por lotes y flujos locales.

### ☁️ Integración con Google Drive

DriveSync PRO mantiene sus herramientas para trabajar con contenido disponible a través de Google Drive y combinar operaciones de nube con procesamiento local.

> ⚠️ **Google Drive para escritorio es obligatorio para las funciones de DriveSync PRO que trabajan con Google Drive.** El modo de procesamiento estrictamente local puede tener requisitos distintos según la operación utilizada.

### ⚙️ Dependencias multimedia

La aplicación automatiza la detección y configuración de las dependencias multimedia compatibles cuando corresponde, reduciendo la necesidad de instalación manual.

### 🔄 Actualizaciones

Consulta las versiones publicadas en GitHub Releases para obtener los archivos de distribución y las notas de cada versión.

---

## 📊 Comparativa v2026.1 vs v2026.2.3

| Característica | v2026.1 | v2026.2.3 |
|---|---|---|
| 🎬 Modo Anti-Duplicados local | ✅ | ✅ |
| 📂 Procesamiento local | ✅ | ✅ |
| ⚡ Motor de extracción masiva | — | ✅ Nuevo |
| 🧵 Pipeline concurrente | — | ✅ Nuevo |
| 💾 Indexación y caché para evitar repeticiones | — | ✅ Nuevo |
| 🔑 Activación de licencias | Vinculación por hardware | Activación conectada a la nube |
| ☁️ Vinculación del equipo | Flujo anterior | Automática durante el primer inicio compatible |
| 🔄 Recuperación tras reinstalación | Requería reactivación manual según licencia | Zero-Prompt cuando la licencia puede reconocerse |
| 🛡️ Validación criptográfica | ECC V3 y compatibilidad legacy | Validación reforzada y compatibilidad con claves previas |
| 📦 Tamaño de distribución indicado | Aproximadamente 23 MB | Aproximadamente 4,4 MB |
| ⚙️ Arquitectura | Núcleo de distribución anterior | Componentes binarios nativos optimizados |
| 🖥️ Lanzador | Lanzador anterior | `DRIVESYNC PRO.exe` |
| ⏱️ Pases temporales | — | 1 día, 3 días y 1 semana |

---

## 🔑 Opciones de licencia

### 1. DriveSync PRO Lifetime — Acceso vitalicio

Acceso permanente a las funciones de DriveSync PRO incluidas en la licencia, con soporte y actualizaciones futuras conforme a las condiciones de la licencia adquirida.

### 2. Pases de extracción masiva — Acceso temporal

- **Pase Diario:** 24 horas.
- **Pase Pro:** 3 días.
- **Pase Semanal:** 7 días.

El contador de vigencia comienza cuando se utiliza la clave por primera vez.

---

## 💻 Requisitos y compatibilidad

- 🪟 **Windows x64**.
- 🌐 Conexión a Internet para activación, validación de licencias y funciones online.
- 🔐 Una licencia válida de DriveSync PRO.
- ☁️ **Google Drive para escritorio, obligatorio para las funciones relacionadas con Google Drive.**

### 💾 Instalar Google Drive para escritorio

Descarga e instala la versión oficial antes de utilizar las funciones de DriveSync PRO que dependen de Google Drive.

[![Descargar Google Drive para escritorio](https://img.shields.io/badge/Google%20Drive%20para%20escritorio-Descargar-4285F4?style=for-the-badge&logo=googledrive&logoColor=white)](https://dl.google.com/drive-file-stream/GoogleDriveSetup.exe)

**Enlace oficial directo:**  
https://dl.google.com/drive-file-stream/GoogleDriveSetup.exe

---

## 🛡️ Transparencia técnica, privacidad y seguridad

En v2026.2.3, el módulo TikTok revisado utiliza Microsoft Edge mediante CDP local como alternativa para resolver perfiles. No se encontró uso de `--cookies-from-browser` ni lectura de bases de datos de cookies en ese módulo. DriveSync PRO también se comunica con su servicio remoto para validar licencias y mantener las cuotas de uso.

Para conocer qué perfiles de navegador pueden detectarse, qué datos se envían, qué servicios externos intervienen y cómo se prepara el runtime de la distribución ligera, consulta la documentación:

[📄 Leer la declaración técnica de transparencia, privacidad y seguridad](TRANSPARENCIA-SEGURIDAD.md)

> La documentación describe el código fuente revisado. No debe interpretarse como una auditoría independiente del ejecutable ni como una verificación de correspondencia binaria mientras no se publique un manifiesto de compilación.

---

## 📥 Descargar DriveSync PRO v2026.2.3

**Versión:** `v2026.2.2`

[![Descargar para Windows x64](https://img.shields.io/badge/Download-Windows%20x64-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/JeanDev-rgb/DriveSync-PRO/releases/tag/v2026.2.3)

[📦 Ver archivos y notas de la release v2026.2.3](https://github.com/JeanDev-rgb/DriveSync-PRO/releases/tag/v2026.2.3)

> El nombre exacto del archivo descargable puede variar según los assets publicados en la página de la release.

---

## 📦 Instalación

1. 📥 Abre la [release v2026.2.3](https://github.com/JeanDev-rgb/DriveSync-PRO/releases/tag/v2026.2.3) y descarga `DriveSync-PRO-v2026.2.3-Windows-x64.zip`.
2. 📂 Si la descarga es un ZIP, extrae **todo** su contenido en una carpeta.
3. ☁️ Instala Google Drive para escritorio si vas a utilizar las funciones relacionadas con Google Drive.
4. ▶️ Ejecuta `DRIVESYNC PRO.exe` desde la carpeta extraída.
5. 🔐 Activa la aplicación con una licencia válida si se solicita.
6. 🌐 Mantén conexión a Internet durante las operaciones que requieran validación cloud.

> ⚠️ No ejecutes la aplicación directamente desde el interior de un archivo ZIP. Descarga siempre los archivos desde la página oficial de la release.

---

## 📝 Changelog

### v2026.2.3 — Resolución de perfiles TikTok mediante Edge/CDP
- 🌐 Integración de Microsoft Edge como alternativa para resolver perfiles TikTok.
- 🔌 Comunicación CDP local con validación del endpoint WebSocket.
- 🧩 Obtención y validación de `secUid` y `uniqueId`.
- 🗂️ Uso de un perfil Edge separado cuando DriveSync inicia su propia instancia.
- 🧪 Nuevas pruebas automatizadas para el flujo CDP.
- 📦 Incorporación de `websocket-client>=1.9.2` a las dependencias declaradas.

### v2026.2.2 — Mejoras de extracción y correcciones
- 🎵 Mejoras en la extracción de perfiles de TikTok y recuperación de URLs de vídeos.
- 🍪 Manejo mejorado de cookies y perfiles de navegador compatibles.
- 📊 Eventos de progreso más detallados y gestión optimizada de workers.
- 🧾 Logging específico por hilo y diagnósticos de errores más claros.
- 🔐 Normalización de HWID y migración de dispositivos con preservación del historial.
- ☁️ Sincronización inmediata de incrementos de cuotas con Cloudflare.

### v2026.2 — Motor concurrente y arquitectura cloud

#### ✨ Añadido
- ⚡ Motor de extracción y procesamiento masivo.
- 🧵 Pipeline de tareas concurrentes.
- 💾 Indexación y caché inteligente para reducir el reprocesamiento.
- ⏱️ Pases temporales de 1 día, 3 días y 1 semana.
- ☁️ Administración de licencias conectada a infraestructura cloud.
- 🔄 Sistema de reactivación Zero-Prompt para licencias compatibles.
- 🖥️ Nuevo lanzador nativo `DRIVESYNC PRO.exe`.
- ⚙️ Componentes binarios nativos precompilados.

#### 🚀 Mejorado
- 📉 Tamaño de distribución indicado de aproximadamente 23 MB a 4,4 MB.
- ⚡ Optimización del arranque y de la ejecución del núcleo.
- 🎨 Navegación, estados de transferencia y control de interrupciones.
- 🛡️ Validación de licencias y compatibilidad con claves anteriores.

### v2026.1 — Nueva arquitectura
- 🎬 Modo Anti-Duplicados para carpetas locales.
- 📂 Procesamiento local y recursivo de vídeos.
- 🏷️ Marcas de agua de trazabilidad y optimización de metadatos.
- 🔐 ECC V3 basado en ECDSA NIST P-256 + SHA-256, con compatibilidad con RSA V2 y Legacy V1.
- ⚙️ Gestión automatizada de dependencias multimedia.
- 📊 TUI multifase y métricas de procesamiento.
- 🔄 Comprobador de actualizaciones basado en GitHub Releases.
- 🧱 Arquitectura desacoplada mediante `ProgressReporter`.

---

## 🔍 Comparación de versiones

[![Comparar v2026.1 con v2026.2](https://img.shields.io/badge/Compare-v2026.2.2%20%E2%86%92%20v2026.2.3-6f42c1?style=for-the-badge&logo=github)](https://github.com/JeanDev-rgb/DriveSync-PRO/compare/v2026.2.2...v2026.2.3)

---

## 📩 Soporte y contacto

### 🌐 ForoBeta
**JeanDev** · [Visitar perfil](https://forobeta.com/members/jeandev.362650/)

### 💬 WhatsApp
[Contactar por WhatsApp (+51 925030997)](https://wa.me/51925030997)

---

## 📜 Licencia

DriveSync PRO utiliza un sistema de **licenciamiento comercial**. Se requiere una licencia válida para utilizar las funciones protegidas. Consulta las condiciones de la licencia antes de distribuir, modificar o utilizar el software.

---

<p align="center">
  <strong>© DriveSync PRO — v2026.2.3</strong><br>
  <sub>Desarrollado por JeanDev · Streamify+</sub>
</p>
