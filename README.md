# Automated nanonates & Application Workflow

An end-to-end automated nanonates that trains a predictive risk model, ingests financial application data from **Google Sheets**, evaluates applicants through multi-tiered conditional logic, and sends automated decision notifications via **Gmail**.

---

## 🚀 System Architecture & Workflow

The entire automation engine is driven by an asynchronous node-based workflow in n8n. It processes batch applications sequentially, passing them through structured evaluation matrices (`IF` filters) to arrive at three primary states: **Auto-Approve**, **Manual Review**, or **Auto-Reject**.

### Workflow Visual Map
<img src="./Screenshot (22).png" alt="Nanonets AI Extraction Agent Interface" width="100%"/>
<img src="./Screenshot (23).png" alt="Extracted Tabular Document Fields" width="100%"/>
