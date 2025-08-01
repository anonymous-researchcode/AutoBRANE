# CLRS-30
Code to reproduce our results on CLRS-30.

## Install
We recommend to use the package manager [`conda`](https://docs.conda.io/en/latest/). Once installed run

```bash
conda create -n towards-principled-gts python=3.10

conda activate towards-principled-gts
```
Install all dependencies via:
```bash
pip install -e .
```
## Configuration
By default, logging with `wandb` is disabled. To enable it set `--wandb_project` in the command line.  Optionally, set `--wandb_entity` and `--wandb_name` to configure your entity and run name, respectively.

## Experiments
To benchmark the edge transformer on e.g., Dijkstra, run

```bash
python -m clrs.examples.run --algorithms dijkstra
```

To run the multitask learning, following the script 

```
CUDA_VISIBLE_DEVICES=0 python -m clrs.examples.run \
    --algorithms "bfs","dfs","bellman_ford","dijkstra","mst_kruskal","mst_prim"\
    --use_projection --projection_dim 16 --processor_type "triplet_mpnn" --num_layers 5 --runs 1
```

To run branching networks, following the format of tree_structure to define the tree and run the folloing script

```
python -m clrs.examples.run --algorithms "bfs","dfs","topological_sort","articulation_points","bridges","strongly_connected_components","mst_kruskal","mst_prim","dijkstra","bellman_ford",'dag_shortest_paths',"floyd_warshall" --use_branching_structure --branching_structure_dir "example_tree_structure" --processor_type branching_edge_t
```

