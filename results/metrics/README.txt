Experiment 1 — MCDnCNN MRI Denoising Results
================================================

This folder contains five CSV files extracted from the saved outputs of:
- EXP__1.ipynb (Kaggle resumed-training and final evaluation notebook)
- EXP_1.ipynb (initial experiment/training notebook, used for context and
  cross-checking the original experiment setup)

SOURCE AND TRACEABILITY
-----------------------
The all-noise-level summary and all-noise-level subject PSNR records were
read from the printed output of cell 20 in EXP__1.ipynb.
The separate 5%-noise subject-wise PSNR records were read from cell 19 in
EXP__1.ipynb.
The training records for epochs 42–50 were read from cell 15 in
EXP__1.ipynb.

No metric values were calculated, estimated, interpolated, or fabricated.
CSV fields are stored as text-compatible decimal strings so that the
precision displayed in the notebook output is retained.

FILES
-----

1. Experiment1_All_Noise_Levels_Summary.csv
   24 records: dataset-level summary for BrainWeb, IXI_Guys, and
   IXI_HH_Internal at noise levels 1%, 3%, 5%, 7%, 9%, 11%, 13%, and 15%.
   Includes Noisy/Restored PSNR, SSIM, RMSE, CC, and UQI.

2. Experiment1_All_Noise_Levels_Subject_PSNR.csv
   168 records: subject-wise Noisy and Restored PSNR for 21 scans
   (10 IXI_HH_Internal, 10 IXI_Guys, and 1 BrainWeb), at all eight
   noise levels. PSNR values retain the two decimal places printed in
   the all-noise-level evaluation output.

3. Experiment1_5Percent_Dataset_Summary.csv
   3 records: the 5% rows selected directly from
   Experiment1_All_Noise_Levels_Summary.csv. This intentionally uses
   the all-noise-level run, not the separate 5%-only evaluation.

4. Experiment1_5Percent_Subject_PSNR.csv
   21 records: subject-wise Noisy and Restored PSNR from the separate
   5%-noise evaluation output (cell 19). The decimal precision varies
   exactly as printed in that output.

5. Training_History_Epochs_42_to_50.csv
   9 records: Training_Loss, Best_Loss, and Learning_Rate printed for
   epochs 42 through 50. Individual epoch values for epochs 1–41 are
   not included because they are not printed in the resumed-training
   output. The final best loss is also printed separately at higher
   precision in the notebook, but this CSV preserves the per-epoch
   values exactly as displayed in the epoch log.

METRIC AVAILABILITY
-------------------
Subject-wise metrics in the printed per-scan evaluation outputs are
PSNR only. Subject-level SSIM, RMSE, CC, and UQI are not available in
those printed records and have not been added. The five other metrics
are available only in the dataset-level summary table.

VALIDATION
----------
All five CSVs were checked after writing:
- File 1: 24 data rows, 12 columns.
- File 2: 168 data rows, 5 columns.
- File 3: 3 data rows, 12 columns.
- File 4: 21 data rows, 5 columns.
- File 5: 9 data rows, 4 columns.
- No duplicate (Dataset, Subject, Noise_Percent) combinations in
  subject-wise files.
- Every subject in the all-noise-level file has exactly one record at
  each of the eight expected noise levels.
- Dataset names are consistent: BrainWeb, IXI_Guys, IXI_HH_Internal.
- File 3 is an exact 5% subset of File 1.
