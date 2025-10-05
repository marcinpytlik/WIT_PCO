# 🧪 Lab 03 – Compute

## Cel
- Tworzenie VM  
- Wdrażanie aplikacji z App Service  
- Skrypty Bicep  

## Kroki
1. Utwórz RG `rg-lab03`.  
2. Wdróż VM `vm-lab03` (Windows Server 2022), rozmiar `B2s`, user: `labadmin`.  
3. Połącz się przez RDP.  
4. Zainstaluj IIS:  
   ```powershell
   Install-WindowsFeature -name Web-Server -IncludeManagementTools
   ```  
5. Utwórz **App Service Plan** + **Web App** `weblab03`.  
6. Wdróż przykładową aplikację (`.zip deploy`).  
7. Utwórz prosty plik `main.bicep`:  
   ```bicep
   resource rg 'Microsoft.Resources/resourceGroups@2021-04-01' = {
     name: 'rg-bicep'
     location: 'eastus'
   }
   ```  
8. Wdróż Bicep:  
   ```bash
   az deployment sub create --location eastus --template-file main.bicep
   ```  
