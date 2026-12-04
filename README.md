Konfiguracja adresacji IPv6

Projekt sieciowy ze studiów trasowania IPv6 na routerze oraz weryfikację komunikacji.

## Topologia
* Router brzegowy `R1` łączący sieci lokalne (`S1`, `S2`) oraz łącze szeregowe `Serial0/0/0` w stronę `ISP`.
* Hosty klienckie i serwery w dwóch podsieciach `/64` (`Sales`, `Billing`, `Accounting` oraz `Design` / `Projekt`, `Engineering`, `CAD`).
* Włączenie przekazywania pakietów IPv6 (`ipv6 unicast-routing`) na routerze `R1`.
* Przypisanie adresów IPv6 oraz adresów *link-local* (`FE80::1`) jako bramy domyślnej na interfejsach i hostach[cite: 3].

* 
<img width="742" height="456" alt="image" src="https://github.com/user-attachments/assets/8bff23e5-b7d1-4254-a737-b2c218ccd04b" />

## Tabela adresacji

| Urządzenie | Interfejs / Karta | Adres IPv6 / Prefiks | Brama domyślna |
| :--- | :--- | :--- | :--- |
| `R1` | `G0/0` | `2001:DB8:1:1::1/64` 
| `R1` | `G0/1` | `2001:DB8:1:2::1/64`
| `R1` | `S0/0/0` | `2001:DB8:1:A001::2/64`
| `R1` | `Link-local` | `FE80::1`
| `Sales` | `NIC` | `2001:DB8:1:1::2/64` | `FE80::1` |
| `Billing` | Karta sieciowa | `2001:DB8:1:1::3/64` | `FE80::1` |
| `Accounting` | Karta sieciowa | `2001:DB8:1:1::4/64` | `FE80::1` |
| `Design` | Karta sieciowa | `2001:DB8:1:2::2/64` | `FE80::1` |
| `Engineering` | Karta sieciowa | `2001:DB8:1:2::3/64` | `FE80::1` |
| `CAD` | Karta sieciowa | `2001:DB8:1:2::4/64` | `FE80::1` |

 polecenia
```text
enable
configure terminal
ipv6 unicast-routing

interface GigabitEthernet0/0
 ipv6 address 2001:DB8:1:1::1/64
 ipv6 address FE80::1 link-local
 no shutdown

interface GigabitEthernet0/1
 ipv6 address 2001:DB8:1:2::1/64
 ipv6 address FE80::1 link-local
 no shutdown

interface Serial0/0/0
 ipv6 address 2001:DB8:1:A001::2/64
 ipv6 address FE80::1 link-local
 no shutdown
