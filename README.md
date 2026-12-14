# TradeSuite Pro

Suite de herramientas standalone para trading (100% HTML/CSS/JS en un único archivo), enfocada en gestión de riesgo, horarios de mercado y disciplina pre-trade.

## Funcionalidades principales

- **Calculadora de Pips, Lotaje y Riesgo**:
  - Precios en vivo para divisas y oro (`XAU/USD`).
  - Dos modos de cálculo: **Por Riesgo % → Lotaje** y **Por Lotaje → Valor del Pip**.
  - Cálculo de niveles exactos (`SL` y `TP`) para MetaTrader 5 y conversor Pips ↔ Puntos/Pipettes.
- **Sesiones & Killzones**:
  - Reloj multi-zona horaria, barra de 24h con solapamiento Londres + Nueva York y estado en vivo de Sídney, Tokio, Londres y Nueva York.
  - **Radar de Noticias por Par** según el par seleccionado.
- **Checklist Pre-Trade (Semáforo de Ejecución)**:
  - Semáforo visual dinámico (`ALTO`, `ESPERA`, `LISTO`) con 3 reglas base totalmente editables (editar, eliminar, agregar) persistidas en `localStorage`.
- **Diccionario & Atlas Visual de Velas**:
  - Glosario de trading con buscador, categorías y términos específicos para operar **EUR** y **JPY**.
  - Atlas visual SVG de patrones de velas japonesas.
- **Calendario Económico & Noticias**:
  - Widget de TradingView en tiempo real con **filtro multi-selección por pares** y nivel de impacto.
  - Directorio de fuentes y foros especializados.
- **5 Temas Visuales**: Crimson Noir, Emerald Desk, Cobalt Terminal, Amber Onyx y Soft Daylight.

## Uso

Abre `index.html` directamente en cualquier navegador moderno (requiere conexión a internet para cargar Tailwind CSS, precios en vivo y el calendario de TradingView).
