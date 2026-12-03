
### Supported Operating Systems / 対応OS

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
> Windowsをご利用の方は、[Windows Subsystem for Linux (WSL)](https://learn.microsoft.com/ja-jp/windows/wsl/install) を利用することで、Windows上にLinux環境を構築することも可能です。
>
> 本講習会では、WSL環境に関する限定的な技術サポートを行う予定ですが、すべてのソフトウェアおよびサンプルスクリプトの正常な動作を保証するものではありません。
>
> また、WSLの導入には、PCのシステム設定の変更が必要となる場合があります。WSLの導入および利用を希望される方は、ご自身の責任においてインストールや環境構築を行ってください。WSLのインストール、設定および利用に伴って生じたトラブル等について、講習会主催者は責任を負いかねますので、あらかじめご了承ください。

>If you are using a computer managed by your university or institution, please consult your system administrator before installing WSL.

>所属大学・研究機関等が管理するPCをご利用の場合は、WSLをインストールする前に、所属機関のシステム管理者にご確認ください。

### Python Environment / Python実行環境

**Python version: 3.12 or later (Python >= 3.12)**

The following Python packages are required for the hands-on sessions.

ハンズオン実習には、以下のPythonパッケージが必要です。

| Package | Version | Purpose / 用途 |
| --- | --- | --- |
| `jwst` | == 3.0.0 | JWST pipeline processing / パイプライン処理 |
| `jupyter` | — | Running Jupyter notebooks / Notebookの実行 |
| `photutils` | >= 3.0.0 | Photometry / 測光 |
| `pandas` | — | Tabular data handling / 表形式データの処理 |

### Recommended Applications / 推奨アプリケーション

We also recommend installing the following applications for data visualization and inspection.

また、データの可視化および確認のため、以下のアプリケーションのインストールを推奨します。

| Application | Purpose / 用途 |
| --- | --- |
| [SAOImage DS9](https://sites.google.com/cfa.harvard.edu/saoimageds9) | FITS image visualization / FITS画像の表示 |
| [CARTA](https://cartavis.org/) | Image and data cube visualization / 画像・データキューブの表示 |
| [QFitsView](https://www.mpe.mpg.de/~ott/QFitsView/) | FITS image and spectral data visualization / FITS画像・スペクトルデータの表示 |
| [TOPCAT](https://www.star.bris.ac.uk/~mbt/topcat/) | Catalog visualization and analysis / カタログの表示・解析 |
