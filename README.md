# Hi, I'm Hasif 👋

I use Python to explore Malaysia’s economy, study how language models work and animate maths problems.

## 📊 Malaysia’s energy, economy and ringgit

In December 2026, I built four interactive projects for Ts. Dr. Mohd Hazli bin Mohamed Zabil at Universiti Tenaga Nasional (UNITEN). I started by checking Malaysia’s electricity data, then used it to ask how demand changes as factories produce more.

**[Does electricity use track manufacturing?](https://hsfhmmni.github.io/uniten-projects/04-energy-economy/)** From 2019 to 2024, manufacturing growth and commercial electricity growth moved together closely (correlation +0.77). When I excluded year-on-year comparisons involving 2020 or 2021, the correlation fell to −0.15. You can switch those years on and off in the dashboard to see how much they change the result.

| [01 · Electricity dashboard](https://hsfhmmni.github.io/uniten-projects/01-energy-dashboard/) | [02 · Electricity forecast](https://hsfhmmni.github.io/uniten-projects/02-electricity-forecast/) |
|:---:|:---:|
| [![Electricity dashboard](https://raw.githubusercontent.com/hsfhmmni/uniten-projects/main/01-energy-dashboard/assets/preview-2026-12-18.png)](https://hsfhmmni.github.io/uniten-projects/01-energy-dashboard/) | [![Electricity forecast](https://raw.githubusercontent.com/hsfhmmni/uniten-projects/main/02-electricity-forecast/assets/preview-2026-12-18.png)](https://hsfhmmni.github.io/uniten-projects/02-electricity-forecast/) |
| Explore Malaysia’s electricity use from 2018 to 2024 and see where official sources disagree. | A one-line rule had a forecast error of 2.4%, compared with 5.4% for the best machine learning model. |
| **[03 · Ringgit forecast](https://hsfhmmni.github.io/uniten-projects/03-ringgit-forecast/)** | **[04 · Electricity and the economy](https://hsfhmmni.github.io/uniten-projects/04-energy-economy/)** |
| [![Ringgit forecast](https://raw.githubusercontent.com/hsfhmmni/uniten-projects/main/03-ringgit-forecast/assets/preview-2026-12-18.png)](https://hsfhmmni.github.io/uniten-projects/03-ringgit-forecast/) | [![Electricity and the economy](https://raw.githubusercontent.com/hsfhmmni/uniten-projects/main/04-energy-economy/assets/preview-2026-12-19.png)](https://hsfhmmni.github.io/uniten-projects/04-energy-economy/) |
| The best model predicted the ringgit’s direction correctly 51.4% of the time. A simple rule scored 53.1%. | Adding manufacturing data cut the random forest’s three-month forecast error by 9.71%. A simple growth rule still did better overall. |

For the electricity and ringgit forecasts, I set the rules before testing, checked that models could only use information available at the time and compared economic indicators with random inputs. I also tested how small changes in the data affected the models’ explanations.

[Compare six Southeast Asian economies](https://hsfhmmni.github.io/uniten-projects/04-energy-economy/output/asean.html) · [Explore the code, data and methods](https://github.com/hsfhmmni/uniten-projects)

I built these projects with help from AI coding tools. Every number here can be traced to the project results or their cited sources.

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
