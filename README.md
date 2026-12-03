<div align="center">

# 🖥️ Home Lab: Proxmox + Zabbix ile Altyapı İzleme

**Eski bir dizüstü bilgisayardan sanallaştırma sunucusu, üzerinde gerçek zamanlı izleme ve telefona anlık bildirim.**

![Proxmox](https://img.shields.io/badge/Proxmox%20VE-9.2-E57000?logo=proxmox&logoColor=white)
![Zabbix](https://img.shields.io/badge/Zabbix-6.0%20LTS-D40000?logo=zabbix&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu%20Server-24.04-E95420?logo=ubuntu&logoColor=white)
![SNMP](https://img.shields.io/badge/SNMP-v2c-2C7BE5)
![Telegram](https://img.shields.io/badge/Alerts-Telegram-26A5E4?logo=telegram&logoColor=white)

<img src="docs/images/01-dashboard.png" alt="Zabbix Ev Lab Dashboard" width="900">

</div>

---

## 📌 Bu proje ne yapıyor?

Günlük kullanımdan çıkmış ~10 yıllık bir dizüstü bilgisayarı **Proxmox VE** sanallaştırma sunucusuna çevirdim. Üzerine kurduğum **Zabbix** ile sunucuyu, sanal makineleri ve ağ cihazını izliyorum. Bir şey bozulduğunda **Telegram'dan** anında mesaj geliyor, düzelince "çözüldü" mesajı geliyor.

Amaç: gerçek bir sistem/ağ operasyon ortamını evde kurmak ve işletmek.

## 🧭 İçindekiler

1. [Mimari](#-mimari)
2. [Kullanılan donanım ve yazılımlar](#-kullanılan-donanım-ve-yazılımlar)
3. [Neler yaptım?](#-neler-yaptım)
4. [Ekran görüntüleri](#-ekran-görüntüleri)
5. [Güvenlik notları](#-güvenlik-notları)
6. [Öğrendiklerim](#-öğrendiklerim)
7. [Sıradaki adımlar](#-sıradaki-adımlar)

## 🏗️ Mimari

```mermaid
flowchart LR
    NET((Internet)) --- KEEN[Keenetic Router<br/>192.168.10.1]
    KEEN --- ZYX[Zyxel VMG3625-T50B<br/>Switch modunda<br/>192.168.10.5]

    subgraph LAB[Proxmox VE Sunucusu - 192.168.10.101]
        VM100[VM 100: Ubuntu Server<br/>Zabbix Server<br/>192.168.10.115]
    end

    VM100 -- HTTP API<br/>PVEAuditor token --> LAB
    VM100 -- SNMP v2c --> ZYX
    VM100 -- Alarm --> TG[Telegram Bot]
    TG --> PHONE[Telefon]
```

> Ağ yapısı sadeleştirilmiştir. Oklar izleme ve bildirim akışını gösterir.

## 🧰 Kullanılan donanım ve yazılımlar

| Katman | Detay |
|---|---|
| Sunucu | HP Pavilion Power 15-cb0xx, Intel Core i7-7700HQ, 16 GB RAM |
| Sanallaştırma | Proxmox VE 9.2 (KVM/QEMU) |
| İzleme sunucusu | Ubuntu Server 24.04 LTS (VM 100) |
| İzleme | Zabbix 6.0 LTS, MariaDB, Apache2, PHP |
| Uzaktan erişim | Tailscale |
| Ağ cihazları | Keenetic router, Zyxel VMG3625-T50B (eski modemden dönüştürülen switch) |
| Bildirim | Telegram Bot API (Zabbix webhook medya türü) |

## 🔧 Neler yaptım?

### 1. Sanallaştırma altyapısı
- Eski dizüstüne Proxmox VE kurdum, yönetim ağını ve izole **LAN / DMZ** köprülerini (`vmbr0`, `vmbr1`, `vmbr2`) hazırladım.
- Ubuntu Server, pfSense, Pardus, DMZ web sunucusu ve Windows Server 2025 için sanal makineleri oluşturdum.
- Güncelleme öncesi **snapshot** alarak geri dönüş noktası oluşturdum.

### 2. Zabbix kurulumu
- Ubuntu Server üzerine Zabbix Server, MariaDB, Apache2 ve Zabbix Agent kurdum, 6.0.48'den 6.0.49'a yükselttim.
- CPU, RAM, disk, ağ trafiği ve servis durumlarını izledim.

### 3. Proxmox API entegrasyonu
- Zabbix için ayrı bir Proxmox kullanıcısı ve **API token** oluşturdum.
- En az yetki prensibiyle yalnızca `PVEAuditor` rolü verdim.
- Resmî **Proxmox VE by HTTP** şablonuyla düğüm, depolama ve sanal makine metriklerini otomatik keşfettirdim.

### 4. Ağ cihazı izleme (SNMP)
- Eski **Zyxel VMG3625-T50B** modemi DHCP'yi kapatıp statik IP vererek **switch** olarak yeniden kullanıma kazandırdım.
- Cihazda SNMP'yi açıp varsayılan `public`/`private` topluluk adlarını değiştirdim.
- `snmpwalk` ile doğruladıktan sonra Zabbix'e **Network Generic Device by SNMP** şablonuyla ekledim.

### 5. Alarm ve bildirim
- Telegram botu oluşturup Zabbix webhook medya türüne bağladım.
- "Uyarı ve üstü" sorunlar için bir **trigger action** yazdım, kurtarma mesajını da ekledim.
- Zyxel'e erişimi bilerek keserek zinciri uçtan uca test ettim: sorun mesajı ve çözüldü mesajı telefona geldi.

### 6. Dashboard
- Proxmox düğümünün CPU, RAM, disk ve ağ trafiği grafiklerini tek bir Zabbix kontrol panelinde topladım.

## 🖼️ Ekran görüntüleri

### Merkezi dashboard
<img src="docs/images/01-dashboard.png" alt="Dashboard" width="900">

### Telegram bildirimi (sorun ve çözüldü)
<img src="docs/images/02-telegram-alert.png" alt="Telegram bildirimi" width="320">

### Alarmın tetiklenmesi (Zabbix Sorunlar ekranı)
Zyxel'e erişim bilerek kesildiğinde Zabbix `Generic SNMP: Unavailable by ICMP ping` sorununu açıyor, aynı anda Telegram mesajı gidiyor.

<img src="docs/images/06-zabbix-problem-alert.png" alt="Zabbix sorun ekranı" width="900">

### Proxmox sanal makineler
<img src="docs/images/03-proxmox-vms.png" alt="Proxmox VM listesi" width="900">

### Zabbix sunucu listesi
<img src="docs/images/04-zabbix-hosts.png" alt="Zabbix hosts" width="900">

### Zyxel switch SNMP verileri
<img src="docs/images/05-zyxel-snmp-data.png" alt="Zyxel SNMP verileri" width="900">

## 🔒 Güvenlik notları

- Bot token, SNMP topluluk adları ve şifreler **bu repoda yok**.
- SNMP varsayılan topluluk adları (`public`/`private`) değiştirildi.
- Bot token'ı sızma ihtimaline karşı yenilendi (`/revoke`).
- Zabbix için Proxmox'ta salt okunur (`PVEAuditor`) token kullanıldı.
- Uzaktan erişim Tailscale üzerinden, dışarıya port açmadan yapılıyor.

## 📚 Öğrendiklerim

Proxmox/KVM sanallaştırma · Linux sunucu yönetimi (apt, systemd, SSH) · MariaDB/Apache · Zabbix şablon, keşif ve trigger mantığı · REST API token yetkilendirme · SNMP ve `snmpwalk` ile sorun giderme · Webhook ve bot entegrasyonu · Snapshot ile güvenli değişiklik · Ağ cihazını yeniden kullanıma kazandırma

## 🚀 Sıradaki adımlar

- [ ] Proxmox ve VM'ler için CPU/RAM/disk alarm eşikleri
- [ ] pfSense ile LAN / DMZ ayrımı ve güvenlik duvarı kuralları
- [ ] Windows Server 2025: Active Directory, DNS, DHCP
- [ ] DMZ web sunucusu
- [ ] Wireshark/tshark ile ağ trafiği analizi
- [ ] Diğer sanal makinelere Zabbix Agent kurulumu

---

<div align="center">

**İsa Demirtaş** · Bilişim Teknolojileri Teknisyeni
[GitHub](https://github.com/dmrt-57)

</div>
