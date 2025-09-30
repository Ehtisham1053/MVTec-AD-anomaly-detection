# MVTec AD — Anomaly Detection (CPU)

**Official Models**: Unsupervised **PaDiM** and **PatchCore** on ImageNet-pretrained ResNet-50 features.  
**Hardware**: CPU-only.  
**Image Size**: 256.

## Best Model per Category
| Category | Winner | AUROC | AUPRC | Pixel AUROC | Δ AUROC vs Other | Other |
|---|---:|---:|---:|---:|---:|---|
| bottle | PatchCore | 0.9960 | 0.9988 | - | 0.0079 | PaDiM |
| cable | PatchCore | 0.9775 | 0.9849 | - | 0.1108 | PaDiM |
| capsule | PatchCore | 0.9777 | 0.9951 | - | 0.0842 | PaDiM |
| carpet | PaDiM | 0.9944 | 0.9983 | - | 0.0353 | PatchCore |
| grid | PatchCore | 0.9332 | 0.9772 | - | 0.0117 | PaDiM |
| hazelnut | PatchCore | 0.9964 | 0.9979 | - | 0.0664 | PaDiM |
| leather | PaDiM | 1.0000 | 1.0000 | - | 0.0000 | PatchCore |
| metal_nut | PatchCore | 0.9907 | 0.9978 | - | 0.1178 | PaDiM |
| pill | PatchCore | 0.9111 | 0.9833 | - | 0.0270 | PaDiM |
| screw | PatchCore | 0.9205 | 0.9405 | - | 0.0449 | PaDiM |
| tile | PaDiM | 0.9614 | 0.9806 | - | 0.0119 | PatchCore |
| toothbrush | PatchCore | 0.9194 | 0.9641 | - | 0.1417 | PaDiM |
| transistor | PatchCore | 0.9879 | 0.9854 | - | 0.0258 | PaDiM |
| wood | PaDiM | 0.9912 | 0.9973 | - | 0.0079 | PatchCore |
| zipper | PatchCore | 0.9727 | 0.9918 | - | 0.1066 | PaDiM |

**Macro means** — PaDiM: AUROC=0.9190, AUPRC=0.9594 | PatchCore: AUROC=0.9650, AUPRC=0.9849

### Notes
- **Selection rule**: Highest image-level **AUROC** wins; **AUPRC** breaks ties.
- **Pixel AUROC** is only meaningful for methods producing pixel maps (PaDiM does; our PatchCore variant reports image scores only).
- Training-free methods (no backprop), fully reproducible. See `metrics/` and `figures*/` folders for artifacts.


### Top Categories Where PatchCore Wins (by AUROC)
|Category|AUROC PatchCore|AUROC PaDiM|Δ AUROC|AUPRC PatchCore|AUPRC PaDiM|Δ AUPRC|
|---|---:|---:|---:|---:|---:|---:|
|toothbrush|0.9194|0.7778|0.1417|0.9641|0.8267|0.1374|
|metal_nut|0.9907|0.8729|0.1178|0.9978|0.9645|0.0332|
|cable|0.9775|0.8668|0.1108|0.9849|0.9127|0.0722|
|zipper|0.9727|0.8661|0.1066|0.9918|0.9485|0.0433|
|capsule|0.9777|0.8935|0.0842|0.9951|0.9677|0.0274|
|hazelnut|0.9964|0.9300|0.0664|0.9979|0.9603|0.0375|
|screw|0.9205|0.8756|0.0449|0.9405|0.9434|-0.0028|

### Top Categories Where PaDiM Wins (by AUROC)
|Category|AUROC PatchCore|AUROC PaDiM|Δ AUROC|AUPRC PatchCore|AUPRC PaDiM|Δ AUPRC|
|---|---:|---:|---:|---:|---:|---:|
|carpet|0.9591|0.9944|-0.0353|0.9855|0.9983|-0.0128|
|tile|0.9495|0.9614|-0.0119|0.9771|0.9806|-0.0035|
|wood|0.9833|0.9912|-0.0079|0.9948|0.9973|-0.0025|
|leather|1.0000|1.0000|0.0000|1.0000|1.0000|0.0000|
|bottle|0.9960|0.9881|0.0079|0.9988|0.9960|0.0028|
|grid|0.9332|0.9215|0.0117|0.9772|0.9737|0.0035|
|transistor|0.9879|0.9621|0.0258|0.9854|0.9453|0.0401|