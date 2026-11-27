DPD-MRNet Reproduction Package
This repository contains Python code, experiment configurations, protocol files, reference material, and software checks for Design–Perception Discrepancy-Aware Multimodal Prediction of Perceived Restorativeness in Virtual Nature Environments (DPD-MRNet). This README describes the contents of the package only.
Repository contents
Path	Contents
dpd/	Python package for data acquisition and preparation, feature extraction, model training, baselines, evaluation, and reporting.
configs/	JSON configurations for the manuscript protocol, revised protocol, encoder settings, and broader parameter search.
protocol/	Frozen public-data protocol, eligible record identifiers, scene-group assignments, and fold metadata.
references/	Bibliography, source metadata, numeric targets, and transcriptions of manuscript tables for comparison.
results/	Bundled cohort, category-reference, and article-alignment files organized by analysis.
validation/	Source-audit records, software-validation records, reference-integrity checks, and test output.
tests/	Automated tests for package components and alignment checks.
tools/	Scripts for media-manifest construction, reference extraction, revised-protocol preparation, table synchronization, package validation, and experiment orchestration.
pyproject.toml	Package metadata, dependencies, optional dependency groups, and the dpd command-line entry point.
LICENSE	License file supplied with the package.


Python modules
Module	Implemented components
download.py, source_audit.py	Public-source retrieval and source-file auditing.
prepare.py, protocol.py, io.py	Record normalization, cohort construction, feature packing, protocol checks, and input/output utilities.
media.py	Visual and audio extraction from media manifests, including supported perturbation settings.
model.py, train.py, experiment.py	DPD-MRNet and perception-proxy definitions, fitting routines, model selection, fold orchestration, and external inference.
baselines.py, neural_baselines.py	Conventional and neural comparison-model implementations.
metrics.py, alignment.py, report.py	Predictive and interval metrics, calibration and statistical utilities, manuscript-alignment exports, reference checks, and plots.
factorial.py, robustness.py, efficiency.py	Factorial-data analysis, robustness routines, and efficiency benchmarking.
cli.py	Command-line interface that exposes the package workflows through dpd.


Documentation included
- AI_REPRODUCTION_GUIDE.md: workflow guide for using the package.
- IMPLEMENTATION_DECISIONS.md: model and implementation choices.
- MANUSCRIPT_ALIGNMENT.md: mapping between the manuscript and package protocol.
- REPRODUCTION_FINDINGS.md: source-audit and reproduction notes.
- RESULTS_STATUS.md: inventory and status of bundled analysis artifacts.
- 复现核验说明.md: Chinese notes on package verification.
- CHECKSUMS.sha256: checksums for supplied files.
The files in references/ are manuscript reference material. The files in results/ and validation/ are separate bundled artifacts; their contents and provenance are documented in the corresponding files.
