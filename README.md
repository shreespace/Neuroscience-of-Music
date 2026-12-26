# Neuroscience of Music

### Characterization of Alpha-Band EEG Activity During Music Listening

A computational neuroscience project exploring brain electrical activity during music listening using EEG signal processing, spectral analysis and MNE-Python.

## Objective

To characterize alpha-band (8–13 Hz) brain activity during music listening and visualize its spatial distribution across EEG electrodes using Power Spectral Density (PSD) analysis.

## Project Resources

| Resource | Link |
|---|---|
| Python Implementation | [Jupyter Notebook](./EEG_Alpha_Band_Analysis.ipynb) |
| Project Report | [Read Report](./Report.pdf) |
| Presentation | [View Presentation PDF](./Presentation.pdf) |
| Canva Presentation | [View on Canva](https://canva.link/3nqdeudoura2be1) |
| Original Dataset | [MUSIN-G Dataset](https://nemar.org/dataset/on003774) |

## Dataset

The project utilizes the publicly available MUSIN-G dataset, containing EEG recordings of participants listening to music across different genres.

- Participants in dataset: 20
- Selected participant: sub-001
- EEG channels: 129
- Sampling frequency: 250 Hz
- Recording duration: Approximately 136 seconds

## Methodology

1. EEG data acquisition and loading
2. Raw EEG signal visualization
3. Power Spectral Density estimation using Welch's method
4. Alpha-band frequency extraction (8–13 Hz)
5. Mean alpha-band power calculation
6. Scalp topography visualization

## Results

The analysis yielded a mean alpha-band spectral density of 3.3259 × 10⁻¹² and visualized the spatial distribution of alpha activity across EEG electrodes.

The findings are descriptive and based on a single recording rather than establishing a causal relationship between music and brain activity.

## Tools & Technologies

- Python
- MNE-Python
- Jupyter Notebook
- Scientific Computing
- EEG Signal Processing
- Spectral Analysis
- Data Visualization

## Reference

[Miyapuram et al. (2022) — EEG Dataset During Naturalistic Music Listening](https://doi.org/10.1016/j.dib.2022.108663)

## Author

**Kritika Shree**  
Indian Institute of Technology Guwahati
