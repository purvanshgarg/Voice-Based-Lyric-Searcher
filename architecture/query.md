flowchart TD

U[User speaks Hindi to Siri] --> V[Siri Speech to Text]

V --> W[Apple Shortcut]
W --> X[HTTP Request to Local FastAPI Server]

X --> Y[Query Preprocessor]
Y --> Z[Add 'query:' prefix for E5 model]

Z --> A1[Embedding Model multilingual-e5-base]
A1 --> B1[Query Vector]

B1 --> C1[FAISS Similarity Search Top-K]
C1 --> D1[Retrieve Matching Lyric Chunk]

D1 --> E1[Confidence Threshold Check]

E1 -->|Match Found| F1[Return Lyrics Text]
E1 -->|No Match| G1[Return "No suitable lyric found"]

F1 --> H1[Siri Text-to-Speech]
H1 --> I1[User hears the lyric]
