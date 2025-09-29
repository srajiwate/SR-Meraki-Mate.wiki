# 💻 Usage Examples  

If using the azureKey-vault than you you need to login to azure.
---
az login 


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



