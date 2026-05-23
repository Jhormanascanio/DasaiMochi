# DaSaimochi: Custom Interactive Display Helmets

![DaSaimochi Banner](./docs/assets/dasaimochi-banner.jpg)

**DaSaimochi** es un proyecto de código abierto que integra pantallas OLED interactivas en cascos personalizados temáticos. Desarrollado por **Harol Torrado** y **Jhorman Ascanio**, este proyecto permite crear dispositivos emoticon interactivos con control por Bluetooth, notificaciones, navegación GPS y más.

> Este repositorio es **independiente** de OttoMind. DaSaimochi tiene su propio espacio de desarrollo.

## 📋 Tabla de Contenidos

- [Qué es DaSaimochi](#qué-es-dasaimochi)
- [Características principales](#características-principales)
- [Versiones disponibles](#versiones-disponibles)
- [Requisitos](#requisitos)
- [Instalación rápida](#instalación-rápida)
- [Uso y configuración](#uso-y-configuración)
- [Hardware](#hardware)
- [Documentación](#documentación)
- [Modelos 3D](#modelos-3d)
- [Contribuir](#contribuir)
- [Autoría y créditos](#autoría-y-créditos)
- [Licencia](#licencia)

## ✨ Qué es DaSaimochi

DaSaimochi es un dispositivo emoticon interactivo basado en ESP32 C3 Mini que integra:

- **Pantalla OLED SSD1306** para mostrar animaciones
- **Más de 80 efectos de animación GIF** con sonido
- **Notificaciones de llamadas y mensajes** desde Android
- **Navegación con Google Maps** para indicaciones en tiempo real
- **Visualización de hora, batería y fecha** con sincronización automática
- **Control por sensores táctiles** (toques, deslizamientos)
- **Conectividad Bluetooth** vía aplicación Chronos
- **Personalización completa** de hardware y comportamiento

Todo empaquetado en hermosos diseños de cascos temáticos: **Amarillo clásico**, **Rojo intenso** y **Verde estilo Gundam**.

## 🔧 Características principales

### 📱 Biểu Cảm Dasai Mochi
Más de 80 efectos de movimiento aleatorio que crean una sensación dinámica y divertida. Permite personalizar la velocidad de los GIF y el tiempo entre animaciones. Incluye 80 GIF con sonido en versión mejorada.

### 🖼️ Intro Khởi Động
Cambio flexible de intro al encender. Selecciona cualquier intro de la lista de 80+ GIF disponibles.

### 🔊 Personalización de Sonido
Ajusta el sonido de:
- Intro al encender
- Notificaciones
- Sensor táctil
- Efectos de deslizamiento

### 👆 Interacción por Sensores
Controla DaSaimochi mediante:
- Sensor táctil TTP223
- Deslizamientos y gestos
- Botones físicos
- Personalización de funciones por escenario

### ⏰ Visualización de Hora y Estado
Reloj digital, porcentaje de batería del teléfono, fecha y mes actualizados continuamente. Se sincroniza automáticamente con el teléfono y funciona incluso sin conexión.

### 🗺️ Navegación Google Maps
Muestra indicaciones de ruta, tiempo de viaje y direcciones mediante iconos y texto.

### 📱 Notificaciones de Llamadas y Apps
Visualiza:
- Nombre del llamador
- Mensajes de Zalo y Messenger
- Notificaciones de otras aplicaciones
- Indicador de batería

### ⚙️ Personalización Completa
Panel web intuitivo para:
- Configurar pines de hardware
- Seleccionar pantalla (0.96" o 1.3")
- Elegir efectos y sonidos
- Ajustar comportamientos
- Guardar configuraciones

## 📦 Versiones disponibles

| Versión | Fecha | Características | Notas |
|---------|-------|-----------------|-------|
| **4.3.1** | 28/07/2025 | Fixes, soporte de GIF externo con SD, sincronización de tiempo | ✅ Recomendada |
| **4.3** | 25/07/2025 | GIF desde tarjeta microSD, soporte de audio externo | Versión estable |
| **4.2.8** | 20/07/2025 | Audio por GIF, menú integrado, idioma en inglés | Desarrollo |
| **4.2.5** | 10/07/2025 | Flip de pantalla, delay de GIF mejorado | Desarrollo |
| **4.2.3** | 01/07/2025 | GIF de Liberty Walk, iconos Bluetooth | Desarrollo |
| **4.1.0** | 30/06/2025 | Reloj interno, escenarios de sensor táctil | Desarrollo |
| **4.0.2** | 22/06/2025 | Panel web, soporte de audio, sensores táctiles | Hito importante |
| **3.1.0** | - | 60 biểu cảm, navegación, notificaciones | Soporte parcial |
| **1.0.0** | - | Legacy - 60 biểu cảm básicos | Descontinuado |

## 📋 Requisitos

### Hardware

- **Microcontrolador:** ESP32 C3 Mini
- **Pantalla:** OLED SSD1306 (0.96" o 1.3")
- **Batería:** Li-ion 3.7V con cargador TP4056
- **Sensor táctil:** TTP223 (opcional pero recomendado)
- **Audio:** Buzzer 5V O amplificador MAX98357 + loa 8ohm (opcional)
- **Tarjeta microSD:** Para almacenar GIF personalizados (opcional, v4.3+)
- **Cable USB Type-C:** Con soporte de transferencia de datos
- **Conexión:** Bluetooth integrado en ESP32

### Software

- **Navegador:** Chrome o Edge (requieren Web Serial API)
- **Sistema operativo:** Windows, macOS, Linux
- **Teléfono:** Android 8.0+ para aplicación Chronos
- **Controlador USB:** CH340/CP2102 (Windows 10+ puede no requerirlo)

## 🚀 Instalación rápida

### Paso 1: Preparar el Hardware

1. Consigue todos los componentes listados en la sección de Requisitos
2. Ensambla el hardware según el diagrama en `docs/CONEXIONES.md`
3. Conecta el ESP32 C3 Mini a tu computadora vía USB Type-C

### Paso 2: Negar Firmware

1. Accede al **Web Flasher oficial:**
   ```
   https://themochi.huykhong.com/
   ```

2. **Antes de conectar:** Mantén presionado el botón **BOOT** en el ESP32 (al lado del puerto USB)

3. Sin soltar BOOT, conecta el cable USB a tu computadora

4. En la página web:
   - Selecciona la versión de firmware (recomendada: 4.3.1)
   - Click en "Nạp Firmware"
   - Selecciona el puerto COM correcto
   - Click en "Install firmware"
   - Espera a que finalice (2-5 minutos)

5. Desconecta el cable USB

### Paso 3: Configurar DaSaimochi

1. Abre la página de configuración:
   ```
   https://themochi.huykhong.com/thietlap
   ```

2. Click en "Kết nối the Mochi"

3. Selecciona el puerto COM (sin necesidad de presionar BOOT esta vez)

4. La página de configuración cargará automáticamente

5. Personaliza:
   - Pines de hardware
   - Tipo de pantalla
   - Velocidad de animaciones
   - Sonidos
   - Comportamientos

6. **Importante:** Haz click en "Lưu thiết lập" (Guardar configuración)

### Paso 4: Conectar con Chronos (Teléfono Android)

1. Instala **Chronos** desde Google Play (desarrollador: fbiego)

2. En la app Chronos:
   - Abre la sección "Đồng hồ"
   - Click en "Tìm kiếm" para descubrir dispositivos
   - Selecciona "The Mochi" cuando aparezca

3. Otorga permisos:
   - Acceso a notificaciones
   - Acceso a ubicación (para Google Maps)
   - Acceso a calendario (opcional)

4. Configura en Chronos:
   - Habilita "Điều hướng" para recibir indicaciones de Google Maps
   - Selecciona aplicaciones para notificaciones
   - Configura iconos de notificación

## 🧪 Uso y configuración

### Iniciar DaSaimochi

1. **Enciende el dispositivo** - Se ejecutará automáticamente
2. **Observa la intro** - Verás la animación de inicio
3. **Interactúa** - Toca el sensor para cambiar comportamientos

### Control básico

| Acción | Resultado |
|--------|-----------|
| **Toque único** | Siguiente animación |
| **Toque doble** | Mostrar reloj |
| **Toque triple** | Abrir menú (v4.2.8+) |
| **Deslizar** | Cambiar escena |
| **Mantener presionado** | Menú de opciones |

### Crear y agregar GIF personalizados

1. Descarga la herramienta **GIF Maker**:
   ```
   https://themochi.huykhong.com/gif.html
   ```

2. Arrastra tus archivos GIF y de audio

3. Ajusta parámetros de velocidad y delay

4. Click en "Convert to BIN" → "Export to GIF"

5. Copia la carpeta generada a la tarjeta microSD:
   ```
   /gifs/tu_carpeta_gif/
   ```

6. La carpeta aparecerá automáticamente en el panel de configuración

### Panel web de control

Accede en cualquier momento desde:
```
https://themochi.huykhong.com/thietlap
```

Aquí puedes:
- Cambiar pines de hardware en vivo
- Seleccionar tipo de pantalla
- Ajustar velocidades y delays
- Personalizar sonidos
- Crear escenarios de sensores
- Guardar/cargar configuraciones

## 🔌 Hardware

### Componentes principales

| Componente | Especificación | Cantidad |
|-----------|----------------|----------|
| ESP32 C3 Mini | Microcontrolador | 1 |
| Pantalla OLED | SSD1306, 0.96" o 1.3" | 1 |
| Batería | Li-ion 3.7V, ~1000mAh | 1 |
| Cargador | TP4056 | 1 |
| Sensor táctil | TTP223 | 1 (opcional) |
| Buzzer | 5V, pasivo | 1 (opcional) |
| Amplificador | MAX98357 | 1 (si usas loa) |
| Loa | 8ohm mini | 1 (opcional) |
| microSD | Hasta 32GB | 1 (opcional, v4.3+) |

### Conexiones básicas (ESP32 C3 → OLED)

```
Pantalla OLED SSD1306:
- VCC   → 3.3V
- GND   → GND
- SCL   → GPIO 21
- SDA   → GPIO 20
```

Para diagramas completos y esquemas avanzados, consulta `docs/CONEXIONES.md`.

## 📚 Documentación

| Documento | Propósito |
|-----------|-----------|
| `README.md` | Introducción y guía general |
| `docs/CONEXIONES.md` | Esquemas y diagramas de hardware |
| `docs/PUESTA_EN_MARCHA.md` | Guía detallada de instalación |
| `docs/TROUBLESHOOTING.md` | Solución de problemas comunes |
| `CONTRIBUTING.md` | Cómo contribuir al proyecto |
| `CODE_OF_CONDUCT.md` | Código de conducta de la comunidad |
| `SECURITY.md` | Política de seguridad |
| `LICENSE` | Licencia MIT |

## 🎨 Modelos 3D

La comunidad ha creado varios diseños 3D para DaSaimochi:

### Liberty Walker
**Autor:** John Angelo Dela Cruz

Casco con núcleo modular reorganizable.

[Descargar](https://drive.google.com/drive/folders/18gSLA81cZHDuQHA5P0ecnXx-fAHNWQun)

### Mochi Helmet Headphone
**Autor:** Lê Đắc Đảm

Casco Mochi mejorado con auriculares integrados.

[Descargar](https://drive.google.com/file/d/1UbJS0Ihqzf5-tDwfIKyZvk6a7AEVSqBE/view)

### Mochi Helmet Headphone Upgrade
**Autor:** Tiến Long

Versión mejorada con base de montaje para componentes.

[Descargar](https://makerworld.com/en/models/1625851-d-mochi-clone)

### Gundam Head para Pantalla Color
**Autor:** AioT Lab

Diseño Gundam para pantallas a color.

[Descargar](https://drive.google.com/drive/folders/18mpiFQn_pxrCZRRYizK9fZqGv5u4SYGQ)

### Gundam Head con Base
**Autor:** Nguyễn Quốc Tú

Gundam Head para OLED con base de montaje integrada.

[Descargar](https://drive.google.com/drive/folders/1FfbSBIPBzsajVfNgEyAbT3Ysj2IDMUrv)

### Llavero Mochi
**Autor:** Đoàn Nguyễn Thanh Triết

Versión portátil con base para carga.

[Descargar](https://makerworld.com/en/models/1626687-dasai-mochi-keychain)

### Mochi TV
**Autor:** Tân Nguyễn

Diseño de televisión con base de montaje y marco.

[Descargar](https://drive.google.com/file/d/1e7KrtxAMKW27BWswg8W7Aja93ze-_HxQ/view)

### Mochi TV v2
**Autor:** Tân Nguyễn

Versión mejorada con estructura interna optimizada.

[Descargar](https://drive.google.com/file/d/1RTAMHov1-mABd-oE9NSv_PobDMMPwBzC/view)

## 🤝 Contribuir

Este proyecto es independiente y mantiene su propio espacio de desarrollo.

**Antes de contribuir:**

1. Lee `CONTRIBUTING.md` y `CODE_OF_CONDUCT.md`
2. Confirma que tu cambio es relevante para DaSaimochi
3. No mezcles contenido con otros proyectos

**Flujo recomendado:**

1. Haz un fork del repositorio
2. Crea una rama: `feature/descripcion`
3. Realiza cambios pequeños y enfocados
4. Compila/prueba en hardware real
5. Abre un Pull Request con descripción clara

Para más detalles, consulta `CONTRIBUTING.md`.

## ✍️ Autoría y créditos

**Desarrolladores principales:**
- **Harol Torrado**
- **Jhorman Ascanio**

**Comunidad y colaboradores:**
- Todos los autores de modelos 3D listados en esta documentación
- [Fbiego](https://github.com/fbiego) - Aplicación Chronos y librería ChronosESP
- Comunidad del grupo [Nạn nhân của Dasai Mochi](https://www.facebook.com/groups/2442849046100292)

**Inspiración:**
- Proyecto original Dasai Mochi Clone
- The Mochi por Huykhong

## 📞 Comunidad y Soporte

- **Grupo Facebook:** [Nạn nhân của Dasai Mochi](https://www.facebook.com/groups/2442849046100292)
- **Email:** Para consultas: contacta con los desarrolladores

## ⚠️ Notas importantes

1. **Validación en hardware:** Este proyecto es educativo. Valida todas las conexiones en tu hardware específico antes de usar.

2. **Seguridad:** No uses el pin GPIO0 para periféricos personalizados.

3. **Versiones:** Siempre descarga el firmware desde `https://themochi.huykhong.com/`.

4. **Configuración:** Recuerda guardar la configuración después de cambios (botón "Lưu thiết lập").

5. **Chronos:** Requiere Android 8.0+. Descárgalo desde Google Play.

## 📄 Licencia

DaSaimochi se distribuye bajo la **Licencia MIT**. Consulta `LICENSE` para detalles completos.

---

**Hecho con ❤️ por la comunidad maker**

Última actualización: Julio 2025