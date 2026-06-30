### Install the training dependencies
`cd /rl/act-main-3/detr/`
`pip install -e .`

### Setup the configs
1. In constant, replace the `DATA_DIR` to your data folder.
2. If your dataset consists of waypoints, replace the `waypoints` with the waypoint numbers in your database.
3. In the train.sh, replace the task name with your task name. 

### Run the training
under /rl/act-main-3/, run `bash train.sh` to start training. 

### Notes
You may encounter some errors like missing some modules (i.e., h5py). Just `pip install xxx` will be fine. 

### Eval
the eval code is located in `/rl/eval.py`, make sure you replace the model path: self.model_path['whole'] to your model path. And you can specify the folder to save the rollouts with: self.video_dir.

### Collect random-view pkl data

For the current `needle_pick` setup, collect random camera-view demonstrations with:

```bash
bash collect_random_view_data.sh 300 camera
```

This writes pkl files to:

```text
/home/huazifan/SKJ-SurRoL-Development-main/colleted_data/300_needle_pick_data_random_view_camera
```

The script defaults to `/home/huazifan/miniconda3/envs/surrol_py38/bin/python` and runs a dependency preflight before collection.

The collection script calls `surrol/data/data_generation_foveal.py` with `--view_invariant`, saves `view_meta` in every pkl, and fails fast if `view_meta.randomization.enabled` is not true. This prevents accidentally collecting another fixed-view dataset.

After collection, check that the view distribution is not degenerate:

```bash
wsl.exe /home/huazifan/miniconda3/envs/surrol_py38/bin/python /home/huazifan/SKJ-SurRoL-Development-main/rl/act-main-3/analyze_data_coverage.py --task_name needle_pick --dataset_dir /home/huazifan/SKJ-SurRoL-Development-main/colleted_data/300_needle_pick_data_random_view_camera --num_episodes 300 --out_dir /home/huazifan/SKJ-SurRoL-Development-main/rl/act-main-3/analysis/needle_pick_random_view_camera_coverage
```

Train with view metadata enabled:

```bash
bash train.sh needle_pick train
```

`constants.py` now points to the random-view camera dataset path, and `train.sh` defaults to `USE_VIEW_META=1`.
