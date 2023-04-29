Welcome to the Photo-SynthSeg wiki!

Project Github link: [here](https://github.com/MGH-LEMoN/Photo-SynthSeg)
Forked from the original [SynthSeg](https://github.com/BBillot/SynthSeg)

> _**>>> Branches on the repo:**_
* _master_ - Original SynthSeg
* _lesion-SynthSeg_ - Same as above
* _fixed-spacing_ - Branch for SynthSeg on Photos (with fixed spacing)
* _variable-spacing_ - Branch for SynthSeg on Photos (with variable spacing)

*_NOTE:_* You will almost always work with the `photo-{fixed|variable}-spacing` branch.

Path on calico: `/space/calico/1/users/Harsha/SynthSeg`

### Setting up the project:
Please refer to the [setup](https://github.com/MGH-LEMoN/photo-reconstruction/blob/main/init.sh) script. *TODO*

Python Environment:
* Option 1. Build your own using the [requirements](https://github.com/MGH-LEMoN/Photo-SynthSeg/blob/photos-fixed-spacing/requirements.txt) file.
* Option 2. Source my environment- `source /space/calico_001/users/Harsha/venvs/synthseg-venv/bin/activate`

NOTE (important): Before running this project, please add the project directory to the `PYTHONPATH` environment variable as follows:

`export PYTHONPATH=/path/to/Photo-SynthSeg/in/your/space`

_Directory Structure:_ (followed by a description of contents)

<img width="169" alt="image" src="https://user-images.githubusercontent.com/9400767/235188566-d9144dfc-2eb9-4a47-996a-1a2216f919ba.png">

> _**data**_ - data for Photo-SynthSeg. For more information, please refer to instructions.txt in the same folder.
* _SynthSeg_label_maps_manual_auto_photos_ - Segmentation maps (whole brain) for training Photo-SynthSeg
* _SynthSeg_label_maps_manual_auto_photos_noCerebellumOrBrainstem_ - Segmentation maps (whole brain) without Cerebellum and Brainstem
* _SynthSeg_label_maps_manual_auto_photos_noCerebellumOrBrainstem_lh_ - Segmentation maps (hemi brain) without Cerebellum and Brainstem
* _SynthSeg_param_files_manual_auto_photos_ - (see below)
* _SynthSeg_param_files_manual_auto_photos_noCerebellumOrBrainstem_ -

    _generation_charm_choroid_lesions_lh.npy_ - generation labels (i.e., the set of unique labels in the segmentation)

    _generation_classes_charm_choroid_lesions_gm_lh.npy_ - the generation classes (which group some CSF classes, hippocampus with amygdala, etc)

    _segmentation_new_charm_choroid_lesions_lh.npy_ - segmentation labels (which ignore some segmentation labels, like the CSF around the skull, which is label 24). Please note that the number of neutral labels is 7.

    _topo_classes_lh.npy_ - For more information, please refer to `~/Photo-SynthSeg/scripts/tutorials/2-generation-explained.py`

* _SynthSeg_param_files_manual_auto_photos_noCerebellumOrBrainstem_lh_
* _SynthSeg_test_data_ -  


> _**ext**_ - External modules used in the project
* _lab2im_ - `utils.py` is an exact copy of lab2im/utils.py from SynthSeg. Some functions that are dependent on tensorflow/keras have been commented out.

> _**scripts**_
* _3d_photo_reconstruction.py_ - A local copy* of [mri_3d_photo_recon](https://github.com/freesurfer/freesurfer/blob/dev/mri_3d_photo_recon/mri_3d_photo_recon) but with extra flags to simulate various skips. *Currently, this script is lagging `mri_3d_photo_recon` (but not too far behind).
* _hcp_replicate_photos.py_ - Script to simulate the HCP experiment. Please take a look at experiment 1 in the paper for more information
* _hcp_registration_error.py_ - Script to calculate and plot (boxplot) reconstruction error on the data simulated in the above script. Before running this script, you have to run `make hcp_recon`. Please refer to the `Makefile` for more information.
*  _fig-recon-error.ipynb_ - This notebook is a modified copy of the plotting function from _hcp_registration_error.py_ to plot the final figure used in the manuscript.
* _*.m_ - For information on the Matlab scripts, please talk to Eugenio. He can explain them better.

> _**init.sh**_ - Shell script to setup the project in your home directory

> _**trash**_ - I often maintain a `trash` directory in every project to avoid accidents.

> _**results**_
* _hcp-results-20220912_ - The most up-to-date results from the HCP simulation.
* _uw_gt_map.csv_ - Index of the ground truth slice for UW data (1-indexing for MATLAB). For more information, please refer to [this page](https://github.com/MGH-LEMoN/photo-reconstruction/wiki/Index-of-GT-slices)
* _output_gt_slice_idx_hard.txt_ - Index of the ground truth slice for UW data (0-indexing for Python)


