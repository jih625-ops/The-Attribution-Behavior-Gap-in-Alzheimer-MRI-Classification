# AI-Use Reflection

DSCI 498 / ECE 350: Explainable AI — Fall 2026
Project: The Attribution–Behavior Gap in Alzheimer MRI Classification
Authors: Jiahao Huang, Shuangshi Qi, Jiansong Wang

---

## Overview of AI Tool Usage

We used Claude (Anthropic's AI assistant) as a coding and writing assistant throughout this project. This reflection documents how AI was used, what it contributed, what it could not do, and what we learned.

## How AI Was Used

### 1. Notebook Development

**Task:** Building the experimental pipeline as 8 self-contained Google Colab notebooks.

**What AI did:** Claude helped write the notebook code, including:
- Shared utility functions (data loading, model building, XAI heatmap generation, metric computation) inlined into each notebook's setup cell.
- Google Drive mounting, pip install commands, and path configuration.
- The BCF (Behaviorally-Calibrated Fusion) implementation: consensus computation, regional calibration weights, split-half cross-validation, and visualization.
- Visualization code for all figures (gap bar charts, scatter plots, heatmap overlays).

**What we did:** We designed the experimental pipeline, chose the methods and metrics, defined the gap metric (flip_rate - attribution_fraction), designed the texture-patch experiment, and specified all experimental parameters. We ran all 8 notebooks on Google Colab, verified outputs, and debugged runtime issues.

### 2. Texture-Patch Experiment Design

**Task:** Designing a shortcut that rules out the visual-unnaturalness objection.

**What AI did:** Claude implemented the `TexturePatchSpec` class and the full NB 06 pipeline after we described the idea: crop real brain tissue from a donor image and use it as the shortcut instead of a white square.

**What we did:** We conceived the texture-patch idea as a response to the natural objection that "XAI ignores the watermark because it looks unnatural." We chose the specific donor (first NonDemented training image, center crop) and verified that the texture model learned the shortcut reliably (75.00% accuracy, 0.460 flip rate).

### 3. Report and Presentation

**Task:** Formatting the LaTeX report, PPTX slides, and speech script.

**What AI did:** Claude assisted with LaTeX formatting (tables, equations, figure placement, IEEE template boilerplate), wrote the build_pptx.py script to generate slides, and extracted numerical values from our JSON/CSV result files into the correct LaTeX table format.

**What we did:** We wrote the analysis and narrative text of the report ourselves, structured the argument (three-stage framework, H1/H2/H3 alignment), and made all interpretive claims. Claude's role was mechanical: formatting our text into LaTeX, populating tables with numbers from experiment outputs, and generating presentation code. We reviewed all formatted output and compiled the final PDF.

### 4. Debugging

**What AI did:** When notebooks encountered errors (e.g., UnicodeDecodeError with Windows encoding, Pillow deprecation warnings), Claude diagnosed the issues and provided fixes.

**What we did:** We identified errors by running notebooks and sharing tracebacks, then verified fixes by re-running.

## What AI Could Not Do

1. **Design the experiments.** The research question, three-stage framework, hypothesis structure (H1/H2/H3), watermark design, texture-patch concept, variation matrix, and BCF method were all designed by our team. Claude implemented our designs but did not propose new experiments.

2. **Run the experiments.** All notebooks were executed on Google Colab with our Google Drive data. Claude cannot access Colab or our data.

3. **Interpret results in clinical context.** While Claude could read numerical results, the domain-specific interpretation (e.g., why peripheral regions show the largest gap, what the permutation p-value asymmetry means for XAI methodology) required our understanding of the medical imaging and XAI context.

4. **Conduct stakeholder interviews.** The stakeholder-evidence component required citing practitioner-based literature, which we identified and selected.

5. **Make judgment calls about scope.** Deciding which approaches to abandon (LIME in large-scale experiments, background threshold analysis) required weighing computational cost, scientific value, and time constraints.

## What We Learned

### About AI as a Research Tool

**Efficiency gains.** The most significant value was in code implementation — writing 8 self-contained notebooks with consistent utilities, visualization code, and proper cross-validation would have taken substantially longer without AI assistance. The BCF implementation (consensus, calibration, cross-validation, 3 figures) was implemented in one session.

**Reliability of generated code.** AI-generated code was generally correct but required testing. Issues included: undefined function references when adapting between notebook versions, encoding errors specific to the Windows/Colab difference, and Pillow API deprecations that Claude's training data predated. Running the actual code on Colab was essential.

**Formatting assistance vs. writing.** Claude's LaTeX formatting was accurate but mechanical — it placed our text and results into the IEEE template without contributing analysis or interpretation. We wrote the narrative and all interpretive content ourselves.

### About AI and Explainability (Meta-Reflection)

Working with an AI assistant on a project about AI explainability creates a parallel:

- **Partial faithfulness applies to AI assistants too.** Claude's code contributions were mostly correct but sometimes contained subtle errors. Like the XAI methods we study, AI assistance is useful but requires verification.

- **The importance of ground truth.** Just as our watermark provides ground truth for testing explanation faithfulness, running actual notebooks provides ground truth for testing code correctness. Without execution, correctness is unknown.

- **Multi-method verification.** We wouldn't trust a single XAI method; similarly, we didn't trust AI-generated code without manual review and testing.

## Summary

| Aspect | Human contribution | AI contribution |
|--------|-------------------|-----------------|
| Research design | Full | None |
| Experiment execution | Full | None |
| Code implementation | Architecture, specs | Writing code |
| Debugging | Error identification | Fix implementation |
| Report writing | Analysis, narrative, interpretation | LaTeX formatting, table population |
| Result interpretation | Full | Data extraction |
| Decision-making | Full | None |
| Texture-patch concept | Full (idea) | Implementation |
| BCF method design | Full (formula, CV) | Implementation |

AI was a productivity tool, not a research partner. It accelerated the mechanical aspects (code writing, boilerplate, visualization) but did not contribute to the intellectual substance: experimental design, the texture-patch insight, the BCF formulation, or domain interpretation. All judgment calls were made by our team.
