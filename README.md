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

## Request code and materials

**Contact: [17628669796@163.com](mailto:17628669796@163.com?subject=ICOPL%20code%20request)**

Please use the subject **ICOPL code request** and briefly describe your intended use and the materials you need, such as implementation code, configurations or saved experimental results. The author handles requests by email and provides the applicable versioned package and access terms.

This public repository contains project information only. The implementation is maintained separately in a private repository; there is no public code download on this page.

## Reproduction materials

The prepared package contains pipeline code, pinned environment information, configurations, frozen-input metadata and labels, analysis scripts, saved results and verification records. Original dataset photographs and model checkpoint files are not bundled; users must obtain the required external assets under their providers' terms. Third-party materials retain their applicable terms.

The implementation has passed bounded real-data GPU checks, including teacher inference, paired pseudo-label generation and student updates consuming the generated labels. These checks are distinct from rerunning the full-length manuscript experiments through the portable package.

## Publication

The manuscript is being prepared. Publication details and a citation will be added when available.
