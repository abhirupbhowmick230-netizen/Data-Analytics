# DeepThought Assignment – Part B (Question 2)
## 1000-Company Sourcing & Qualification Plan

---

## Objective

The goal is to build a list of **1000 high-quality ICP (Federer) companies within 1 month**, ensuring:
- They are real manufacturers (not traders/services)
- They operate in technical, differentiated segments
- They show growth intent and capability building

From my experience working on the Pune instrumentation dataset, the biggest insight was:
> The challenge is not finding companies — it is filtering them correctly.

---

## 1. Source of Initial Company Universe

Instead of random searching, I would start with **cluster-based sourcing**.

### Key Clusters:
- Pune → Sensors & Instrumentation  
- Ahmedabad → Specialty Chemicals  
- Hyderabad → Biotech & Pharma  
- Coimbatore → Engineering MSMEs  
- Chennai → Electronics & Auto Components  

### Data Sources:
- Industrial directories (IndiaMART, TradeIndia)  
- LinkedIn company search  
- DSIR-recognized R&D units  
- Export/import databases  
- Trade expo exhibitor lists  

**Expected Output:** ~3000–4000 companies

---

## 2. Automation Strategy

To handle scale efficiently, I would use a combination of AI + scripting:

### Step 1: Data Collection
- Scrape company name, website, product descriptions  
- Use Python (BeautifulSoup/Selenium) where needed  

### Step 2: AI-Based Filtering
Use LLMs (Claude/Gemini) to:
- Classify manufacturer vs trader  
- Identify service companies  
- Detect relevance to target segments  

### Step 3: Keyword Filtering
Apply keyword signals:
- “manufacturing”, “plant”, “facility”  
- “R&D”, “certification”, “export”  
- Product-specific terms (sensors, enzymes, catalysts, etc.)  

---

## 3. ICP Scoring System

Each company will be scored based on DeepThought’s 6 criteria:

- Manufacturer  
- India-based  
- Differentiation  
- Technical Decision-Maker  
- Growing Sector  
- Growth Signals  

Each company will get:
- A qualitative score (Weak/Moderate/Strong)  
- A derived numeric score for ranking  

**Output:** ~800–1200 shortlisted companies

---

## 4. Quality Control Approach

This is the most critical layer.

### Key Filters:
- Reject if no manufacturing proof  
- Reject service companies (CROs, testing labs, etc.)  
- Reject commodity players without differentiation  

### Manual Validation (Top 30%):
- Website check → product-level validation  
- LinkedIn → founder background  
- Look for strong signals:
  - R&D / DSIR  
  - Certifications  
  - Export presence  

---

## 5. Weekly Execution Plan

### Week 1: Universe Building
- Identify clusters and segments  
- Collect 3000–4000 companies  
- Clean and deduplicate data  

### Week 2: AI Filtering
- Run classification models  
- Remove traders/services  
- Apply keyword filtering  

**Output:** ~1500–1800 companies  

---

### Week 3: ICP Scoring
- Apply 6-criteria scoring system  
- Rank companies  

**Output:** ~800–1200 companies  

---

### Week 4: Final Validation
- Manual verification of top companies  
- Add personalization hooks  

**Final Output:** 1000 ICP-qualified companies  

---

## 6. Expected Yield

| Stage | Companies |
|------|----------|
| Initial universe | 3000–4000 |
| After AI filtering | 1500–1800 |
| After scoring | 800–1200 |
| Final validated | ~1000 |

---

## 7. Tools Used

- Python (data scraping & processing)  
- Pandas (data handling)  
- Claude / Gemini (classification & filtering)  
- LinkedIn (validation)  

---

## 8. Final Output Quality

Each company will include:
- Verified manufacturing activity  
- Segment classification  
- ICP score  
- Personalization hook  

This ensures the output is not just a list, but directly usable for outreach.

---

## Conclusion

This plan combines:
- Cluster-based sourcing (to improve yield)
- AI-driven filtering (to scale efficiently)
- Manual validation (to ensure quality)

The approach replicates the depth used in the 25-company dataset and scales it systematically across India.
