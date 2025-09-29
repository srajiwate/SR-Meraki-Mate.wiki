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

