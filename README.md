# ICOPL: Image-Class-Guided Offline Pseudo-Labeling

Project information and code access for our study of pseudo-label class sources in long-tailed insect pest detection.

[中文说明](README_zh.md)

## Overview

ICOPL uses a frozen teacher detector to propose object locations and combines selected locations with existing image-level species labels to construct offline detection annotations. The generated labels are fixed before student training.

On IP102, the main pipeline retains the highest-confidence valid proposal in an admitted photograph and assigns its image class to the selected box. A teacher-category comparator uses exactly the same photographs and box coordinates, changing only the class source. Pest24 provides a complementary simulated missing-annotation setting: the known image-level class set filters proposals while their predicted classes and coordinates are retained.

```text
GT-labelled images → train and freeze teacher detector
Classification photographs → teacher proposals → admission and box selection
Selected box coordinates + existing image class → fixed pseudo-labels
GT labels + fixed pseudo-labels → train student detector
```

## Download ICOPL v1.2.1

[Download the encrypted 7z archive](https://github.com/xxs1231/ICOPL-info/raw/refs/heads/main/downloads/v1.2.1/ICOPL-v1.2.1.7z) · [SHA-256](downloads/v1.2.1/SHA256.txt) · [中文说明](README_zh.md)

The archive is publicly downloadable. To request the extraction password, email [17628669796@163.com](mailto:17628669796@163.com?subject=ICOPL%20v1.2.1%20access) with the subject **ICOPL v1.2.1 access** and a short description of your research use. Please keep the password out of public issues.

1. Download both files into the same directory. Verify the checksum with `sha256sum -c SHA256.txt` on Linux or compare `Get-FileHash .\ICOPL-v1.2.1.7z -Algorithm SHA256` with SHA256.txt on Windows.
2. Extract the archive using a 7z-compatible tool. Open **START.md** inside **ICOPL-v1.2.1**.
3. Run `python -B icopl.py verify` with Python 3.10 or later. The offline check needs no GPU, images or model weights.

## Contents and verification

The package contains training and inference code, configurations, frozen image identifiers, derived labels, analysis scripts, saved results and bilingual instructions. Obtain the original images, model weights and external dependencies separately under the providers' terms. Access is controlled. See NOTICE.md inside the archive for use and redistribution conditions.

The validation records cover 33 short GPU checks with four successful parameter updates each, 64 images processed by trained teachers on GPU, and an independent CPU comparison on 1,129 Pest24 images. These checks do not establish a complete rerun of the study. The archive documents the observed differences and comparison tolerances.

## Publication

The manuscript is being prepared. Publication details and a citation will be added when available.
