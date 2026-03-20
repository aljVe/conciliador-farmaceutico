# 🏥 Conciliador Farmacéutico (Medication Reconciliator)

Una *Single Page Application* (SPA) médica 100% Client-Side para la extracción eficiente de posologías clínicas a partir de textos brutos o tabulares procedentes de Historias Clínicas Electrónicas.

## 🌟 Características
- **Privacidad Total (Cumplimiento LOPD):** Diseñado en un único fichero `index.html`. No requiere conexión a Internet, ni instalaciones, ni envía datos a ningún servidor externo. El procesamiento computacional ocurre estricta y nativamente en tu navegador local.
- **Doble Compatibilidad de Origen:**
  - **Formato Texto Plano:** Analiza los bloques copiados listando cada fármaco individualmente.
  - **Formato Tabular Enriquecido:** Reconoce las celdas automáticamente si copias directamente la tabla desde la interfaz del sistema sanitario.
- **Algoritmo de Limpieza Determinista:** Identifica mediante Expresiones Regulares la información "basura" en la pauta médica (códigos ATC, números de empaquetado, tipo de envase clínico) y depura la salida final conservando el principio activo en *Title Case* y las pautas depuradas.
- **Agrupamiento Modular de Tomas (X-Y-Z):** Infiere frases naturales de las historias clínicas como *"1 CAP con el desayuno"* o pautas en hora literales como *"08:00"* a su equivalente clínico estandarizado de la hospitalización como *1-0-0*. Soporta posologías de 4 cuartiles en caso de medicación de tarde (ej. *1-0-1-1*), así como dosis fraccionadas complejas (*0,5-0-0-0,5* o *1/2-0-0*).

## 🚀 Uso Rápido
1. Abre el archivo `index.html` en Chrome, Edge, Safari o Firefox haciendo doble clic en él.
2. Copia la medicación directamente desde tu software clínico.
3. Pégala en la primera caja de texto (Input).
4. Elige tu formato temporal de salida ("Formato Lista" para un salto de línea por producto o "Formato Párrafo").
5. Haz clic en **Copiar al Portapapeles** para traspasar la revisión médica a tus evoluciones en la historia clínica.
