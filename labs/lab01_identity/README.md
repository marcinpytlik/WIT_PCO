# 🧪 Lab 01 – Identity & Governance

## Cel
- Tworzenie użytkowników i grup w Entra ID (Azure AD)  
- Wdrażanie RBAC  
- Konfiguracja polityk i tagów  

## Kroki
1. Zaloguj się do [Azure Portal](https://portal.azure.com).  
2. Przejdź do **Microsoft Entra ID** → **Users** → **+ New user**.  
3. Dodaj dwóch użytkowników testowych (np. `labuser1`, `labuser2`).  
4. Utwórz grupę `LabAdmins` i dodaj użytkowników.  
5. Otwórz **Subscriptions** → wybierz swoją subskrypcję → **Access control (IAM)** → **Add role assignment**.  
6. Przypisz rolę `Contributor` do grupy `LabAdmins`.  
7. Włącz **Resource groups** → utwórz nową RG `rg-lab01`.  
8. Dodaj **tags**: `env=lab`, `owner=student`.  
9. Włącz **Policy** → utwórz politykę wymuszającą tag `env`.  
