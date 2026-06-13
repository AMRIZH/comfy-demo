Here is the comprehensive specification and pricing table for the GPU tiers currently available in Google Colab.

### Google Colab GPU Specifications & Pricing

| GPU Tier | GPU VRAM | System RAM | CPU Cores (vCPU) | Typical Disk Storage | Est. CU / Hour | Est. Cost / Hour |
| --- | --- | --- | --- | --- | --- | --- |
| **H100** | 80 GB HBM3 | ~125 GB | 16 | ~225 GB | ~18.02 | ~$1.80 |
| **G4 (RTX PRO 6000)** | 96 GB GDDR6 | ~128 GB | 16 | ~166 GB - 225 GB | ~6.71 | ~$0.67 |
| **A100 (Standard)** | 40 GB HBM2e | ~85 GB | 12 | ~166 GB | ~5.37 | ~$0.54 |
| **A100 (High-RAM)** | 80 GB HBM2e | ~170 GB | 24 | ~225 GB | ~13.0 - 15.0 | ~$1.30 - $1.50 |
| **L4** | 24 GB GDDR6 | ~32 - 53 GB | 8 | ~78 GB - 166 GB | ~1.70 - 2.50 | ~$0.17 - $0.25 |

---

### Hardware & Configuration Notes

* **VRAM & Memory Bandwidth:** * **H100 & A100** utilize HBM (High Bandwidth Memory), providing the massive memory bandwidth necessary for large-scale LLM training and heavy tensor operations.
* **G4 (Blackwell Server Edition)** uses GDDR6 but compensates with an enormous **96 GB VRAM** capacity. This makes it an incredibly cost-effective "sweet spot" if your primary bottleneck is loading large model weights (like heavy fine-tunes or high-context inference) without hitting Out-Of-Memory (OOM) errors.


* **System RAM & Storage Behavior:** Google Colab provisions System RAM and Disk Storage dynamically depending on the backend container. Storage typically starts at 78 GB for basic runtimes and automatically mounts larger persistent disks (166 GB to over 225 GB) when you connect to premium tiers or select a "High-RAM" runtime shape.
* **Cost Calculation:** The USD pricing is estimated based on the standard *Pay As You Go* rate, where a top-up of 100 Compute Units (CU) costs $9.99 (making 1 CU ≈ **$0.10**). Keep in mind that Colab burns CUs actively as long as the runtime is alive, including during setup and idle times.