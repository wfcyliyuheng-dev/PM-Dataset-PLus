# PM-Dataset-Plus: Rubber Tree Powdery Mildew Detection Dataset

A large-scale, high-quality image dataset for detecting powdery mildew on rubber tree leaves.

## Overview

PM-Dataset-Plus is an enhanced dataset designed for automated detection of rubber tree powdery mildew. This dataset expands the original PM-Dataset from 6,200 images to **9,765 carefully curated high-resolution images**, capturing a wider range of lesion appearances across different lighting conditions, backgrounds, and scale variations.

## Dataset Features

- **Total Images**: 9,765 high-resolution images
- **Disease Severity Levels**: 6 levels (0, 1, 3, 5, 7, 9)
- **Image Resolutions**: 4640×6960, 6240×4160, 3120×3120
- **Annotation Format**: YOLO format (LabelImg)

## Data Collection

Images were acquired from two distinct settings:

1. **Natural Field Conditions**: Three major rubber-producing regions in Hainan Province, China
   - Baoting
   - Qiongzhong
   - Danzhou

2. **Controlled Laboratory Environment**: Sanya Research Institute of Southern Propagation (SRI), Hainan University

### Acquisition Devices
- High-resolution DSLR cameras (Canon 6D Mark II, Nikon D90)
- Mobile devices (iPhone 13)
- 4G-enabled remote monitoring cameras

## Download

**Baidu Netdisk**:
- Link: [https://pan.baidu.com/s/17HrLp9_QzVaTo3GIYVeweQ?pwd=jtk3](https://pan.baidu.com/s/17HrLp9_QzVaTo3GIYVeweQ?pwd=jtk3)
- Password: `jtk3`

## Dataset Structure

```
PM_Dataset_Plus/
├── images/
│   ├── train/
│   ├── val/
│   └── test/
└── labels/
    ├── train/
    ├── val/
    └── test/
```


## License

This dataset is released for academic research purposes only. For commercial use, please contact the authors.


This work was supported by:
- National Key R&D Program of China (2024YFD1400600)
- National Natural Science Foundation of China (32460644)
- Hainan Provincial Science and Technology Talent Innovation Project (KJRC2023C43)
