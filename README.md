<h1 align="center">
  Who Is Who Among Look-Alikes:<br>
  Crowd-Aware Identity and Anchored Geometry for Satellite Video Object Tracking
</h1>

<p align="center">
  <img src="figure/gif/scene_car_95_11.gif" alt="Who is who among look-alikes in SAT-MTB car_95" width="100%">
  <img src="figure/gif/scene_car_90_12.gif" alt="Who is who among look-alikes in SAT-MTB car_90" width="100%">
  <img src="figure/gif/scene_ship_70_6.gif" alt="Who is who among look-alikes in SAT-MTB ship_70" width="100%">
  <img src="figure/gif/legend_scene.png" alt="Legend of the animations above" width="100%">
</p>

<p align="center">Who is who among look-alikes in three co-annotated training videos of SAT-MTB (car_95, car_90, and ship_70), in which every object is annotated with its identity. From left to right: the frame with the co-annotated objects, the zoom around the target T with the template of frame 1 and the search region, the normalized cross-correlation (NCC) of the template, the co-annotated identities, and the ties of T to its look-alikes over frames, with the offsets 40 frames earlier as dashed rings. In car_95, the highest NCC of the template falls on a look-alike in 38 of the 51 frames shown. In ship_70, 10 co-annotated ships share a river, shown every sixth frame up to frame 301 with rings 80 frames earlier.</p>

<p align="center">
  <img src="figure/gif/satsot_car_51.gif" alt="satsot_car_51" width="19.9%"><img src="figure/gif/satsot_car_29.gif" alt="satsot_car_29" width="19.9%"><img src="figure/gif/satsot_car_46.gif" alt="satsot_car_46" width="19.9%"><img src="figure/gif/satsot_train_05.gif" alt="satsot_train_05" width="19.9%"><img src="figure/gif/satsot_train_19.gif" alt="satsot_train_19" width="19.9%">
  <br>
  <img src="figure/gif/legend_row1.png" alt="Legend of row 1" width="100%">
</p>

<p align="center">
  <img src="figure/gif/sv248s_06_000016.gif" alt="sv248s_06_000016" width="19.9%"><img src="figure/gif/sv248s_02_000018.gif" alt="sv248s_02_000018" width="19.9%"><img src="figure/gif/ootb_ship_22.gif" alt="ootb_ship_22" width="19.9%"><img src="figure/gif/ootb_train_9.gif" alt="ootb_train_9" width="19.9%"><img src="figure/gif/ootb_plane_16.gif" alt="ootb_plane_16" width="19.9%">
  <br>
  <img src="figure/gif/legend_row2.png" alt="Legend of row 2" width="100%">
</p>

<p align="center">Tracking examples of Cairn (red) with the ground truth (green) and the compared trackers of the qualitative figures in the paper: SatSOT in the top row, SV248S and OOTB in the bottom row. The inset enlarges the region around the target, and the yellow number is the frame index.</p>

<p align="center">
  <img src="figure/gif/attention_satsot_car_22.gif" alt="Attention of Cairn on SatSOT car_22" width="100%">
  <img src="figure/gif/attention_satsot_car_46.gif" alt="Attention of Cairn on SatSOT car_46" width="100%">
</p>

<p align="center">How the target slot of the relational identity memory attends to the search region at depths 1, 4, 8, and 12, over frames 2 to 100 of SatSOT sequences. From left to right: the frame with a zoom window, the search region with the ground truth (green) and Cairn (red), and the attention at the four depths.</p>

## News

- We created the project page of Cairn.
- We released the tracking results of Cairn on SatSOT, SV248S, and OOTB in <code>results/</code>.
- We released the model weights of Cairn (<a href="https://drive.google.com/file/d/1HGygcl6snPmJI_iPBOPv9TT78X75mxvi/view?usp=sharing">Cairn_weights.zip</a>).
- The code will be released.

## Results

### Comparison with generic video trackers on SatSOT

| Tracker | Venue | Cue/Backbone | Setting | Pre | Suc |
| :--- | :--- | :--- | :--- | :---: | :---: |
| DaSiamRPN | ECCV 2018 | Static/AlexNet | 271-Default | 0.542 | 0.416 |
| OSTrack | ECCV 2022 | Static/ViT-Base | 256-Default | 0.475 | 0.390 |
| SeqTrack | CVPR 2023 | Temporal/ViT-Base | 256-Default | 0.490 | 0.408 |
| ODTrack | AAAI 2024 | Temporal/ViT-Base | 384-Default | 0.524 | 0.419 |
| AQATrack | CVPR 2024 | Temporal/HiViT-Base | 256-Default | 0.533 | 0.417 |
| EVPTrack | AAAI 2024 | Temporal/HiViT-Base | 224-Default | 0.501 | 0.406 |
| HIPTrack | CVPR 2024 | Temporal/ViT-Base | 384-Default | 0.526 | 0.422 |
| ARTrackV2 | CVPR 2024 | T+M/ViT-Base | 256-Default | 0.626 | 0.478 |
| SSTrack | AAAI 2025 | Temporal/ViT-Base | 256-Default | 0.514 | 0.405 |
| ORTrack | CVPR 2025 | Static/DeiT-Tiny | 256-Default | 0.460 | 0.380 |
| MPT | ICML 2025 | Motion/ViT-Base | 256-Default | 0.580 | 0.437 |
| FARTrack | ICLR 2026 | T+M/ViT-Tiny | 224-Default | 0.565 | 0.432 |
| LETrack | CVPR 2026 | Temporal/DeiT-Tiny | 256-Default | 0.498 | 0.386 |
| UTPTrack | CVPR 2026 | Temporal/ViT-Base | 384-Default | 0.523 | 0.420 |
| TGTrack | CVPR 2026 | Temporal/Fast-iTPN-B | 256-Default | 0.490 | 0.412 |
| UETrack | CVPR 2026 | Static/Fast-iTPN-T | 224-Base | 0.551 | 0.444 |
| RELO | ICML 2026 | Temporal/Fast-iTPN-L | 256-Default | 0.543 | 0.443 |
| **Cairn** | Ours | Crowd/ViT-Base | 256-Default | **0.695** | **0.579** |

### Comparison with satellite video trackers on SatSOT

| Tracker | Venue | Cue/Framework | Pre | Suc |
| :--- | :--- | :--- | :---: | :---: |
| CFME | TGRS 2020 | Motion/CF | 0.564 | 0.422 |
| CPKF | TGRS 2022 | Motion/CF | 0.595 | 0.466 |
| RAMC | RS 2022 | Motion/CF | 0.510 | 0.372 |
| DF | JSTARS 2022 | Motion/CF | 0.560 | 0.436 |
| SiamMDM | TGRS 2023 | T+M/Siamese | 0.592 | 0.461 |
| SiamTM | RS 2023 | Static/Siamese | 0.598 | 0.466 |
| DOCPF | TGRS 2024 | Motion/CF | 0.611 | 0.481 |
| TATrans | TGRS 2024 | Static/Transformer | 0.556 | 0.448 |
| MACF | TGRS 2024 | Motion/CF | 0.637 | 0.495 |
| SiamS<sup>2</sup>F | TGRS 2025 | Temporal/Siamese | 0.602 | 0.487 |
| SiamTITP | TIP 2025 | T+M/Siamese | 0.649 | 0.513 |
| STAR | TGRS 2025 | T+M/ViT | 0.639 | 0.537 |
| RDTracker | TMM 2026 | Temporal/DiMP | 0.646 | 0.501 |
| SPTrack | JSTARS 2026 | T+M/ViT | 0.632 | 0.499 |
| SiamGM | arXiv 2026 | Motion/Siamese | 0.644 | 0.476 |
| **Cairn** | Ours | Crowd/ViT | **0.695** | **0.579** |

<p align="justify">Cue is a static template (Static), temporal appearance (Temporal), target motion (Motion), both (T+M), or a crowd memory (Crowd). Setting is the search size and configuration, and CF is a correlation filter.</p>

### Results on SV248S and OOTB

| Tracker | Venue | SV248S Pre | SV248S Suc | OOTB Pre | OOTB NPR | OOTB Suc |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| *Generic video trackers* |  |  |  |  |  |  |
| DaSiamRPN | ECCV 2018 | 0.564 | 0.221 | 0.704 | 0.738 | 0.577 |
| OSTrack | ECCV 2022 | 0.314 | 0.152 | 0.665 | 0.650 | 0.515 |
| SeqTrack | CVPR 2023 | 0.366 | 0.161 | 0.726 | 0.720 | 0.550 |
| ODTrack | AAAI 2024 | 0.438 | 0.182 | 0.686 | 0.695 | 0.526 |
| AQATrack | CVPR 2024 | 0.465 | 0.200 | 0.773 | 0.741 | 0.579 |
| EVPTrack | AAAI 2024 | 0.461 | 0.194 | 0.741 | 0.722 | 0.562 |
| HIPTrack | CVPR 2024 | 0.331 | 0.153 | 0.773 | 0.737 | 0.585 |
| ARTrackV2 | CVPR 2024 | 0.524 | 0.224 | 0.823 | 0.782 | 0.598 |
| SSTrack | AAAI 2025 | 0.474 | 0.198 | 0.755 | 0.751 | 0.530 |
| ORTrack | CVPR 2025 | 0.382 | 0.175 | 0.668 | 0.666 | 0.524 |
| MPT | ICML 2025 | 0.520 | 0.210 | 0.797 | 0.765 | 0.622 |
| FARTrack | ICLR 2026 | 0.456 | 0.196 | 0.735 | 0.722 | 0.566 |
| LETrack | CVPR 2026 | 0.455 | 0.189 | 0.700 | 0.682 | 0.557 |
| UTPTrack | CVPR 2026 | 0.365 | 0.164 | 0.754 | 0.735 | 0.613 |
| TGTrack | CVPR 2026 | 0.308 | 0.164 | 0.761 | 0.730 | 0.609 |
| UETrack | CVPR 2026 | 0.393 | 0.177 | 0.770 | 0.749 | 0.626 |
| RELO | ICML 2026 | 0.334 | 0.163 | 0.772 | 0.731 | 0.604 |
| *Satellite video trackers* |  |  |  |  |  |  |
| CFME | TGRS 2020 | 0.426 | 0.290 | 0.753 | 0.714 | 0.610 |
| CPKF | TGRS 2022 | 0.829 | 0.537 | 0.796 | 0.772 | 0.512 |
| RAMC | RS 2022 | 0.707 | 0.384 | 0.781 | 0.703 | 0.598 |
| DOCPF | TGRS 2024 | **0.830** | 0.547 | 0.804 | 0.776 | 0.514 |
| TATrans | TGRS 2024 | 0.618 | 0.339 | 0.664 | 0.695 | 0.518 |
| SiamS<sup>2</sup>F | TGRS 2025 | 0.757 | 0.506 | 0.807 | 0.795 | 0.486 |
| SiamTITP | TIP 2025 | 0.826 | 0.544 | 0.827 | 0.798 | 0.605 |
| STAR | TGRS 2025 | 0.774 | 0.523 | 0.846 | 0.826 | 0.678 |
| SPTrack | JSTARS 2026 | 0.776 | 0.475 | 0.834 | 0.834 | 0.567 |
| **Cairn** | Ours | 0.791 | **0.571** | **0.907** | **0.868** | **0.746** |

### Precision and success plots

<p align="center">
  <img src="figure/curves_satsot.png" alt="Precision and success plots on SatSOT" width="100%">
  <br>Comparison with satellite video trackers on SatSOT. Legends give Pre and Suc.
</p>

<p align="center">
  <img src="figure/curves_sv248s.png" alt="Precision and success plots on SV248S" width="100%">
  <br>Comparison with generic and satellite video trackers on SV248S. Legends give the Pre and Suc of each tracker.
</p>

<p align="center">
  <img src="figure/curves_ootb.png" alt="Precision and success plots on OOTB" width="100%">
  <br>Comparison with generic and satellite video trackers on OOTB. Legends give the Pre and Suc of each tracker.
</p>

### Attribute-based evaluation on SatSOT

<p align="center">
  <img src="figure/attributes_satsot.png" alt="Attribute-wise precision and success on SatSOT" width="100%">
</p>

<p align="justify">Attribute-wise Pre and Suc on SatSOT for Cairn and the satellite video trackers of highest Suc. Each axis runs from the lowest to the highest value of these trackers, given in parentheses below its attribute name, with the highest values of Cairn in red.</p>

### Qualitative results

<p align="center">
  <img src="figure/qualitative_satsot.jpg" alt="Tracking examples on SatSOT" width="100%">
</p>

<p align="justify">Tracking examples on SatSOT sequences, car_51, car_29, car_46, train_05, and train_19 from top to bottom. Each zoom window shows the region around the target and the box of Cairn, and yellow numbers give the frame indices.</p>

<p align="center">
  <img src="figure/qualitative_sv248s_ootb.jpg" alt="Tracking examples on SV248S and OOTB" width="100%">
</p>

<p align="justify">Tracking examples on SV248S (06_000016 and 02_000018) and OOTB (ship_22, train_9, and plane_16) from top to bottom. The OOTB ground truths are oriented boxes, and yellow numbers give the frame indices.</p>

## Acknowledgements

<p align="justify"><b>Compared trackers.</b> We thank the authors of the trackers compared in this work. The generic video trackers are DaSiamRPN, OSTrack, SeqTrack, ODTrack, AQATrack, EVPTrack, HIPTrack, ARTrackV2, SSTrack, ORTrack, MPT, FARTrack, LETrack, UTPTrack, TGTrack, UETrack, and RELO. The satellite video trackers are CFME, CPKF, RAMC, DF, SiamMDM, SiamTM, DOCPF, TATrans, MACF, SiamS<sup>2</sup>F, SiamTITP, STAR, RDTracker, SPTrack, and SiamGM.</p>

<p align="justify"><b>Benchmarks.</b> We thank the creators of <a href="https://doi.org/10.1109/TGRS.2022.3140809">SatSOT</a>, <a href="https://github.com/xdai-dlgvv/SV248S">SV248S</a>, <a href="https://github.com/YZCU/OOTB">OOTB</a>, and <a href="https://doi.org/10.1109/TGRS.2023.3278075">SAT-MTB</a> for providing the benchmarks and their evaluation toolkits.</p>
