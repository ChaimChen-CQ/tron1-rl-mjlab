# tron1-rl-mjlab

## Installation

```shell
uv sync
```

## Usage

### Training

```shell
uv run python scripts/rsl_rl/train.py Mjlab-WF-Tron
```

### Training with env. number & iteration number
uv run python ./scripts/rsl_rl/train.py Mjlab-WF-Tron\
  --env.scene.num-envs=2048 \
  --agent.max-iterations=2000


### From checkpoint

unset CUDA_VISIBLE_DEVICES
uv run python ./scripts/rsl_rl/train.py Mjlab-WF-Tron \
  --gpu-ids='[0]' \
  --env.scene.num-envs=1024 \
  --agent.resume=True \
  --agent.load-run='^2026-04-18_18-10-36$' \
  --agent.load-checkpoint='^model_2600\.pt$' \
  --agent.max-iterations=7400

### Evaluation

```shell
uv run python scripts/rsl_rl/play.py Mjlab-WF-Tron \
  --checkpoint-file /home/chaim/tron1-rl-mjlab/logs/rsl_rl/wf_tron/2026-04-18_18-16-24/model_9999.pt \
  --viewer viser  --export-onnx True
```

uv run python scripts/rsl_rl/play.py Mjlab-WF-Tron \
  --checkpoint-file /home/chaim/tron1-rl-mjlab/logs/rsl_rl/wf_tron/2026-04-18_16-19-27/model_1999.pt \
  --viewer viser ### or native

