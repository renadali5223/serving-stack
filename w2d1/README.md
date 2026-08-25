\# W2D1: First Contact



\## Model and GPU

\- Model: `Qwen/Qwen2.5-1.5B-Instruct`

\- GPU: `Tesla T4`

\- GPU memory: 16 GB



\## Prediction

Using the formula:

`memory ≈ number of parameters × bytes per parameter`



The model has approximately 1.5 billion parameters.



| dtype | Predicted weights |

|---|---:|

| fp16 | 3.0 GB |

| int8 | 1.5 GB |

| int4 | 0.75 GB |



\## Measured Results



| dtype | predicted GB | measured GB | observed bytes/param | tokens/s |

|---|---:|---:|---:|---:|

| fp16 | 3.0 | 3.29 | 2.19 | 30.5 |

| int8 | 1.5 | 1.87 | 1.25 | 4.0 |

| int4 | 0.75 | 1.24 | 0.83 | 13.3 |



\## Deliverables

\- `generate.py`

\- `results.json`

\- `README.md`

