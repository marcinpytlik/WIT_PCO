# 🧪 Lab 05 – Monitoring & Backup

## Cel
- Monitorowanie metryk i logów  
- Tworzenie alertów  
- Backup i Site Recovery  

## Kroki
1. Otwórz **Azure Monitor** → wybierz VM z Lab03 → sprawdź **metrics** (CPU).  
2. Skonfiguruj **Alert rule**: CPU > 70% → email.  
3. Otwórz **Log Analytics Workspace** → uruchom zapytanie KQL:  
   ```kusto
   Perf | take 10
   ```  
4. Włącz **Network Watcher** i uruchom Connection Monitor między `vm-web` a `vm-db`.  
5. Skonfiguruj **Recovery Services Vault** → dodaj backup dla `vm-web`.  
6. Włącz **Azure Site Recovery** → skonfiguruj replikację `vm-web`.  
