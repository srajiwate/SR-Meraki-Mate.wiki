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