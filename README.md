# LEO Satellite Identification

## What this evaluates

This project focuses on identifying Low Earth Orbit (LEO) satellites based on their Radio Frequency (RF) signal characteristics.

The main objective is to determine which satellite transmitted a received signal by analyzing its I/Q data and extracting features that help distinguish between different satellite identities.

The experiment uses the IridiumRF-MR dataset, which contains real signal recordings from the Iridium satellite system. The selected Pluto1 data is used for the identification task, with ten satellite classes and up to 300 samples per class.

## Dataset and preprocessing

The original dataset is available on Zenodo (Record 21926940). The experiment uses the `data_pluto1.mat` file, which contains the recorded signal data and its associated information.

Before training, the notebook loads the MATLAB file, inspects its fields, and selects the required satellite classes and signal samples. The preprocessing stage removes invalid samples, handles duplicate signals, and excludes classes that do not meet the minimum sample requirement.

The selected I/Q signals are then converted into numerical features, including amplitude, phase-related, and frequency-domain characteristics. These features are used as the input to the identification model, while `satlabel` represents the satellite identity that the model is expected to predict.

## Identification approach

The identification task is treated as a supervised classification problem. The model learns the relationship between the extracted RF features and their corresponding satellite labels using the training data.

The dataset is divided into training and testing sets. After training, the model predicts the satellite identity for unseen signals. Its performance is evaluated using Accuracy and Macro F1-score.

## Evaluation and testing

The current evaluation includes a guarded original holdout test and an additional cross-receiver time/ID candidate test.

The guarded original holdout evaluates the model using test samples whose time groups do not overlap with the identification training groups. The additional test examines a smaller set of candidate signals matched by timestamp and satellite identity across receivers.

The current results are considered baseline results and require further investigation before drawing final conclusions about the model's identification performance.

## Repository contents

The repository contains the main identification notebook, the additional test-only script, and the aligned split package used for the shared evaluation protocol.

The original dataset file is not included in the repository because of its large size. It must be downloaded separately from Zenodo before running the notebook.

## Notes

The identification and verification tasks use different evaluation approaches, even though they share parts of the dataset and the aligned split protocol. The identification model predicts a satellite identity, whereas verification determines whether two signals belong to the same transmitter.

The supplied split files should be preserved to maintain consistency between the two experiments.
