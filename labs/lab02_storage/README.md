# 🧪 Lab 02 – Storage

## Cel
- Tworzenie i zabezpieczanie kont Storage  
- Praca z blobami i Azure Files  

## Kroki
1. Utwórz **Storage Account**: `stlab02`, region = `East US`, redundancy = `LRS`.  
2. W sekcji **Networking** wybierz „Public endpoint (selected networks)”.  
3. Utwórz **container** `images`.  
4. Wgraj plik PNG.  
5. Skonfiguruj **soft delete** (blob versioning).  
6. Skopiuj **SAS URL** i sprawdź w przeglądarce.  
7. Utwórz udział plikowy `share1` w **Azure Files**.  
8. Zamontuj udział w Windows:  
   ```powershell
   net use Z: \\stlab02.file.core.windows.net\share1 /u:Azure\\<storageaccountname> <key>
   ```  
