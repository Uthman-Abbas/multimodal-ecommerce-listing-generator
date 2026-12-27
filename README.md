# Multimodal E-Commerce Product Listing Generator

A multimodal generative AI application that combines product images with structured product information to generate e-commerce descriptions. The project includes a reproducible training and evaluation pipeline and an interactive Gradio application for comparing model outputs.

**Course:** CSE848 — Generative AI & Applications  
**Author:** Usman Abbas

## Overview

Writing product listings requires accurate product information, readable descriptions and relevant search terms. An image provides visual context, while structured information can clarify details such as product identity, category and brand.

This project investigates the following research question:

> Does incorporating structured product information alongside product images improve the quality and SEO relevance of automatically generated e-commerce product descriptions?

Three configurations are compared:

| Configuration | Input | Model |
|---|---|---|
| Pretrained baseline | Product image | Pretrained BLIP |
| Image-only fine-tuning | Product image | BLIP fine-tuned on product descriptions |
| Metadata-conditioned fine-tuning | Product image, product title, category and brand | BLIP fine-tuned with a structured text prefix |

The main trained and evaluated output is the **product description**. The application also provides a suggested title and SEO terms using rules applied to the supplied information. These are not independently trained generation models.

## Features

- Image-based and metadata-conditioned product description generation.
- Side-by-side comparison of three BLIP models.
- Dataset cleaning, persistent splits and resumable training.
- Automatic evaluation, paired bootstrap comparisons and a blank-image diagnostic.
- Anonymous human-review templates and analysis.
- Gradio interface for generating descriptions from new product images.
- Persistent checkpoints, predictions and reports in Google Drive.

## Repository structure

| Path | Description |
|---|---|
| [notebooks/Listing_Generator_v2.ipynb](notebooks/Listing_Generator_v2.ipynb) | Complete data preparation, training, evaluation and report export pipeline |
| [notebooks/List_Testing.ipynb](notebooks/List_Testing.ipynb) | Gradio application using saved model checkpoints |
| [presentation/Presentation_v2.pptx](presentation/Presentation_v2.pptx) | Project presentation |
| [results/reported_test_metrics.csv](results/reported_test_metrics.csv) | Recorded aggregate V2 test metrics |
| [results/reported_comparisons.json](results/reported_comparisons.json) | Recorded paired comparisons and confidence intervals |
| [docs/REPOSITORY_NOTES.md](docs/REPOSITORY_NOTES.md) | Repository preparation notes and validation scope |

Model weights, downloaded product data and individual reviewer files are not included in the repository.

## Dataset

The project uses [NVIDIA Shopify Product Catalogue 8k](https://huggingface.co/datasets/nvidia/Shopify-product-catalogue-8k), which provides product images, titles, descriptions, categories and brand information.

Data preparation removes descriptions with fewer than 20 words, screens for English, removes repeated title–description pairs and checks image validity. Identical decoded images are grouped when assigning splits. Language detection is heuristic.

The recorded run retained **5,208 products** from the original 8,000:

| Split | Products |
|---|---:|
| Training | 4,166 |
| Validation | 521 |
| Test | 521 |

Filtering records, manifests and split assignments are saved with each run.

## Method

The base model is [Salesforce BLIP image-captioning-base](https://huggingface.co/Salesforce/blip-image-captioning-base). Both fine-tuned configurations start from the same pretrained checkpoint. The visual encoder is frozen and the text decoder is trained on reference product descriptions.

For metadata-conditioned generation, the decoder receives a prefix containing the product title, category and brand, followed by `Description:`. Repetition controls apply to newly generated text rather than the supplied prefix.

| Setting | Value |
|---|---|
| Random seed | 42 |
| Epochs per fine-tuned model | 3 |
| Batch size | 2 |
| Learning rate | `1e-5` |
| Weight decay | `0.01` |
| Maximum target tokens | 192 |
| Maximum metadata tokens | 96 |
| Generation | Deterministic, 3 beams, up to 192 new tokens |

## Requirements

Google Colab with a T4 or A100 GPU is the intended environment. Training requires a working CUDA-enabled PyTorch installation. The application supports CPU fallback, although loading three models requires sufficient RAM and generation is slower.

The notebooks use PyTorch, Transformers, Datasets, pandas, Pillow, language detection, ROUGE scoring and supporting analysis libraries. The application additionally uses Gradio. Each notebook installs missing dependencies as needed while retaining the existing Colab PyTorch/CUDA environment.

Internet access is required for initial model and dataset downloads. Google Drive provides persistent storage. No paid API key is required.

## Training and evaluation

1. Open `notebooks/Listing_Generator_v2.ipynb` in Google Colab and select a GPU runtime.
2. Run the dependency and configuration sections. Authorize Google Drive access when prompted.
3. Optionally set `QUICK_TRIAL = True` to check the pipeline on a small sample. Trial outputs use a separate folder and their scores are not project results.
4. Set `QUICK_TRIAL = False` for the full experiment and run all sections in order. Use a new `RUN_NAME` for an independent run; an existing matching run reuses completed stages.
5. The notebook prepares the data, generates the pretrained baseline, trains both fine-tuned models, evaluates predictions and exports report assets.
6. For human evaluation, complete the exported anonymous review template. Save one file per reviewer as `completed_review_<reviewer>.csv` in `human_review/test/`, retaining the identifiers and headers, then rerun the human-analysis cell. Keep `PRIVATE_model_key.csv` hidden from reviewers until ratings are complete.

Training recovery is saved at epoch boundaries and generated predictions are saved after each product. After a runtime interruption, reconnect, mount Drive and rerun setup in order. An unfinished epoch may repeat.

The full notebook's optional Gradio launch defaults to `False` so execution can reach the report export. Use the dedicated application notebook to launch the three-model interface.

## Running the application

The application requires completed image-only and metadata-conditioned checkpoints. These can be produced by the training notebook or obtained as a separate checkpoint package.

1. Place the completed run folder in Google Drive at `MyDrive/shopify_blip_project/complete_notebook_v2`, or update `ROOT` in the application notebook to match its location.
2. Open `notebooks/List_Testing.ipynb` in Google Colab and run its code cells in order.
3. After the models load, run the final cell and open the generated Gradio URL.
4. Upload a product image, enter the product name, category and brand, optionally supply keywords, and select **Generate listing**.
5. Compare the three descriptions and review the suggested title, SEO terms and warnings.

The shareable URL is temporary and remains usable only while the Colab application is running. Each request generates three descriptions sequentially.

### Checkpoint layout

The run folder must contain:

- `config.json` and `source_revisions.json`.
- `models/image_only/status.json` and its selected `best_epoch_XX/` checkpoint directory.
- `models/metadata/status.json` and its selected `best_epoch_XX/` checkpoint directory.

Each `status.json` identifies the selected checkpoint through `best_path`. Copy the entire checkpoint directory, including configuration, weights or all weight shards and their index, and saved processor/tokenizer assets. The application resolves the checkpoint directory relative to the run folder.

Files under `human_review/test/` provide optional example buttons. They are not required for uploading new images. The lightweight `report_assets.zip` export excludes weights and cannot replace a checkpoint package.

### Inputs and outputs

| Item | Role |
|---|---|
| Product image | Visual input for all three models |
| Product name, category and brand | Structured inputs for the metadata-conditioned description |
| Optional keywords | Inputs for rule-based SEO term suggestions and warning checks |
| Descriptions | Generated by the three BLIP configurations |
| Suggested title and SEO terms | Derived from supplied information using rules |
| Warning text | Heuristic checks for potentially problematic output |

Optional keywords are **not included in the BLIP description prompt**. Generated specifications, materials, quantities and performance claims should be checked against verified product information.

## Evaluation and results

Automatic evaluation includes ROUGE-1, ROUGE-L, BLEU-4, metadata term recall, repetition statistics and unmatched-number flags. Product-level paired bootstrap comparisons estimate uncertainty within the evaluated run. A blank-image diagnostic examines the contribution of image content to the metadata model.

Recorded V2 results on the same **521 held-out test products**:

| Model | ROUGE-1 F1 | ROUGE-L F1 | BLEU-4 | Metadata term recall (%) |
|---|---:|---:|---:|---:|
| Pretrained BLIP | 5.99 | 4.96 | 0.00 | 7.35 |
| Fine-tuned image only | 14.35 | 8.87 | 0.53 | 12.40 |
| Fine-tuned image + metadata | **21.74** | **13.81** | **1.49** | **41.26** |

Scores use the notebook's percentage-style reporting. The metadata model improved ROUGE-L by **4.94 points** over the image-only fine-tuned model, with a product-bootstrap 95% confidence interval of **4.29–5.59**.

On 100 validation products, the metadata model's real-image input improved ROUGE-L by **1.41 points** compared with a blank image (95% interval: **0.50–2.36**). This diagnostic is not a separately trained text-only baseline.

The small human study involved two reviewers and ten distinct products, with incomplete criterion ratings. All reported paired confidence intervals included zero, so a clear improvement in human-rated quality was not established.

These results indicate improved reference overlap and product-term coverage with structured information in this run. They do not establish factual reliability or actual search-ranking improvements. The recorded metrics were extracted from the submitted V2 notebook outputs; they were not recomputed during repository preparation.

## Saved outputs and reproducibility

By default, full-run outputs are saved under `MyDrive/shopify_blip_project/complete_notebook_v2`. The configuration section prints the active location.

| Location within the run folder | Contents |
|---|---|
| `config.json`, `source_revisions.json` | Settings and pinned model/dataset revisions |
| `data/` | Filtering records, product manifest and split assignments |
| `models/image_only/`, `models/metadata/` | Best checkpoints, training history and status |
| `predictions/` | Generated descriptions and associated run records |
| `evaluation/validation/`, `evaluation/test/` | Metrics, per-product scores and paired comparisons |
| `evaluation/validation/blank_image_ablation.csv` | Blank-image diagnostic results |
| `human_review/test/` | Review templates, examples and human-analysis outputs |
| `environments/`, `environment_snapshot.txt` | Environment and package records |
| `report_assets.zip` | Lightweight report bundle without model weights |

Use validation data for development and keep the final test protocol fixed. Retain source revisions, split assignments, configuration and environment records when comparing runs. Results currently reflect one training seed; hardware and package differences can affect reproduction. Environment snapshots document a run and should not be blindly installed over a working Colab GPU environment.

## Limitations

- Models can misidentify products, invent attributes or produce repetitive and malformed text.
- Product metadata and reference descriptions may be noisy or include information invisible in images.
- ROUGE and BLEU measure text overlap rather than factual correctness. Metadata term recall can reward copying supplied text.
- SEO relevance is assessed through proxy term coverage and human judgments; rankings, traffic, sales and conversion were not measured.
- Human evaluation is small and incomplete, and uncertainty estimates do not capture variability across training seeds.
- Title and SEO term suggestions are rule-based. Description generation is the main learned contribution.
- Warning checks are heuristic and do not guarantee hallucination detection.

## Troubleshooting

| Issue | Suggested action |
|---|---|
| Run folder or checkpoint missing | Check the connected Drive account, `ROOT`, model status files and selected checkpoint directories. |
| Drive mount path already contains files | Choose a new empty mount path and update the path variable. Preserve existing files. |
| GPU selected but CUDA unavailable | Check `torch.cuda.is_available()` in the active session and reconnect to a working GPU runtime. |
| Configuration or signature mismatch | Restore the saved settings or choose a new run name. |
| Copied full run contains old checkpoint paths | Use the application notebook for inference; full-pipeline reuse may require updating absolute `best_path` values in copied status files. |
| Gradio URL expired | Restart the application in an active runtime and use the new URL. |
| Missing dependency | Rerun the missing-package setup cell or install the specific missing package. |

## References and licensing

- [BLIP model card](https://huggingface.co/Salesforce/blip-image-captioning-base)
- [Shopify Product Catalogue 8k dataset card](https://huggingface.co/datasets/nvidia/Shopify-product-catalogue-8k)

This project is an academic prototype. Model, dataset and third-party product content remain subject to their respective terms. No blanket license has been assigned to this repository.
