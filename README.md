# Euronext Exercise: Document Transformation with GitHub Copilot

This repository contains a hands-on exercise for business analysts.

## Objective

Use GitHub Copilot in VS Code to transform an input document across two mandatory steps:

1. Transform a Word document (`.docx`) into a clean, technical Markdown document (`.md`)
2. Transform that Markdown document into a PowerPoint presentation (`.pptx`)

## Expected Output Structure

The Markdown output must include the following sections:

1. Feature overview
2. Functional description
3. Configuration parameters
4. Edge cases
5. Logging and audit requirements

The PowerPoint must reflect the same structure (one or more slides per section).

## Files Provided

- `materials/source_document_unstructured.docx`: Word source file for the primary exercise path
- `materials/source_document_unstructured.md`: messy source content to transform
- `materials/target_structure_template.md`: optional output skeleton

## Trainer Setup (Optional)

If you want to customize the source scenario, edit `materials/source_document_unstructured.md` and regenerate the `.docx`.

## Participant Instructions

1. Open this repository in VS Code.
2. Open GitHub Copilot Chat.
3. Transform `materials/source_document_unstructured.docx` into a structured Markdown document.
4. Validate consistency, remove ambiguities, and keep assumptions explicit.
5. Transform your final Markdown into a `.pptx` deck.
6. Share both outputs in Teams (or copy/paste/share files as instructed).

## Evaluation Focus

- Clarity and structure quality
- Handling of conflicting or ambiguous details
- Completeness vs. required section list
- Quality of assumptions and normalization choices
- Fidelity between Markdown and PowerPoint outputs
