# Segmentor

A PyQt5 desktop application for thresholding and unsupervised segmentation of grayscale and color images.

## Overview

Segmentor lets a user load an image and apply classical segmentation methods from a single interface, then compare the result with the input side by side. Every algorithm is implemented in the `classes/` package (using NumPy and OpenCV for image handling), and the GUI in `index.py` is built from the Qt Designer file `mainwindow.ui`. Long-running methods (mean shift and region growing) run in worker threads so the interface stays responsive.

## Key features

### Thresholding (grayscale images)
- Optimal thresholding
- Otsu's method
- Multilevel (spectral) Otsu thresholding with a configurable number of classes
- Each method can be applied globally or locally (block/patch based)

### Unsupervised segmentation (grayscale and color images)
- K-means clustering
  ![K-means](assets/km.png)
- Region growing, with seed points picked by clicking on the input image
  ![RG](assets/rg1.png)
- Agglomerative clustering
  ![AC](assets/agl.png)
- Mean shift
  ![MS](assets/ms.png)
- RGB to LUV color-space mapping (`classes/LUV.py`)

## Tech stack

- Python 3.10 or newer (the code uses `match` statements)
- PyQt5 and pyqtgraph for the interface
- OpenCV, NumPy and SciPy for image processing and numerics

## Repository structure

```
Segmentor/
|-- index.py            # Application entry point and GUI logic
|-- mainwindow.ui       # Qt Designer layout loaded at runtime
|-- classes/
|   |-- Thresholding.py     # Global/local optimal, Otsu and multilevel Otsu thresholding
|   |-- KMeans.py           # K-means clustering
|   |-- RegionGrowing.py    # Region growing from seed points
|   |-- Agglomerative.py    # Agglomerative clustering
|   |-- MeanShift.py        # Mean shift segmentation
|   |-- LUV.py              # RGB to LUV conversion
|   `-- Threads.py          # QThread workers for mean shift and region growing
|-- assets/             # Sample images and result screenshots
`-- requirements.txt
```

## Installation

```bash
git clone https://github.com/Ziyad-HF/Segmentor.git
cd Segmentor
pip install -r requirements.txt
```

## Usage

```bash
python index.py
```

In the application, open an image, choose the **Segmentation** or **Thresholding** tab, pick a method from the drop-down list, adjust its parameters and press the apply button. For region growing, click on the input image to add seed points before applying.

## Data

The repository does not include a dataset. The `assets/` folder holds sample images used for demonstration; any image readable by OpenCV can be loaded through the file dialog.

## Contributors <a name = "contributors"></a>
<table>
  <tr>
    <td align="center">
    <a href="https://github.com/AbdulrahmanGhitani" target="_black">
    <img src="https://avatars.githubusercontent.com/u/114954706?v=4" width="150px;" alt="Abdulrahman Shawky"/>
    <br />
    <sub><b>Abdulrahman Shawky</b></sub></a>
    </td>
  <td align="center">
    <a href="https://github.com/Ziyad-HF" target="_black">
    <img src="https://avatars.githubusercontent.com/u/99608059?v=4" width="150px;" alt="Ziyad El Fayoumy"/>
    <br />
    <sub><b>Ziyad El Fayoumy</b></sub></a>
    </td>
<td align="center">
    <a href="https://github.com/omarnasser0" target="_black">
    <img src="https://avatars.githubusercontent.com/u/100535160?v=4" width="150px;" alt="omarnasser0"/>
    <br />
    <sub><b>Omar Abdulnasser</b></sub></a>
    </td>
    <td align="center">
    <a href="https://github.com/MohamedSayedDiab" target="_black">
    <img src="https://avatars.githubusercontent.com/u/90231744?v=4" width="150px;" alt="Mohammed Sayed Diab"/>
    <br />
    <sub><b>Mohammed Sayed Diab</b></sub></a>
    </td>
     <td align="center">
    <a href="https://github.com/RushingBlast" target="_black">
    <img src="https://avatars.githubusercontent.com/u/96780345?v=4" width="150px;" alt="Assem Hussein"/>
    <br />
    <sub><b>Assem Hussein</b></sub></a>
    </td>
      </tr>
 </table>

## License

No license file is included in this repository.

## Contact

Ziyad El Fayoumy: [LinkedIn](https://www.linkedin.com/in/ziyad-el-fayoumy)
