# Guía de contribución para DaSaimochi

¡Gracias por interesarte en mejorar DaSaimochi! Este documento explica cómo proponer cambios, reportar problemas y colaborar con claridad.

## Tabla de contenidos

- [Antes de contribuir](#antes-de-contribuir)
- [Cómo reportar errores](#cómo-reportar-errores)
- [Cómo sugerir mejoras](#cómo-sugerir-mejoras)
- [Flujo de trabajo recomendado](#flujo-de-trabajo-recomendado)
- [Estilo de código](#estilo-de-código)
- [Convenciones de commit](#convenciones-de-commit)
- [Pruebas y validación](#pruebas-y-validación)
- [Recursos útiles](#recursos-útiles)

## Antes de contribuir

1. **Lee la documentación principal** en `README.md`
2. **Revisa issues existentes** para evitar duplicados
3. **Confirma que tu cambio es relevante** para DaSaimochi
4. **Asegúrate de cumplir con el Código de Conducta** (`CODE_OF_CONDUCT.md`)
5. **Este repositorio es independiente** de otros proyectos - no mezcles contenidos

## Cómo reportar errores

### Antes de crear un issue

- Actualiza a la **versión más reciente** de DaSaimochi
- **Busca issues duplicados** en el repositorio
- **Verifica la sección TROUBLESHOOTING** en `docs/TROUBLESHOOTING.md`
- Confirma que es un **error real**, no un mal uso

### Abre un issue con esta información

Usa el siguiente formato para reportes claros:

```markdown
### Descripción del problema
Descripción clara y concisa del error.

### Versión afectada
- Versión de firmware: (ej: 4.3.1)
- Hardware: (ej: ESP32 C3 Mini + OLED 0.96")
- Pantalla: (0.96" o 1.3")
- Sistema operativo: (Windows/macOS/Linux)

### Pasos para reproducir
1. Primer paso
2. Segundo paso
3. ...

### Comportamiento esperado
¿Qué debería suceder?

### Comportamiento actual
¿Qué sucede realmente?

### Logs o capturas
Pega logs relevantes o capturas de pantalla aquí.

### Información adicional
Cualquier contexto extra que ayude a entender el problema.
```

## Cómo sugerir mejoras

### Ideas para mejoras

Abre un issue con etiqueta `enhancement` y describe:

1. **Descripción de la mejora** - ¿Qué cambio propones?
2. **Caso de uso** - ¿Cuándo se usaría?
3. **Beneficio** - ¿Qué problema resuelve?
4. **Alternativas consideradas** - ¿Hay otras formas?
5. **Contexto adicional** - Cualquier otra información

## Flujo de trabajo recomendado

### 1. Haz un fork

```bash
git clone https://github.com/<tu_usuario>/DaSaimochi.git
cd DaSaimochi
git remote add upstream https://github.com/Jhormanascanio/DaSaimochi.git
```

### 2. Sincroniza con la rama principal

```bash
git checkout main
git pull upstream main
```

### 3. Crea una rama nueva

```bash
git checkout -b feature/descripcion-corta
```

**Convenciones de nombres:**

- `feature/nueva-funcionalidad` - Para nuevas características
- `fix/nombre-del-bug` - Para correcciones
- `docs/mejora-documentacion` - Para documentación
- `refactor/nombre-refactor` - Para refactorización de código
- `test/nombre-prueba` - Para nuevas pruebas

### 4. Realiza cambios pequeños y enfocados

- **Un PR = Un problema o una mejora**
- No mezcles firme, documentación y diseño en un solo PR
- Mantén commits lógicos y legibles
- Comenta tu código si la lógica es compleja

### 5. Sube tus cambios

```bash
git add .
git commit -m "Feature: descripción clara de los cambios"
git push origin feature/descripcion-corta
```

### 6. Abre un Pull Request

En GitHub:

1. Compara tu rama con `main`
2. Describe qué cambios haces y por qué
3. Menciona cualquier issue relacionado (#123)
4. Espera revisión de mantenedores

**Plantilla de PR recomendada:**

```markdown
## Descripción
Descripción clara de los cambios realizados.

## Tipo de cambio
- [ ] Bug fix
- [ ] Nueva característica
- [ ] Mejora de documentación
- [ ] Refactorización de código

## Relacionado con issue
Cierra #123

## Cómo se probó
Describe cómo validaste los cambios:
- En ESP32 C3 Mini
- Con pantalla OLED 0.96"
- Versión de firmware: 4.3.1

## Checklist
- [ ] Mi código sigue el estilo de este proyecto
- [ ] He realizado una autorevisión de mi propio código
- [ ] He comentado el código donde es necesario
- [ ] La documentación está actualizada
- [ ] No hay cambios no relacionados en este PR
```

## Estilo de código

### Firmware / Arduino (C++)

- **Indentación:** 2 espacios
- **Constantes:** `UPPER_CASE`
- **Variables:** `snake_case`
- **Funciones:** `camelCase`
- **Comentarios:** Español o inglés, claros y útiles

Ejemplo:

```cpp
#define MAX_ANIMATIONS 80
int current_animation = 0;

void displayAnimation() {
  // Mostrar la animación actual
  updateOLED();
}
```

### Web / HTML / JavaScript

- **Indentación:** 2 espacios
- **Funciones:** `camelCase`
- **Variables:** `camelCase`
- **Clases CSS:** `kebab-case`
- **IDs HTML:** `kebab-case`

Ejemplo:

```html
<div class="control-panel">
  <button id="start-animation">Iniciar</button>
</div>

<script>
function updateDisplay() {
  // Actualizar pantalla
}
</script>

<style>
.control-panel {
  display: flex;
}
</style>
```

### Markdown / Documentación

- **Encabezados:** Máximo 3 niveles de anidación
- **Listas:** Consistentes con guiones o números
- **Enlaces:** Texto descriptivo entre corchetes
- **Código:** Bloques con lenguaje especificado

## Convenciones de commit

Usa mensajes **breves y claros en español o inglés** (elige uno y sé consistente):

```bash
# Bien
git commit -m "Fix: corregir delay de GIF en pantalla 1.3 pulgadas"
git commit -m "Docs: actualizar guía de conexiones ESP32"
git commit -m "Feature: agregar soporte para microSD en v4.3"

# Mal
git commit -m "cambios"
git commit -m "asdf"
git commit -m "Fix varios"
```

**Formato recomendado:**

```
<Tipo>: <Descripción corta>

<Descripción detallada si es necesario>

Closes #123
```

**Tipos comunes:**

- `Feature:` - Nueva funcionalidad
- `Fix:` - Corrección de bug
- `Docs:` - Cambios en documentación
- `Refactor:` - Mejora de código existente
- `Test:` - Nuevas pruebas
- `Style:` - Cambios de formato (no afectan funcionamiento)
- `Perf:` - Mejoras de rendimiento

## Pruebas y validación

### Para cambios de firmware

1. **Compila el código** sin errores
2. **Carga en ESP32 C3 Mini**
3. **Valida en hardware real:**
   - Pantalla OLED actualiza correctamente
   - Los sensores responden
   - La conectividad Bluetooth funciona
   - La batería se carga (si usas TP4056)
4. **Verifica el panel web** en `https://themochi.huykhong.com/thietlap`

### Para cambios de documentación

1. **Verifica que los enlaces funcionen**
2. **Comprueba la sintaxis Markdown**
3. **Lee la documentación** para claridad
4. **Asegúrate que sea relevante** para DaSaimochi
5. **Incluye capturas** si es una guía nueva

### Para cambios en modelos 3D

1. **Proporciona archivos `.stl` o `.step`**
2. **Documenta materiales recomendados**
3. **Incluye instrucciones de impresión**
4. **Proporciona fotos del resultado final**

## Reglas del proyecto

✅ **Sí:**

- Mejoras de firmware y hardware
- Documentación clara y útil
- Modelos 3D de calidad
- Soluciones de bugs reportados
- Optimizaciones de rendimiento

❌ **No:**

- Mezclar contenido de otros proyectos
- Agregar marcas o enlaces no autorizados
- Cambios sin pruebas en hardware
- Código sin comentarios ni documentación
- Violaciones del Código de Conducta

## Preguntas frecuentes

### ¿Cuánto tarda la revisión?

Intentamos revisar PRs en **7-14 días**. Proyectos de código abierto dependen de voluntarios.

### ¿Qué pasa si mi PR es rechazado?

- Recibirás feedback detallado
- Puedes hacer cambios y reenviarlo
- No es personal - queremos mantener calidad

### ¿Puedo proponer cambios grandes?

**Sí, pero primero abre un issue** para discutir la idea. Así evitamos trabajo innecesario.

### ¿Debo firmar algo?

No requerimos Contributor License Agreement (CLA). Al contribuir aceptas que tu código se distribuya bajo la licencia MIT del proyecto.

## Recursos útiles

- **README.md** - Introducción y características
- **docs/CONEXIONES.md** - Esquemas de hardware
- **docs/PUESTA_EN_MARCHA.md** - Guía de instalación
- **docs/TROUBLESHOOTING.md** - Solución de problemas
- **SECURITY.md** - Reporte de vulnerabilidades
- **CODE_OF_CONDUCT.md** - Normas de comunidad
- **LICENSE** - Términos de licencia MIT

## Contacto

Para preguntas sobre contribuciones:

📧 **Email:** jhorman.ascanio09@gmail.com

---

¡Gracias por contribuir a DaSaimochi! 🎉