# 😀 Sentence Sentimental Analysis 😞

## 📊 Project Overview

The project is simply about analysing the sentimental meaning of sentences, which are defined to be either positive or negative. In our case, we will make use of Large Language Models (LLM) and fine-tune them based on the data provided, utilising Parameter-Efficient Fine-Tuning (PEFT) methods, in this case Low Rank Adaption (LoRA) and Quantisation to train our models in a faster way.

## 👨‍💻 Project Tech Stack

Programming Language: Python

Libraries & Dependencies: `transformers`, `peft`, `bitsandbytes`, `torch`, `torchvision`, `torchaudio`, `accelerate`, `seaborn`, `matplotlib`, `scikit-learn`, `numpy`, `pandas` (Can be found in the `requirements.txt` file)

Others: Hugging Face

## 📝 Brief Summary of Models Tested

The details and results of the various models tested are below:

| Base Model                       | Epochs | Precision | Accuracy | Remarks                             | Model Link\*                                                                                                                                                   |
| -------------------------------- | ------ | --------- | -------- | ----------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `google-bert/bert-base-uncased`  | 20     | 0.91      | 0.88     |                                     | [https://huggingface.co/OwenTanKL/bert-base-uncased-finetuned-sa-20epochs](https://huggingface.co/OwenTanKL/bert-base-uncased-finetuned-sa-20epochs)           |
| `google-bert/bert-large-uncased` | 20     | 0.91      | 0.88     | Trained using LoRA and Quantisation | [https://huggingface.co/OwenTanKL/bert-large-uncased-finetunedlora-sa-20epochs](https://huggingface.co/OwenTanKL/bert-large-uncased-finetunedlora-sa-20epochs) |
|                                  |        |           |          |                                     |                                                                                                                                                                |

\*As Github is unable to accomodate our model files due to the file size capacity, I have uploaded them onto my Hugging Face account instead. Hence, the importing of the model will have to be done differently if you would like to try it out yourself! :D

## Project Instructions

### Set-up

You should install the necessary requirements by doing:

```powershell
pip install -r requirements.txt
```

### Execution

For ingestion of input data into the respective training, validation and testing data sets, you can run the following:

```powershell
python -m scripts.data_ingestion
```

For the fine-tuning of the models, you can also run the script found in `scripts/model_fine_tuning.py` by doing:

```powershell
python -m scripts.model_fine_tuning
```

Apart from the above, you can also refer to the notebook in `src.notebooks.main.ipynb` for the entire workflow.
