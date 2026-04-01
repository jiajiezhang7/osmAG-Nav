# osmAG-Nav: A Hierarchical Semantic Topometric Navigation Stack for Robust Lifelong Indoor Autonomy

This repository hosts the project page for the osmAG-Nav paper.

**[Paper](./static/papers/osmag-nav-arxiv-2603.28271.pdf)** | **[arXiv](https://arxiv.org/abs/2603.28271)** | **[Code](https://github.com/jiajiezhang7/osmAG-Nav)**

## Abstract

The deployment of mobile robots in large-scale, multi-floor environments demands navigation systems that achieve spatial scalability without compromising local kinematic precision. Traditional navigation stacks, predominantly reliant on monolithic occupancy grid maps, face severe bottlenecks in storage efficiency, cross-floor reasoning, and long-horizon planning.

To address these systemic limitations, this paper presents **osmAG-Nav**, a complete, open-source navigation stack for ROS2 built upon the hierarchical semantic topometric **OpenStreetMap Area Graph (osmAG)** map standard. The system follows a "System of Systems" architecture that decouples global topological reasoning from local metric execution. Extensive experiments on a real-world multi-story indoor-outdoor campus (>11,025 m^2) show that, on the comparable same-floor benchmark subset, osmAG-Nav delivers up to 7816x lower planning latency than a grid-based baseline on long routes while maintaining low path-length overhead and lifelong localization stability.

## Citation

```bibtex
@misc{zhang2026osmagnavhierarchicalsemantictopometric,
  title={osmAG-Nav: A Hierarchical Semantic Topometric Navigation Stack for Robust Lifelong Indoor Autonomy},
  author={Yongqi Zhang and Jiajie Zhang and Chengqian Li and Fujing Xie and Sören Schwertfeger},
  year={2026},
  eprint={2603.28271},
  archivePrefix={arXiv},
  primaryClass={cs.RO},
  url={https://arxiv.org/abs/2603.28271},
}
```
