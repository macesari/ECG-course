# ECG Course – Binder-ready notebooks

This repository contains two interactive ECG practicals designed to run in Binder.

## Launch the course

After uploading this repository to a **public GitHub repository**, replace `YOUR_USERNAME` below with your GitHub username.

- [Launch Practical 1 – ECG analysis](https://mybinder.org/v2/gh/YOUR_USERNAME/ECG-course/HEAD?urlpath=lab/tree/notebooks/01_ECG_analysis.ipynb)
- [Launch Practical 2 – RMSSD, age and sex](https://mybinder.org/v2/gh/YOUR_USERNAME/ECG-course/HEAD?urlpath=lab/tree/notebooks/02_RMSSD_age_sex.ipynb)

Binder builds the Python environment from `environment.yml`. The first launch can take several minutes.

## Repository contents

```text
ECG-course/
├── environment.yml
├── README.md
└── notebooks/
    ├── 01_ECG_analysis.ipynb
    └── 02_RMSSD_age_sex.ipynb
```

## Dataset

Both notebooks use the open-access PhysioNet dataset:

Schumann, A., & Bär, K. (2021). *Autonomic Aging: A dataset to quantify changes of cardiovascular autonomic function during healthy aging* (version 1.0.0). https://doi.org/10.13026/2hsy-t491

The dataset is accessed directly from PhysioNet using WFDB. The full dataset is not included in this repository.

## Important notes for students

- No local Python installation is needed.
- Internet access is required to start Binder and retrieve the PhysioNet recordings.
- Binder sessions are temporary. Download your modified notebook (`.ipynb`) before closing the session.
- Do not upload personal, identifiable or otherwise sensitive ECG recordings to this public repository.
- These practicals are educational exercises, not clinical diagnostic tools.

## Instructor notes

- The notebooks use the 50 Hz powerline setting, appropriate for the European teaching context. Change this to 60 Hz where appropriate.
- The 0.5 Hz high-pass filter is included to demonstrate baseline-wander attenuation. It can affect ST-segment morphology and should not be treated as a universal clinical ECG filter.
- Practical 2 uses the first five minutes of each selected record to limit download and processing time.
- The RMSSD comparison uses simple RR thresholding for teaching. It is not a substitute for a validated ectopic-beat correction and NN-interval quality-control pipeline.
