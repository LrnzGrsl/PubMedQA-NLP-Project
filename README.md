This NLP project was focused on medical question answering, utilizing the PubMedQA dataset.  

Exploratory Data & Semantic Clustering: We began with vocabulary extraction and trained a custom Word2Vec model, visualizing semantic relationships in 3D via t-SNE. We then compared TF-IDF and Word2Vec-based clustering (K-Means) and applied Latent Dirichlet Allocation (LDA) for topic modeling.  

Advanced Search Engine: We built an Information Retrieval pipeline using PyTerrier, evaluating BM25 and TF-IDF models. To boost retrieval accuracy, we implemented a robust re-ranking step utilizing an MS MARCO-trained CrossEncoder.  

Deep Learning Sequence Classification: To correctly classify medical contexts, we evaluated multiple architectures. While our Logistic Regression baseline struggled (24.18% accuracy), our sequence models excelled: an LSTM achieved 82.7%, and a fine-tuned TinyBERT model reached a peak of 83.22% accuracy. We also evaluated Zero-shot and Few-shot prompting paradigms with DeBERTa.  

Voice-Enabled Medical Chatbot: We culminated the project by developing a full RAG (Retrieval-Augmented Generation) application with a graphical interface. The system leverages OpenAI's Whisper for Speech-to-Text, Langchain and ChromaDB for document retrieval, FLAN-T5/GPT-2 for context-aware generation, and pyttsx3 for Text-to-Speech playback.

A Comprehensive Medical NLP Pipeline: Semantic Clustering, Information Retrieval, Transformers, GenAI and Voice-Enabled RAG Chatbots
