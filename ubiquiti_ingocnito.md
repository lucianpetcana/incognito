# Ubiquiti – plan echipamente pentru cafenea (Basic / Medium / Future‑proof)

Obiectiv: rețea stabilă pentru o cafenea (Wi‑Fi clienți și POS/IoT), supraveghere video, management centralizat – în doua coșuri de cumpărături.
Ipoteze: 80–200 m², 60–120 clienți/zi, 10–30 device‑uri simultane Wi‑Fi, 2–6 camere, backhaul pe cablu Cat6, preferabil PoE.

## Basic (minim) – configurația finală
- Gateway/Controller: Cloud Gateway Ultra (CG‑Ultra)
- NVR: UCK‑G2‑Plus SAU UNVR (alternativă)
  - **UCK‑G2‑Plus**: 1× HDD 2.5" max 5TB, suport 24× HD / 14× 2K / 8× 4K
  - **UNVR** (alternativă €270): 4× bay HDD 2.5"/3.5", suport 60× HD / 30× 2K / 18× 4K
  - Pentru 10× G5 Dome: UCK‑G2+ cu 5TB ≈ 21 zile vs UNVR cu 4× HDD 4TB ≈ 45-60 zile retenție
- Switch-uri:
  - sw01 (subsol): USW‑Lite‑8‑PoE (4× PoE, 60W)
  - sw02 (parter): USW‑Ultra‑60W (8× PoE, 52W)
  - sw03 (etaj1+2): USW‑Ultra‑60W (8× PoE, 52W)
- AP-uri: 4× U6+ (subsol 1, parter 2, etaj1 1) + 1× U6‑Mesh cablat (terasă)
- Camere: 10× G5 Dome + 1× G4 Doorbell Lite (5W PoE)

- Observații: soluție low‑cost, management simplu; PoE și stocare separate de gateway.

### Lista echipamente Configurația A
- 1× Cloud Gateway Ultra
- 1× UCK‑G2‑Plus (upgrade HDD la 4–5 TB recomandat)
sau
- 1x NVR
- 1× USW‑Lite‑8‑PoE (subsol)
- 2× USW‑Ultra‑60W (parter + etaj1/2)
- 3× U6+ (AP interior)
- 1× U6‑Mesh (terasă, cablat)
- 10× G5 Dome
- 1× G4 Doorbell Lite
- Cablare: patch‑panel, patch‑corduri, Cat6 bulk

### Port map și buget PoE – Configurația A

#### sw01 – Subsol (USW‑Lite‑8‑PoE: 4× PoE, 60W) | **Alimentat din**: CG‑Ultra
- P1: uplink din CG‑Ultra (non‑PoE)
- P2: UCK‑G2‑Plus (5W)
- P3: CCTV1 G5 Dome (4W)
- P4: U6+ Subsol (9W)
- P5–P8: libere (4× porturi non‑PoE)
- **TOTAL**: 18W din 60W | **PoE liber**: 42W | **Porturi libere**: 1 PoE + 4 non‑PoE

#### sw02 – Parter (USW‑Ultra‑60W: 8× PoE, 52W) | **Alimentat din**: CG‑Ultra
- P1: uplink din CG‑Ultra (non‑PoE)
- P2: CCTV2 G5 Dome (4W)
- P3: CCTV3 G5 Dome (4W)
- P4: CCTV4 G5 Dome (4W)
- P5: CCTV5 G5 Dome (4W)
- P6: UVC‑Doorbell (5W)
- P7: U6+ Parter (9W)
- P8: liber
- **TOTAL**: 30W din 52W | **PoE liber**: 22W | **Porturi libere**: 1 PoE

#### sw03 – Etaj1+2 (USW‑Ultra‑60W: 8× PoE, 52W) | **Alimentat din**: CG‑Ultra
- P1: uplink din CG‑Ultra (non‑PoE)
- P2: CCTV6 G5 Dome (4W)
- P3: CCTV7 G5 Dome (4W)
- P4: CCTV8 G5 Dome (4W)
- P5: CCTV9 G5 Dome (4W)
- P6: CCTV10 G5 Dome (4W)
- P7: U6+ Etaj 1 (9W)
- P8: U6‑Mesh Terasă (13W)
- **TOTAL**: 42W din 52W | **PoE liber**: 10W | **Porturi libere**: 0 PoE

**Total sistem Configurația A**: 90W PoE consumat din 164W disponibil | 74W rezervă (45% headroom) ✅

### Schema arhitectură – Configurația A

```mermaid
graph TB
    subgraph "Subsol"
        DIGI[DIGI ONT]
        CG[Cloud Gateway Ultra]
        UCK[UCK-G2-Plus]
        SW01[USW-Lite-8-PoE]
        AP_SUB[U6+ Subsol]
        CAM1[CCTV1]
    end
    
    subgraph "Parter"
        SW02[USW-Ultra-60W]
        AP_P1[U6+ Parter 1]
        AP_P2[U6+ Parter 2]
        DOORBELL[G4 Doorbell]
        CAM2[CCTV2]
        CAM3[CCTV3]
        CAM4[CCTV4]
        CAM5[CCTV5]
    end
    
    subgraph "Etaj 1"
        SW03[USW-Ultra-60W]
        AP_E1[U6+ Etaj1]
        CAM6[CCTV6]
        CAM7[CCTV7]
        CAM8[CCTV8]
    end
    
    subgraph "Etaj 2"
        CAM9[CCTV9]
        CAM10[CCTV10]
    end
    
    subgraph "Terasă"
        AP_TER[U6-Mesh]
    end
    
    %% Connections
    DIGI --> CG
    CG --> SW01
    SW01 --> UCK
    SW01 --> SW02
    SW01 --> SW03
    SW01 --> AP_SUB
    SW01 --> CAM1
    
    SW02 --> AP_P1
    SW02 --> AP_P2
    SW02 --> DOORBELL
    SW02 --> CAM2
    SW02 --> CAM3
    SW02 --> CAM4
    SW02 --> CAM5
    
    SW03 --> AP_E1
    SW03 --> CAM6
    SW03 --> CAM7
    SW03 --> CAM8
    SW03 --> CAM9
    SW03 --> CAM10
    SW03 --> AP_TER
    
    %% Styling
    classDef gateway fill:#e1f5fe
    classDef switch fill:#f3e5f5
    classDef ap fill:#e8f5e8
    classDef camera fill:#fff3e0
    classDef storage fill:#fce4ec
    
    class CG gateway
    class SW01,SW02,SW03 switch
    class AP_SUB,AP_P1,AP_P2,AP_E1,AP_TER ap
    class CAM1,CAM2,CAM3,CAM4,CAM5,CAM6,CAM7,CAM8,CAM9,CAM10,DOORBELL camera
    class UCK storage
```

## Planul B (centralizat PoE) – configurația finală
- Gateway/Controller/PoE: UDM‑SE (€449) – 8 porturi (4× PoE + 4× PoE+), 180W total
  - **Stocare internă**: 128GB SSD + **1× bay HDD 3.5"** (până la 16TB)
  - **Cu HDD 4TB**: ~21 zile retenție pentru 11 camere
  - **Cu HDD 8TB**: ~42 zile retenție pentru 11 camere
- **NVR opțional**: UCK‑G2‑Plus SAU UNVR – doar dacă vrei stocare suplimentară
  - **UNVR + 4× HDD**: pentru retenție foarte lungă (60+ zile)
- Topologie centralizată din subsol:
  - UDM‑SE + 3× PoE++ Injector (60W) alimentate din AC
  - 3 cabluri PoE++ către etaje pentru alimentarea switch‑urilor
  - Switch‑urile oferă PoE local pentru camere
  - AP‑urile pe AC local
- Switch‑uri pe etaje:
  - sw01 (subsol): direct din UDM‑SE (1× AP + 1× cameră)
  - sw02 (parter): USW‑Ultra‑60W alimentat PoE++ din subsol
  - sw03 (etaj1): USW‑Ultra‑60W alimentat PoE++ din subsol  
  - sw04 (exterior): USW‑Ultra‑60W alimentat PoE++ din subsol
- AP‑uri: 3× U6+ (subsol 1, parter 1, etaj1 1) + 1× U6‑Mesh cablat (terasă)
- Camere: 10× G5 Dome + 1× G4 Doorbell Lite (5W PoE)
- Observații: scalabilitate mare, management centralizat, PoE centralizat.

### Lista echipamente Configurația B
- 1× UDM‑SE (€449) + HDD 4TB/8TB (€100-200)
- 1× UCK‑G2‑Plus SAU UNVR (€270) – **opțional**
- 3× PoE++ Injector 60W (~€50‑70 fiecare)
- 3× USW‑Ultra‑60W (parter + etaj1 + exterior)
- 3× U6+ (AP interior)
- 1× U6‑Mesh (terasă, cablat)
- 10× G5 Dome
- 1× G4 Doorbell Lite
- Cablare: patch‑panel, patch‑corduri, Cat6 bulk

### Port map și buget PoE – Configurația B

#### UDM‑SE – Subsol (8× PoE: 4× PoE + 4× PoE+, 180W) | **Alimentat din**: DIGI ONT
- P1: uplink DIGI (non‑PoE)
- P2: UCK‑G2‑Plus SAU UNVR (5W) – **opțional**
- P3: CCTV1 G5 Dome (4W)
- P4: U6+ Subsol (9W)
- P5: PoE++ Injector #1 → sw02 Parter (30W)
- P6: PoE++ Injector #2 → sw03 Etaj1 (30W)
- P7: PoE++ Injector #3 → sw04 Exterior (30W)
- P8: liber
- **TOTAL**: 108W din 180W | **PoE liber**: 72W | **Porturi libere**: 1 PoE

#### sw02 – Parter (USW‑Ultra‑60W: 8× PoE, 52W) | **Alimentat din**: UDM‑SE P5 (PoE++ Injector #1)
- P1: uplink PoE++ din UDM‑SE (non‑PoE local)
- P2: CCTV2 G5 Dome (4W)
- P3: CCTV3 G5 Dome (4W)
- P4: CCTV4 G5 Dome (4W)
- P5: CCTV5 G5 Dome (4W)
- P6: UVC‑Doorbell (5W)
- P7: U6+ Parter (9W) – AC local
- P8: liber
- **TOTAL**: 30W din 52W | **PoE liber**: 22W | **Porturi libere**: 1 PoE

#### sw03 – Etaj1 (USW‑Ultra‑60W: 8× PoE, 52W) | **Alimentat din**: UDM‑SE P6 (PoE++ Injector #2)
- P1: uplink PoE++ din UDM‑SE (non‑PoE local)
- P2: CCTV6 G5 Dome (4W)
- P3: CCTV7 G5 Dome (4W)
- P4: CCTV8 G5 Dome (4W)
- P5: U6+ Etaj 1 (9W) – AC local
- P6–P8: libere
- **TOTAL**: 21W din 52W | **PoE liber**: 31W | **Porturi libere**: 3 PoE

#### sw04 – Exterior (USW‑Ultra‑60W: 8× PoE, 52W) | **Alimentat din**: UDM‑SE P7 (PoE++ Injector #3)
- P1: uplink PoE++ din UDM‑SE (non‑PoE local)
- P2: CCTV9 G5 Dome (4W)
- P3: CCTV10 G5 Dome (4W)
- P4: U6‑Mesh Terasă (13W)
- P5–P8: libere
- **TOTAL**: 21W din 52W | **PoE liber**: 31W | **Porturi libere**: 4 PoE

**Total sistem Configurația B**: 170W PoE consumat din 336W disponibil | 166W rezervă (49% headroom) ✅

### Schema arhitectură – Configurația B

```mermaid
graph TB
    subgraph "Subsol - Rack centralizat"
        DIGI[DIGI ONT]
        UDM[UDM-SE]
        UCK[UCK-G2-Plus/UNVR]
        AP_SUB[U6+ Subsol]
        CAM1[CCTV1]
        INJ1[PoE++ Injector 1]
        INJ2[PoE++ Injector 2]
        INJ3[PoE++ Injector 3]
    end
    
    subgraph "Parter"
        SW02[USW-Ultra-60W]
        AP_P1[U6+ Parter 1]
        AP_P2[U6+ Parter 2]
        DOORBELL[G4 Doorbell]
        CAM2[CCTV2]
        CAM3[CCTV3]
        CAM4[CCTV4]
        CAM5[CCTV5]
    end
    
    subgraph "Etaj 1"
        SW03[USW-Ultra-60W]
        AP_E1[U6+ Etaj1]
        CAM6[CCTV6]
        CAM7[CCTV7]
        CAM8[CCTV8]
    end
    
    subgraph "Etaj 2"
        CAM9[CCTV9]
    end
    
    subgraph "Terasă/Exterior"
        SW04[USW-Ultra-60W]
        AP_TER[U6-Mesh]
        CAM10[CCTV10]
    end
    
    %% Network connections
    DIGI --> UDM
    UDM --> UCK
    UDM --> AP_SUB
    UDM --> CAM1
    UDM --> INJ1
    UDM --> INJ2
    UDM --> INJ3
    
    INJ1 -->|PoE++| SW02
    INJ2 -->|PoE++| SW03
    INJ3 -->|PoE++| SW04
    
    SW02 --> AP_P1
    SW02 --> AP_P2
    SW02 --> DOORBELL
    SW02 --> CAM2
    SW02 --> CAM3
    SW02 --> CAM4
    SW02 --> CAM5
    
    SW03 --> AP_E1
    SW03 --> CAM6
    SW03 --> CAM7
    SW03 --> CAM8
    SW03 --> CAM9
    
    SW04 --> AP_TER
    SW04 --> CAM10
    
    %% Styling
    classDef gateway fill:#e1f5fe
    classDef switch fill:#f3e5f5
    classDef ap fill:#e8f5e8
    classDef camera fill:#fff3e0
    classDef storage fill:#fce4ec
    classDef injector fill:#f1f8e9
    
    class UDM gateway
    class SW02,SW03,SW04 switch
    class AP_SUB,AP_P1,AP_P2,AP_E1,AP_TER ap
    class CAM1,CAM2,CAM3,CAM4,CAM5,CAM6,CAM7,CAM8,CAM9,CAM10,DOORBELL camera
    class UCK storage
    class INJ1,INJ2,INJ3 injector
```





## Accesorii recomandate (toate nivelurile)
- Bobină cablu Cat6/Cat6a solid (LSZH), prize/cupe keystone, plăci perete
- Injectoare PoE de rezervă (dacă rămâi fără porturi PoE)
- Sertizor + tester cabluri, bride velcro, etichete
- Senzor temperatură rack, PDU cu protecție la supratensiune

## Configurare rapidă (checklist)
- [ ] VLAN „Guest” pentru clienți (isolare client‑to‑client, limită viteză)
- [ ] VLAN „POS/Backoffice” separat (SSIDs distincte: Cafe‑Guest / Cafe‑Staff)
- [ ] IP static pentru camere și NVR; profil PoE corect pe porturi
- [ ] QoS pentru terminale de plăți/VoIP; blocare multicast inutil pe Guest
- [ ] Actualizări firmware + backup configurație; alertare e‑mail/Telegram

## Estimări cost (orientativ, fără TVA)
- **Configurația A**: ~€1.200–1.500 (echipamente principale)
- **Configurația B**: ~€1.600–1.900 (echipamente principale)


## Tabel comparativ echipamente

| Echipament UniFi | Configurația A | Configurația B |
|------------------|----------------|----------------|
| **Gateway/Controller** |
| Cloud Gateway Ultra | 1 buc | - |
| UDM‑SE | - | 1 buc |
| **NVR/Stocare** |
| UCK‑G2‑Plus | 1 buc | - (**opțional**) |
| UNVR | - (opțional) | - (**opțional**) |
|| **HDD 3.5"** | - | **1× HDD 4-8TB** |
| **Switch‑uri** |
| USW‑Lite‑8‑PoE | 1 buc | - |
| USW‑Ultra‑60W | 2 buc | 3 buc |
| **Backup/Alimentare** |
| PoE++ Injector 60W | - | 3 buc |
| **Access Points** |
| U6+ | 3 buc | 3 buc |
| U6‑Mesh | 1 buc | 1 buc |
| **Camere** |
| G5 Dome | 10 buc | 10 buc |
| G4 Doorbell Lite | 1 buc | 1 buc |
| **Caracteristici** |
| Backup camere | ❌ Nu | ❌ Nu |
| Management integrat | Separat (CG‑Ultra + UCK) | Integrat (UDM‑SE) |
| Scalabilitate | Limitată | Mare (100+ device‑uri) |
| Complexitate instalare | Simplă | Medie |
| **Estimare cost** |
| Echipamente principale | ~€1.200‑1.500 | ~€1.600‑1.900 |



