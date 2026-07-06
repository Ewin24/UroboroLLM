# UroboroLLM

> **Construir un LLM desde cero para entender cómo funciona un Transformer, no para usarlo como caja negra.**

## 🎯 ¿Por qué existe este proyecto?

UroboroLLM es un proyecto personal de **aprendizaje**, no un producto. El objetivo no es "entregar un LLM que funcione" — es **entender cada pieza** del Transformer: por qué existen los embeddings, qué resuelve la atención, por qué un residual connection no es opcional, cómo el gradient descent aprende a predecir el siguiente token.

El LLM es el **vehículo**. El destino es el aprendizaje.

> [!NOTE]
> El código en este repo muestra **QUÉ** se hizo. El **porqué y los aprendizajes** viven en notas personales de Obsidian — no en el repo.

## 🗺️ Roadmap (10 semanas, ~1h diaria)

| # | Fase | Concepto central | Checkpoint de comprensión |
|---|------|------------------|---------------------------|
| 0 | **Preparación** | Entorno + matemáticas base | Colab corre, GPU detectada, Quijote cargado |
| 1 | **El Traductor** | Texto → números (tokenización + embeddings) | `decode(encode(x)) == x` perfecto |
| 2 | **El Cerebro** | Self-Attention + Multi-Head | Heatmap de atención muestra estructura, no ruido |
| 3 | **El Ensamblaje** | Transformer block completo | Forward pass completo, parámetros contados |
| 4 | **El Entrenamiento** | Cross-entropy + AdamW | Loss baja monótonamente, sin overfitting severo |
| 5 | **La Inferencia** | Autoregressive decoding + sampling | Genera texto estilo Quijote |

## 🛠️ Stack

- **Python 3.11+** · **PyTorch 2.x** · **Jupyter**
- **Dataset:** El Quijote (Project Gutenberg, dominio público, ~2MB, español)
- **Entorno:** Google Colab T4 (gratis) o GPU local

## 🚀 Quick Start

### Local — smoke tests sin GPU

```bash
git clone <repo-url>
cd UroboroLLM

python -m venv .venv
source .venv/Scripts/activate   # Windows Git Bash
# source .venv/bin/activate    # Linux / macOS

pip install -e ".[dev]"
jupyter notebook notebooks/00_setup_check.ipynb
```

### Google Colab T4 — entrenamiento real

1. Subir el notebook de la fase a Google Colab
2. **Runtime → Change runtime type → T4 GPU**
3. La primera celda instala dependencias y descarga el dataset
4. Ejecutar el resto

## 📚 Recursos principales

- 🎥 [3Blue1Brown — Essence of Linear Algebra](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab) — intuición visual de matrices
- 🎥 [3Blue1Brown — Neural Networks](https://www.youtube.com/playlist?list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3iA) — gradientes y backprop
- 🎥 [Andrej Karpathy — "Let's build GPT: from scratch"](https://www.youtube.com/watch?v=kCc8FmEb1nY) — mapa mental del proyecto
- 📄 [Attention Is All You Need (Vaswani et al., 2017)](https://arxiv.org/abs/1706.03762) — paper original del Transformer

## 📊 Estado actual

- ✅ **Fase 0 (Preparación)** — entorno y dataset listos
- 🔲 **Fase 1 — Tokenización y Embeddings** — pendiente
- 🔲 **Fase 2-5** — pendientes

## ⚠️ Expectativas realistas

Con 1M-10M parámetros y el Quijote como único dataset (~2MB), este modelo **no va a razonar ni a generar texto con sentido semántico perfecto**. El objetivo es que capture el vocabulario y el estilo del español del Siglo de Oro, y que el autor (yo) entienda cada decisión de arquitectura que llevó a esos resultados.

El éxito del proyecto se mide en **cuánto se aprendió**, no en métricas de perplexity.

---

📓 El caso de estudio del viaje se documenta **fase por fase, dentro de este repo**, en el momento en que se aprende — no se pre-escribe. El README y `docs/` crecen con cada fase completada.
