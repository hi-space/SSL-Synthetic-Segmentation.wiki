# Paper

```sh
===>road:	86.46
===>sidewalk:	35.96
===>building:	79.92
===>wall:	23.41
===>fence:	23.27
===>pole:	23.87
===>light:	35.24
===>sign:	14.77
===>vegetation:	83.35
===>terrain:	33.25
===>sky:	75.62
===>person:	58.49
===>rider:	27.55
===>car:	73.65
===>truck:	32.48
===>bus:	35.42
===>train:	3.85
===>motocycle:	30.05
===>bicycle:	28.11
===> mIoU: 42.35
```

# MyTrain 

```sh
python train_gta2cityscapes_multi.py --snapshot-dir ./snapshots/GTA2Cityscapes_single_lsgan \
                                     --lambda-seg 0.0 \
                                     --lambda-adv-target1 0.0 --lambda-adv-target2 0.01 \
                                     --gan LS
```

- `batch size`: 1
- `epoch`: 150000

### Result

```sh
===>road:	29.97
===>sidewalk:	1.1
===>building:	25.15
===>wall:	0.3
===>fence:	0.34
===>pole:	0.58
===>light:	0.43
===>sign:	0.36
===>vegetation:	13.66
===>terrain:	3.13
===>sky:	5.49
===>person:	3.11
===>rider:	2.06
===>car:	8.19
===>truck:	2.45
===>bus:	0.78
===>train:	0.0
===>motocycle:	0.15
===>bicycle:	2.45
===> mIoU: 5.25
```

# Multi

```sh
===>road:	35.79
===>sidewalk:	5.81
===>building:	25.44
===>wall:	1.02
===>fence:	2.27
===>pole:	1.2
===>light:	1.13
===>sign:	0.27
===>vegetation:	20.14
===>terrain:	1.62
===>sky:	7.19
===>person:	3.5
===>rider:	0.69
===>car:	9.75
===>truck:	3.02
===>bus:	6.35
===>train:	0.0
===>motocycle:	0.34
===>bicycle:	3.06
===> mIoU: 6.77
```

# Oracle

```sh
===>road:	40.07
===>sidewalk:	5.39
===>building:	26.17
===>wall:	7.2
===>fence:	3.34
===>pole:	1.33
===>light:	0.89
===>sign:	1.14
===>vegetation:	21.25
===>terrain:	3.55
===>sky:	8.86
===>person:	5.44
===>rider:	0.66
===>car:	8.93
===>truck:	7.06
===>bus:	6.66
===>train:	0.01
===>motocycle:	0.9
===>bicycle:	2.48
===> mIoU: 7.96
```