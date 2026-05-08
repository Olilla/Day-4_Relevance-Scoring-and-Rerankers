# Lab Summary: Relevance Scoring and Rerankers

Reranking helped most when queries were broad or used general legal terminology 
that appeared across many chunks — for example, "obligations for high-risk AI systems" 
returned relevant but loosely ordered results with basic similarity search, while 
Cohere reranking pushed Article 16 (the most directly relevant chunk) to the top with 
a score of 0.9986. The improvement was also notable for queries mixing legal and ethical 
concepts, where basic retrieval sometimes returned tangentially related chunks from the 
wrong section of the document.

Reranking added less value when the query was very specific and similarity search already 
returned the right chunk first, or when all retrieved chunks were equally relevant 
(high-scoring across the board). In those cases, reranking reordered but did not 
meaningfully change the final answer.

Reranking is recommended when building RAG systems over long, dense legal or regulatory 
documents where many chunks share similar vocabulary but vary significantly in relevance, 
and when answer precision matters more than speed or cost. For simple factual queries over 
well-structured documents, basic similarity search may be sufficient.