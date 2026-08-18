# AI-Powered Product Feature Prioritization Framework

## Project Title
**AI-Powered Product Feature Prioritization Framework for SaaS Products**

## Project Overview
This project simulates a real-world Product Management workflow used by SaaS companies to evaluate, score, and prioritize 100+ feature requests using data, frameworks, and AI. 

Instead of relying on gut feel or "HiPPO" decisions, this framework combines **RICE, MoSCoW, Kano Model + AI Sentiment Analysis** to turn messy customer feedback into a clear, defensible product roadmap.

Final output: A dashboard that shows `CUSTOMER NEED → BUSINESS VALUE → FEATURE PRIORITY → PRODUCT DECISION → ROADMAP`

## Business Problem
TaskFlow, a B2B SaaS project management tool, receives 200+ feature requests per quarter from customers, sales, support, and leadership. 
Engineering can only build ~10 features per quarter. 

**Problem**: How do we decide what to build next to maximize customer value, revenue, and strategic alignment without burning engineering resources?

## Objective
1. Collect and clean feature requests from multiple sources
2. Score features using RICE, Business Value, and AI Priority models
3. Categorize features using MoSCoW and Kano frameworks  
4. Generate AI-powered recommendations to support PM decisions
5. Build a quarterly Product Roadmap: Now / Next / Later
6. Create an executive dashboard for stakeholder alignment

## Product Scenario
**Company**: TaskFlow  
**Product**: B2B SaaS Project Management Platform for 100-5000 employee companies  
**Users**: Product Managers, Team Leads, Executives  
**Request Sources**: Customer interviews, Support tickets, Sales CRM, App Store Reviews, Competitor analysis, Engineering proposals

## Dataset
The dataset contains 100+ realistic feature requests with 30+ attributes.

**Key Columns**:
- `Feature ID, Feature Name, Description`
- `Request Source, Customer Segment, Number of Requests`
- `Customer Impact, Business Value, Revenue Potential, Strategic Alignment`
- `User Pain, Dev Effort, Cost, Time, Tech Complexity, Tech Risk`
- `RICE Score, MoSCoW, Kano Category`
- `AI Sentiment, AI Demand, AI Priority Score`
- `Final Priority Score, PM Decision, Roadmap Quarter, Status`

`data/raw_feature_requests.csv` contains the full dataset.

## Feature Prioritization Methodology

### 1. RICE Framework
`RICE = (Reach x Impact x Confidence) / Effort`
Used to objectively compare features by potential impact vs cost.

### 2. MoSCoW Framework
- **Must Have**: Non-negotiable for this quarter
- **Should Have**: Important but not critical  
- **Could Have**: Nice to have if time permits
- **Won’t Have**: Not in scope for now

### 3. Kano Model
- **Basic**: Must-have. Causes dissatisfaction if missing
- **Performance**: More = More satisfaction
- **Delighter**: Excites customers, competitive advantage
- **Indifferent**: No impact on satisfaction

### 4. AI Prioritization Logic
AI Priority Score combines:
