# kelompok_04
UAS_STD

https://github.com/shvnsyah/kelompok_04

import networkx as nx
from networkx.algorithms.community import louvain_communities

# Membuat graph
G = nx.Graph()

# Daftar hubungan antar node
edges = [
    ("Andi", "Budi"),
    ("Andi", "Citra"),
    ("Budi", "Citra"),
    ("Budi", "Dedi"),
    ("Citra", "Dedi"),
    ("Dedi", "Eko"),
    ("Eko", "Fajar"),
    ("Fajar", "Gita"),
    ("Gita", "Eko"),
    ("Hani", "Indra"),
    ("Hani", "Joko"),
    ("Indra", "Joko"),
    ("Joko", "Andi"),
    ("Gita", "Hani"),
    ("Fajar", "Indra")
]

G.add_edges_from(edges)

# Deteksi komunitas dengan Louvain
communities = louvain_communities(G)

# Output hasil
print("HASIL DETEKSI KOMUNITAS")
for i, com in enumerate(communities):
    print(f"Komunitas {i+1}: {list(com)}")
