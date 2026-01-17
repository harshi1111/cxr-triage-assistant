# CXR Triage Assistant

A prototype application that uses Google's HAI-DEF CXR Foundation model to generate embeddings from chest X-ray images, intended to demonstrate a workflow for prioritizing patient scans in resource-constrained clinical environments.

**This project is a submission for the [MedGemma Impact Challenge](https://www.kaggle.com/competitions/med-gemma-impact-challenge) on Kaggle.**

## Overview
This tool is designed as a proof-of-concept for a triage assistant. It leverages the open-weight `google/cxr-foundation` model from the Health AI Developer Foundations (HAI-DEF) suite. The model generates dense embeddings from chest X-ray images, which can be used as inputs for downstream priority classification tasks.

## Project Status
🚧 **Prototype Phase** - Core embedding generation is functional via the official CXR Foundation API.

## Next Development Steps
1.  Streamline the official demo code into a standalone script.
2.  Integrate a lightweight classifier on top of the embeddings to predict "Priority Review" vs. "Routine".
3.  Package the application for local execution (Edge AI focus) or as a simple web demo.

## Requirements
*   Access to the `google/cxr-foundation` gated model on Hugging Face.
*   Google Cloud Authentication (for the research API endpoint).
*   Python environment with dependencies listed in `requirements.txt` (to be added).

---
*This repository is actively developed for the competition.*
