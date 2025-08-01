### Overview

We provide the implementation of Learning Branching Networks for Multitask Algorithmic Reasoning on Graphs.

### Requirements

We list the package requirements under each folder. Install related packages within each corresponding folder based on the following:

```
pip install -r requirements.txt
```

### Experiments

**CLRS**

Compute gradients:

```
python -m clrs.examples.fast_estimation_compute_gradients --algorithms dijkstra
```

Compute estimated outputs:

```
python -m clrs.examples.fast_estimation_compute_outputs --algorithms dijkstra
```

**CLRS-Text**

First make the folder for logs:

```
cd ./graph-algorithms
mkdir results
mkdir external_lightning_log
```

The tasks can be chosen from the combination of {bfs, bellman-ford, dijkstra, mst-prim}.

Train an AutoBRANE GNN:

```
python train_clrs_text.py --task_names strongly_connected_components \
    --model_key "meta-llama/Llama-3.1-8B" \
    --batch_size 4 --inference_batch_size 4 --max_length 32 --max_output_length 256 --generate_output \
    --save_name test_pretraining_cross_attn --epochs 10 --use_graph_llama \
    --few_shot_k 0 --downsample_ratio 0.05 --minimum_samples 1000 --minimum_samples_validation 100 --train_lengths 15 --test_lengths 15 \
    --only_train_graph 
```

Train a Llama-3-8B base on the pre-trained AutoBRANE GNN:

```
python train_clrs_text.py --task_names strongly_connected_components \
    --model_key "meta-llama/Llama-3.1-8B" \
    --batch_size 4 --inference_batch_size 4 --max_length 32 --max_output_length 256 --generate_output \
    --save_name test_pretraining_cross_attn --epochs 10 --use_graph_llama \
    --few_shot_k 0 --downsample_ratio 0.05 --minimum_samples 1000 --minimum_samples_validation 100 --train_lengths 15 --test_lengths 15 \
    --load_model_dir MODEL_FILE 
```
