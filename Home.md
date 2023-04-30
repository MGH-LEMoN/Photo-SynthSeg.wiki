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

    _generation_classes_charm_choroid_lesions_gm_lh.npy_ - the generation classes (which group some CSF classes, hippocampus with the amygdala, etc.)

    _segmentation_new_charm_choroid_lesions_lh.npy_ - segmentation labels (which ignore some segmentation labels, like the CSF around the skull, which is label 24). So that you know, the number of neutral labels is 7.

    _topo_classes_lh.npy_ - For more information, please refer to `~/Photo-SynthSeg/scripts/tutorials/2-generation-explained.py`

* _SynthSeg_param_files_manual_auto_photos_noCerebellumOrBrainstem_lh_
* _SynthSeg_test_data_ - 
* _uw_photo_ - Please refer to photo-reconstruction [wiki](https://github.com/MGH-LEMoN/photo-reconstruction/wiki)

> _**ext**_ - External modules used in the project

> _**logs**_ - SLURM logs for different recipes/targets run on the cluster

> _**misc**_ - Miscellaneous scripts written for the project

> _**models**_ - Collection of all Photo-SynthSeg models

* _jei-model_ - Eugenio trained a fixed spacing (4 mm) model. I'd safely ignore it for now.

* _SynthSeg.h5_ - Model from master branch (irrelevant to photos project)

* _models-2022_ - Various models trained to segment 3D reconstructed volumes from Photographs
    
    _**NOTE**_: S{`spacing`}R{`run_id`} means a model trained with a 'fixed-spacing' of `spacing` mm. VS{`run-id`} means 'variable-spacing'. The difference between `VS` and `VS-accordion` is- in `VS`, the spacing within a volume is fixed but randomized between batches, whereas in `VS-accordion`, the spacing is randomized both within a volume as well as between batches. If the model name ends with an `n`, it means the `n_neutral_labels` is set to some integer. `no-flip` means `flipping` has been set to False.

    _**NOTE (very important)**_: Continuing the above description, please use models with an `n` and no `no-flip`.

> _**results**_ - Collection of all results

* _20220328_ - Ignore

* _20220407_ - Ignore

* _20220411_ - This is the latest/final set of results used in the paper. Performed automated segmentations on UW reconstructions using the models mentioned above. The script used to generate this result is `~/scripts/hg_dice_scripts/new.py`.

* _mgh_inference_20230411_ - Performed automated segmentations on MGH reconstructions using final select models. The script used to generate this result is `~/scripts/mgh_inference.py` (in the `fixed-spacing` branch).

* _new-recons_ - Reconstructions on UW data using updated reconstruction code (aka with interleaved training)

* _old-recons_ - Same as above but before finalizing the reconstruction script. This folder can be safely ignored.

> _**scripts**_ - Collection of Python scripts used in the project

* _commands_ - training*, prediction and few other scripts written by Benjamin, *modified by @hvgazula.

* _hg_dice_scripts_ - Scripts written by @hvgazula for post-processing on reconstructions and segmentations

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1. _dice_avg_plots.ipynb_ - Notebook to generate the boxplots of dice scores in the paper

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2.
_dice_avg_plots.py_ - Python script to generate boxplots of dice scores across all models.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3. _dice_calculations.py_ - script to calculate and store dice scores

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 4. _dice_config.py_ - configuration file to enable and postprocessing

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 5. _dice_gather.py_ - collect all required files (reconstructions and segmentations) as needed for postprocessing

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  6. _dice_mri_utils.py_ - enables registration or conversion of 'space' of one volume to another for dice calculations

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  7. _dice_plots.py_ - plotting (as the name suggests)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 8. _dice_stats.py_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 9. _dice_utils.py_ - common utilities across all other scripts in the current directory.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 10. _dice_volumes.py_ - calculate/store volumes

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 11. _new.py_ - postprocessing script (**important**)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  12. _old.py_ - same as above but can be safely ignored.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 13. _uw_config.py_ - some configuration paramterers for postprocessing

* _tutorials_ - Written by Benjamin. This could be a starting point for understanding the modeling approach behind SynthSeg

> _**submit-pipeline.sh**_ - Please refer to ~/scripts/hg_dice_scripts/new.py or the Makefile for more information

> _**submit-samseg.sh**_ - shell script to run SAMSEG. This was necessitated because SAMSEG was run using Freesurfer (but in a very roundabout way)

> _**submit.sh**_ - SLURM submission script to run Make recipes as needed

