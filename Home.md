# 📘 Welcome to the SR-Meraki-Mate Wiki!  

SR-Meraki-Mate is an **open-source CLI automation toolkit** for Cisco Meraki 🚀.  
This wiki serves as a **knowledge hub** with step-by-step guides, examples, and advanced usage tips.  

---

## 📂 Wiki Sections  

- [🔧 Installation Guide](./Installation-Guide)  
- [⚙️ Configuration Templates](./Configuration-Templates)  
- [💻 Usage Examples](./Usage-Examples)  
- [🔐 Security Features](./Security-Features)  
- [🧠 Troubleshooting](./Troubleshooting)  
- [🌍 Advanced Integrations](./Advanced-Integrations)  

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


---

## 3️⃣ Configuration Templates  

```markdown
# ⚙️ Configuration Templates  

SR-Meraki-Mate uses **YAML & Excel templates** stored in the `/data` folder.  

---

## 📂 Available Templates  

- `vlans.yaml` → VLAN definitions (IDs, names, subnets, appliance IPs)  
- `dhcp.yaml` → Bulk DHCP settings for VLANs  
- `fixed_ips.yaml` → Bulk reserved IPs (MAC ↔ IP mapping)  
- `reserved_ranges.yaml` → Reserved IP ranges inside VLANs  
- `l3_firewall_rules.yaml` → L3 firewall rules  
- `inbound_firewall_rules.yaml` → Inbound firewall rules  
- `policy_objects.yaml` → Policy object definitions (IPs for object creation)  
- `vpn_exclusion_input.xlsx` → Excel input for VPN exclusion (push list)  
- `vpn_exclusion_removal_input.xlsx` → Excel input for VPN exclusion (removal list)  
- `meraki_offline_knowledge.yaml` → Offline knowledge base for troubleshooting  

---

📌 You can edit these files before running commands — the tool will read them dynamically.  

# 💻 Usage Examples  

---

## Run the tool  

```bash
python3 main.py

Main Menu Options

📦 Claim Devices

🔀 Switch Configuration

📡 Wireless Configuration

🔥 Appliance Configuration

🧱 Policy Object Automation

🌐 VPN Exclusion (Local Internet Breakout)

🔐 Site-to-Site VPN Configuration

🧪 Troubleshooting

📶 Device Status

🗂️ Inventory View

⬅️ Exit

Example: Bulk VLAN Configuration

Edit data/vlans.yaml with your VLAN details.

Run main.py → choose Appliance Configuration → Bulk Configure VLAN.

VLANs are pushed automatically via API.

Example: VPN Exclusion (Excel Input)

Fill vpn_exclusion_input.xlsx with domains to exclude.

Run main.py → choose VPN Exclusion → Push.

Changes applied across networks.



---

## 5️⃣ Security Features  

```markdown
# 🔐 Security Features  

SR-Meraki-Mate has **built-in security** to keep your automation safe.  

---

## 🔑 API Key Handling  

- Supports **Azure Key Vault** integration.  
- If no Key Vault is configured, you’ll be **prompted to enter API key manually**.  
- API key input is **masked** (hidden when typing).  

---

# 🧠 Troubleshooting  

---

## Common Issues  

- **API Key Error**  
  Ensure you have a valid Meraki Dashboard API key with correct permissions.  

- **Excel/YAML Parse Error**  
  Validate your input files — they must follow the correct format.  

- **Azure Key Vault Authentication Failed**  
  Make sure your environment has `az login` or proper managed identity.  

---

## Offline Knowledge Base  

- Found in `data/meraki_offline_knowledge.yaml`.  
- Contains common issues and recommended actions.  
- Can be extended by editing the file.  

---
# 🌍 Advanced Integrations  

---

## 🔒 Azure Key Vault  
- Store Meraki API keys securely.  
- No hardcoding of sensitive credentials.  

---

## 🧠 AI-Powered Troubleshooting (Optional)  
- Extend SR-MerakiMate with OpenAI API calls.  
- Analyze Meraki logs or configs automatically.  

---

## 🚀 Contribution  
- Fork the repo  
- Create a new branch  
- Add feature / fix  
- Submit Pull Request  

---

