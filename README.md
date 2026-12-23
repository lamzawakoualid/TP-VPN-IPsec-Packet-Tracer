# TP – Mise en place d’un VPN IPsec site à site (Cisco Packet Tracer)

**Étudiant :** Oualid Lamzawak  
**Environnement :** Cisco Packet Tracer 9.2.0  

## Contenu du dépôt
- `TP_VPN_IPsec_Packet_Tracer.pdf` : Énoncé du TP.
- `Compte_Rendu_TP_VPN_IPsec_Oualid_Lamzawak.pdf` : Compte rendu complet (configuration, réponses aux questions 1 à 42, résultats et captures d’écran).
- `TP_VPN_IPsec_Oualid_Lamzawak.pkt` : Maquette Cisco Packet Tracer fonctionnelle.

## Plan d’adressage
| Équipement | Interface | Adresse IP | Masque | Passerelle |
| --- | --- | --- | --- | --- |
| PC-A | FastEthernet0 | 10.0.0.1 | 255.0.0.0 | 10.0.0.254 |
| Routeur 1 | Fa0/0 | 10.0.0.254 | 255.0.0.0 | — |
| Routeur 1 | Serial0/3/0 | 101.0.0.253 | 255.0.0.0 | — |
| Routeur 3 | Serial0/3/0 | 101.0.0.254 | 255.0.0.0 | — |
| Routeur 3 | Serial0/3/1 | 102.0.0.254 | 255.0.0.0 | — |
| Routeur 2 | Serial0/3/0 | 102.0.0.253 | 255.0.0.0 | — |
| Routeur 2 | Fa0/0 | 30.0.0.254 | 255.0.0.0 | — |
| PC-B | FastEthernet0 | 30.0.0.1 | 255.0.0.0 | 30.0.0.254 |

## Paramètres VPN IPsec
- **Phase 1 (IKE/ISAKMP)** : AES, SHA, Pre-Shared Key (`CLESECRETE`), DH Group 2, Lifetime `86400 s`
- **Phase 2 (IPsec)** : Transform-set `VPNLABO` (`esp-aes esp-sha-hmac`), Crypto-map `CARTEVPN`, ACL `VPN`, Lifetime `86400 s`

## Vérification
- `ping 30.0.0.1` depuis PC-A : **4/4 paquets reçus (0% de perte, 2 ms)**
- `show crypto isakmp sa` : **`QM_IDLE` / `ACTIVE`**
- `show crypto ipsec sa` : **`#pkts encaps: 7`, `#pkts encrypt: 7`, `#pkts decaps: 6`, `#pkts decrypt: 6`**
