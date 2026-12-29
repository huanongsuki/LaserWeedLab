# LaserWeedLab

## Demonstration videos and results

The three videos show simulated field runs at a ridge height of 0.15 m. Each MP4 plays at 20× speed. The ZIP file in the same row contains the results for that recording.

| Recorded run | Video | Results |
| --- | --- | --- |
| Navigation on intact ridges | [MP4](Videos/01_Intact_navigation_20x.mp4) · [Backup download](https://github.com/huanongsuki/LaserWeedLab/releases/latest/download/01_Intact_navigation_20x.mp4) | [ZIP](Demonstration_results/01_Intact_navigation_results.zip) · [Backup download](https://github.com/huanongsuki/LaserWeedLab/releases/latest/download/01_Intact_navigation_results.zip) |
| Navigation on partially missing ridges | [MP4](Videos/02_Broken_navigation_20x.mp4) · [Backup download](https://github.com/huanongsuki/LaserWeedLab/releases/latest/download/02_Broken_navigation_20x.mp4) | [ZIP](Demonstration_results/02_Broken_navigation_results.zip) · [Backup download](https://github.com/huanongsuki/LaserWeedLab/releases/latest/download/02_Broken_navigation_results.zip) |
| Navigation and laser weeding on intact ridges | [MP4](Videos/03_Intact_weeding_20x.mp4) · [Backup download](https://github.com/huanongsuki/LaserWeedLab/releases/latest/download/03_Intact_weeding_20x.mp4) | [ZIP](Demonstration_results/03_Intact_weeding_results.zip) · [Backup download](https://github.com/huanongsuki/LaserWeedLab/releases/latest/download/03_Intact_weeding_results.zip) |

Each archive contains a navigation log (`navigation.csv`), a run summary (`result.json`), and the final video frame. The two navigation archives include a plot of the run. The weeding archive also contains initial weed positions, target coordinates, laser events, and weed removal statistics.

## Results from 48 experimental trials

Each ZIP file contains four trials for one experiment and ridge height.

| Ridge height | Navigation on intact ridges | Navigation on partially missing ridges | Navigation and laser weeding on intact ridges |
| --- | --- | --- | --- |
| 0.05 m | [4 trials (ZIP)](Trial_results/04_intact_ridge_navigation_height_005_4_trials.zip) · [Backup download](https://github.com/huanongsuki/LaserWeedLab/releases/latest/download/04_intact_ridge_navigation_height_005_4_trials.zip) | [4 trials (ZIP)](Trial_results/05_broken_ridge_navigation_height_005_4_trials.zip) · [Backup download](https://github.com/huanongsuki/LaserWeedLab/releases/latest/download/05_broken_ridge_navigation_height_005_4_trials.zip) | [4 trials (ZIP)](Trial_results/06_intact_ridge_weeding_height_005_4_trials.zip) · [Backup download](https://github.com/huanongsuki/LaserWeedLab/releases/latest/download/06_intact_ridge_weeding_height_005_4_trials.zip) |
| 0.10 m | [4 trials (ZIP)](Trial_results/04_intact_ridge_navigation_height_010_4_trials.zip) · [Backup download](https://github.com/huanongsuki/LaserWeedLab/releases/latest/download/04_intact_ridge_navigation_height_010_4_trials.zip) | [4 trials (ZIP)](Trial_results/05_broken_ridge_navigation_height_010_4_trials.zip) · [Backup download](https://github.com/huanongsuki/LaserWeedLab/releases/latest/download/05_broken_ridge_navigation_height_010_4_trials.zip) | [4 trials (ZIP)](Trial_results/06_intact_ridge_weeding_height_010_4_trials.zip) · [Backup download](https://github.com/huanongsuki/LaserWeedLab/releases/latest/download/06_intact_ridge_weeding_height_010_4_trials.zip) |
| 0.15 m | [4 trials (ZIP)](Trial_results/04_intact_ridge_navigation_height_015_4_trials.zip) · [Backup download](https://github.com/huanongsuki/LaserWeedLab/releases/latest/download/04_intact_ridge_navigation_height_015_4_trials.zip) | [4 trials (ZIP)](Trial_results/05_broken_ridge_navigation_height_015_4_trials.zip) · [Backup download](https://github.com/huanongsuki/LaserWeedLab/releases/latest/download/05_broken_ridge_navigation_height_015_4_trials.zip) | [4 trials (ZIP)](Trial_results/06_intact_ridge_weeding_height_015_4_trials.zip) · [Backup download](https://github.com/huanongsuki/LaserWeedLab/releases/latest/download/06_intact_ridge_weeding_height_015_4_trials.zip) |
| 0.20 m | [4 trials (ZIP)](Trial_results/04_intact_ridge_navigation_height_020_4_trials.zip) · [Backup download](https://github.com/huanongsuki/LaserWeedLab/releases/latest/download/04_intact_ridge_navigation_height_020_4_trials.zip) | [4 trials (ZIP)](Trial_results/05_broken_ridge_navigation_height_020_4_trials.zip) · [Backup download](https://github.com/huanongsuki/LaserWeedLab/releases/latest/download/05_broken_ridge_navigation_height_020_4_trials.zip) | [4 trials (ZIP)](Trial_results/06_intact_ridge_weeding_height_020_4_trials.zip) · [Backup download](https://github.com/huanongsuki/LaserWeedLab/releases/latest/download/06_intact_ridge_weeding_height_020_4_trials.zip) |

Each trial folder contains metadata, numerical metrics, a navigation log, and plots of the trajectory, control commands, lateral error, heading error, and LiDAR boundary fits. Weeding trials also include target coordinates, laser events, weed removal metrics, a time series, and a progress plot.

## YOLOv8n training, validation, and test results

The object classes are small weeds, medium weeds, large weeds, and crops.

| Stage | Files |
| --- | --- |
| [Training](Model_training_results/Training/) | [Training settings](Model_training_results/Training/args.yaml), [losses and validation metrics for all 100 epochs](Model_training_results/Training/results.csv), and [learning curves](Model_training_results/Training/results.png) |
| [Validation](Model_training_results/Validation/) | [Precision–recall curve](Model_training_results/Validation/BoxPR_curve.png) and [confusion matrix](Model_training_results/Validation/confusion_matrix.png) |
| [Test](Model_training_results/Test/) | [Precision–recall curve](Model_training_results/Test/BoxPR_curve.png) and [confusion matrix](Model_training_results/Test/confusion_matrix.png) |

The validation and test folders also contain precision, recall, and F1 curves across confidence thresholds, a normalized confusion matrix, and paired images showing ground-truth boxes (`*_labels.jpg`) and predictions (`*_pred.jpg`). The `val_batch` images in the test folder correspond to the independent test set used for Table 2.
