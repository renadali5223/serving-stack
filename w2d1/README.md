W2D1: First Contact

Loaded `Qwen/Qwen2.5-1.5B-Instruct` on a Tesla T4 at fp16, int8, and int4 
to check the "memory ≈ parameters × bytes" formula against reality. Every 
measured number came in higher than predicted (CUDA context, tokenizer, 
allocator overhead — none of that shows up in the raw formula). The bigger 
surprise was speed: fp16 was fastest, and int8 was actually the slowest of 
the three — slower than int4 — because bitsandbytes dequantizes on the fly 
during generation, trading speed for memory rather than saving both.

| dtype | predicted GB | measured GB | observed bytes/param | tokens/s |
|---|---:|---:|---:|---:|
| fp16 | 3.0 | 3.29 | 2.19 | 30.5 |
| int8 | 1.5 | 1.87 | 1.25 | 4.0 |
| int4 | 0.75 | 1.24 | 0.83 | 13.3 |

Files
- `generate.py` — loads the model at a given precision, reports tokens/sec
- `results.json` — measurements above, in the format the verifier checks
