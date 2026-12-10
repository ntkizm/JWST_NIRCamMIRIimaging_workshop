# JWST Data Analysis Workshop – NIRCam/MIRI Imaging

This repository provides sample scripts, Jupyter notebooks, and instructions for setting up the software environment required for the hands-on sessions.

Additional data analysis scripts and workshop materials will be added to this repository as they become available. Please check this page regularly for updates.


本リポジトリでは、ハンズオン実習で使用するサンプルスクリプト、Jupyter Notebook、およびデータ解析に必要な環境の構築方法を提供しています。

解析用スクリプトや講習会資料は随時追加・更新していきますので、定期的に本ページをご確認ください。


> [!IMPORTANT]
> This repository contains unofficial educational materials prepared specifically for the JWST Data Analysis Workshop. Use of these materials for scientific research is at the user's own risk.
>
> This repository will remain publicly available only until December 31, 2026.
>
> 本リポジトリはJWSTデータ解析講習会のために独自に作成された非公式の教育用資料です。科学研究への利用は、利用者自身の責任において行ってください。
>
> 本リポジトリの公開期間は2026年12月31日までです。


---
## Table of Contents / 目次

- [1. Software Requirements / 必要な解析環境](#1-software-requirements--必要な解析環境)
  - [1.1. Supported Operating Systems / 対応OS](#11-supported-operating-systems--対応os)
  - [1.2. Python Environment / Python実行環境](#12-python-environment--python実行環境)
  - [1.3. Recommended Applications / 推奨アプリケーション](#13-recommended-applications--推奨アプリケーション)
- [2. Installation Instructions / インストール方法](#2-installation-instructions--インストール方法)
- [3. Workshop Materials / 講習会資料](#3-workshop-materials--講習会資料)
- [4. Useful Links / 参考リンク](#4-useful-links--参考リンク)
- [5. Disclaimer / 注意事項・免責事項](#5-disclaimer--注意事項免責事項)

---

## 1. Software Requirements / 必要な解析環境

### 1.1. Supported Operating Systems / 対応OS

- macOS
- Linux

The workshop materials and sample scripts are intended for use on macOS and Linux.

本講習会の教材およびサンプルスクリプトは、macOSおよびLinux環境での使用を想定しています。

> **Note for Windows users / Windowsをご利用の方へ**
>
> Windows users may also set up a Linux environment using [Windows Subsystem for Linux (WSL)](https://learn.microsoft.com/en-us/windows/wsl/install).
>
> Limited technical support for WSL environments will be available during the workshop. However, we cannot guarantee that all software and sample scripts will work properly in WSL environments.
>
> Please note that installing WSL may require changes to your computer's system settings. Participants who choose to install and use WSL should do so at their own risk and responsibility. The workshop organizers cannot be held responsible for any issues arising from its installation, configuration, or use.
> 
>If you are using a computer managed by your university or institution, please consult your system administrator before installing WSL.
>
> Windowsをご利用の方は、[Windows Subsystem for Linux (WSL)](https://learn.microsoft.com/ja-jp/windows/wsl/install) を利用することで、Windows上にLinux環境を構築することも可能です。
>
> 本講習会では、WSL環境に関する限定的な技術サポートを行う予定ですが、すべてのソフトウェアおよびサンプルスクリプトの正常な動作を保証するものではありません。
>
> また、WSLの導入には、PCのシステム設定の変更が必要となる場合があります。WSLの導入および利用を希望される方は、ご自身の責任においてインストールや環境構築を行ってください。WSLのインストール、設定および利用に伴って生じたトラブル等について、講習会主催者は責任を負いかねますので、あらかじめご了承ください。
>
>所属大学・研究機関等が管理するPCをご利用の場合は、WSLをインストールする前に、所属機関のシステム管理者にご確認ください。

### 1.2. Python Environment / Python実行環境

**Python version: 3.12 or later (Python >= 3.12)**

The following Python packages are required for the hands-on sessions.

ハンズオン実習には、以下のPythonパッケージが必要です。

| Package | Version | Purpose / 用途 |
| --- | --- | --- |
| `jwst` | == 3.0.0 | JWST pipeline processing / パイプライン処理 |
| `jupyter` | — | Running Jupyter notebooks / Notebookの実行 |
| `photutils` | >= 3.0.0 | Photometry / 測光 |
| `pandas` | — | Tabular data handling / 表形式データの処理 |

### 1.3. Recommended Applications / 推奨アプリケーション

We also recommend installing the following applications for data visualization and inspection.

また、データの可視化および確認のため、以下のアプリケーションのインストールを推奨します。

| Application | Purpose / 用途 |
| --- | --- |
| [SAOImage DS9](https://sites.google.com/cfa.harvard.edu/saoimageds9) | FITS image visualization / FITS画像の表示 |
| [CARTA](https://cartavis.org/) | Image and data cube visualization / 画像・データキューブの表示 |
| [QFitsView](https://www.mpe.mpg.de/~ott/QFitsView/) | FITS image and spectral data visualization / FITS画像・スペクトルデータの表示 |
| [TOPCAT](https://www.star.bris.ac.uk/~mbt/topcat/) | Catalog visualization and analysis / カタログの表示・解析 |


---

## 2. Installation Instructions / インストール方法

We strongly recommend creating a dedicated Python environment for this workshop to avoid conflicts with existing Python environments and packages.

既存のPython環境やパッケージとの競合を避けるため、本講習会専用のPython仮想環境を作成することを強く推奨します。

The following instructions describe how to create a dedicated environment using `conda` and install the required Python packages using `pip`.

以下では、`conda` を用いて講習会専用の仮想環境を作成し、`pip` を用いて必要なPythonパッケージをインストールする方法を説明します。

### Step 1. Install Miniconda / Minicondaのインストール

If you do not already have Miniconda or Anaconda installed, please install Miniconda by following the official instructions below.

MinicondaまたはAnacondaをインストールしていない方は、以下の公式ページを参照し、Minicondaをインストールしてください。

- [Miniconda Installation Guide](https://www.anaconda.com/docs/getting-started/miniconda/install)

If you already have Miniconda or Anaconda installed, you can skip this step.

すでにMinicondaまたはAnacondaをインストールしている場合は、このステップをスキップしてください。

### Step 2. Create a new Python environment / Python仮想環境の作成

Open a terminal and run the following command to create a new environment named `jwst_workshop` with Python 3.12.

ターミナルを開き、以下のコマンドを実行して、Python 3.12を使用する `jwst_workshop` という名前の仮想環境を作成してください。

```bash
conda create -n jwst_workshop python=3.12
```

### Step 3. Activate the environment / 仮想環境の有効化

Activate the newly created environment.

作成した仮想環境を有効化します。

```bash
conda activate jwst_workshop
```

After activation, `(jwst_workshop)` should appear at the beginning of your terminal prompt.

仮想環境が有効化されると、ターミナルのプロンプトの先頭に `(jwst_workshop)` と表示されます。

### Step 4. Install the required Python packages / 必要なPythonパッケージのインストール

Make sure that the `jwst_workshop` environment is activated before running the following commands.

`jwst_workshop` 環境が有効化されていることを確認してから、以下のコマンドを実行してください。

```bash
python -m pip install --upgrade pip
python -m pip install jwst==3.0.0 jupyter "photutils>=3.0.0" pandas
```

This may take several minutes, depending on your computer and internet connection.

PCの性能やインターネット接続環境によっては、インストールに数分以上かかる場合があります。

### Step 5. Verify the installation / インストールの確認

Check the Python version.

Pythonのバージョンを確認してください。

```bash
python --version
```

Check whether the required Python packages have been successfully installed.

必要なPythonパッケージが正常にインストールされていることを確認してください。

```bash
python -c "import jwst, jupyter, photutils, pandas; print('All packages imported successfully!')"
```

Check the installed package versions.

インストールされた各パッケージのバージョンを確認してください。

```bash
python -c "import jwst; print('jwst:', jwst.__version__)"
python -c "import photutils; print('photutils:', photutils.__version__)"
python -c "import pandas; print('pandas:', pandas.__version__)"
```

### Step 6. Launch Jupyter Notebook / Jupyter Notebookの起動

Navigate to the directory containing the workshop notebooks and launch Jupyter Notebook.

講習会用のNotebookが保存されているディレクトリに移動し、Jupyter Notebookを起動してください。

```bash
jupyter notebook
```

Jupyter Notebook should open automatically in your web browser.

Jupyter NotebookがWebブラウザ上で自動的に起動します。

### Step 7. Deactivate the environment / 仮想環境の終了

When you have finished your data analysis, you can deactivate the environment using the following command.

データ解析を終了した後は、以下のコマンドで仮想環境を無効化することができます。

```bash
conda deactivate
```

> [!IMPORTANT]
> Every time you start a new terminal session for the workshop, please activate the `jwst_workshop` environment before running Python or launching Jupyter Notebook.
>
> 講習会で使用するために新しくターミナルを開いた際には、PythonやJupyter Notebookを起動する前に、必ず `jwst_workshop` 環境を有効化してください。

```bash
conda activate jwst_workshop
jupyter notebook
```

---

## 3. Workshop Materials / 講習会資料

### 3.1. Basic JWST pipeline processing example / JWST Pipelineを用いた基本的なデータ処理例
- English Version
  - [NIRCam Imaging Pipeline Example_EN](./NIRCam_Imaging_pipeline_example_EN.ipynb)
  - [MIRI Imaging Pipeline Example_EN](./MIRI_Imaging_pipeline_example_EN.ipynb)
- 日本語版
  - [NIRCam Imaging Pipeline_Example_JP](./NIRCam_Imaging_pipeline_example_JP.ipynb)
  - [MIRI Imaging Pipeline_Example_JP](./MIRI_Imaging_pipeline_example_JP.ipynb)
  
### 3.2. CRDS Reference Files (Aperture correction, AB-Vega offset) Inspection

- [CRDS_Reference_File_Inspection_Example](./JWST_CRDS_Reference_File_Inspection_example.ipynb)

### 3.3. Source Detection, Photometry and Cross-match
- Source Detection and Photometry
  - [NIRCam_MIRI_Photometry_SimpleExample](./JWST_NIRCam_MIRI_Photometry_SimpleExample.ipynb)
- Cross-match and make a Color-Magnitude and/or Color-Color diagram
  - [Catalog_Crossmatching_Example](./JWST_catalog_crossmatching_example.ipynb)

### 3.4. Sample Data

- Sample stage 3 data
  - [Sample FITS Data (ZIP, ~2 GB)](https://drive.google.com/file/d/1-h1fRuTFKjCxsZjahsetgn-wzU2ZOIhR/view?usp=sharing)
  - [Sample FITS Data for CARTA (ZIP, ~2 GB)](https://drive.google.com/file/d/1KyF1GqU9p29fboEUAIjark_A7AXN2oIB/view?usp=sharing)

> [!NOTE]
> The sample fits data are hosted on Google Drive due to their large file size.
> Please download and extract the data before the workshop.
> Make sure that you have sufficient free disk space.
>
> Google Drive may display a warning that the file is too large to scan for viruses.
>
> サンプルFitsデータはファイルサイズが大きいため、Google Driveにて配布しています。
> 講習会開始前にデータのダウンロードおよび解凍を済ませておいてください。
> また、十分なディスク空き容量を確保してください。
>
> Google Driveでは、ファイルサイズが大きいためウイルススキャンを実行できない旨の警告が表示される場合があります。

- Sample raw (uncal) data
  - [NIRCam_F115W_F277W(ZIP)](https://drive.google.com/file/d/1QSvwxj96pVbtDxS6dmzWzHnDVNYQu8FX/view?usp=sharing)
  - [NIRCam_F187N_F333M(ZIP)](https://drive.google.com/file/d/1u8Pw2iJMuhQ6P9sWBhdT_ke9oRP7b5fV/view?usp=sharing)
  - [NIRCam_F200W_F400W(ZIP)](https://drive.google.com/file/d/16NxYr8WWnp_QVjSJCvHezWR7EpfvD6Zu/view?usp=sharing)
  - [MIRI_F770W(ZIP)](https://drive.google.com/file/d/1pNeq8kMo4-fO6tIHoSryxknzURewpy64/view?usp=sharing)
  - [MIRI_F1000W(ZIP)](https://drive.google.com/file/d/1mhuYHFi8MR8Ct57Gbcdgw7rcmYOmOJ6t/view?usp=sharing)
  - [MIRI_F1130W(ZIP)](https://drive.google.com/file/d/1zwR5Ym5CgfKnSJlkSxLKOBRn7-Kmj7kx/view?usp=sharing)
  - [MIRI_F1500W(ZIP)](https://drive.google.com/file/d/14CI_epa3SIMxJWMSZMbeif-GWjAGhzWn/view?usp=sharing)
  - [MIRI_F2100W(ZIP)](https://drive.google.com/file/d/19RMHJV3v-GaC_UpsAkWnTpqaPmzwOHtU/view?usp=sharing)

> [!NOTE]
> The sample raw  data are also hosted on Google Drive due to their large file size.
> To reduce the data volume and processing time for the hands-on sessions, only a subset of the original observational data is provided in this repository.
> - **MIRI Imaging:** Data from four mosaic pointings.
> - **NIRCam Imaging:** Data from a single mosaic pointing, using Module A only. The original observations also include Module B data, which are not included in the sample dataset.
> 
> Please note that the sample data do not cover the entire region of the original observations.
>
> サンプルの生データもファイルサイズが大きいため、Google Driveにて配布しています。
> ハンズオン実習で使用するデータ容量および処理時間を削減するため、本リポジトリでは元の観測データの一部のみを提供しています。
> 
> - **MIRI Imaging：** 4つのモザイクポインティングのデータ
> - **NIRCam Imaging：** 1つのモザイクポインティングのModule Aのデータのみ（実際の観測にはModule Bのデータも含まれていますが、今回のサンプルデータには含めていません。）
> 
> 今回配布するサンプルデータは、元の観測領域全体をカバーしていないことにご注意ください。
> 
>
>The sample pipeline scripts are designed to process data from multiple filters in a single run. However, processing all filters may take a considerable amount of time.
>If you simply wish to test the pipeline or familiarize yourself with the processing procedures, we recommend starting with a single filter.
>For NIRCam, since observations in the short-wavelength (SW) and long-wavelength (LW) channels are obtained simultaneously, we recommend processing a single SW/LW filter pair for the initial test.
>
>今回用意したパイプライン処理用のサンプルスクリプトでは、複数のフィルターのデータを一度に処理できるようになっています。ただし、すべてのフィルターのデータを処理するには、かなりの時間を要する場合があります。
>パイプラインの動作確認や処理手順の理解を目的とする場合は、まず1つのフィルターのデータのみを用いて実行することを推奨します。
>ただし、NIRCamでは短波長（SW）チャンネルと長波長（LW）チャンネルの観測が同時に行われるため、最初の動作確認では、SWとLWのフィルター1組（計2フィルター）のデータを処理することを推奨します。

- CRDS Reference Files (Aperture correction, AB-Vega offset)
  - [Reference file](./CRDS_file.zip)

> [!NOTE]
> The reference files provided here are intended for visualization and inspection purposes.
>
> When running the JWST Pipeline, the required reference files are automatically downloaded by CRDS and stored in the local CRDS cache (e.g., `crds/references/jwst/nircam/` or `crds/references/jwst/miri/`).
> Therefore, there is no need to download these files separately from this repository.
>
> ここに掲載しているReference Fileは、可視化および内容確認用のサンプルです。
>
> JWST Pipelineを実行すると、処理に必要なReference FileはCRDSによって自動的にダウンロードされ、ローカルのCRDSキャッシュ（例：`crds/references/jwst/nircam/` または `crds/references/jwst/miri/`）に保存されます。
> そのため、本リポジトリから別途ダウンロードする必要はありません。
> 

## 4. Useful Links / 参考リンク

- JWST pipeline notebooks:\
https://github.com/spacetelescope/jwst-pipeline-notebooks

- JWST MAST Search:\
https://mast.stsci.edu/search/ui/#/jwst

- JWST Calibration Reference Data System (CRDS):\
https://jwst-crds.stsci.edu/

- JWST DQ flag information:\
https://jwst-pipeline.readthedocs.io/en/latest/jwst/references_general/references_general.html#data-quality-flags

- NGC634 JWST Imaging paper:\
https://iopscience.iop.org/article/10.3847/1538-4357/ad5343/pdf

---

## 5. Disclaimer / 注意事項・免責事項

The materials, information, and sample scripts provided in this repository have been independently prepared for educational purposes, specifically for the JWST Data Analysis Workshop. They are not official JWST documentation or officially endorsed data analysis procedures.

While reasonable efforts have been made to ensure the accuracy of the materials, no guarantee is provided regarding their accuracy, completeness, reliability, or suitability for scientific research.

When using these materials or sample scripts for actual scientific research, users are responsible for thoroughly understanding the underlying methods, assumptions, and data processing procedures, and for independently verifying the validity of their results. Users are strongly encouraged to consult the [official JWST documentation](https://jwst-docs.stsci.edu/) and the [JWST Pipeline documentation](https://jwst-pipeline.readthedocs.io/).

All materials are provided as is and are to be used at the user's own risk. Neither the author nor the workshop organizers assume responsibility for any errors, issues, damages, or scientific results arising from the use of these materials.

**Limited availability:** This repository is intended primarily for the workshop and will remain publicly available only until December 31, 2026.

本リポジトリに掲載されている資料、情報、およびサンプルスクリプトは、JWSTデータ解析講習会での教育目的のために独自に作成・整理したものであり、JWSTの公式資料や公式に推奨されたデータ解析手順ではありません。

掲載内容の正確性には十分配慮しておりますが、その正確性、完全性、信頼性、および科学研究への適用可能性を保証するものではありません。

これらの資料やサンプルスクリプトを実際の科学研究に使用する場合は、利用者自身が解析手法、その前提条件、および各データ処理の内容を十分に理解した上で、得られた結果の妥当性を自ら検証してください。また、[JWSTの公式ドキュメント](https://jwst-docs.stsci.edu/) および [JWST Pipelineの公式ドキュメント](https://jwst-pipeline.readthedocs.io/) も併せて参照することを強く推奨します。

本リポジトリの資料は現状のまま提供されるものであり、ご自身の責任においてご利用ください。本資料の利用に起因する誤り、トラブル、損害、および得られた研究結果等について、資料作成者および講習会主催者は一切の責任を負いかねます。

**公開期間について：** 本リポジトリは主に講習会での利用を目的としたものであり、公開期間は2026年12月31日までとします。

---

