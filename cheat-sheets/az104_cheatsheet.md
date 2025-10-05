# 📑 AZ-104 – Cheat Sheet

## 🔹 Azure CLI

### Logowanie i subskrypcje
```bash
az login
az account list -o table
az account set --subscription "SubName"
```

### Resource groups
```bash
az group create -n rg-demo -l eastus
az group list -o table
az group delete -n rg-demo --yes --no-wait
```

### Storage
```bash
az storage account create -n staz104demo -g rg-demo -l eastus --sku Standard_LRS
az storage container create -n files --account-name staz104demo
az storage blob upload -f ./plik.txt -c files -n plik.txt --account-name staz104demo
```

### VM
```bash
az vm create -n vm-demo -g rg-demo --image Win2022Datacenter --admin-username labadmin --admin-password 'Haslo!123'
az vm list-ip-addresses -n vm-demo -o table
az vm open-port -g rg-demo -n vm-demo --port 80
```

### Networking
```bash
az network vnet create -n vnet-demo -g rg-demo --address-prefix 10.0.0.0/16 --subnet-name subnet1 --subnet-prefix 10.0.1.0/24
az network nsg create -n nsg-demo -g rg-demo
az network nsg rule create -g rg-demo --nsg-name nsg-demo -n allow-http --priority 1000 --destination-port-ranges 80 --access Allow --protocol Tcp
```

---

## 🔹 Azure PowerShell

### Logowanie
```powershell
Connect-AzAccount
Get-AzSubscription
Set-AzContext -Subscription "SubName"
```

### Resource groups
```powershell
New-AzResourceGroup -Name rg-demo -Location eastus
Get-AzResourceGroup
Remove-AzResourceGroup -Name rg-demo -Force
```

### Storage
```powershell
New-AzStorageAccount -ResourceGroupName rg-demo -Name staz104demo -Location eastus -SkuName Standard_LRS -Kind StorageV2
New-AzStorageContainer -Name files -Context (Get-AzStorageAccount -ResourceGroupName rg-demo -Name staz104demo).Context
Set-AzStorageBlobContent -File .\plik.txt -Container files -Blob plik.txt -Context (Get-AzStorageAccount -ResourceGroupName rg-demo -Name staz104demo).Context
```

### VM
```powershell
New-AzVM -ResourceGroupName rg-demo -Name vm-demo -Image Win2022Datacenter -Credential (Get-Credential)
Get-AzPublicIpAddress -ResourceGroupName rg-demo | Select IpAddress
```

### Networking
```powershell
New-AzVirtualNetwork -Name vnet-demo -ResourceGroupName rg-demo -Location eastus -AddressPrefix 10.0.0.0/16 -Subnet @(New-AzVirtualNetworkSubnetConfig -Name subnet1 -AddressPrefix 10.0.1.0/24)
New-AzNetworkSecurityGroup -ResourceGroupName rg-demo -Name nsg-demo -Location eastus
New-AzNetworkSecurityRuleConfig -Name allow-http -Description "Allow HTTP" -Access Allow -Protocol Tcp -Direction Inbound -Priority 100 -SourceAddressPrefix * -SourcePortRange * -DestinationAddressPrefix * -DestinationPortRange 80
```

---

## 🔹 KQL (Log Analytics)

### Podstawy
```kusto
Heartbeat
| take 10
```

### Filtrowanie VM
```kusto
Heartbeat
| where Computer == "vm-demo"
| summarize LastSeen = max(TimeGenerated)
```

### Średnie CPU
```kusto
Perf
| where ObjectName == "Processor" and CounterName == "% Processor Time"
| summarize AvgCPU=avg(CounterValue) by Computer
```

### Ruch sieciowy
```kusto
AzureDiagnostics
| where ResourceType == "NETWORKSECURITYGROUPS"
| summarize count() by bin(TimeGenerated, 5m), Action
```
