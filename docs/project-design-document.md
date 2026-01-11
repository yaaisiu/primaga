# **Project Design Document: Hybrid Personal Photo Gallery**

## **1\. Project Overview**

Name: Personal Photo Gallery with Hybrid Semantic Search  
Target Platform: Desktop & Web-based (Local LAN)  
Architecture Type: Hybrid Inference (Local \+ Cloud)

### **Purpose**

A secure, self-hosted system to manage personal photos. It features a unique **"Privacy-First Triage"** workflow: photos are manually classified by the user before any AI processing occurs.

* **Public Photos:** Processed by OpenAI (GPT-4o/5) for high-fidelity captioning.  
* **Private/Confidential Photos:** Processed entirely locally using **Qwen3-VL** (or Qwen2.5-VL) to ensure data never leaves the home network.

### **Core Philosophy**

"Your memories, your hardware, your rules." The system defaults to **Private**. No bit leaves the network without explicit user action.

## **2\. High-Level Architecture**

### **2.1. The Stack**

* **Frontend:** React (Vite \+ Tailwind). Optimized for fast keyboard-based triage.  
* **Backend:** Python (FastAPI). Acts as the traffic controller between local storage, local AI, and cloud APIs.  
* **Database:** **PostgreSQL 17+** with pgvector extension.  
  * *Why:* Stores image metadata, privacy flags, and vector embeddings in a single, robust system. No need for a separate vector DB.  
* **Local Inference Engine:** Dockerized Python worker running **Qwen3-VL** (quantized).  
  * *Why:* State-of-the-art open VLM as of late 2025/2026.  
* **Cloud Integration:** OpenAI API Client (strictly gated).

### **2.2. Component Diagram**

graph TD  
    User\[User (Browser)\] \--\>|Uploads| UI\[React Frontend\]  
    UI \--\>|API Calls| API\[FastAPI Backend\]  
      
    subgraph "Local Network (Home Lab)"  
        API \--\>|Store Files| FS\[Local File System\]  
        API \--\>|Read/Write| DB\[(PostgreSQL \+ pgvector)\]  
          
        API \--\>|Task: Private Image| LocalWorker\[Local Inference Worker\]  
        LocalWorker \--\>|Run| Model\[Qwen3-VL (Dockerized)\]  
    end  
      
    subgraph "External Cloud (Public Internet)"  
        API \--\>|Task: Public Image| CloudWorker\[Cloud Client\]  
        CloudWorker \--\>|HTTPS| OpenAI\[OpenAI API\]  
    end

## **3\. Functional Requirements**

### **3.1. The "Inbox Zero" Triage Workflow (CRITICAL)**

This is the central security feature.

1. **Ingestion:** User drags folder to "Inbox". Images are stored locally but **not** sent to any AI.  
2. **Triage UI:** User is presented with a fast, keyboard-driven interface (Grid or Single View).  
3. **Action:** User marks images:  
   * \[1\] Public: Safe for social media/cloud.  
   * \[2\] Private: Personal memories (processed locally).  
   * \[3\] Confidential: Sensitive docs/IDs (processed locally \+ encrypted at rest option).  
   * \[4\] Delete: Discard.  
4. **Routing:**  
   * If **Public** \-\> Added to Cloud\_Queue.  
   * If **Private/Confidential** \-\> Added to Local\_Queue.

### **3.2. Metadata & Semantic Search**

* **Embedding Model:** use CLIP (or SigLIP) running locally for *all* images to ensure the *search space* is unified.  
  * *Note:* Even public images get a local embedding so search works offline.  
* **Captioning (VLM):**  
  * **Public:** "Describe this image in detail for a travel blog." (via OpenAI).  
  * **Private:** "Describe this image concisely for personal archive." (via Qwen3-VL).  
* **Search:** "Show me photos of the dog on the beach in Croatia" searches embeddings of both public and private captions.

### **3.3. Map View**

* Extract GPS from EXIF data (locally) using exiftool.  
* Render on Leaflet/Mapbox. *Privacy Note:* Do not reverse-geocode private coordinates using an external API unless explicitly allowed. Use a local offline geocoder (like reverse-geocoder python lib) if possible.

## **4\. Security & Privacy Controls**

### **4.1. The "Airgap" Logic**

* **Network Isolation:** The Local Inference Worker container should have network\_mode: none or restricted egress to prevent it from "phoning home" with your photos.  
* **Supply Chain Security:**  
  * Use .safetensors model weights only.  
  * Verify SHA256 hashes of Qwen3-VL model files against official Alibaba/Qwen repo before loading.

### **4.2. Access Control**

* **Authentication:** Basic Auth or OAuth2 (local) required to access the Web UI.  
* **API Key Management:** OpenAI Key stored in .env file, never committed to git, never exposed to frontend.

## **5\. Implementation Roadmap (Vibe Coding)**

### **Phase 1: The "Skeleton" (Days 1-2)**

* \[ \] Set up Docker Compose (Postgres, FastAPI, React).  
* \[ \] Build "Ingestion": Upload file \-\> Save to disk \-\> Read EXIF \-\> Save to DB.  
* \[ \] Build "Triage UI": Display image \+ buttons to set privacy\_level in DB.

### **Phase 2: The "Brain" (Days 3-5)**

* \[ \] **Local:** Set up Qwen3-VL container. Write script to poll Local\_Queue and generate captions.  
* \[ \] **Cloud:** Set up OpenAI client. Write script to poll Cloud\_Queue.  
* \[ \] **Embeddings:** Integrate sentence-transformers (CLIP) to embed the captions \+ images.

### **Phase 3: The "Magic" (Days 6-7)**

* \[ \] Implement Vector Search in Postgres (SELECT \* FROM photos ORDER BY embedding \<=\> query\_embedding).  
* \[ \] Build Search UI.

## **6\. Technology Stack Details**

| Component | Choice | Reason |
| :---- | :---- | :---- |
| **Language** | Python 3.12+ | Ecosystem for AI & Backend. |
| **Web Framework** | FastAPI | Fast, async, auto-docs. |
| **Database** | PostgreSQL \+ pgvector | Robust, simplifies stack (no separate vector DB). |
| **ORM** | SQLModel (Pydantic \+ SQLAlchemy) | Modern, type-safe database interaction. |
| **Local VLM** | **Qwen3-VL-Instruct (Int4/GPTQ)** | Best-in-class open model (Jan 2026). Efficient on consumer GPU. |
| **Cloud VLM** | OpenAI GPT-4o / GPT-5 | Best possible quality for public data. |
| **Task Queue** | Python asyncio \+ DB status flags | Keep it simple (no Redis/Celery for MVP). |
