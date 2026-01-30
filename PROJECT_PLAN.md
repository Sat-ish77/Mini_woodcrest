# PropertyAI - Full Project Plan & Technical Research

## Document Purpose

This document serves as the team's reference for the kickoff meeting and Sprint Zero
deliverables. It covers deployment strategy (cloud vs. on-prem vs. hybrid), model
selection, cost analysis, OCR options, and sprint planning.

---

## Table of Contents

1. [Meeting Debrief (Jan 29, 2026)](#1-meeting-debrief-jan-29-2026)
2. [The Core Misunderstanding: RAG vs. Training](#2-the-core-misunderstanding-rag-vs-training)
3. [Deployment Options Explained](#3-deployment-options-explained)
4. [Three Model Comparison](#4-three-model-comparison)
5. [OCR Solutions for On-Prem](#5-ocr-solutions-for-on-prem)
6. [Embedding Models for On-Prem](#6-embedding-models-for-on-prem)
7. [Hardware Requirements](#7-hardware-requirements)
8. [Cost Analysis: All Three Approaches](#8-cost-analysis-all-three-approaches)
9. [5-7 TB Data: What It Actually Means](#9-5-7-tb-data-what-it-actually-means)
10. [Revised Sprint Plan](#10-revised-sprint-plan)
11. [What Exists Today (Current Prototype)](#11-what-exists-today-current-prototype)
12. [Architecture: Current vs. Target](#12-architecture-current-vs-target)
13. [Key Decisions Needed](#13-key-decisions-needed)

---

## 1. Meeting Debrief (Jan 29, 2026)

### What the Client Actually Wants

The client's core requirement, clarified in the kickoff meeting, fundamentally changes
the architecture from our original plan:

- **They do NOT want to pay ongoing token fees.** No per-query costs to OpenAI, Google,
  or any cloud AI provider in production.
- **Development can happen on the cloud** (GCP), but the **final product must run
  on-premises** with no recurring AI costs.
- **They want an open-source model** that can be downloaded and run locally.
- **Data is sensitive** (5-7 TB, includes PII). NDAs required. Security is a top priority.
- **Two LLM teams** are working independently on this problem. Each must produce a
  distinct approach.
- **Success metrics are defined:**
  - 50% reduction in time to answer common property questions
  - 95%+ accuracy in document-to-property association
  - Zero confirmed hallucinated numeric values in production

### Did We Say the Right Things?

**Yes, the questions asked were appropriate.** Specifically:

- Asking about cloud-to-on-prem transition was exactly the right question. This is the
  single most important architectural decision and it came up naturally.
- Clarifying Sprint Zero scope (charter + scope only) was correct and showed
  understanding of the process.
- Asking about success metric changes during PRD revision was a good governance question.

**What we should also ask in the next meeting:**

- "What is the expected concurrent user count?" (affects hardware sizing)
- "Do you have existing GPU hardware, or is this a new purchase?"
- "What is the acceptable response latency for a query?" (2 seconds? 10 seconds? 30?)
- "Is the 5-7 TB mostly scanned documents or digital-native PDFs?" (affects OCR load)
- "Do you want the system to learn from corrections (feedback loop)?"

---

## 2. The Core Misunderstanding: RAG vs. Training

This is the most important concept for the team and the client to understand.

### What "Training" Means (and Why We Are NOT Doing It)

| Term | What It Means | Cost | Do We Need It? |
|------|---------------|------|----------------|
| **Pre-training** | Building a model from scratch on trillions of words. This is what OpenAI/Google/Meta do. | $10M - $100M+ | Absolutely not |
| **Fine-tuning** | Taking an existing model and teaching it new behavior on your specific data. | $500 - $50,000 depending on data size | Probably not for RAG |
| **RAG (what we do)** | Using an existing model as-is. We feed it relevant documents at query time and it answers based on those documents. | Cost of running the model (cloud tokens or local hardware) | Yes, this is our approach |

### How RAG Works (No "Training" Needed)

```
1. SETUP PHASE (one-time):
   - Download an open-source model (free)
   - Process all 5-7 TB of documents:
     - Extract text (OCR if scanned)
     - Split into chunks
     - Generate embeddings (vector representations)
     - Store in PostgreSQL with pgvector

2. QUERY PHASE (every question):
   - User asks: "What's the HVAC warranty for Suite 127?"
   - System converts question to embedding
   - Finds most similar document chunks in the database
   - Feeds those chunks + question to the LLM
   - LLM generates answer based on the provided context
   - No "training" happens. The model just reads and answers.
```

**Key insight for the client:** We are NOT training a model on their data. We are
building a search + answer system that uses their data at query time. The model itself
is pre-trained by Google/Meta/Mistral and we use it as-is.

This means:
- **No training costs** (we don't train anything)
- **No fine-tuning costs** (we don't modify the model)
- **The only compute cost is:** generating embeddings (one-time) + answering queries (ongoing)
- **On-prem means:** that ongoing query cost is just electricity, not API fees

---

## 3. Deployment Options Explained

### Option A: Cloud Only

```
User Browser
    |
    v
[Cloud Run - GCP]  <-- App server
    |
    +---> [Cloud SQL + pgvector] <-- Database + vector search
    +---> [Cloud Storage] <-- Document files
    +---> [Vertex AI / Gemini API] <-- AI queries (PAY PER TOKEN)
    +---> [Document AI] <-- OCR (PAY PER PAGE)
```

**How it works:** Everything runs on Google Cloud. Every AI query costs money
(tokens). Every OCR page costs money.

**Pros:**
- Fastest to set up and develop
- No hardware to buy or maintain
- Automatic scaling
- Always have access to the latest models
- Easy for a distributed team to access

**Cons:**
- Ongoing monthly costs that scale with usage ($200-500+/month in production)
- Data lives on Google's servers (security concern for client)
- Vendor lock-in to GCP services
- **Client explicitly does not want this for production**

**When to use:** Development and testing phase only.

---

### Option B: On-Premises Only

```
User Browser (internal network)
    |
    v
[On-Prem Server]
    |
    +---> [PostgreSQL + pgvector] <-- Installed locally
    +---> [Local filesystem / NAS] <-- Document files
    +---> [Ollama / vLLM running Llama/Gemma] <-- Local AI (FREE)
    +---> [Surya / PaddleOCR] <-- Local OCR (FREE)
```

**How it works:** Buy a server with GPU(s). Install everything locally.
Download the open-source model. All processing happens on this server.
Zero API calls. Zero ongoing AI costs.

**Pros:**
- No recurring AI/cloud costs after setup
- Complete data privacy (nothing leaves the building)
- Full control over the system
- Predictable costs (just electricity)
- **This is what the client wants for production**

**Cons:**
- High upfront hardware cost ($8,000 - $25,000+)
- Slower development (need hardware before you can test)
- Limited by hardware (can't easily scale up)
- Team needs to manage the server (updates, backups, hardware failures)
- Harder for distributed development team to access during development
- Model quality limited by what the hardware can run

**When to use:** Production deployment.

---

### Option C: Hybrid (Develop on Cloud, Deploy On-Prem) -- RECOMMENDED

```
DEVELOPMENT PHASE:                    PRODUCTION PHASE:

User Browser                          User Browser (internal network)
    |                                     |
    v                                     v
[Cloud Run - GCP]                     [On-Prem Server]
    |                                     |
    +-> [Cloud SQL]                       +-> [Local PostgreSQL]
    +-> [GCS]                             +-> [Local storage]
    +-> [Gemini API / OpenAI]             +-> [Ollama + Llama/Gemma]  FREE
    +-> [Document AI]                     +-> [Surya/PaddleOCR]       FREE

Monthly cost: $100-300                Monthly cost: ~$50 electricity
Duration: 6-8 months                  Duration: Permanent
```

**How it works:**

1. **Develop on GCP** using cloud APIs for speed. This lets the team work
   without waiting for hardware procurement.

2. **Build with abstraction layers.** Design the code so the LLM, embedding
   model, and OCR are swappable backends:

   ```python
   # Abstract interface (simplified example)
   class LLMProvider:
       def generate(self, prompt: str) -> str: ...

   class OpenAIProvider(LLMProvider):    # Used during development
       def generate(self, prompt): return openai.chat(prompt)

   class OllamaProvider(LLMProvider):    # Used in production
       def generate(self, prompt): return ollama.generate(prompt)
   ```

3. **When ready for production**, swap cloud providers for local ones:
   - OpenAI/Gemini API -> Ollama running Llama 3.3 or Gemma 3
   - OpenAI embeddings -> Local BGE or nomic-embed model
   - Google Document AI -> Surya or PaddleOCR
   - Cloud SQL -> Local PostgreSQL
   - GCS -> Local filesystem

4. **Deploy to on-prem server.** Same application code, different backend
   configuration. Switch via environment variables or config file.

**Pros:**
- Fastest development (cloud APIs, no hardware delays)
- Cheapest production (no ongoing AI fees)
- Team can develop from anywhere during development phase
- Can validate architecture before committing to hardware purchase
- Informed hardware purchase (know exactly what you need after development)
- **Best of both worlds**

**Cons:**
- Need to plan for portability from Day 1 (abstraction layers)
- Some differences between cloud and local model behavior
- Need to test on both environments before production

**This is the recommended approach** because it aligns with:
- The client's requirement for no ongoing costs
- The academic timeline (develop in semester 1, harden in semester 2)
- The team's ability to work remotely during development
- Practical constraints (NDAs and hardware procurement take time)

---

## 4. Three Model Comparison

These are the three open-source models the team should research, as requested
by the client. All three can be downloaded for free and run locally.

### Model 1: Meta Llama 3.3 / 3.2

| Attribute | Details |
|-----------|---------|
| **Developer** | Meta (Facebook) |
| **Latest version** | Llama 3.3 (text), Llama 3.2 (multimodal) |
| **Sizes available** | 1B, 3B, 8B, 11B (vision), 70B, 90B (vision) |
| **Recommended size** | 70B for best quality, 8B for budget hardware |
| **License** | Llama 3 Community License (free for companies with <700M MAU) |
| **Vision/OCR** | Llama 3.2 11B and 90B have vision capabilities (can read images/docs) |
| **Context window** | 128K tokens (~100 pages of text) |
| **Hardware needed** | 8B: 1x RTX 4090 (24GB). 70B: 2-4x RTX 4090 or 1x A100 80GB |
| **Run locally with** | Ollama, vLLM, llama.cpp, HuggingFace Transformers |

**Strengths:**
- Best overall quality among open-source models at every size class
- Largest community and ecosystem (most tutorials, tools, benchmarks)
- Llama 3.2 Vision can directly read images/scanned documents (built-in OCR)
- 128K context window is large enough for entire lease documents
- Excellent at following instructions and citing sources
- Proven in production at many companies

**Weaknesses:**
- 70B model requires significant GPU memory (needs high-end hardware)
- License restricts companies with 700M+ monthly active users (not an issue here)
- Vision models (11B, 90B) need more VRAM than text-only counterparts
- Meta's support is community-driven, not enterprise support

**Best for this project if:** Budget allows for mid-range hardware ($15K-25K server
with 2+ GPUs). The 70B text model gives the best answers, and the 11B vision model
adds built-in OCR capability.

---

### Model 2: Google Gemma 3

| Attribute | Details |
|-----------|---------|
| **Developer** | Google DeepMind |
| **Latest version** | Gemma 3 (released March 2025) |
| **Sizes available** | 1B, 4B, 12B, 27B |
| **Recommended size** | 27B for best quality, 12B for budget hardware |
| **License** | Gemma license (free for most commercial use) |
| **Vision/OCR** | Gemma 3 4B/12B/27B have multimodal vision capabilities |
| **Context window** | 128K tokens |
| **Hardware needed** | 12B: 1x RTX 4090 (24GB). 27B: 1x RTX 4090 (quantized) or A6000 |
| **Run locally with** | Ollama, vLLM, HuggingFace Transformers |

**Strengths:**
- Google-backed, aligns with the client's existing Google ecosystem
- Gemma 3 has built-in vision (can read images/scanned documents)
- 27B model fits on a single GPU (more affordable hardware than Llama 70B)
- Good performance for its size (competitive with larger models)
- 128K context window matches Llama
- Works well with Google tools (Workspace, Drive)

**Weaknesses:**
- Smaller community than Llama (fewer tutorials and third-party tools)
- 27B parameter ceiling means it cannot match Llama 70B quality
- Gemma license is more restrictive than Apache 2.0
- Newer model, less battle-tested in production environments
- Google may deprecate or change direction (Gemma 1 -> 2 -> 3 in rapid succession)

**Best for this project if:** The client values Google ecosystem alignment and wants
a single-GPU solution. The 27B model is a sweet spot between quality and hardware
cost. Good compromise option.

---

### Model 3: Mistral / Mixtral (Mistral AI)

| Attribute | Details |
|-----------|---------|
| **Developer** | Mistral AI (French company) |
| **Latest version** | Mistral Small 3.1 (2025), Mixtral 8x7B |
| **Sizes available** | 7B (Mistral), 8x7B MoE (Mixtral), 24B (Mistral Small 3.1) |
| **Recommended size** | Mistral Small 3.1 24B or Mixtral 8x7B |
| **License** | Apache 2.0 (fully open, no restrictions) |
| **Vision/OCR** | Mistral Small 3.1 has vision capabilities |
| **Context window** | 32K-128K tokens (varies by model) |
| **Hardware needed** | 7B: 1x RTX 4090. Mixtral 8x7B: 2x RTX 4090. Small 3.1: 1x RTX 4090 (quantized) |
| **Run locally with** | Ollama, vLLM, HuggingFace Transformers |

**Strengths:**
- Apache 2.0 license (most permissive, zero commercial restrictions)
- Mixture of Experts (MoE) architecture in Mixtral: acts like a 47B model but only
  uses 12.9B parameters per query (faster inference, less power)
- Very efficient: fast responses with lower hardware utilization
- Mistral Small 3.1 has vision capabilities
- Strong multilingual support
- Good instruction-following ability

**Weaknesses:**
- Smaller company than Meta/Google (potential longevity concern)
- Community is smaller than Llama's
- Raw quality slightly behind Llama 3.3 70B on most benchmarks
- MoE architecture needs more total VRAM (even though active parameters are fewer)
- Less documentation and fewer production case studies

**Best for this project if:** The team prioritizes Apache 2.0 licensing (no
restrictions at all) and wants efficient inference (faster responses on lower
hardware). Good if budget is constrained.

---

### Head-to-Head Comparison

| Criteria | Llama 3.3/3.2 | Gemma 3 | Mistral/Mixtral |
|----------|---------------|---------|-----------------|
| **Raw quality (text)** | Best (70B) | Good (27B) | Good (24B/8x7B) |
| **Vision/OCR built-in** | Yes (3.2 11B/90B) | Yes (3 4B/12B/27B) | Yes (Small 3.1) |
| **License freedom** | Restricted (700M MAU cap) | Restricted (Gemma terms) | Apache 2.0 (fully open) |
| **Min GPU for good quality** | 1x 24GB (8B) or 2x 24GB (70B) | 1x 24GB (27B) | 1x 24GB (7B/24B) |
| **Community/ecosystem** | Largest | Medium | Smaller |
| **Google ecosystem fit** | Neutral | Best | Neutral |
| **Inference speed** | Good | Good | Best (MoE) |
| **Context window** | 128K | 128K | 32K-128K |
| **Production readiness** | Most proven | Less proven | Moderately proven |

### Recommendation

**Primary choice: Llama 3.3 70B (text) + Llama 3.2 11B Vision (OCR)**
- Best quality answers for property management queries
- Vision model provides built-in OCR
- Largest community for troubleshooting
- Requires mid-range hardware (~$15K-25K server)

**Budget alternative: Gemma 3 27B**
- Good quality on single GPU
- Google ecosystem alignment
- Lower hardware requirement (~$8K-12K server)
- Built-in vision for OCR

**If licensing is a concern: Mistral Small 3.1 24B**
- Apache 2.0 means zero legal questions
- Fast inference
- Single GPU capable
- Vision support

---

## 5. OCR Solutions for On-Prem

Since the client wants no cloud fees, we cannot use Google Document AI in production.
Here are the free, open-source OCR alternatives:

### Option 1: Surya (Recommended)

- **What:** State-of-the-art open-source OCR and document understanding
- **License:** GPL-3.0
- **Quality:** Excellent, competitive with commercial OCR
- **Features:** Text detection, text recognition, layout analysis, table detection
- **Languages:** 90+ languages
- **Hardware:** Runs on GPU (much faster) or CPU (slower but works)
- **Install:** `pip install surya-ocr`
- **Best for:** High-quality OCR on diverse document types

### Option 2: PaddleOCR

- **What:** Baidu's open-source OCR toolkit
- **License:** Apache 2.0
- **Quality:** Very good, especially for structured documents
- **Features:** Text detection, recognition, layout analysis, table recognition
- **Languages:** 80+ languages
- **Hardware:** GPU recommended, CPU possible
- **Install:** `pip install paddleocr paddlepaddle`
- **Best for:** Structured documents (invoices, forms, tables)

### Option 3: Tesseract + DocTR

- **What:** Tesseract is Google's legacy OCR engine; DocTR wraps it with deep learning
- **License:** Apache 2.0
- **Quality:** Tesseract alone is moderate; DocTR improves it significantly
- **Features:** Basic OCR (Tesseract) or full document understanding (DocTR)
- **Hardware:** CPU-friendly
- **Install:** `apt install tesseract-ocr && pip install python-doctr`
- **Best for:** Budget hardware or CPU-only setups

### Option 4: Use Vision LLM as OCR (Llama 3.2 Vision / Gemma 3)

- **What:** The same LLM that answers questions can also read images
- **License:** Same as the model
- **Quality:** Good for general documents, less precise than dedicated OCR for tables
- **Features:** Can read and understand document images directly
- **Hardware:** Same GPU as your LLM
- **Install:** Already part of your model setup
- **Best for:** Simple documents, or as a fallback for complex documents

### Recommendation

Use a **two-tier approach:**
1. **Primary:** Surya or PaddleOCR for high-quality text extraction from scanned docs
2. **Fallback:** Vision LLM (Llama 3.2 / Gemma 3) for documents that OCR struggles with
3. **Always try** PyPDF2 first (free, fast) for digital-native PDFs

```
Document arrives
    |
    v
[Try PyPDF2 text extraction]
    |
    +--> Got clean text? --> Use it (no OCR needed)
    |
    +--> No text / gibberish?
            |
            v
         [Run Surya/PaddleOCR]
            |
            +--> Got clean text? --> Use it
            |
            +--> Still bad? --> [Run Vision LLM on image]
                                    |
                                    v
                                Use that text
```

---

## 6. Embedding Models for On-Prem

Instead of OpenAI's `text-embedding-3-small` ($0.02 per 1M tokens), use free local
embedding models:

| Model | Dimensions | Quality | Speed | Size |
|-------|-----------|---------|-------|------|
| **BGE-large-en-v1.5** | 1024 | Excellent | Fast on GPU | 1.3 GB |
| **nomic-embed-text-v1.5** | 768 | Very good | Fast | 550 MB |
| **all-MiniLM-L6-v2** | 384 | Good | Very fast (runs on CPU) | 80 MB |
| **mxbai-embed-large-v1** | 1024 | Excellent | Fast on GPU | 1.3 GB |
| **gte-large-en-v1.5** | 1024 | Excellent | Fast on GPU | 1.3 GB |

**Recommendation:** `BGE-large-en-v1.5` or `nomic-embed-text-v1.5`
- Both are free, run locally, and produce high-quality embeddings
- Use via `sentence-transformers` library or Ollama
- One-time embedding generation for all documents (a few days of processing for 5-7 TB)

**Important:** Whatever embedding model you choose for production, you must use the
**same model** for both document embeddings and query embeddings. If you switch models,
you must re-embed all documents. Plan for this.

---

## 7. Hardware Requirements

### For the Recommended Model (Llama 3.3 70B + Llama 3.2 11B Vision)

#### Mid-Range Server ($15,000 - $25,000)

| Component | Specification | Est. Cost |
|-----------|--------------|-----------|
| **GPUs** | 2x NVIDIA RTX 4090 (24GB VRAM each, 48GB total) | $4,000 - $5,000 |
| **CPU** | AMD EPYC 7313 or Intel Xeon w5-2465X (16+ cores) | $800 - $1,500 |
| **RAM** | 128GB DDR5 ECC | $400 - $600 |
| **Storage (OS + Models)** | 2TB NVMe SSD | $150 - $200 |
| **Storage (Data)** | 8TB NVMe SSD or 12TB HDD RAID | $500 - $1,200 |
| **PSU** | 1600W Platinum (for dual GPUs) | $300 - $400 |
| **Chassis** | Tower server or 4U rackmount | $300 - $800 |
| **Networking** | 10GbE NIC | $50 - $100 |
| **Cooling** | Adequate GPU cooling solution | $100 - $300 |
| **Total** | | **$6,600 - $10,100** (DIY) or **$15,000 - $25,000** (pre-built server) |

Can run: Llama 3.3 70B (4-bit quantized), Llama 3.2 11B Vision, embedding model,
OCR, and PostgreSQL all on the same machine.

#### Budget Server ($5,000 - $10,000)

| Component | Specification | Est. Cost |
|-----------|--------------|-----------|
| **GPU** | 1x NVIDIA RTX 4090 (24GB VRAM) | $2,000 - $2,500 |
| **CPU** | AMD Ryzen 9 7950X or similar (16 cores) | $500 - $700 |
| **RAM** | 64GB DDR5 | $200 - $300 |
| **Storage** | 2TB NVMe + 8TB HDD | $400 - $600 |
| **PSU** | 1000W Gold | $150 - $200 |
| **Total** | | **$3,250 - $4,300** (DIY) or **$5,000 - $10,000** (pre-built) |

Can run: Gemma 3 27B or Llama 3.3 8B (full precision) or Llama 3.3 70B (heavily
quantized, lower quality). Adequate for a good RAG system but not top-tier quality.

#### Enterprise Server ($40,000 - $80,000)

| Component | Specification | Est. Cost |
|-----------|--------------|-----------|
| **GPUs** | 2x NVIDIA A100 (80GB each) or 1x H100 | $20,000 - $40,000 |
| **CPU** | Dual AMD EPYC or Intel Xeon | $3,000 - $6,000 |
| **RAM** | 256GB+ DDR5 ECC | $1,000 - $2,000 |
| **Storage** | 4TB NVMe + 20TB enterprise SSD RAID | $2,000 - $5,000 |
| **Total** | | **$40,000 - $80,000** |

Overkill for this use case. Only consider if the client plans to scale to dozens of
properties with hundreds of concurrent users.

---

## 8. Cost Analysis: All Three Approaches

### Assumptions
- Development phase: 8 months (2 semesters)
- 5-7 TB of documents
- 10-50 concurrent users in production
- 100-500 queries per day in production

### Option A: Cloud Only (5-Year TCO)

| Cost Category | Year 1 | Year 2-5 (each) | 5-Year Total |
|---------------|--------|------------------|--------------|
| Cloud SQL (PostgreSQL) | $360-600 | $360-600 | $1,800-3,000 |
| Cloud Storage (6 TB) | $1,440 | $1,440 | $7,200 |
| Cloud Run (app hosting) | $240-600 | $240-600 | $1,200-3,000 |
| Vertex AI / OpenAI (queries) | $2,400-6,000 | $2,400-6,000 | $12,000-30,000 |
| Document AI (OCR, one-time bulk) | $3,000-8,000 | $100-500 | $3,400-10,000 |
| Embedding generation (one-time) | $200-500 | $0 | $200-500 |
| **Total** | **$7,640-15,700** | **$4,540-8,640/yr** | **$25,800-50,260** |

**Verdict:** Most expensive long-term. The AI query costs never stop. The client
explicitly does not want this.

### Option B: On-Prem Only (5-Year TCO)

| Cost Category | Year 1 | Year 2-5 (each) | 5-Year Total |
|---------------|--------|------------------|--------------|
| Server hardware (mid-range) | $15,000-25,000 | $0 | $15,000-25,000 |
| Electricity (~500W avg) | $500-700 | $500-700 | $2,500-3,500 |
| Hardware maintenance/warranty | $500 | $500 | $2,500 |
| Software (all open-source) | $0 | $0 | $0 |
| AI model costs | $0 | $0 | $0 |
| Internet/networking | Existing | Existing | $0 |
| **Total** | **$16,000-26,200** | **$1,000-1,200/yr** | **$20,000-31,000** |

**Verdict:** High upfront cost but cheapest long-term. Zero AI fees. All data stays
on-site. **This is what the client wants for production.**

**Challenge:** Development phase is harder without cloud. Team would need the
physical server from Day 1, or each developer needs a decent GPU for local testing.

### Option C: Hybrid - RECOMMENDED (5-Year TCO)

| Cost Category | Dev Phase (8mo) | Year 1 Production | Year 2-5 (each) | 5-Year Total |
|---------------|-----------------|-------------------|------------------|--------------|
| GCP dev costs | $800-2,400 | $0 | $0 | $800-2,400 |
| Server hardware | $0 (buy in month 6-8) | $15,000-25,000 | $0 | $15,000-25,000 |
| Electricity | $0 | $500-700 | $500-700 | $2,500-3,500 |
| Maintenance | $0 | $500 | $500 | $2,500 |
| Software | $0 | $0 | $0 | $0 |
| **Total** | **$800-2,400** | **$16,000-26,200** | **$1,000-1,200/yr** | **$20,800-33,900** |

**Verdict:** Slightly more than pure on-prem due to dev cloud costs, but:
- Faster development (no hardware procurement delays)
- Team can work remotely during development
- Can validate architecture before buying hardware
- Informed hardware purchase decision
- **Marginal cost difference ($800-2,400) pays for itself in development speed**

### Cost Summary Chart

```
5-Year Total Cost (estimated range):

Cloud Only:    $$$$$$$$$$$$$$$$$$$$$$$$$$ ($26K - $50K)
On-Prem Only:  $$$$$$$$$$$$$$$$$$        ($20K - $31K)
Hybrid:        $$$$$$$$$$$$$$$$$$$       ($21K - $34K)
                                        ^cheapest long-term
```

### What to Tell the Client

"The order-of-magnitude cost for the hardware is $15,000-$25,000 one-time for a
mid-range server that can run a 70B parameter model. Ongoing costs are just electricity
and maintenance, roughly $1,000-$1,200 per year. No per-query AI fees.

For development, we estimate $100-$300/month in cloud costs for 6-8 months, totaling
$800-$2,400, which lets us build and test without waiting for hardware procurement.

5-year total cost of ownership is approximately $20,000-$34,000, compared to
$26,000-$50,000 for a pure cloud solution."

---

## 9. 5-7 TB Data: What It Actually Means

### Breaking Down the Data

The 5-7 TB is NOT all text. Here's a realistic breakdown:

| Data Type | Est. Size | What It Is | Processing Needed |
|-----------|-----------|------------|-------------------|
| Scanned PDFs (images) | 3-4 TB | Paper documents scanned at 300 DPI | OCR (heaviest processing) |
| Digital PDFs | 500 GB - 1 TB | Computer-generated PDFs (Word, Excel exports) | PyPDF2 text extraction |
| Email archives (.pst/.mbox) | 200-500 GB | Old property manager emails | Email parsing + attachment extraction |
| Images (JPG, PNG, TIFF) | 200-500 GB | Photos of properties, documents, receipts | OCR if documents, skip if photos |
| Other (spreadsheets, docs) | 100-300 GB | Excel files, Word docs | Text extraction |
| Promise DB exports | 10-50 GB | Structured data (CSV, SQL dumps) | Database import |

### What the System Actually Stores

After processing, the database stores much less than 5-7 TB:

| What | Est. Size | Notes |
|------|-----------|-------|
| Extracted text (all documents) | 50-200 GB | Text is much smaller than scanned images |
| Vector embeddings | 20-80 GB | 1024-dim float vectors for every chunk |
| Document metadata | 1-5 GB | Properties, suites, tenants, dates, etc. |
| PostgreSQL overhead | 10-30 GB | Indexes, WAL, etc. |
| **Total database size** | **80-315 GB** | Fits on a single 1TB SSD easily |

The original 5-7 TB of files would be stored on a separate drive (or NAS) as an
archive. The database only holds extracted text and embeddings.

### Processing Time Estimates

| Task | Speed (with GPU) | Time for full dataset |
|------|-------------------|-----------------------|
| OCR (scanned PDFs) | ~2-5 pages/second | 2-4 weeks (for millions of pages) |
| Text extraction (digital PDFs) | ~50-100 pages/second | 1-2 days |
| Chunking | ~1000 documents/minute | Hours |
| Embedding generation | ~100-500 chunks/second (GPU) | 1-3 days |
| **Total initial processing** | | **3-5 weeks** |

This is a one-time cost. After initial ingestion, new documents are processed
individually in seconds.

### Important: Start Small

For Sprint 1-2, we start with just **3 properties** (as agreed in the meeting):
- 2 shopping centers
- 1 piece of raw land

This is probably 10-50 GB of data, which can be processed in a day or two. This is
enough to build and validate the entire pipeline before scaling to the full dataset.

---

## 10. Revised Sprint Plan

Based on the kickoff meeting outcomes, here is the updated sprint plan. This
accounts for: hybrid deployment, open-source models, on-prem production, NDAs,
and the two-semester timeline.

### Sprint 0: Foundation (Current - Week 2)
**Goal:** Project charter, scope definition, research deliverables

| Task | Owner | Deliverable |
|------|-------|-------------|
| Project charter document | Entire team | Written charter |
| Research 3 models (this document) | Dev team | Model comparison report |
| Cost estimation (this document) | Dev team | Cost analysis |
| Cloud vs. on-prem analysis (this document) | Dev team | Deployment strategy |
| Sign NDAs | Everyone | Signed NDAs |
| Set up GCP project for development | DevOps lead | GCP project + billing |
| Finalize PRD with David/Eric | Client + team | Updated PRD |
| Receive initial data (3 properties) | Client provides | Data on SSD/cloud |

### Sprint 1 (Weeks 3-4): Infrastructure + Pipeline
**Goal:** GCP dev environment running, document pipeline working with open-source model

| Task | Owner | Deliverable |
|------|-------|-------------|
| Set up Cloud SQL with pgvector | Backend/DevOps | Running database |
| Set up Cloud Storage bucket | DevOps | Storage for documents |
| Set up Cloud Run | DevOps | App deployment pipeline |
| Design full database schema (properties, suites, tenants, documents, chunks) | Backend | SQL schema + migrations |
| Build document ingestion pipeline with OCR | Data/OCR Lead | Working pipeline |
| Test Llama/Gemma/Mistral via Ollama on GCP VM | AI/RAG Lead | Model evaluation results |
| Replace OpenAI embedding with local model | AI/RAG Lead | Local embeddings working |
| Basic FastAPI backend | Backend | API server running |

### Sprint 2 (Weeks 5-6): Core RAG + Entity Awareness
**Goal:** Entity-aware RAG system working for 3 test properties

| Task | Owner | Deliverable |
|------|-------|-------------|
| Ingest 3 properties from initial data | Data Lead | Documents in database |
| Build entity-aware metadata extraction (property, suite, tenant, dates) | AI Lead | Metadata pipeline |
| Implement time-aware suite tracking | Backend | Suite history working |
| Build multi-step retrieval (agentic RAG) | AI Lead | Cross-document Q&A |
| Build citation system (answer must reference source docs) | AI Lead | Citations in answers |
| Basic Streamlit UI (upload + Q&A + results) | Frontend | Working UI |
| Integration testing with real data | Everyone | Test report |

### Sprint 3 (Weeks 7-8): Intelligence + Data Sources
**Goal:** Multi-document cross-referencing, Gmail integration

| Task | Owner | Deliverable |
|------|-------|-------------|
| Implement cross-document queries (lease + HVAC + warranty) | AI Lead | Working cross-reference |
| Gmail API integration for email ingestion | DevOps/Integration | Email pipeline working |
| Time-filtered vector search | Backend/AI | Date-aware retrieval |
| Anti-hallucination measures (confidence thresholds, citations) | AI Lead | Quality metrics |
| Document viewer with timeline | Frontend | Timeline UI |
| Search filters (by property, type, date range) | Frontend/Backend | Filtered search |
| Performance testing | Everyone | Benchmark results |

### Sprint 4 (Weeks 9-10): Production Preparation
**Goal:** On-prem deployment tested, production hardening

| Task | Owner | Deliverable |
|------|-------|-------------|
| Procure on-prem server hardware | Client/DevOps | Server delivered |
| Install and configure on-prem server (PostgreSQL, Ollama, etc.) | DevOps | Server running |
| Swap cloud APIs for local models (LLM, embeddings, OCR) | AI/DevOps | Local inference working |
| Migrate data from Cloud SQL to local PostgreSQL | Backend/DevOps | Data migrated |
| End-to-end testing on on-prem | Everyone | Test report |
| User acceptance testing with property managers | Frontend + Client | UAT feedback |
| Promise system data exploration | Integration Lead | Import feasibility report |

### Semester 2: Hardening + Scale
**Goal:** Production deployment, full data ingestion, optimization

| Sprint | Focus |
|--------|-------|
| Sprint 5-6 | Full 5-7 TB data ingestion, batch processing pipeline |
| Sprint 7-8 | Promise system integration, advanced features |
| Sprint 9-10 | Performance optimization, UX improvements based on feedback |
| Sprint 11-12 | Documentation, handoff, production monitoring, final presentation |

---

## 11. What Exists Today (Current Prototype)

The current codebase (`Mini_woodcrest`) is a working prototype with:

### Files and Components

| File | Lines | Purpose |
|------|-------|---------|
| `app.py` | 381 | Streamlit UI (upload, Q&A, document viewer) |
| `auth.py` | 147 | Supabase authentication (login/signup) |
| `database.py` | 347 | Database operations (CRUD, semantic search) |
| `ingest.py` | 466 | Document pipeline (extract, chunk, embed) |
| `qa.py` | 232 | RAG Q&A system (retrieve, answer, score) |
| `ADD_CHUNKS_TABLE.sql` | 90 | Database schema for chunks + pgvector |

### Current Tech Stack

- **Frontend:** Streamlit
- **Backend:** Python (inside Streamlit)
- **Database:** Supabase (PostgreSQL + pgvector)
- **AI Model:** OpenAI GPT-4o-mini
- **Embeddings:** OpenAI text-embedding-3-small (1536 dimensions)
- **File processing:** PyPDF2
- **Auth:** Supabase Auth with JWT

### What Works

- Document upload (PDF/TXT)
- AI metadata extraction (property, type, vendor, amount, date)
- Text chunking (500 chars, 50 overlap)
- Vector embedding and storage
- Semantic search via pgvector
- Q&A with confidence scoring
- User authentication and data isolation (RLS)

### What Needs to Change for Production

| Current | Production Target | Why |
|---------|-------------------|-----|
| OpenAI GPT-4o-mini | Llama 3.3 / Gemma 3 (local) | No token fees |
| OpenAI embeddings | BGE-large / nomic-embed (local) | No token fees |
| Supabase | Local PostgreSQL + pgvector | On-premises |
| No OCR | Surya / PaddleOCR (local) | Scanned documents |
| Streamlit (combined) | FastAPI backend + Streamlit/React frontend | Separation of concerns |
| Simple metadata | Entity-aware (property > suite > tenant > time) | Real-world complexity |
| Single-doc search | Multi-doc cross-referencing | Complex queries |
| No time awareness | Time-filtered retrieval | Suite/lease history |

---

## 12. Architecture: Current vs. Target

### Current Architecture

```
[Streamlit App (app.py)]
    |
    +-- auth.py --> [Supabase Auth]
    +-- ingest.py --> [OpenAI API] (metadata + embeddings)
    +-- database.py --> [Supabase PostgreSQL + pgvector]
    +-- qa.py --> [OpenAI API] (Q&A generation)
```

Everything goes through cloud APIs. Simple but incurs per-token costs.

### Target Architecture (Hybrid Development / On-Prem Production)

```
Development (GCP):                     Production (On-Prem):

[FastAPI Backend]                      [FastAPI Backend]
    |                                      |
    +-- LLM Provider Interface             +-- LLM Provider Interface
    |   +-> GeminiProvider                 |   +-> OllamaProvider
    |   +-> OpenAIProvider                 |       (Llama 3.3 70B local)
    |                                      |
    +-- Embedding Interface                +-- Embedding Interface
    |   +-> OpenAIEmbeddings               |   +-> LocalEmbeddings
    |                                      |       (BGE-large local)
    |                                      |
    +-- OCR Interface                      +-- OCR Interface
    |   +-> DocumentAI                     |   +-> SuryaOCR
    |   +-> PyPDF2                         |   +-> PyPDF2
    |                                      |
    +-- [Cloud SQL + pgvector]             +-- [Local PostgreSQL + pgvector]
    +-- [Cloud Storage]                    +-- [Local filesystem / NAS]
    |                                      |
[Streamlit / React Frontend]           [Streamlit / React Frontend]
```

The key design principle: **abstraction layers** for every external dependency.
The application code is identical in both environments. Only the configuration
(which provider to use) changes.

---

## 13. Key Decisions Needed

These decisions should be made by end of Sprint 0:

### Decision 1: Primary Model
- [ ] Llama 3.3 70B (best quality, needs $15K+ hardware)
- [ ] Gemma 3 27B (good quality, needs $8K+ hardware, Google alignment)
- [ ] Mistral Small 3.1 24B (good quality, Apache 2.0 license, efficient)

### Decision 2: Hardware Budget
- [ ] Budget ($5K-10K): Single GPU, limited to smaller models
- [ ] Mid-range ($15K-25K): Dual GPU, can run 70B models
- [ ] Enterprise ($40K+): Overkill unless scaling to hundreds of users

### Decision 3: OCR Tool
- [ ] Surya (best quality, GPL license)
- [ ] PaddleOCR (very good, Apache 2.0)
- [ ] Vision LLM only (simpler setup, less precise on tables)

### Decision 4: Development Phase Cloud Provider
- [ ] GCP (aligns with client ecosystem)
- [ ] Use OpenAI APIs during dev (faster development, swap later)
- [ ] Local development from Day 1 (slowest, cheapest)

### Decision 5: Frontend Framework
- [ ] Streamlit (faster for MVP, Python-only team)
- [ ] React/Next.js (better UX, needs JavaScript skills)

### Decision 6: Embedding Model
- [ ] BGE-large-en-v1.5 (1024 dim, excellent quality)
- [ ] nomic-embed-text-v1.5 (768 dim, good quality, smaller)
- [ ] all-MiniLM-L6-v2 (384 dim, runs on CPU, lower quality)

---

## Appendix A: Glossary

| Term | Definition |
|------|-----------|
| **RAG** | Retrieval Augmented Generation. Find relevant documents first, then generate an answer using them. |
| **LLM** | Large Language Model. An AI model trained on text (GPT, Llama, Gemma, etc.) |
| **Embedding** | A list of numbers (vector) that represents the meaning of text. Similar texts have similar embeddings. |
| **pgvector** | PostgreSQL extension that adds vector search capability to a regular database. |
| **Ollama** | Free tool to run LLMs locally on your own computer/server. |
| **vLLM** | High-performance LLM inference engine for production use. |
| **OCR** | Optical Character Recognition. Reading text from images/scanned documents. |
| **MoE** | Mixture of Experts. Architecture where only part of the model activates per query (Mixtral uses this). |
| **Quantization** | Compressing a model to use less memory (e.g., 4-bit instead of 16-bit). Slight quality loss. |
| **Context window** | How much text the model can read at once. 128K tokens is about 100 pages. |
| **Fine-tuning** | Modifying a pre-trained model with new data. We are NOT doing this. |
| **Inference** | Running a model to get answers. This is what costs money (tokens) on cloud, or electricity on-prem. |
| **NAS** | Network Attached Storage. A dedicated file server on the local network. |
| **VRAM** | Video RAM on GPU. Determines how large a model you can run. |

## Appendix B: Links and Resources

- Llama 3: https://llama.meta.com/
- Gemma 3: https://ai.google.dev/gemma
- Mistral: https://mistral.ai/
- Ollama (run models locally): https://ollama.com/
- vLLM (production inference): https://vllm.ai/
- Surya OCR: https://github.com/VikParuchuri/surya
- PaddleOCR: https://github.com/PaddlePaddle/PaddleOCR
- pgvector: https://github.com/pgvector/pgvector
- sentence-transformers: https://www.sbert.net/
- FastAPI: https://fastapi.tiangolo.com/
