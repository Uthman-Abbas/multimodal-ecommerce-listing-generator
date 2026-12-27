# Multimodal E-Commerce Product Listing Generator

**CSE848 — Generative AI & Applications | Usman Abbas**

A semester project that combines a product photograph with basic product information to draft an e-commerce description. A Gradio interface lets a reviewer upload an unseen product image and compare three BLIP models.

**Research question:** Does supplying structured product information alongside an image improve the relevance and quality of generated product descriptions?

## Start here — professor testing

**For the simplest review:** open the live Gradio link supplied by the student. Upload an image, enter the product name, category and brand, optionally add keywords, and select **Generate listing**. No notebook execution is needed. The link works only while the student's Colab session is running; a fresh session generates a new link.

**To launch the app yourself:** use [notebooks/List_Testing.ipynb](notebooks/List_Testing.ipynb). This is the supplied **“List Testing.ipynb”** notebook, renamed for the repository. It loads trained checkpoints and does not retrain models.

1. Obtain the completed `complete_notebook_v2` run folder from the student and copy it into your Google Drive at `MyDrive/shopify_blip_project/complete_notebook_v2`. The weights are required; the repository and lightweight report archive alone are insufficient.
2. Upload/open the testing notebook in Google Colab. Select **Runtime → Change runtime type → GPU** (T4 or A100 recommended).
3. Run the notebook's code cells from top to bottom. Authorize the Google account containing the run folder. The notebook installs missing packages and prints `Models ready on cuda` when loading succeeds.
4. Run the final cell, then open the generated public Gradio URL. Keep that cell and the Colab runtime running throughout testing.
5. Upload a product photo and enter a short, accurate product name, category and brand. Add optional keywords and press **Generate listing**. Inspect the three descriptions, suggested title, SEO terms and warning text.

The app loads three models and generates three descriptions sequentially, so allow time for each request. CPU fallback exists but is slower and still needs sufficient RAM. Initial Hugging Face downloads require internet access. No paid API key is used.

### Required checkpoint folder

Copy the complete run folder where possible. The essential demo files are:

```text
MyDrive/shopify_blip_project/complete_notebook_v2/
├── config.json
├── source_revisions.json
├── models/
│   ├── image_only/
│   │   ├── status.json
│   │   └── best_epoch_XX/   # complete saved Hugging Face checkpoint
│   └── metadata/
│       ├── status.json
│       └── best_epoch_XX/   # complete saved Hugging Face checkpoint
└── human_review/test/      # optional example buttons
    ├── review_template.csv
    └── product_*.jpg
```

Each `status.json` identifies the chosen checkpoint through `best_path`; keep the corresponding folder name. Copy the entire checkpoint directory, including `config.json`, model weights (or every shard and its index), and saved processor/tokenizer files. The testing notebook resolves the checkpoint folder relative to the new run location. If you use a different Drive location, change `ROOT` in its model-loading cell. Missing example files do not prevent uploading your own image.

### Suggested demonstration

Use a clear photograph of an ordinary product such as a shirt, bottle or pencil set. Enter verified product facts only. Compare whether the models identify the item correctly and whether the metadata model reflects the supplied information. Check every generated material, size, quantity and performance claim against the actual product. Try another image and repeat; a single attractive output is not a general evaluation.

Optional keyword input contributes to the suggested SEO terms and warning checks. **It is not included in the BLIP description prompt.** The model's structured description inputs are product name/title, category and brand.

## What the project implements

| Component | Implementation |
|---|---|
| Base vision-language model | `Salesforce/blip-image-captioning-base` |
| Dataset | `nvidia/Shopify-product-catalogue-8k` |
| Experiment 1 | Pretrained image-only BLIP |
| Experiment 2 | BLIP fine-tuned on product images and descriptions |
| Experiment 3 | BLIP fine-tuned with image plus title/category/brand prefix |
| Main learned output | Product description |
| Demo title and SEO terms | Rule-based suggestions from supplied information |
| User interface | Gradio running in Google Colab |

The visual encoder is frozen during fine-tuning; the text decoder is trained to generate the reference description. Both fine-tuned models start from the same base checkpoint. The metadata experiment supplies a text prefix ending in `Description:`. Repetition controls apply to newly generated text rather than the supplied prefix.

The project measures description generation. It does not train independent title/keyword generation models or measure actual search rankings, traffic, sales or conversion. “SEO relevance” refers to proxy term coverage and human judgments.

## Repository files

| File | Purpose |
|---|---|
| [notebooks/List_Testing.ipynb](notebooks/List_Testing.ipynb) | Recommended notebook for professor/demo testing with saved models |
| [notebooks/Listing_Generator_v2.ipynb](notebooks/Listing_Generator_v2.ipynb) | Full cleaning, splits, training, evaluation, human review and export pipeline |
| [presentation/Presentation_v2.pptx](presentation/Presentation_v2.pptx) | Project presentation supplied by the author |
| [results/reported_test_metrics.csv](results/reported_test_metrics.csv) | Aggregate final V2 test results extracted from supplied notebook outputs |
| [results/reported_comparisons.json](results/reported_comparisons.json) | Recorded paired comparison and image-ablation intervals |
| [docs/REPOSITORY_NOTES.md](docs/REPOSITORY_NOTES.md) | Preparation changes, validation scope and licensing notes |

Model weights, downloaded product data and individual reviewer sheets are excluded from Git. Request the checkpoint package separately from the student; provide access to your own copy rather than sharing account credentials.

## Reproduce the full experiment

1. Open `notebooks/Listing_Generator_v2.ipynb` in Google Colab with a GPU. Run the dependency cell: it installs missing packages only. Retain Colab's working PyTorch/CUDA setup; no repository requirements file is needed.
2. In the configuration section, set `QUICK_TRIAL = True` for a small smoke run. Run all sections in order. Trial scores are not project findings. Its outputs use `complete_notebook_v2_trial`.
3. Set `QUICK_TRIAL = False` for the full experiment. The output folder is `MyDrive/shopify_blip_project/complete_notebook_v2`. If it contains a completed run, the pipeline reuses saved stages. Choose a new `RUN_NAME` to start an independent run.
4. Run all sections in order. Both models train for three epochs, then validation, the blank-image diagnostic and the final test run. Training checkpoints persist at epoch boundaries; predictions persist after each product. An interrupted epoch may repeat.
5. Human review requires people to fill the exported anonymous CSV. Save one file per reviewer as `completed_review_<reviewer>.csv` in `human_review/test/`, retaining identifiers and headers. Rerun the general human-analysis cell. Keep `PRIVATE_model_key.csv` hidden from reviewers until ratings are finished.
6. The final export creates `report_assets.zip` inside the run folder. It excludes model weights. The full notebook's optional Gradio launch defaults to `False` so Run all reaches the export. Use the separate testing notebook to demonstrate the three-model comparison.

Full-run settings: seed 42, batch size 2, learning rate `1e-5`, weight decay `0.01`, three epochs, 192 target tokens, 96 metadata tokens, three-beam deterministic decoding and up to 192 new tokens. Model and dataset commit revisions are saved in `source_revisions.json`; session package records are stored with the run. A single training seed and changing hardware/package versions limit exact reproducibility. Do not blindly reinstall a package snapshot over a working GPU runtime.

The filtering keeps descriptions with at least 20 words, screens for English, removes repeated title/description pairs and checks image validity. The recorded run retained 5,208 products: **4,166 training, 521 validation, 521 test**. Language detection is heuristic. The fixed manifest and image-group assignments are saved in `data/`.

Do not change generation settings after inspecting test results and then report the same test set as untouched. Use validation for development and retain the test protocol record.

## Results and interpretation

Recorded **V2 final test results on the same 521 products**:

| Model | ROUGE-1 F1 | ROUGE-L F1 | BLEU-4 | Metadata term recall (%) |
|---|---:|---:|---:|---:|
| Pretrained BLIP | 5.99 | 4.96 | 0.00 | 7.35 |
| Fine-tuned image only | 14.35 | 8.87 | 0.53 | 12.40 |
| Fine-tuned image + metadata | **21.74** | **13.81** | **1.49** | **41.26** |

Scores use the notebook's percentage-style reporting. The paired metadata-minus-image-only ROUGE-L gain was **4.94 points**, with a product-bootstrap 95% interval of **4.29–5.59**. This interval describes sampled products within this trained run; it does not measure variability across training seeds.

The blank-image diagnostic on 100 validation products found a **1.41-point** ROUGE-L advantage for the real image (95% interval **0.50–2.36**). This supports some contribution from image content within the metadata model. It is not a separately trained text-only baseline.

**Conclusion:** structured information improved reference overlap and product-term coverage in this run. It did not establish reliable factual correctness or actual SEO performance. The small human study (two reviewers, ten distinct products, incomplete ratings) had paired intervals crossing zero for every reported criterion. No clear human quality gain was established.

Generated outputs can misidentify products, invent specifications or produce broken/repetitive text. Metadata may itself be noisy, and reference descriptions contain details invisible in an image. ROUGE/BLEU measure overlap rather than truth; term recall can reward copying input. Number warnings are heuristics, not hallucination detection guarantees. All listings require human review.

These aggregate results were extracted from saved outputs of the submitted V2 notebook; they were not rerun during repository preparation. Earlier six-product trials or 100-validation image-only scores should not be mixed into this final test table.

## Where new run outputs are saved

All paths below are relative to the persistent run folder printed by the configuration cell.

| Location | Contents |
|---|---|
| `config.json`, `source_revisions.json` | Experiment settings and pinned source revisions |
| `data/` | Filtering records, product manifest and split assignments |
| `models/image_only/`, `models/metadata/` | Best checkpoints, training history and status |
| `predictions/` | Persisted generated descriptions and matching run records |
| `evaluation/validation/`, `evaluation/test/` | `metrics.csv`, per-product scores and `paired_comparison.json` |
| `evaluation/validation/blank_image_ablation.csv` | Blank-image diagnostic metrics |
| `human_review/test/` | Review template, product examples and human score summaries |
| `environments/`, `environment_snapshot.txt` | Software/environment records |
| `report_assets.zip` | Lightweight report bundle without weights |

Compare models on identical product IDs, read generated examples alongside metrics, and check human ratings and errors before making a claim about quality.

## Troubleshooting

| Problem | Action |
|---|---|
| Project folder missing | Connect the Google account containing the run, copy the checkpoint package, or correct `ROOT`. |
| `status.json` or checkpoint not found | Copy the whole model folder, including the best checkpoint named in its status file. |
| Drive mount path contains files | Choose a new empty mount path and update the path variable. Do not delete unknown files to force a mount. |
| GPU selected but CUDA unavailable | Confirm `torch.cuda.is_available()` in that active runtime; reconnect to a working GPU runtime. Do not reinstall the entire dependency stack. |
| Runtime disconnected | Reconnect, mount Drive and rerun setup in order. Completed stages/prediction rows can be reused if configuration matches. |
| Configuration/signature mismatch | Restore the saved configuration or select a new run name; do not mix results from different runs. |
| Copied full run has old absolute checkpoint paths | Use the dedicated testing notebook for inference. Full-pipeline reuse may require correcting `best_path` in copied status files to the new location. |
| Gradio link expired | Rerun the app launch cell in an active runtime and use its new URL. |
| Missing Python package | Rerun the notebook's missing-package setup cell; install only the named missing package if needed. |

## References and usage

- [BLIP model card](https://huggingface.co/Salesforce/blip-image-captioning-base)
- [Shopify 8k dataset card](https://huggingface.co/datasets/nvidia/Shopify-product-catalogue-8k)

This is an academic prototype. See the model/dataset cards for their terms and limitations. No blanket license is assigned to this submission. The original research question includes title and SEO keyword generation; this implementation's trained and evaluated contribution is description generation conditioned on image and structured product information.
