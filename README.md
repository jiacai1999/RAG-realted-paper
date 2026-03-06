We propose FlexStructRAG, a flexible structure-aware RAG framework that supports multi-granular, query
adaptive retrieval over heterogeneous knowledge representations. FlexStructRAG jointly constructs
 (i) a knowledge graph for binary relations, (ii) a knowledge hypergraph for n-ary relations, and (iii)
structure-aware semantic clusters that aggregate relational evidence into document-grounded context
 units. To reduce semantic fragmentation induced by uniform chunking, we introduce dynamic partitioning and a truncated sliding-window extrac
tion mechanism that incorporates bounded contextual dependencies during knowledge construction. At inference time, FlexStructRAG enables entity-
, edge-, hyperedge-, and cluster-level retrieval, which can be flexibly combined to supply generation with relationally and contextually aligned ev
idence. 
