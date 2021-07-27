# Running cai2bids scripts

1. convert_data_to_BIDS
- make sure any non-runs or extraneous files get moved to an 'ignore' folder in the original data archive
- running this script for a given subject will copy over their data from the original archive, put it into BIDS format, and return a zipped version of the BIDS formatted folder to the original archive.
