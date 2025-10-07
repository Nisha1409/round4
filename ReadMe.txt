Offline Chat-Reply Recommendation System
----------------------------------------

Project Overview:
This project predicts the next reply from User A in a two-person conversation when User B sends a message. 
It uses a Transformer-based model (GPT-2) fine-tuned on a single CSV dataset of conversation history.

Files in Submission Folder:
1. ChatRec_Model.ipynb  - Jupyter Notebook with preprocessing, training, and reply generation.
2. Model.joblib          - Trained GPT-2 model saved using joblib. (Generated after running notebook)
3. Report.pdf            - Project report explaining methodology, model choice, and evaluation.
4. ReadMe.txt            - Instructions for running the project.

Setup Instructions:
1. Install Python 3.10+ and Anaconda.
2. Create a new environment (recommended):
   conda create -n chatrec python=3.10
   conda activate chatrec
3. Install required libraries:
   conda install pandas numpy scikit-learn matplotlib nltk joblib
   conda install pytorch torchvision torchaudio cpuonly -c pytorch
   pip install transformers
4. Place your dataset at:
   C:/Users/Nisha/Desktop/Dataset/conversations.csv
5. Open ChatRec_Model.ipynb in Jupyter Notebook and run all cells.

Usage:
- After training, the model is saved as 'Model.joblib'.
- Use the `generate_reply()` function in the notebook to predict User A's reply:
    Example:
        generate_reply("Hello, how are you?", prev_context=["I am fine."])
