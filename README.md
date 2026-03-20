# Conciliador Farmacéutico

Herramienta web para la extracción y estandarización de posologías clínicas a partir de textos copiados directamente desde Historias Clínicas Electrónicas (HCE).

Diseñada para uso hospitalario, cumple con la **LOPD**: funciona 100% en el navegador local, sin conexión a Internet y sin enviar ningún dato a servidores externos.

---

## Características

- **Privacidad total (LOPD):** Un único archivo `index.html` autocontenido. Sin backend, sin APIs, sin instalaciones. Todo el procesamiento ocurre en el navegador del usuario.
- **Doble formato de entrada:**
  - **Texto plano:** Detecta automáticamente bloques de medicación separados por fecha (`DD/MM/AAAA`).
  - **Tabla enriquecida:** Reconoce columnas separadas por tabuladores al copiar directamente desde el software del hospital.
- **Limpieza determinista del nombre del fármaco:** Elimina códigos ATC, números de presentación y tipo de envase. Conserva el principio activo en *Title Case* con su dosis (ej. `OMEPRAZOL 20MG 28 CÁPSULAS` → `Omeprazol 20mg`).
- **Conversión de posología a formato clínico (X-Y-Z):**
  - Infiere tomas desde texto natural (`"1 comprimido con el desayuno"` → `1-0-0`).
  - Reconoce horarios literales (`08:00`, `14:00`, `22:00`).
  - Soporta posología de 4 cuartiles con toma de tarde (`1-0-1-1`).
  - Soporta dosis fraccionadas (`0,5-0-0` o `1/2-0-0`).
  - Preserva pautas de intervalo fijo (`1 cada 24 horas`, `cada 8 horas`).
- **Dos formatos de salida:**
  - **Formato Lista:** Un fármaco por línea, para copiar a evoluciones clínicas.
  - **Formato Párrafo:** Fármacos separados por comas y punto final, modo compacto.
- **Resultado editable:** El área de salida es modificable antes de copiar, para añadir notas manuales.
- **Copia con un clic:** Botón de copiado al portapapeles con feedback visual de confirmación.

---

## Uso

1. Abre `index.html` en cualquier navegador moderno (Chrome, Edge, Firefox, Safari) haciendo doble clic.
2. Copia la medicación directamente desde tu software clínico.
3. Pégala en el área de texto de entrada.
4. Elige el formato de salida deseado:
   - **Formato Lista** → un fármaco por línea.
   - **Formato Párrafo** → todos los fármacos en una sola línea.
5. Revisa y edita el resultado si es necesario.
6. Pulsa **Copiar al Portapapeles** para trasladar la conciliación a la historia clínica.

---

## Compatibilidad

| Navegador | Soporte |
|-----------|---------|
| Chrome 90+ | Completo |
| Edge 90+ | Completo |
| Firefox 90+ | Completo |
| Safari 14+ | Completo |

> No requiere instalación, conexión a Internet ni permisos especiales.

---

## Limitaciones conocidas

- La herramienta es un extractor determinista basado en reglas; no interpreta clínicamente la medicación.
- El rendimiento depende de la estructura del texto copiado. Formatos muy irregulares o sin fechas pueden requerir edición manual del resultado.
- Diseñada y probada con el formato de exportación de sistemas HCE comunes en hospitales de España.

---

## Privacidad y seguridad

Todo el procesamiento se realiza localmente en el navegador. Ningún dato del paciente abandona el dispositivo del usuario. El archivo no realiza peticiones de red de ningún tipo, cumpliendo con el Reglamento General de Protección de Datos (RGPD) y la Ley Orgánica de Protección de Datos (LOPD).

---

## Tecnologías

- HTML5
- CSS3 (variables nativas, sin frameworks)
- JavaScript Vanilla (sin dependencias)

---

## Licencia

MIT License — libre para uso, modificación y distribución.
