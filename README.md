# Hybrid-Resolution 3D Radio Map Dataset&#x20;

A hybrid-resolution dataset for deep learning-based high-resolution 3D radio map construction from building layouts.

## Overview

This dataset supports research on **high-resolution 3D radio map construction** using deep learning. The key innovation is a **hybrid-resolution** approach that addresses the challenge of obtaining sufficient training data at high spatial resolutions.

### Structure of Dataset

The **hybrid-resolution dataset** contains two components:

| Component               | Grid Size    | Sample Count          | Purpose                          |
|-------------------------| ------------ |-----------------------| -------------------------------- |
| Low-Resolution Dataset  | 4m × 4m × 4m | Large (N=517 samples) | Train coarse radio map predictor |
| High-Resolution Dataset | 1m × 1m × 1m | Small (M<<N samples)  | Train super-resolution network   |

## Data Format Specification

### Building Layout

3D voxel representation of building geometry.

| Attribute | Description                                    |
|-----------|------------------------------------------------|
| Format    | NumPy `.npy` file                              |
| Data type | `float32`                                      |
| Shape     | `(128, 128, 128)`                              |
| Values    | `0.0` = free space, `1.0` = building/obstacle  |

### Radio Map

3D spatial distribution of received signal strength.

| Attribute  | Description            |
| ---------- |------------------------|
| Format     | NumPy `.npy` file      |
| Data type  | `float32`              |
| Shape (LR) | `(32, 32, 32)`         |
| Shape (HR) | `(128, 128, 128)`      |
| Values     | Signal strength in dBm |

### Transmitter Position

| Attribute | Description                             |
|-----------|-----------------------------------------|
| Format    | NumPy `.npy` file                       |
| Data type | `float32`                               |
| Shape     | `(128, 128, 128)`                       |
| Values    | `0.0` = free space, `1.0` = Tx location |

## Download

### Full Dataset

The download link will be released once the paper is accepted.

## Contact

For questions or issues regarding this dataset, please:

* Open an issue on this GitHub repository

* Contact: [lin-eee.zhu@connect.polyu.hk](mailto:lin-eee.zhu@connect.polyu.hk)



