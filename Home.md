Answer:

```python 
import networkx as nx
import igraph
import numpy as np
from scipy import sparse
​
​
def random_attack(g):
    g_damaged = g.copy()
    n_nodes = g.vcount()
    x, y = [0.0], [1.0]
    while g_damaged.vcount() > 0:
        nodes = g_damaged.vs.indices
        random_node = np.random.choice(nodes)
​
        g_damaged.delete_vertices([random_node])
​
        # Measure the connectivity by the fraction of nodes in the largest connected component
        memberships = g_damaged.connected_components().membership
        if len(memberships) == 0:
            x.append(1.0)
            y.append(0.0)
            continue
​
        connectivity = np.max(np.bincount(memberships)) / float(n_nodes)
​
        x.append(1.0 - g_damaged.vcount() / float(n_nodes))
        y.append(connectivity)
​
    return x, y
​
​
def degree_targeted_attack(g):
    g_damaged = g.copy()
    n_nodes = g.vcount()
    x, y = [0.0], [1.0]
    while g_damaged.vcount() > 0:
        nodes = g_damaged.vs.indices
        deg = g_damaged.degree()
        target_node = nodes[int(np.argmax(deg))]
        g_damaged.delete_vertices([target_node])
​
        # Measure the connectivity by the fraction of nodes in the largest connected component
        memberships = g_damaged.connected_components().membership
        if len(memberships) == 0:
            x.append(1.0)
            y.append(0.0)
            continue
​
        connectivity = np.max(np.bincount(memberships)) / float(n_nodes)
​
        x.append(1.0 - g_damaged.vcount() / float(n_nodes))
        y.append(connectivity)
    return x, y
​
​
def betweenness_targeted_attack(g):
    g_damaged = g.copy()
    n_nodes = g.vcount()
    x, y = [0.0], [1.0]
    while g_damaged.vcount() > 0:
        nodes = g_damaged.vs.indices
        bcentrality = g_damaged.betweenness()
        target_node = nodes[int(np.argmax(bcentrality))]
        g_damaged.delete_vertices([target_node])
​
        # Measure the connectivity by the fraction of nodes in the largest connected component
        memberships = g_damaged.connected_components().membership
        if len(memberships) == 0:
            x.append(1.0)
            y.append(0.0)
            continue
​
        connectivity = np.max(np.bincount(memberships)) / float(n_nodes)
​
        x.append(1.0 - g_damaged.vcount() / float(n_nodes))
        y.append(connectivity)
    return x, y

import networkx as nx
import igraph
import numpy as np
from scipy import sparse
​
​
def kcore_decomposition(g, k):
    g_core = g.copy()  # We keep the original network data
​
    # We want to keep the original node_id because igraph will assign a different
    # node id if we remove a node from it.
    g_core.vs["node_id"] = np.arange(g.vcount(), dtype=int)
​
    while True:
        # Find nodes in the network
        nodes_in_network = np.array(g_core.vs.indices)
​
        # Calculate the degree
        degree = np.array(g_core.degree())
​
        # Find nodes with degree $k$ or less
        nodes_to_remove = nodes_in_network[degree < k]
​
        # If there is no node to remove, then terminate the algorithm.
        if len(nodes_to_remove) == 0:
            break
​
        # Remove nodes
        g_core.delete_vertices(nodes_to_remove)
​
    # Get the node ids
    node_indices = g_core.vs()["node_id"]
```