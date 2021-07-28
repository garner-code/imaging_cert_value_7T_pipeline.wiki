# Running cai2bids scripts

1. convert_data_to_BIDS
- make sure any non-runs or extraneous files get moved to an 'ignore' folder in the original data archive
- running this script for a given subject will copy over their data from the original archive, put it into BIDS format, and return a zipped version of the BIDS formatted folder to the original archive.

2. Extract physiological regressor files
- use the wrapper function get_physio_regressor_files.m to call function extractCMRRPhysio.m. The function will extract the physiological regressor files, as well as BIDSifying them. Probably not perfect and could probably use a refinement
- note, you can only use this function on a subject once. Running a second time will require a reset of the data back to its form, prior to running the function
- there is a secret BIDS ignore file to ignore the physiol files for now.

## Next: go to cluster-scripts to run the BIDS validator
