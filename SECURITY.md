# Política de seguridad para DaSaimochi

## Versiones soportadas

DaSaimochi es un proyecto de hardware/software en evolución. Las correcciones de seguridad se aplican preferentemente en la rama principal (main) y se publican como nuevas versiones.

| Versión | Estado | Soporte de seguridad |
|---------|--------|----------------------|
| 4.3.1 | ✅ Actual | Activo - Recomendada |
| 4.3 | ✅ Estable | Activo |
| 4.2.x | ⚠️ Anterior | Limitado (solo críticos) |
| 4.1.x | ⚠️ Anterior | Limitado (solo críticos) |
| 4.0.x | ❌ Descontinuado | No soportado |
| 3.x | ❌ Descontinuado | No soportado |
| 1.x | ❌ Descontinuado | No soportado |

## Cómo reportar una vulnerabilidad de seguridad

**⚠️ IMPORTANTE: NO abras un issue público para reportar vulnerabilidades.**

Los reportes públicos pueden exponer a usuarios a riesgos antes de que se libere un parche. Usa el proceso confidencial que se describe a continuación.

### Proceso de reporte seguro

#### 1. Contacto privado

Envía un correo electrónico a:

```
📧 jhorman.ascanio09@gmail.com
```

**Asunto del email:**

```
[SECURITY] Reporte de vulnerabilidad en DaSaimochi
```

#### 2. Información a incluir

Por favor proporciona:

- **Descripción del problema:** Explicación clara y técnica de la vulnerabilidad
- **Versión afectada:** Versión exacta de firmware (ej: 4.3.1)
- **Componentes afectados:** Hardware, firmware, web, etc.
- **Commit específico:** Si aplica (hash de commit)
- **Pasos para reproducir:** Instrucciones detalladas
- **Impacto estimado:** Alto / Medio / Bajo
- **Severidad:** Crítica / Alta / Media / Baja
- **Prueba de concepto:** Código, capturas o video (si es posible)
- **Datos sensibles:** ¿Afecta contraseñas, tokens, información personal?

#### 3. Ejemplo de reporte

```
Asunto: [SECURITY] Vulnerabilidad de inyección en panel web

Descripción:
El panel web de configuración no valida correctamente las entradas 
de pines GPIO, permitiendo inyección de comandos.

Versión afectada: 4.3.1
Componente: Web - Panel de configuración
Commit: abc1234def5678

Pasos para reproducir:
1. Acceder a https://themochi.huykhong.com/thietlap
2. Hacer clic en "Kết nối the Mochi"
3. Seleccionar puerto COM
4. En la sección "GPIO pins" ingresar: "; rm -rf /"
5. Enviar formulario
6. El código malicioso se ejecuta en la placa

Impacto: ALTO - Ejecución de código arbitrario
Severidad: CRÍTICA

Prueba de concepto: [adjunta archivo exploit.py]
```

#### 4. Qué esperar después

- **Confirmación:** Recibirás confirmación de recepción en máximo 48 horas
- **Investigación:** El equipo investigará y validará
- **Desarrollo de parche:** Se creará una corrección
- **Testing:** Se probará en hardware real
- **Publicación:** Se lanzará como actualización de firmware
- **Créditos:** Se te mencionará en el changelog (si lo deseas)

## Responsabilidades del mantenedor

El equipo de DaSaimochi se compromete a:

1. **Confirmar recepción** de reportes en plazo razonable (máximo 48 horas)
2. **Investigar y validar** la vulnerabilidad reportada
3. **Desarrollar un parche** de seguridad
4. **Probar en hardware real** antes de publicar
5. **Publicar la corrección** como nueva versión
6. **Mantener confidencialidad** durante todo el proceso
7. **Comunicar los cambios** en el changelog
8. **Reconocer al reportero** (si lo autoriza)

## Alcance de seguridad

### Dentro del alcance

Vulnerabilidades en:

- 🔴 **Firmware ESP32** - Código en la placa
- 🌐 **Panel web** - Interfaz de configuración
- 🔒 **Bluetooth/WiFi** - Comunicación inalámbrica
- 📦 **Dependencias de firmware** - Librerías incluidas
- ⚡ **Validación de entradas** - Inyección de comandos
- 🔐 **Almacenamiento de configuración** - Exposición de datos
- 🔌 **Controladores de hardware** - Bugs en SSD1306, TP4056, etc.

### Fuera del alcance

- 🔓 **Acceso físico no autorizado** - Abrir la placa
- ⚙️ **Configuraciones deliberadamente inseguras** - Uso incorrecto
- 📱 **Aplicación Chronos** - Reporta directamente a fbiego
- 🖥️ **Navegador web** - Reporta al navegador
- 🌍 **Servicios terceros** - Google Maps, etc.
- 💻 **Sistema operativo del usuario** - Windows, macOS, Linux

## Buenas prácticas de seguridad

### Para usuarios de DaSaimochi

1. **Actualiza el firmware regularmente** a la última versión
2. **No expongas el dispositivo a redes públicas** - Úsalo solo en red local
3. **Protege tu red WiFi** con contraseña fuerte
4. **No compartas configuraciones personales** con código sensible
5. **Reinicia el dispositivo regularmente** si detectas anomalías
6. **Valida los cables y conexiones** eléctricamente

### Para desarrolladores

1. **Nunca subas credenciales** (API keys, tokens) al repositorio
2. **Usa `.env` y `.gitignore`** para datos sensibles
3. **Valida todas las entradas** de usuario en web y firmware
4. **Escapa caracteres especiales** en HTML/JavaScript
5. **Prueba boundary cases** (valores extremos)
6. **Documenta decisiones de seguridad** en el código
7. **Usa librerías actualizadas** sin vulnerabilidades conocidas

## Vulnerabilidades comunes esperadas

Algunos riesgos conocidos en proyectos similares:

| Riesgo | Mitigation | Estado |
|--------|-----------|--------|
| Inyección en panel web | Validación de entradas | ✅ Implementado |
| Exposición de WiFi | Red local solamente | ✅ Implementado |
| Firmware sin firmar | Verificación en descarga | ✅ Verificado |
| Datos en flash sin encriptar | Investigación activa | ⚠️ Pendiente |
| Bluetooth sin autenticación | Diseño de red local | ✅ Aceptable |

## Proceso de respuesta a incidentes

Si descubres que DaSaimochi fue comprometido en tu dispositivo:

1. **Desconecta inmediatamente** del WiFi y Bluetooth
2. **No usar el dispositivo** para datos sensibles
3. **Reporta la vulnerabilidad** usando este proceso
4. **Reinstala el firmware** desde la versión más reciente
5. **Reconfigura la placa** con nuevos parámetros
6. **Espera la actualización oficial** de seguridad
7. **Documenta lo ocurrido** para ayudar a otros

## Historial de vulnerabilidades reportadas

| Fecha | Severidad | Descripción | Estado |
|-------|-----------|-------------|--------|
| - | - | Sin reportes registrados | ✅ Seguro |

## Política de divulgación responsable

El equipo de DaSaimochi sigue los principios de **divulgación responsable**:

1. **Ventana de tiempo:** 90 días para desarrollar parche
2. **Extensión:** Se puede solicitar si hay razones técnicas
3. **Comunicación:** Solo con reportero y desarrolladores
4. **Publicación:** Parche primero, detalles después

Esto protege a los usuarios mientras asegura que los desarrolladores tengan tiempo para arreglarlo.

## Contacto de seguridad

**Para reportar vulnerabilidades:**

📧 Email: jhorman.ascanio09@gmail.com

**Asunto:** `[SECURITY] ...`

⏱️ **Tiempo de respuesta esperado:** 48 horas máximo

---

## Recursos adicionales

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [CWE Common Weakness Enumeration](https://cwe.mitre.org/)
- [Responsible Disclosure](https://en.wikipedia.org/wiki/Responsible_disclosure)
- [CVE - Common Vulnerabilities and Exposures](https://cve.mitre.org/)

---

**Gracias por ayudar a mantener DaSaimochi seguro.** 🛡️