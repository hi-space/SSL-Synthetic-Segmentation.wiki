# My train (with local pc)

### opts

```sh
autoaug: false
autoaug_target: false
batch_size: 4
class_balance: true
cpu: false
crop_size: 512,256
data_dir: /media/yoo/yoo_data/data/gta
data_dir_target: /media/yoo/yoo_data/data/cityscapes
data_list: ./dataset/gta5_list/train.txt
data_list_target: ./dataset/cityscapes_list/train.txt
droprate: 0.1
fp16: false
gpu_ids: 0,1
ignore_label: 255
input_size: 1280,720
input_size_target: 1024,512
is_training: false
iter_size: 1
lambda_adv_target1: 0.0002
lambda_adv_target2: 0.001
lambda_kl_target: 0.1
lambda_me_target: 0.0
lambda_seg: 0.5
learning_rate: 0.0002
learning_rate_D: 0.0001
log_dir: ./log
max_value: 7.0
model: DeepLab
momentum: 0.9
norm_style: gn
not_restore_last: false
num_classes: 19
num_steps: 250000
num_steps_stop: 250000
num_workers: 2
often_balance: true
only_hard_label: 80.0
power: 0.9
random_mirror: false
random_scale: false
random_seed: 1234
restore_from: http://vllab.ucmerced.edu/ytsai/CVPR18/DeepLab_resnet_pretrained_init-f81d91e8.pth
save_num_images: 2
save_pred_every: 5000
set: train
snapshot_dir: ./snapshots/GTA_TO_CITY
sync_bn: false
target: cityscapes
tensorboard: true
train_bn: false
use_se: true
warm_up: 5000.0
weight_decay: 0.0005
```

### iou

```sh
# --restore-from ./snapshots/GTA_TO_CITY/GTA5_220000.pth
===>road:	79.81
===>sidewalk:	5.39
===>building:	63.41
===>wall:	1.1
===>fence:	0.92
===>pole:	9.85
===>light:	14.27
===>sign:	6.22
===>vegetation:	81.2
===>terrain:	12.79
===>sky:	69.73
===>person:	14.48
===>rider:	0.3
===>car:	77.92
===>truck:	5.35
===>bus:	1.88
===>train:	0.0
===>motocycle:	1.02
===>bicycle:	0.23
===> mIoU: 23.47
```

# My Train (with colab)

### opts

```sh
autoaug: false
autoaug_target: false
batch_size: 2
class_balance: false
cpu: false
crop_size: 384,192
data_dir: /content/gdrive/MyDrive/data/gta
data_dir_target: /content/gdrive/MyDrive/data/citys
data_list: /content/gdrive/MyDrive/Colab Notebooks/SSL-Synthetic-Segmentation/Seg-Uncertainty/dataset/gta5_list/train.txt
data_list_target: /content/gdrive/MyDrive/Colab Notebooks/SSL-Synthetic-Segmentation/Seg-Uncertainty/dataset/cityscapes_list/train.txt
droprate: 0.1
fp16: false
gpu_ids: '0'
ignore_label: 255
input_size: 1280,720
input_size_target: 1024,512
is_training: false
iter_size: 1
lambda_adv_target1: 0.0002
lambda_adv_target2: 0.001
lambda_kl_target: 0.1
lambda_me_target: 0
lambda_seg: 0.2
learning_rate: 0.0002
learning_rate_D: 0.0001
log_dir: /content/gdrive/MyDrive/Colab Notebooks/SSL-Synthetic-Segmentation/Seg-Uncertainty//log
max_value: 2
model: DeepLab
momentum: 0.9
multi_gpu: false
norm_style: bn
not_restore_last: false
num_classes: 19
num_steps: 250000
num_steps_stop: 250000
num_workers: 2
often_balance: true
only_hard_label: 0
power: 0.9
random_mirror: false
random_scale: false
random_seed: 1234
restore_from: /content/gdrive/MyDrive/Colab Notebooks/SSL-Synthetic-Segmentation/Seg-Uncertainty//snapshots/GTA5_167000.pth
save_num_images: 2
save_pred_every: 1000
set: train
snapshot_dir: /content/gdrive/MyDrive/Colab Notebooks/SSL-Synthetic-Segmentation/Seg-Uncertainty//snapshots/
sync_bn: false
tensorboard: true
train_bn: false
use_se: true
warm_up: 1000
weight_decay: 0.0005
```

### iou

```sh
# --restore-from ./snapshots/GTA_TO_CITY_CO/GTA5_204000.pth
===>road:	82.42
===>sidewalk:	2.32
===>building:	74.17
===>wall:	7.1
===>fence:	0.89
===>pole:	22.48
===>light:	1.04
===>sign:	1.41
===>vegetation:	84.74
===>terrain:	22.89
===>sky:	75.19
===>person:	23.59
===>rider:	0.0
===>car:	81.18
===>truck:	10.41
===>bus:	2.81
===>train:	0.0
===>motocycle:	0.0
===>bicycle:	0.0
===> mIoU: 25.93
```