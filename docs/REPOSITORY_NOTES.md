# Repository preparation notes

Source: user-supplied `Listing_Generator_v2.ipynb`, `List Testing.ipynb`, and `Presentation v2.pptx`.

- Removed saved notebook outputs and execution counters for a clean source distribution.
- Removed three session-specific cells that unmounted Drive, imported named reviewer files, and searched personal review folders. The general anonymous CSV analysis remains.
- Disabled the optional app in the full pipeline so Run all reaches the report export. The dedicated demo still launches its shareable Gradio interface.
- The demo now installs missing Transformers, pandas and Pillow as well as Gradio, before importing them. Existing Colab PyTorch is retained.
- Renamed the demo and presentation for convenient repository paths.
- Extracted aggregate V2 metrics from the original notebook outputs. No training or inference was rerun during this preparation.

The notebook implementations, rather than this repository's file layout, define the experiment. Full pipeline training reuse stores absolute checkpoint paths in status files; use the dedicated testing notebook when copying completed runs between accounts because it resolves the checkpoint basename relative to the new run folder.

## Validation performed

Notebook JSON structure and Python syntax, empty saved outputs, required files and result counts were checked locally. GPU training, Google Drive authentication and the live Gradio app require Colab and checkpoint access, and were not rerun here.

## Licensing

No blanket software or content license has been selected by the author. Model, dataset and third-party product content retain their respective terms. Consult their Hugging Face model/dataset cards before redistribution. Product data and model weights are not bundled here.
