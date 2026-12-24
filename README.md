# SIEM — Spatial immune effector mapping

SIEM selects tissue regions for paired sampling on haematoxylin and eosin (H&E) sections. Each sampling mode selects five sites on the same 500 µm grid. The offline viewer and local analysis application serve different purposes.

[中文使用说明](README.zh-CN.md) · [Data sources and terms](THIRD_PARTY.md)

## Explore the 39 study sections

Download or clone the complete repository. Open **SIEM.html** in a recent version of Chrome or Edge. Keep the **viewer** folder beside the page. Browsing the study sections requires no installation, server or internet connection.

The viewer opens on P18. In **Diversity**, select D1 or D5 and use **Compare sites** to inspect the tissue. Choose **Reveal measured RNA** to see the available measurements and review the nominated pair. Switch to **PureTarget** to inspect the second plan. D5 and T2 identify the same location.

| Mode | Selection rule |
| --- | --- |
| Diversity | Balances predicted state, tissue coverage, morphology and spatial dispersion using maximal marginal relevance. |
| PureTarget | Alternates low- and high-effector targets at high Tex7, allocating three sites to state III and two to state II. |

Eff9 and Tex7 predictions are within-section percentile ranks. Image predictions, selection targets and measured RNA states are distinct. Capturing both states in the five sites does not establish that the nominated pair is confirmed.

The three local data files correspond to GSE307534 (25 sections), E-MTAB-13530 (12) and Zenodo 16945965 (2). The reference catalogue also contains identifiers and image scales used for model routing. It does not determine which sections appear in the viewer.

## Analyse a local image

Use Python 3.12 with Tk on Windows. Install the application dependencies and prepare an environment for the encoder. From PowerShell in the repository root:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
python -m venv .encoder
.\.encoder\Scripts\python.exe -m pip install -r requirements-deep.txt
$env:SIEM_PHIKON_PYTHON = (Resolve-Path .\.encoder\Scripts\python.exe).Path
$env:SIEM_PHIKON_MODEL = (Resolve-Path .\weights\phikon-v2).Path
.\SIEM.cmd
```

Before setting the model path, obtain the [specified Phikon-v2 snapshot](https://huggingface.co/owkin/phikon-v2/tree/2ae989a9c40cffaa27f0a6cb29cc94d1d6f9a5fd) under the provider's terms. Set the path to the directory containing the original **model.safetensors**, **config.json** and **preprocessor_config.json**. You can use a directory outside the repository. The program also recognises the pinned snapshot in the standard Hugging Face cache. No encoder weights are downloaded automatically. Select the PyTorch build for your hardware when installing the encoder environment.

**SIEM.cmd** launches the desktop form in Chinese. **载入示例** loads the supplied P3 section. **开始选区** runs both strategies. The initial mode chooses the default export. The report is in English. New images produce image-based estimates only.

### Command line

The output directory must already exist. These commands use the same environment variables as the desktop form.

```powershell
New-Item -ItemType Directory -Force -Path .\outputs
.\.venv\Scripts\python.exe app/app.py app/example/GSM9226173.png --output outputs --mode diversity
```

For a new image, provide its true micrometres per pixel with `--mpp` unless the image supplies a supported physical scale. Use `--roi X0 Y0 X1 Y1` for an optional rectangular region in original pixels. The second mode is `--mode targeted`. Do not use identifiable images or commit local reports and working files.

### Output

Each run creates a new directory. **report.html** is self-contained. **SIEM.csv**, **PureTarget.csv** and the corresponding GeoJSON files describe both plans. **selected.csv** and **selected.geojson** follow the initial mode. **all_blocks.csv** and **run.json** contain candidate scores and run settings. Coordinates use level-0 image pixels, measured from the upper left, with exclusive right and bottom edges.

## Model files and checks

The P3 parameters and fitted PureTarget model are included. The 24 PureTarget source matrices are stored as individual lossless NumPy archives. The loader reconstructs the original support matrix in memory and verifies the original checksum before inference. Keep all files under **app/model_pt** together. The four-state classification and sampling rules are unchanged.

Use `python verify.py` to check the files and viewer data with the Python standard library. This integrity check does not run the image encoder.

For the analysis scripts that expect a single **support.npy**, run `python export_model.py outputs/model_pt` with NumPy installed and a new destination directory. The export checks the original model hashes. This step is optional for the application.

For research use. Review the [third-party terms](THIRD_PARTY.md), including the non-commercial conditions applicable to Phikon-v2 and covered results, before using or sharing these materials.
