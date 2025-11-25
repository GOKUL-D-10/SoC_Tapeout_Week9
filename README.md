# Week 9 – Final Submission and Documentation Guide

## Introduction

Week 9 marks the final stage of the VSDBabySoC project, where all work is consolidated, validated, and presented as a complete, well-documented repository. This phase not only highlights your technical outcomes and analysis but also emphasizes your workflow, experimentation, and problem-solving across the entire development timeline.

---

## 1. Project Consolidation Objectives

- **Demonstrate the full project trajectory**: From architecture and initial goals to final post-route verification.
- **Deliver an auditable and reproducible flow**: All scripts, outputs, and intermediate steps should be included.
- **Provide complete transparency**: Every screenshot and log must show your IITGN Unix username for authorship verification.

---

## 2. Key Documentation Requirements for Week 9

## A. Master README Organization

Your README should be mapped out with clear sections:

**A.1. Project Snapshot**

- Overall aim and definition of VSDBabySoC.
- Technologies, PDK, libraries, and software tools used.
- Summary diagram or table listing core project stages.

**A.2. Week-wise Progression**

- For each week (or major milestone), write a one-paragraph description summarizing what you did and learned.
    - Architecture & RTL
    - Simulation & Verification
    - Synthesis
    - Floorplan
    - Placement
    - Routing
    - CTS (Clock Tree Synthesis)
    - Parasitic Extraction (SPEF)
    - STA (Static Timing Analysis)
    - Final review and fixes

**A.3. Detailed Week 9 Achievements**

- What was reviewed, improved, or consolidated specifically in Week 9?
- List fixes applied based on feedback or timing violations (e.g., resizing, buffering, rerouting).
- Document final scripts used (e.g., your modified STA TCL file).
- Describe your approach for assembling the repository structure.

---

## B. Visual Record and Evidence

**B.1. Screenshot Gallery**

- Upload annotated screenshots for every major project phase.
    - Include terminal logs for setup, synthesis, routing, STA.
    - Add GTKWave or layout visualizations if relevant.
- Each image must clearly show your Unix username in the terminal.
- Use structured naming and folders (e.g., **`week_3_synthesis/`**, **`week_6_routing/`**) to organize images.

**B.2. Output Files and Logs**

- Place critical outputs (timing reports, SPEF, STA logs) in dedicated folders.
- Reference files in your README with explanations of their contents and importance.

---

## C. Unique Experimentation and Customization

- **Detail original work:** If you altered the design flow, explain how and why.
    - Custom scripts for automation.
    - Modified LEF/LIB/SPEF files.
    - Unique TCL or shell scripts for reporting or checking.
- **Impact statement:** Connect each change to its effect on design closure or workflow efficiency.

Example:

> “I created a custom SPEF parsing script to resolve mismatches between extracted parasitics and netlist format. This enabled successful annotation and improved timing correlation in STA.”
> 

---

## D. Timing Results and Analysis

**D.1. Comprehensive Timing Reports**

- Present **final STA metrics**: WNS, TNS, setup and hold slacks for all PVT corners.
- A table comparing metrics before and after fixes, and between post-synthesis and post-route stages.

**D.2. Graphical Summary**

- Include bar charts, line graphs, and/or heatmaps visualizing timing improvements.
- Summarize stats with captions—what does each graph reveal about closure trend?

**D.3. Observations and Reflection**

- Discuss the real timing margin improvements after parasitic-aware analysis.
- Explain any remaining violations, their root causes, and your decision process for addressing them (or why closure was not achieved in rare cases).
- Highlight lessons learned about interconnect effects, tool limitations, and optimization.

---

## E. Instructions for Reviewers

- Guidance on how to navigate the repo and reproduce key steps.
    - Where scripts are found and how to run them.
    - How to interpret major output files.
- List of direct links (relative paths) to critical evidence (images, logs, scripts).

---

## 3. Rules and Compliance

- **Originality**: All materials must be your own work. Plagiarism results in disqualification.
- **Visibility**: Your IITGN username must be visible in *all* screenshots.
- **Completeness**: Each design stage must be accounted for, even if some parts are minimal.
- **Clarity**: README must be organized, sectioned, and easy to follow.

---

## 4. Submission Checklist

- [ ]  Master README with clear week-wise flow and summary
- [ ]  Visual record of all phases, with visible username
- [ ]  Output reports, logs, scripts included and referenced
- [ ]  Explanations for any customizations or experiments
- [ ]  All relevant timing reports and analysis provided
- [ ]  Observations and reflection on project learning
- [ ]  Repository and README comply with assignment rules

---

## 5. Final Thoughts

Week 9 is your opportunity to showcase not just the technical success of VSDBabySoC, but also your engineering workflow, documentation, and authentic contributions. The final repository should serve as a lasting demonstration of your process, decisions, and the evolution of your design.
