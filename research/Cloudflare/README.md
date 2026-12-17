# Data Parallax — Cloudflare

Public research edition.

## Environment

Python version used in the reference environment:
3.13.11

Direct dependencies:

    python -m pip install -r requirements.txt

A Jupyter-compatible interface is required.

## Configuration

Configure your own Cloudflare Radar API token.

Linux / macOS:

    export CLOUDFLARE_API_TOKEN="YOUR_TOKEN"

Windows PowerShell:

    $env:CLOUDFLARE_API_TOKEN="YOUR_TOKEN"

Optional output directory:

    CLOUDFLARE_OUTPUT_DIR

Default: ./data/Cloudflare_Data


## Execution

Open Cloudflare_Radar.ipynb and execute the cells in order.

Statistical parameters are retained from the operational
research notebook.

Telegram notifications are disabled.

The listed package versions are a snapshot of the
reference environment, not a complete dependency lockfile.

Original datasets and private credentials are not included.

Respect source-specific API usage and licensing conditions.

## Data attribution and licensing

Cloudflare Radar API data: CC BY-NC 4.0.
https://radar.cloudflare.com/about

Map data: Natural Earth (public domain).
https://www.naturalearthdata.com/about/terms-of-use/

Derived analyses and visualizations are produced
by Data Parallax for non-commercial research.

## Software license

The original Data Parallax research code is licensed
under the MIT License.

Copyright (c) 2026 Andrea Russo.

Third-party data and materials retain their own licenses.
