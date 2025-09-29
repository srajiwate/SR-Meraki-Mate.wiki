---
# 🔧 Installation Guide  

Follow these steps to install **SR-Meraki-Mate** on your system.  

---

## 🛠️ Prerequisites  

- Python **3.9+**  
- `pip` (Python package manager)  
- Cisco Meraki Dashboard API key  
- (Optional) **Azure Key Vault** access for secure API key management  

---

## 🚀 Steps  

```bash
# Clone the repo
git clone https://github.com/srajiwate/SR-Meraki-Mate.git
cd SR-Meraki-Mate

# Create a virtual environment
python3 -m venv .venv
source .venv/bin/activate   # On Windows use: .venv\Scripts\activate

# Install requirements
pip install -r requirements.txt