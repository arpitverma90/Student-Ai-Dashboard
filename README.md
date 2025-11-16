# Student-Ai-Dashboard

# ✅ **PROJECT OVERVIEW **

This project focuses on understanding how students across India engage with AI tools such as ChatGPT, Copilot, Gemini, and others. Using student survey data, the goal was to create a **dynamic and interactive Excel dashboard** that reveals usage patterns, trust levels, awareness levels, internet accessibility, academic impact, and tool preferences. The dashboard is built using Excel features such as formulas, PivotTables, slicers, Power Query, charts, and filled maps.

To make the dashboard meaningful and story-driven, the analysis is organized into **12 key questions**, each generating a specific visual element — KPI cards, charts, a map, or interactive tables. Together, these components form a cohesive visual system that explains how students use AI, how often they use it, which tools they prefer, how much they trust it, and how AI affects their academic performance.

The dashboard also includes advanced analytical pieces such as usage buckets, approval patterns, and a custom Time-Trust Index that highlights top-performing students in terms of engagement and trust.

---

# ✅ **DATASET OVERVIEW **

The dataset represents responses collected from students across different Indian states, academic streams, and years of study. Each row in the dataset represents one student and includes multiple behavioral, academic, and digital-access attributes. Key fields include:

* **Daily_Usage_Hours** — Time spent using AI tools per day
* **Preferred_AI_Tool & AI_Tools_Used** — Most-used tool and list of tools used
* **Trust_in_AI_Tools (1–5)** — Student trust rating
* **Awareness_Level (1–10)** — Self-rated understanding of AI tools
* **Impact_on_Grades (-3 to +3)** — Academic effect of AI usage
* **Stream & Year_of_Study** — Academic categorization
* **State** — Geographic distribution across India
* **Internet_Access (Poor/Medium/High)** — Digital accessibility
* **Device_Used** — Laptop, Mobile, Tablet
* **Willing_to_Pay_for_Access** — Monetary readiness
* **Do_Professors_Allow_Use** — Institutional acceptance

Together, these fields allow for a full 360° analysis of student–AI interaction.

---

# ✅ **DETAILED EXPLANATION OF THE 12 DASHBOARD QUESTIONS**

Below are the **12 story-driven questions** used to build the entire dashboard.
Each question explains exactly **what the visual represents** and **why it's important**.

---

## **KPI CARDS **

These top-level metrics provide a quick snapshot of the entire dataset.

### **Q1. Total Respondents**

*“How many students completed the survey?”*
This KPI shows the total number of students included in the analysis. It helps understand the dataset size and reliability.

### **Q2. Average Daily Usage**

*“What is the overall average Daily_Usage_Hours across all students?”*
This reveals the typical AI usage level among students, helping measure how deeply AI tools are integrated into daily study routines.

### **Q3. Mean Trust Score**

*“What is the average Trust_in_AI_Tools rating (1–5)?”*
This KPI highlights general trust levels. A higher trust score indicates greater acceptance of AI tools.

### **Q4. % Willing to Pay**

*“What percentage of students are willing to pay for AI access?”*
This metric gives insight into value perception — whether students find AI tools worth paying for.

---

## **CHARTS & VISUALS **

These visuals help understand behavior, preferences, and trends.

### **Q5. Tool Preference Breakdown**

*“Create a doughnut chart showing the share of each Preferred_AI_Tool.”*
Shows which AI tools are most popular. Useful for understanding the market share of ChatGPT, Copilot, Gemini, etc.

<img width="596" height="485" alt="image" src="https://github.com/user-attachments/assets/ea3e748d-a72a-4f60-a46b-2a774fdd30a7" />


### **Q6. Usage by Year**

*“Clustered column chart of average Daily_Usage_Hours by Year_of_Study (1–4).”*
Helps identify whether senior students use AI more than juniors.
<img width="592" height="492" alt="image" src="https://github.com/user-attachments/assets/6326baef-2ea8-4724-9d50-fdc37b1f049a" />


### **Q7. Impact vs. Usage Scatter**

*“Scatter chart of Daily_Usage_Hours vs Impact_on_Grades (with trendline).”*
Checks whether spending more time with AI helps improve grades or not.
<img width="818" height="510" alt="image" src="https://github.com/user-attachments/assets/23305405-82ef-439a-886e-1b112e049e67" />


### **Q8. Internet Access Distribution**

*“Bar chart showing counts of Internet_Access categories (Poor/Medium/High).”*
Shows digital inequality — which directly affects AI usage levels.
<img width="404" height="336" alt="image" src="https://github.com/user-attachments/assets/91354024-bdc4-4caf-83c1-e2e62d7db61e" />


### **Q9. State-Level Trust Map**

*“Filled map of India colored by average Trust_in_AI_Tools per state.”*
Gives a geographic overview of how trust in AI varies across different regions.
<img width="746" height="515" alt="image" src="https://github.com/user-attachments/assets/c536eb79-7dee-4b0f-94ba-16ac4690dcaa" />


---

## **INTERACTIVE TABLES & ADVANCED VIEWS (Q10–Q12)**

These components allow deeper insight and user-controlled exploration.

### **Q10. Stream × Professor Approval Table**

*“PivotTable with Stream on rows and Do_Professors_Allow_Use on columns.”*
This highlights institutional acceptance — which streams have supportive faculty and which do not.

### **Q11. Awareness vs Usage Buckets**

*“Bucket Awareness_Level into 1–3, 4–6, 7–10 and show average Daily_Usage_Hours.”*
Shows how awareness relates to actual AI usage — higher awareness often leads to higher usage.

### **Q12. Top Performers Index (Time-Trust Index)**

*Formula:*
**(Daily_Usage_Hours × Trust_in_AI_Tools) / Awareness_Level**
This ranking highlights students who are highly engaged and highly trusting of AI tools. It’s a custom metric that blends usage behavior and trust.

---

# ✅ **CONCLUSION**

This project successfully transforms raw survey data into a unified, interactive Excel dashboard that explains how students across India use and perceive AI tools. The 12 story-driven questions helped create a clean, meaningful structure that guides users through high-level statistics, behavioral trends, geographic comparisons, and advanced insights.

The dashboard demonstrates that AI tools are becoming a significant part of students’ academic life, with notable variations in usage, trust, awareness, and internet access. The combination of charts, KPIs, tables, and maps makes it easy to identify patterns and take data-driven decisions.

---

# ✅ **WHAT NEEDS TO CHANGE / FUTURE IMPROVEMENTS**

Here are key areas to improve in future versions:

### **📌 1. Data Enhancements**

* Add more detailed demographics (age, gender, device type separation)
* Collect data on actual grades vs AI-assisted grades
* Include AI usage categories (coding, research, writing, tutoring)

### **📌 2. Dashboard Improvements**

* Add tooltips for each chart
* Add slicers for State and Internet_Access
* Connect all visuals using Power Pivot Data Model for more efficiency

### **📌 3. Analytical Improvements**

* Implement real clustering using Python or R
* Build a predictive model for Impact_on_Grades
* Add sentiment analysis on open-text responses (if available)

### **📌 4. README Additions**

* Add screenshots of each chart individually
* Provide a "How to Use Dashboard" section
* Add a data dictionary for new users

  **Full Dashboard**
  <img width="907" height="613" alt="image" src="https://github.com/user-attachments/assets/5e65cb3d-866f-44e1-baed-e8666ff12e04" />
