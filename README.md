### Overview

We provide the implementation of Efficiently Learning Branching Networks for Multitask Algorithmic Reasoning on Graphs.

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

**Text-based datasets**

First make the folder for logs:

```
cd ./graph-algorithms
mkdir results
mkdir external_lightning_log
```

The tasks can be chosen from the combination of {bfs, bellman-ford, dijkstra, mst-prim}.

To fine-tune a model on the Text-Clrs benchmark, follow the script: 

```
python train_clrs_text.py --task_names "bfs" "dfs" "topological_sort" "articulation_points" "bridges" "strongly_connected_components" "mst_kruskal" "mst_prim" "dijkstra" "bellman_ford" 'dag_shortest_paths' "floyd_warshall" \
    --model_key "Qwen/Qwen3-1.7B" \
    --devices 1 --batch_size 4 --inference_batch_size 4 --max_length 632 --max_output_length 480 --train_lengths 10 --test_lengths 10 --generate_output --runs 1 --lr 2e-5 \
    --save_name clrs_all_algorithms --epochs 10 --precision "bf16-true" --train_lora --lora_rank 16 --lora_alpha 128 \
    --few_shot_k 0 --downsample_ratio 0.01 --minimum_samples 200 --minimum_samples_validation 50
```

To fine-tune a model on the GraphQA benchmark, follow the script: 

Before running the script, execute script under `./graph_tasks/` to generate data for GraphQA

```
python train.py --task_names 'edge_existence' 'node_degree' 'node_count' 'edge_count' 'connected_nodes' 'cycle_check' 'disconnected_nodes' 'reachability' 'shortest_path' 'maximum_flow' 'triangle_counting' 'node_classification'\
    --prompt_styles "zero_shot" "zero_shot" "zero_shot" "zero_shot" "zero_shot" "zero_shot" "zero_shot" "zero_shot" "zero_shot" "zero_shot" "zero_shot" "zero_shot"\
    --text_encoders "incident" "incident" "incident" "incident" "incident" "incident" "incident" "incident" "incident" "incident" "incident" "incident" \
    --model_key "meta-llama/Llama-3.2-1B" \
    --devices 1 --batch_size 8 --inference_batch_size 8 --max_length 512 --max_output_length 64 --generate_output --runs 2 --lr 5e-5 \
    --train_lora --lora_rank 16 --lora_alpha 128 \
    --save_name mtl --epochs 10 --precision "bf16-true" --write_results --downsample_ratio 0.1 --minimum_samples 1000
```
