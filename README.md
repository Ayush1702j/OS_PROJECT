# Deadlock Analysis & Resource Management System
**Enterprise Concurrency & Deadlock Simulation Suite**

---

## 🚀 How to Run in Visual Studio Code (VS Code)

### Step 1: Open the Project in VS Code
1. Open **Visual Studio Code**.
2. Go to **File** ➔ **Open Folder...** (or press `Ctrl + K, Ctrl + O`).
3. Select this folder:
   ```text
   C:\Users\ayush\.gemini\antigravity\scratch\deadlock-dashboard
   ```

### Step 2: Open the Integrated Terminal
- In VS Code, press `Ctrl + ~` (or go to **Terminal** ➔ **New Terminal**).

### Step 3: Launch the Application
Run the following command:
```powershell
python -m streamlit run app.py
```
*(Or simply double-click `run.bat` in File Explorer).*

The dashboard will open automatically in your browser at:
`http://localhost:8501`

---

## 🖥️ Core Architecture & Modules

| Module | Key Capabilities |
| :--- | :--- |
| **1. Overview & Strategies** | • Interactive foundations of all 4 deadlock handling strategies (Avoidance, Prevention, Detection, Recovery).<br>• Visual breakdown of Coffman's four conditions.<br>• Avoidance vs. Detection comparative architectural matrix. |
| **2. Deadlock Avoidance** | • Dynamic, editable Allocation, Maximum, and Available matrices.<br>• Real-time Need matrix calculation ($Need = Max - Alloc$).<br>• Banker's Safety Algorithm with step-by-step Work vector logging.<br>• Visual safe execution pipeline ($\langle P_1 \to P_3 \to P_4 \to P_0 \to P_2 \rangle$).<br>• Dynamic Request Dispatcher with atomic testing, state rollback, and four distinct OS states (**Granted**, **Waiting/Deferred**, **Denied/Rolled Back**, and **Invalid Input**). |
| **3. Detection & Recovery** | • Multi-instance Shoshani-Coffman deadlock detection algorithm.<br>• Native Graphviz Resource Allocation Graph (RAG) visualization.<br>• Automated recovery via victim process termination and lock reclamation. |
| **4. Prevention Sandbox** | • Interactive policy simulator for **Hierarchical Resource Ordering** ($F(R_0) < F(R_1) < F(R_2)$).<br>• Conservative (all-or-nothing) allocation evaluation.<br>• Comprehensive trade-off analysis. |
| **5. Benchmark Suite & Analysis** | • 1-Click test case loaders for all benchmark scenarios (TC1 to TC6).<br>• Complete Analytical Results Table with CSV export.<br>• Rigorous boundary and invalid input handling.. |
