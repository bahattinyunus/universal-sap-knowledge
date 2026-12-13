<div align="center">

![SAP Hero Banner](_ASSETS/hero_banner.png)

# 🌐 UNIVERSAL SAP KNOWLEDGE BASE
### "Kurumsal Zekanın Dijital Arşivi & Geleceğin ERP Vizyonu"

[![License: MIT](https://img.shields.io/badge/License-MIT-gold.svg)](https://opensource.org/licenses/MIT)
[![SAP: S/4HANA](https://img.shields.io/badge/SAP-S%2F4HANA-blue.svg)](https://www.sap.com/products/erp/s4hana.html)
[![ABAP: 7.5+](https://img.shields.io/badge/ABAP-7.5%2B-blueviolet.svg)](#)
[![Status: Active](https://img.shields.io/badge/Status-Active-brightgreen.svg)](#)
[![Complexity: Enterprise](https://img.shields.io/badge/Complexity-Enterprise-red.svg)](#)

**Universal SAP Knowledge Base**, SAP ekosistemindeki derin teknik bilgileri, modüler süreçleri ve en iyi uygulama (best practice) örneklerini bir araya getiren vizyoner bir bilgi merkezidir. Bu rehber, sadece işlem kodlarından ibaret değil; kurumsal mimarinin felsefesini ve gelecekteki evrimini (AI, Cloud, Clean Core) kapsar.

[📚 Dökümanları Oku](#-mimari-yapı-dominios) • [🛠️ Araçları Keşfet](#-teknik-araçlar-ve-scriptler) • [🧭 Yol Haritası](#-stratejik-yol-haritası-roadmap) • [🤝 Katkıda Bulun](CONTRIBUTING.md)

</div>

---

## 📜 Yeni Nesil ERP Manifestosu (Philosophy)

SAP dünyası artık sadece "veri girişi" yapılan bir ekranlar bütünü değildir. Modern ERP, **"Clean Core"** (Temiz Çekirdek) prensipleri üzerine inşa edilen, yapay zeka ile güçlendirilmiş ve bulut öncelikli bir sinir sistemidir.

1.  **Standardizasyon Güzelliktir:** Mümkün olduğunca standart süreçleri kullanın (S/4HANA Public Cloud ruhu).
2.  **Clean Core:** Standart çekirdeği kirletmeden extention'lar yazın (BTP & Side-by-Side Extensibility).
3.  **Data as Oxygen:** Verinin kalitesi, iş zekasının doğruluğunu belirler.
4.  **UI/UX Devrimi:** SAP GUI'den kopun, Fiori ve modern web teknolojilerini kucaklayın.

---

## 🏛️ Mimari Yapı (DOMINIONS)

Sistem, SAP'nin devasa ekosistemini yönetilebilir "Dominion"lara (Etki Alanları) ayırır. Her bir alan, kendi içinde derin dökümantasyon ve pratik bilgiler içerir.

```mermaid
graph TD
    subgraph "SAP Modern Enterprise Core"
        S4[S/4HANA Clean Core]
        BTP[SAP Business Technology Platform]
    end
    
    subgraph "Dominions"
        FI[💰 Finance]
        LO[📦 Logistics]
        TC[💻 Technology]
    end
    
    S4 --> FI
    S4 --> LO
    BTP --> TC
    BTP -.-> |Side-by-Side Extensibility| S4
    
    style S4 fill:#0034a1,stroke:#fff,stroke-width:2px,color:#fff
    style BTP fill:#5c2d91,stroke:#fff,stroke-width:2px,color:#fff
    style FI fill:#2d2d2d,color:#fff
    style LO fill:#2d2d2d,color:#fff
    style TC fill:#2d2d2d,color:#fff
```

| Dominion | Derinlik Alanları | Durum | Bağlantı |
| :--- | :--- | :--- | :--- |
| **💰 FINANCE** | FI/CO, Asset Management, Treasury, Group Reporting | 🟢 Stabil | [Kütüphaneye Git](DOMINION_FINANCE/README.md) |
| **📦 LOGISTICS** | MM, SD, PP | 🟡 Genişliyor | [Kütüphaneye Git](DOMINION_LOGISTICS/README.md) |
| **🚚 SUPPLY CHAIN** | EWM, TM, IBP | 🟣 Yeni | [Kütüphaneye Git](DOMINION_SUPPLY_CHAIN/README.md) |
| **👥 HCM** | Core HR, SuccessFactors | 🟣 Yeni | [Kütüphaneye Git](DOMINION_HCM/README.md) |
| **💻 TECHNOLOGY** | ABAP Cloud, BTP, Fiori/UI5 | 🔴 Güncelleniyor | [Kütüphaneye Git](DOMINION_TECH/README.md) |
| **🗺️ REFERENCE** | T-Codes, Glossary, SOP | 🔵 Referans | [Rehberi Aç](_REFERENCE/T_CODES.md) |
| **🆘 TROUBLE** | Troubleshooting & Error DB | 🔶 Yeni | [Rehberi Aç](_REFERENCE/TROUBLESHOOTING.md) |

---

## 🔄 Kritik Süreç Akışları (Business Flows)

Kurumsal dünyadaki verinin yolculuğunu interaktif şemalarla inceleyin:

### 1. Order-to-Cash (Satıştan Tahsilata)
```mermaid
sequenceDiagram
    participant Customer
    participant SD as SAP SD (Sales)
    participant MM as SAP MM (Stok)
    participant FI as SAP FI (Accounting)
    
    Customer->>SD: Sipariş Ver (VA01)
    SD->>MM: Stok Kontrolü & Teslimat (VL01N)
    MM->>SD: Mal Çıkışı & Sevkiyat (MIGO)
    SD->>FI: Fatura Kes (VF01)
    FI->>Customer: Tahsilat Bekle
```

### 2. Procure-to-Pay (İhtiyaçtan Ödemeye)
```mermaid
sequenceDiagram
    participant Depo
    participant MM as SAP MM (Satın Alma)
    participant Vendor
    participant FI as SAP FI (Muhasebe)
    
    Depo->>MM: Satın Alma Talebi (ME51N)
    MM->>Vendor: Sipariş Geç (ME21N)
    Vendor->>Depo: Malı Gönder
    Depo->>MM: Mal Kabulü Yap (MIGO)
    Vendor->>FI: Fatura Gönder
    FI->>MM: Fatura Kontrolü (MIRO)
    FI->>Vendor: Ödeme Yap (F110)
```

---

## 🥋 SAP Academy: Bilginin Yolu

SAP dünyasında bir usta olmak için takip etmeniz gereken gelişim seviyeleri:

```mermaid
quadrantChart
    title SAP Mastery Matrix
    x-axis "Teorik Bilgi" --> "Pratik Deneyim"
    y-axis "Teknik Odak" --> "Fonksiyonel Odak"
    quadrant-1 "Solution Architect"
    quadrant-2 "Business Consultant"
    quadrant-3 "Infrastructure Engineer"
    quadrant-4 "Full-Stack Developer"
    "FI/CO Master": [0.8, 0.9]
    "ABAP Ninja": [0.9, 0.2]
    "BTP Architect": [0.7, 0.4]
    "MM Specialist": [0.4, 0.8]
```

### 🏆 Seviye Kartları
*   **⚪ Beyaz Kuşak (Newbie):** SAP GUI'yi açabiliyor, temel navigasyonu biliyor.
*   **🔵 Mavi Kuşak (Specialist):** En az bir modülde (FI/MM/SD) derinleşmiş, rapor çekebiliyor.
*   **🟤 Kahverengi Kuşak (Expert):** Konfigürasyon yapabiliyor, çözüm mimarisi kurguluyor.
*   **⚫ Siyah Kuşak (Sensei):** BTP, Clean Core ve AI stratejilerini yönetiyor.

---

## 🚀 Stratejik Yol Haritası (Roadmap)

SAP bilgisini nereye götürüyoruz? İşte bu reponun ve modern SAP danışmanının gelişim haritası:

![BTP Elite](_ASSETS/btp_elite.png)

### 📍 Faz 1: Temeller (Mevcut)
- [x] Temel Modül Dökümantasyonları (FI/CO, MM/SD).
- [x] Kritik T-Code Veritabanı.
- [x] Altyapı Scriptleri (T-Code Mapper).

### 📍 Faz 2: Gelişmiş Entegrasyonlar
![AI Joule](_ASSETS/ai_joule.png)

- [ ] **BTP (Business Technology Platform):** CAP ve RAP modellerinin entegrasyonu.
- [ ] **Clean Core Stratejileri:** Side-by-side extension örnekleri.
- [ ] **S/4HANA Geçiş Rehberi:** Brownfield vs Greenfield analizleri.

### 📍 Faz 3: Gelecek (AI & Autonomous ERP)
- [ ] **Joule:** SAP'nin AI asistanı ile etkileşim senaryoları.
- [ ] **Predictive Analytics:** MM ve SD süreçlerinde tahminleme modelleri.
- [ ] **Blockchain in Supply Chain:** İzlenebilirlik rehberi.

---

## 📊 Cinematic Stats: SAP Ekosistemi

Kurumsal dünyanın devasa boyutlarını görselleştirin:

| Metrik | Değer | Etki |
| :--- | :--- | :--- |
| **Global Ticaret** | %77 | Dünyadaki her 100 işlemden 77'si SAP üzerinden geçer. |
| **HANA Hızı** | 10.000x | Geleneksel veritabanlarına göre 10 bin kat daha hızlı raporlama. |
| **Clean Core** | %100 | Geleceğin standart dökümantasyon hedefi. |
| **Joule ROI** | %40 | AI asistanı ile verimlilik artış potansiyeli. |

---

## 🛠️ Teknik Araçlar ve Scriptler

Repo içerisinde SAP danışmanları ve geliştiricileri için hızlandırıcı araçlar yer almaktadır:

### 🔍 SAP T-Code Mapper
T-Code veritabanında hızlı arama yapmanızı sağlayan Python aracı.
```bash
python scripts/tcode_mapper.py MM01
```

---

## 📊 Ekosistem İstatistikleri ve Teknolojiler

Bu repo sadece döküman değil, bir teknoloji yığınıdır:

*   **Backend:** ABAP 7.5+, ABAP Cloud (RAP/CAP).
*   **Infrastructure:** Python 3.x (Helping Scripts).
*   **Frontend:** SAP Fiori (Elements & Freestyle), UI5.
*   **Database:** SAP HANA (In-Memory Performance).

---

## 🚀 Nasıl Katkıda Bulunursunuz?

Geleceğin SAP mimarisini birlikte inşa edelim:
1.  **Fork** edin ve kendi dominion'unuzu yaratın.
2.  **Issue** açarak eksik gördüğünüz kurumsal süreçleri bildirin.
3.  **PR** göndererek teknik makalelerinizi paylaşın.

<div align="center">

**[Universal SAP Knowledge Base]** - *Build for the Enterprise, Scale for the Future.*
*"Data is the fuel, SAP is the engine, You are the pilot."*

</div>
ਊ瀼愠楬湧∽散瑮牥㸢 㰠畳㹢敄楳湧戠⁹猼牴湯㹧牁瑡䐠湹浡捩㱳猯牴湯㹧⼼畳㹢㰊瀯ਾ

---

<!-- ARAT-DYNAMICS-BRAND -->
<div align="center">

<h3>🌐 UNIVERSAL SAP KNOWLEDGE BASE — SİSTEM TASARIMI</h3>

<p>
  <i>Disiplinler arası sistem düşüncesi ve ileri teknoloji odağında geliştirilen proje.</i>
</p>

<p>
  <a href="https://github.com/ARAT-DYNAMICS">
    <img src="https://img.shields.io/badge/ARAT_DYNAMICS-ENGINEERING-0B1F3A?style=for-the-badge" alt="Arat Dynamics Engineering" />
  </a>
  <a href="https://github.com/bahattinyunus/universal-sap-knowledge#readme">
    <img src="https://img.shields.io/badge/PROJECT%20FOCUS-S%C4%B0STEM%20TASARIMI-C8102E?style=for-the-badge" alt="PROJECT FOCUS: SİSTEM TASARIMI" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/OPEN_SOURCE-ARAT_DYNAMICS-1E293B?style=for-the-badge" alt="Open source by Arat Dynamics" />
  </a>
</p>

<p>
  <strong>Building What Comes Next</strong><br/>
  <sub>Tasarım &amp; Mühendislik: <a href="https://github.com/ARAT-DYNAMICS"><strong>Arat Dynamics</strong></a> &nbsp;·&nbsp; <a href="https://github.com/bahattinyunus"><strong>Bahattin Yunus ÇETİN</strong></a></sub>
</p>

<p>
  <sub><a href="https://github.com/bahattinyunus/universal-sap-knowledge#readme">↑ Başa Dön</a></sub>
</p>

</div>
<!-- /ARAT-DYNAMICS-BRAND -->
