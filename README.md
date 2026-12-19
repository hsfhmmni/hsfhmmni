# Hi, I'm hsfhmmni 👋

<!-- Write one or two lines about yourself here: what you study or work on, and what you are learning. -->

## 📊 Data projects: does machine learning beat simple methods?

In December 2026 I built three data projects for Ts. Dr. Mohd Hazli bin Mohamed Zabil at UNITEN (Universiti Tenaga Nasional). They share one question. Once the test is fair, does machine learning really beat a simple method that anyone could do by hand? Each project is a single web page that works on a phone and offline.

| [![Electricity dashboard](https://raw.githubusercontent.com/hsfhmmni/uniten-projects/main/01-energy-dashboard/assets/preview-2026-12-18.png)](https://hsfhmmni.github.io/uniten-projects/01-energy-dashboard/) | [![Electricity forecast](https://raw.githubusercontent.com/hsfhmmni/uniten-projects/main/02-electricity-forecast/assets/preview-2026-12-18.png)](https://hsfhmmni.github.io/uniten-projects/02-electricity-forecast/) | [![Ringgit forecast](https://raw.githubusercontent.com/hsfhmmni/uniten-projects/main/03-ringgit-forecast/assets/preview-2026-12-18.png)](https://hsfhmmni.github.io/uniten-projects/03-ringgit-forecast/) |
|:---:|:---:|:---:|
| **Malaysia's electricity, 2018-2024.** The data foundation, with every figure checked against its official source | **Can machine learning forecast electricity use?** No. A one-line rule missed by 2.4%, against 5.4% for the best model | **Can machine learning predict the ringgit?** No. The best model scored 51.4%, a coin flip scores 50% and a simple rule 53.1% |

- **Fair tests:** the rules for winning were fixed before any result, an automatic test checks that no model can see the future, and every added input has to beat random numbers.
- **More than accuracy:** methods are also ranked on how steady they are and on whether their explanations hold up, using a published fuzzy ranking method whose scores my code reproduces exactly.
- **Robustness:** for the ringgit, small errors in the data changed which inputs the models relied on more than their accuracy.

Live pages: [electricity dashboard](https://hsfhmmni.github.io/uniten-projects/01-energy-dashboard/) · [electricity forecast](https://hsfhmmni.github.io/uniten-projects/02-electricity-forecast/) · [ringgit forecast](https://hsfhmmni.github.io/uniten-projects/03-ringgit-forecast/) · Code: [hsfhmmni/uniten-projects](https://github.com/hsfhmmni/uniten-projects) · Built with help from AI coding tools.

**Tools:** Python · pandas · scikit-learn · SHAP · SciPy · Plotly · Matplotlib · GitHub Actions · GitHub Pages

## 🔬 Research: MYSSP 2026, Project A-5

From October to November 2026 I took part in **MYSSP**, working in a team of three on **Project A-5**, mentored by Alizishaan Khatri.

**Twins apart: how adversarial rewrites move LLM internal states, and what that means for activation guard probes.**

When someone rewrites a harmful request to trick a chatbot (a jailbreak), what changes inside the model? We took over 16,000 pairs of prompts, each a plain request and its tricky rewrite, ran them through four open models (Qwen2.5, Gemma-2, Mistral and Llama-3.1), and recorded the model's internal state for each one. Then we asked whether a small detector that reads those internal states can still catch the rewrites.

```mermaid
flowchart LR
    A["16,000+ prompt pairs<br/>plain request + tricky rewrite"] --> B["4 open models<br/>Qwen2.5 · Gemma-2 · Mistral · Llama-3.1"]
    B --> C["Record the model's<br/>internal state"]
    C --> D["Geometry: how far does<br/>the rewrite move it?"]
    C --> E["Guard probe: can a small<br/>detector still catch it?"]
```

| [![idea](assets/myssp/idea.png)](https://github.com/dennischiong/Project-a5) | [![shift](assets/myssp/shift.png)](https://github.com/dennischiong/Project-a5) |
|:---:|:---:|
| The idea: a jailbreak slides a harmful request towards the harmless side | What we saw: rewrites pull harmful requests down and push harmless ones up |
| [![tactics](assets/myssp/tactics.png)](https://github.com/dennischiong/Project-a5) | [![guards](assets/myssp/guards.png)](https://github.com/dennischiong/Project-a5) |
| Persuasion hides harm best, more than codes or translation | A guard probe reading the internal state beats the model's own refusal |

- **My part (WS3):** the geometry of those internal states. I measured how far each rewrite pushes a prompt along a direction that separates harmful from harmless prompts, whether different trick styles cluster together, and whether that direction survives 4-bit compression of the model.
- **Rigour:** hypotheses and decision rules were pre-registered and locked before the main results came in; every number has a 95% bootstrap confidence interval; every figure regenerates from one script; no harmful text is stored anywhere, only ids and numbers.
- **Outcome:** a written report and a talk at MYSSP Demo Day on 28 November 2026.

Code: [dennischiong/Project-a5](https://github.com/dennischiong/Project-a5) · **Tools:** Python · PyTorch · Hugging Face Transformers · NumPy · scikit-learn · Matplotlib · Modal (cloud GPUs) · Google Colab · LaTeX

## 🎬 Maths animation with Manim

I make 3Blue1Brown-style explainer videos with [Manim](https://www.manim.community/), the Python animation library.

### [Daily Integral, animated](https://github.com/hsfhmmni/daily-integral-manim)

Every day's Medium and Hard integrals from [dailyintegral.com](https://dailyintegral.com), solved and animated: picture first, a question, rectangles that converge, the key idea highlighted, equations that morph. **60 videos so far**, each checked automatically against the website's own TeX for LaTeX, layout and numerical accuracy, and approved by hand before it is published.

| [![reflection](https://raw.githubusercontent.com/hsfhmmni/daily-integral-manim/main/assets/hero_reflection.gif)](https://github.com/hsfhmmni/daily-integral-manim) | [![rectangles](https://raw.githubusercontent.com/hsfhmmni/daily-integral-manim/main/assets/hero_rectangles.gif)](https://github.com/hsfhmmni/daily-integral-manim) |
|:---:|:---:|
| Symmetry: mirror the curve and add | Riemann sums closing in on the answer |

Latest: [Sunday 1 November 2026](https://github.com/hsfhmmni/daily-integral-manim#latest-sunday-1-november-2026) · [Beginner](https://github.com/hsfhmmni/daily-integral-manim/tree/main/Beginner) · [Easy](https://github.com/hsfhmmni/daily-integral-manim/tree/main/Easy) · [Medium](https://github.com/hsfhmmni/daily-integral-manim/tree/main/Medium) · [Hard](https://github.com/hsfhmmni/daily-integral-manim/tree/main/Hard)

**Tools:** Python · Manim CE · NumPy · mpmath · SymPy · SciPy · LaTeX · FFmpeg
