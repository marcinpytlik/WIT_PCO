# 📝 Dodatkowe ćwiczenia – AZ-104

Poniżej 20 dodatkowych zadań do kursu AZ-104 (Identity, Storage, Compute, Networking, Monitoring).

---

## Identity & Governance

1. **Grupy dynamiczne (Średnie, 4 pkt)**  
Utwórz grupę dynamiczną, która automatycznie zbiera użytkowników z atrybutem `department = IT`.  
✅ Kryterium: nowo dodany użytkownik z `department=IT` pojawia się w grupie w ≤ 5 min.

2. **RBAC – zakres precyzyjny (Średnie, 4 pkt)**  
Nadaj rolę `Reader` tylko na poziomie jednego zasobu (np. Storage).  
✅ Kryterium: użytkownik widzi tylko wskazany zasób.

3. **Policy Initiative (Trudne, 6 pkt)**  
Stwórz initiative wymuszającą: `env` tag + blokadę publicznych IP dla VM.  
✅ Kryterium: brak tagu → odrzucony, VM z public IP → odrzucona.

---

## Storage

4. **SAS z ograniczeniem IP (Średnie, 4 pkt)**  
Wygeneruj SAS dla blobu z zakresem IP i czasem ważności 1h.  
✅ Kryterium: działa tylko z wybranego IP i tylko 1h.

5. **Lifecycle Management (Średnie, 4 pkt)**  
Reguła: blob → Cool po 7 dniach, Archive po 30 dniach.  
✅ Kryterium: symulacja rule preview poprawna.

6. **Private Endpoint (Trudne, 6 pkt)**  
Dodaj Private Endpoint do Storage i zablokuj publiczny dostęp.  
✅ Kryterium: dostęp działa tylko z VNet.

---

## Compute

7. **VM – Custom Script Extension (Średnie, 4 pkt)**  
Rozszerzenie instalujące IIS na VM.  
✅ Kryterium: strona testowa na porcie 80.

8. **VM Scale Set – autoskalowanie (Trudne, 6 pkt)**  
Reguła: +1 instancja przy CPU >70% przez 10 min.  
✅ Kryterium: skalowanie działa wg metryki.

9. **App Service – Deployment Slot (Średnie, 4 pkt)**  
Dodaj slot `staging`, wdroż demo i zrób swap.  
✅ Kryterium: staging → production z nową wersją.

10. **Bicep – parametryzacja (Średnie, 4 pkt)**  
Szablon Bicep tworzący RG i Storage z parametrami.  
✅ Kryterium: wdrożenie działa, `what-if` zgodny.

---

## Networking

11. **UDR + appliance (Trudne, 6 pkt)**  
Dodaj UDR, aby ruch między podsieciami szedł przez VM-appliance.  
✅ Kryterium: traceroute przechodzi przez appliance.

12. **NSG – priorytety (Średnie, 4 pkt)**  
Reguła: deny 3389 z Internetu, allow z IP biura.  
✅ Kryterium: RDP działa tylko z biura.

13. **Private DNS Zone (Średnie, 4 pkt)**  
Skonfiguruj `priv.contoso.local`, rekord A dla usługi.  
✅ Kryterium: VM w VNet rozwiązuje nazwę na prywatny IP.

14. **Bastion (Łatwe, 2 pkt)**  
Połącz się do VM bez publicznego IP.  
✅ Kryterium: sesja działa w portalu.

15. **Load Balancer – probe (Średnie, 4 pkt)**  
Skonfiguruj LB probe TCP:80 i regułę.  
✅ Kryterium: status backendu = healthy.

16. **Application Gateway (Trudne, 6 pkt)**  
Wdróż App Gateway (WAF v2) z Web App.  
✅ Kryterium: dostęp przez AG, logi w WAF.

---

## Monitoring & Backup

17. **Azure Monitor – alert + Action Group (Średnie, 4 pkt)**  
Reguła: CPU>70%, akcja: email.  
✅ Kryterium: przychodzi e‑mail alert.

18. **Log Analytics – KQL (Średnie, 4 pkt)**  
Zapytanie: średnie CPU per VM w 24h.  
✅ Kryterium: tabela `Computer`, `AvgCPU`.

19. **Backup – retencja (Średnie, 4 pkt)**  
Backup polityka 12 m-cy, VM.  
✅ Kryterium: job widoczny w Vault.

20. **Site Recovery – test failover (Trudne, 6 pkt)**  
ASR dla VM, wykonaj test failover.  
✅ Kryterium: status succeeded, raport w Vault.
