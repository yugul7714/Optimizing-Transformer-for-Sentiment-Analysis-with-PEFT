## Adaptation of T5-Small for Sentiment Analysis Using PEFT


## AIM

Given a movie review, classify it as *positive* or *negative* using `t5-small` with different PEFT methods instead of full fine-tuning.

This project investigates various Parameter-Efficient Fine-Tuning (PEFT) methodologies for tailoring the t5-small model to perform sentiment analysis. The entire workflow was executed on Google Colab.

A comparative analysis was conducted on the following PEFT approaches:

- Prompt Tuning

- Adapter Layers

- LoRA (Low-Rank Adaptation)


The project utilizes the well-known IMDB Movie Reviews dataset, sourced directly from Hugging Face datasets.


|                | Batch Size | Trainable Param | %trainable | Test Acc. |
|----------------|------------|-----------------|------------|-----------|
| Prompt Tuning  | 48         | 10,240          | 0.0169%     | 70.27%    |
| Adapter Layers | 24         | 399,744         | 0.66%       | 90.56%    |
| LoRA           | 32         | 147,456         | 0.2431%     | 88.88%    |
