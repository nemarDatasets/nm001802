[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001802-blue)](https://doi.org/10.82901/nemar.nm001802)

# EEG data of modified flanker and mental rotation task

This raw EEG dataset contains 39 continuous BrainVision recordings from 20 participants performing a modified flanker task and a mental rotation task. The recordings total 24.507 hours at 500 Hz.

## Source

Sven Hoffmann and Michael Falkenstein, Harvard Dataverse, version 2.3, DOI [10.7910/DVN/XHANW7](https://doi.org/10.7910/DVN/XHANW7). The source data are released under CC0-1.0. See LICENSE for the terms.

The Dataverse download manifest used for conversion lists 40 BrainVision triplets and one Word document. This release includes all 39 nonempty signal files with their headers and markers. One flanker signal has zero bytes upstream, so its triplet is omitted. DataCite also lists a second Word file size. Neither Word document is distributed here. Nineteen participants have both tasks and one has only mental rotation.

## Tasks and participants

The source prefixes f and r correspond to task-flanker (modified flanker) and task-rotation (mental rotation). The source filenames share a final participant number across tasks. Each distinct number receives one local participant label. The two tasks form a within-participant comparison in Plewan et al. (2016). Group assignment, response mapping and task order are not encoded in the BIDS labels.

## Acquisition and conversion

Plewan et al. describe a Brain Products QuickAmp recording system and a 500 Hz acquisition rate. The BrainVision headers list 65 signals per recording. Counting the named channels gives 59 scalp and mastoid EEG channels, four eye channels (SO2, IO2, LO1 and LO2) and two auxiliary channels (KraftL and KraftR). The paper reports 63 electrodes and describes the four eye channels separately. For analysis, use the channel types in the channel tables. The auxiliary channels retain the header voltage units without force calibration.

The acquisition reference is unspecified in the headers. The paper describes linked mastoids for offline analysis. This conversion preserves the continuous signal samples without offline re-referencing, filtering or resampling. Header comments and absolute times were omitted. The marker files preserve segment boundaries and stimulus markers. The events tables contain 137,883 stimulus markers with elapsed time in seconds, zero-based samples and the numeric part of each S code. Consult the corrected source documentation before interpreting target and response codes.

## Ethics and publications

Plewan et al. (2016), Methods, report written informed consent and state “The local ethics committee of the Leibniz Research Centre for Working Environment and Human Factors approved the study.”

- [Plewan et al. (2016), Classifying Response Correctness across Different Task Sets](https://doi.org/10.1371/journal.pone.0152864)
- [Hoffmann and Falkenstein (2010), Independent component analysis of erroneous and correct responses suggests online response control](https://doi.org/10.1002/hbm.20937)

## Directory Layout

Data follow standard BIDS organization: each participant folder `sub-<label>/eeg/` contains the EEG recording files alongside `*_eeg.json`, `*_channels.tsv`, and event sidecars. Root-level files include `dataset_description.json`, `participants.tsv`, `participants.json`, `CHANGES`, `LICENSE`, and `README.md`. Quality-control summary outputs are stored under `derivatives/neuralreport/`.

## Auxiliary Channels

Alongside scalp `EEG` channels, recordings include auxiliary `EOG` (electrooculography) channels listed in `*_channels.tsv`.

## Channels without signal

Two participants each have one EEG channel that is zero throughout both recordings: `CP2` in `sub-05` and `T7` in `sub-12`. These four channels are marked `bad` in `*_channels.tsv`. The other channels in these four tables have the status `n/a`, because they were not rated.
