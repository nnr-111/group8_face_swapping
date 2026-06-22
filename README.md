# Group 8 Face Swapping - Image Manipulation

This repository contains the implementation for the Image Manipulation final project.

The project improves image-based face swapping using a SimSwap-based refinement pipeline. Instead of building a new face-swapping model from scratch, the system uses the pretrained SimSwap output and applies controlled refinement stages to improve identity preservation, local facial detail, face-region consistency, and traceability.

## Pipeline

The implemented pipeline consists of four main stages:

1. **Partial Fine-Tuning**  
   Uses the pretrained fine-tuned SimSwap branch from the previous experiment. Training is not required when running the final inference pipeline.

2. **High-Frequency Residual Enhancement**  
   Uses Real-ESRGAN as a detail reference, computes high-frequency residuals, and adds controlled facial details while limiting visual drift.

3. **Face-Region Harmonization**  
   Applies face-region masking, color matching, lighting adjustment, and boundary blending to make the swapped face more consistent with the target image.

4. **Watermarking**  
   Adds visible and/or invisible watermarking after the final visual result is selected.

## Repository Structure

```text
group8_face_swapping/
├── common/
├── partial_finetuning/
├── high_frequency_residual_enhancement/
├── face_region_harmonization/
├── watermarking/
├── demo/
├── configs/
├── assets/
├── report/
├── requirements.txt
└── README.md
```

## External Files

Large files are not included in this GitHub repository.

The pretrained models, datasets, and generated outputs should be downloaded or copied separately.

Expected local structure:

```text
external/
├── SimSwap/
│   ├── arcface_model/
│   ├── checkpoints/
│   │   └── people_ft3/
│   ├── insightface_func/
│   │   └── models/
│   ├── eval_celeba_original/
│   │   └── pairs.csv
│   └── eval_celeba_original_ft3/
│       └── generated/
└── Real-ESRGAN/
    └── weights/
```

Important folder names should follow the previous experiment:

```text
people_ft3
eval_celeba_original
eval_celeba_original_ft3
```

The pretrained files and dataset can be stored separately, for example in Google Drive. They should not be committed directly to GitHub.

## Setup

```bash
conda create -n image-manip python=3.10 -y
conda activate image-manip

pip install -r requirements.txt
```

If Real-ESRGAN is used from source:

```bash
cd external/Real-ESRGAN
pip install -r requirements.txt
python setup.py develop
cd ../..
```

## Copy Local Files on the Server

Example server setup:

```bash
cd /home/lab716a/NNR/group8_face_swapping

mkdir -p external
rsync -a /home/lab716a/NNR/SimSwap/ external/SimSwap/
rsync -a /home/lab716a/NNR/Real-ESRGAN/ external/Real-ESRGAN/
```

The `external/` folder is ignored by Git, so these files will not be uploaded.

## Run High-Frequency Residual Enhancement

```bash
python high_frequency_residual_enhancement/run_hf_residual_enhancement.py \
  --source data/source.jpg \
  --input outputs/simswap/result.jpg \
  --output outputs/high_frequency/enhanced.jpg \
  --realesrgan_root external/Real-ESRGAN
```

## Run Face-Region Harmonization

```bash
python face_region_harmonization/run_face_region_harmonization.py \
  --input outputs/high_frequency/enhanced.jpg \
  --target data/target.jpg \
  --output outputs/harmonization/final.jpg
```

## Run Demo

```bash
python demo/gradio_demo.py \
  --pairs_csv external/SimSwap/eval_celeba_original/pairs.csv \
  --simswap_root external/SimSwap \
  --realesrgan_root external/Real-ESRGAN
```

## Notes

Training is not required for the final inference pipeline.

The partial fine-tuning checkpoint, dataset, SimSwap files, ArcFace checkpoint, InsightFace models, and Real-ESRGAN weights should be prepared locally or downloaded separately.

GitHub only stores the project code, configuration files, report references, and lightweight assets.
