# Neural Architecture Search

Hardware-aware neural architecture search for optimizing models on specific accelerator constraints.

## Features

- **Search Space** — Flexible DAG-based search space definition
- **Hardware Constraints** — FLOPs, latency, memory aware
- **Multi-Objective** — Pareto-optimal architecture discovery
- **Transfer Learning** — Warm-start from supernet weights

## Results

Discovered architectures achieve:
- 2.3% top-1 accuracy improvement over EfficientNet-B0
- 15% lower latency on AMD MI300X
- 40% fewer parameters with comparable accuracy

## License

MIT License