# 📝 Mock Exam – AZ-104 (30 pytań)

## Identity & Governance
1. W którym miejscu przypiszesz rolę RBAC, aby użytkownik miał dostęp tylko do jednej maszyny wirtualnej?  
   - [ ] Subskrypcja  
   - [ ] Resource Group  
   - [x] Zasób (VM)  

2. Co umożliwia **Azure Policy**?  
   - [x] Wymuszanie tagów na zasobach  
   - [x] Blokowanie tworzenia zasobów niezgodnych ze standardami  
   - [ ] Nadawanie uprawnień użytkownikom  

3. Jaką rolę nadać, aby użytkownik mógł **odczytywać** wszystkie zasoby w subskrypcji, ale nic nie zmieniać?  
   - [x] Reader  
   - [ ] Contributor  
   - [ ] Owner  

---

## Storage
4. Który typ redundancji przechowuje **3 kopie danych w tym samym regionie**?  
   - [x] LRS  
   - [ ] ZRS  
   - [ ] GRS  

5. Jaką funkcję należy skonfigurować, aby możliwe było **przywrócenie usuniętych blobów**?  
   - [ ] Versioning  
   - [x] Soft delete  
   - [ ] Lifecycle Management  

6. Do czego służy **Shared Access Signature (SAS)**?  
   - [x] Udostępnianie ograniczonego dostępu do zasobów  
   - [ ] Szyfrowanie danych w locie  
   - [ ] Kopie zapasowe blobów  

---

## Compute
7. Które narzędzie pozwala deklaratywnie opisać infrastrukturę w Azure?  
   - [ ] Azure Monitor  
   - [x] Bicep  
   - [ ] Log Analytics  

8. Jakim poleceniem utworzysz VM w Azure CLI?  
   - [ ] `az group create`  
   - [x] `az vm create`  
   - [ ] `az resource deploy`  

9. Co zapewnia **Availability Set**?  
   - [x] Odporność na awarie hosta w ramach jednego regionu  
   - [ ] Globalny load balancing  
   - [ ] Backup VM  

10. Której usługi użyjesz do hostowania aplikacji webowej bez potrzeby zarządzania VM?  
    - [x] Azure App Service  
    - [ ] Azure Bastion  
    - [ ] Azure Files  

---

## Networking
11. Co definiuje **VNet**?  
    - [x] Prywatną sieć logiczną w Azure  
    - [ ] Globalną sieć Microsoft  
    - [ ] Sieć VPN site-to-site  

12. Do czego służy **NSG (Network Security Group)**?  
    - [x] Definiowanie reguł dostępu do podsieci/VM  
    - [ ] Monitorowanie ruchu  
    - [ ] Łączenie VNet  

13. Jak połączysz dwa VNet w tym samym regionie?  
    - [x] VNet Peering  
    - [ ] ExpressRoute  
    - [ ] VPN Gateway  

14. Co umożliwia **Azure Bastion**?  
    - [x] Logowanie do VM bez publicznego IP  
    - [ ] Skalowanie aplikacji webowych  
    - [ ] Kopiowanie plików do Storage  

15. Jak działa **Azure Load Balancer** (warstwa L4)?  
    - [x] Równoważy ruch TCP/UDP  
    - [ ] WAF dla aplikacji HTTP  
    - [ ] Cache treści statycznych  

16. Która usługa działa na warstwie L7 i potrafi filtrować ruch HTTP/HTTPS?  
    - [ ] Azure Load Balancer  
    - [x] Application Gateway  
    - [ ] Azure Traffic Manager  

---

## Monitorowanie i Backup
17. Do czego służy **Azure Monitor**?  
    - [x] Zbieranie metryk i logów  
    - [ ] Backup zasobów  
    - [ ] Zarządzanie RBAC  

18. Jakie zapytania piszemy w **Log Analytics**?  
    - [ ] SQL  
    - [x] KQL  
    - [ ] T-SQL  

19. Co umożliwia **Connection Monitor** w Network Watcher?  
    - [x] Sprawdzanie dostępności połączeń między VM  
    - [ ] Tworzenie reguł firewall  
    - [ ] Analizę kosztów  

20. Do czego służy **Recovery Services Vault**?  
    - [x] Backup i Site Recovery  
    - [ ] Przechowywanie SAS tokenów  
    - [ ] Zarządzanie tożsamościami  

21. Jaką usługę użyjesz do **replikacji VM między regionami**?  
    - [ ] Azure Backup  
    - [x] Azure Site Recovery  
    - [ ] Azure Bastion  

---

## Mixed Scenarios
22. Masz aplikację webową działającą w 3 regionach. Która usługa wybierze najbliższy region dla użytkownika?  
    - [ ] Azure Load Balancer  
    - [ ] Application Gateway  
    - [x] Azure Traffic Manager  

23. Chcesz, aby wszystkie zasoby w RG miały tag `env=prod`. Co skonfigurujesz?  
    - [ ] RBAC  
    - [x] Azure Policy  
    - [ ] Advisor  

24. Użytkownik raportuje, że nie może otworzyć portu 1433 do SQL VM. Co sprawdzisz najpierw?  
    - [x] NSG reguły  
    - [ ] Azure Policy  
    - [ ] Azure Monitor  

25. Masz wymóg, aby dane były replikowane **między regionami**. Którą opcję redundancji wybierzesz?  
    - [ ] LRS  
    - [ ] ZRS  
    - [x] GRS  

26. Która komenda CLI tworzy Resource Group?  
    - [ ] `az vm create`  
    - [x] `az group create`  
    - [ ] `az storage create`  

27. Jak sprawdzisz adres publiczny VM w PowerShell?  
    - [ ] `Get-AzVM`  
    - [x] `Get-AzPublicIpAddress`  
    - [ ] `Get-AzResourceGroup`  

28. Co umożliwia **Management Group**?  
    - [ ] Grupowanie VM w RG  
    - [ ] Grupowanie RG w subskrypcji  
    - [x] Grupowanie subskrypcji  

29. Która usługa pozwoli Ci wdrożyć politykę geograficzną routingu DNS?  
    - [ ] Application Gateway  
    - [x] Azure Traffic Manager  
    - [ ] Load Balancer  

30. Masz VM z krytycznymi danymi. Jaką konfigurację zastosujesz, aby uniknąć utraty danych?  
    - [x] Backup w Recovery Services Vault  
    - [ ] Load Balancer  
    - [ ] Azure Bastion  
