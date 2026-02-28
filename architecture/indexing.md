flowchart TD

A[Screenshot Folder] --> B[PaddleOCR Hindi]
B --> C[Raw Extracted Text]

C --> D[Text Cleaner]
D --> E[Remove timestamps UI junk emojis]
E --> F[Normalize Devanagari spacing]

F --> G[Lyric Chunker 2 to 4 lines overlap]
G --> H[Create lyric segments]

H --> I[Embedding Model multilingual-e5-base]
I --> J[Vector Embeddings]

J --> K[FAISS Index Builder]
K --> L[(lyrics_index.faiss)]

L --> M[Metadata Store JSON]
