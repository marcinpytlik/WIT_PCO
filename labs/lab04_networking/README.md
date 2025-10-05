# 🧪 Lab 04 – Networking

## Cel
- Tworzenie VNet i podsieci  
- Peering, NSG, Bastion  
- Load Balancer  

## Kroki
1. Utwórz VNet `vnet-lab04` z podsieciami `subnet-web`, `subnet-db`.  
2. Utwórz 2 VM: `vm-web`, `vm-db`, każda w innej podsieci.  
3. Skonfiguruj **NSG**: zezwól `HTTP (80)` do `vm-web`, blokuj z internetu do `vm-db`.  
4. Skonfiguruj **Bastion** dla bezpiecznego logowania.  
5. Utwórz drugi VNet `vnet-branch` i połącz go **VNet peering** z `vnet-lab04`.  
6. Utwórz **Load Balancer** → dodaj `vm-web` do backend pool → skonfiguruj probe + rule.  
7. Przetestuj dostęp do publicznego IP LB.  
