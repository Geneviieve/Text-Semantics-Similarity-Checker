# Semantic Text Similarity Checker
Unlike traditional keyword-based searches, this approach understands the contextual meaning of the text to provide a more accurate similarity score.

This project serves as a hands-on experiment using a powerful pre-trained model from the sentence-transformers library to solve a practical problem. It does not involve training a machine learning model from scratch.

## Use Case: Job Description to Resume Matching
The specific application demonstrated in this project is matching resumes (CVs) against a job description (JD). The goal is to quantify how well a candidate's resume aligns with the requirements of a job posting, going beyond simple keyword matching to understand the actual meaning and context.


## Process
The process for calculating the similarity score is as follows:

    - Text Extraction: Text is extracted from various file formats, including .docx for resumes and .txt for the job description.

    - Text Embedding (Vectorization):
        A pre-trained model from sentence-transformrs (all-MiniLM-L6-v2) is used to convert each document (the JD and each CV) into a high-dimensional numerical vector, also known as an embedding.
        This embedding captures the semantic meaning of the text. Documents with similar meanings will have vectors that are "closer" to each other in the vector space.

    - Similarity Calculation:
        Cosine Similarity is calculated between the job description's vector and each resume's vector.
        This metric measures the cosine of the angle between two vectors, which effectively quantifies their similarity in direction (meaning), regardless of their length (word count).
        The resulting score is converted to a percentage representing the match score.
        
## Tools Used
- Python
- sentence-transformers: for text embeddings
- scikit-learn: for cosine_similarity
- python-docx: for reading .docx files
- Jupyter Notebook as the working environment.
