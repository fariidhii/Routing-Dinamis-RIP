# Simulasi Routing Dinamis RIP – Cisco Packet Tracer

Tugas mata kuliah **Komunikasi Data dan Jaringan Komputer**, STMIK TIME (2024).

Proyek ini mensimulasikan jaringan dengan 9 router yang saling terhubung, di mana setiap router melayani satu jaringan LAN. Seluruh router menggunakan protokol routing dinamis **RIP** sehingga setiap PC dapat berkomunikasi dengan PC di jaringan mana pun tanpa perlu menulis rute secara manual.

![Topologi jaringan](topologi.png)

## Ringkasan Topologi

| Komponen | Jumlah | Keterangan |
|---|---|---|
| Router | 9 | Cisco 1841 |
| Switch | 9 | Cisco 2950T-24 |
| PC | 9 | Satu PC di setiap LAN |
| Jaringan LAN | 9 | 192.168.0.0 – 192.168.8.0 /24 |
| Link antar-router | 8 | 192.168.10.0 – 192.168.17.0 /24 (serial) |

Router1 berperan sebagai router pusat yang terhubung ke Router0, Router3, Router4, dan Router5. Masing-masing router tersebut kemudian terhubung lagi ke satu router di ujung jaringan.

## Tabel Pengalamatan IP

### Jaringan LAN

| Router | Jaringan LAN | PC | Default Gateway PC |
|---|---|---|---|
| Router6 | 192.168.0.0/24 | PC1 | [192.168.0.1] |
| Router3 | 192.168.1.0/24 | PC2 | [192.168.1.1] |
| Router4 | 192.168.2.0/24 | PC8 | [192.168.2.1] |
| Router7 | 192.168.3.0/24 | PC7 | [192.168.3.1] |
| Router2 | 192.168.4.0/24 | PC0 | [192.168.4.1] |
| Router0 | 192.168.5.0/24 | PC3 | [192.168.5.1] |
| Router1 | 192.168.6.0/24 | PC4 | [192.168.6.1] |
| Router5 | 192.168.7.0/24 | PC5 | [192.168.7.1] |
| Router8 | 192.168.8.0/24 | PC6 | [192.168.8.1] |

### Link Antar-Router

| Jaringan | Menghubungkan |
|---|---|
| 192.168.10.0/24 | Router1 – Router0 |
| 192.168.11.0/24 | Router1 – Router5 |
| 192.168.12.0/24 | Router1 – Router3 |
| 192.168.13.0/24 | Router1 – Router4 |
| 192.168.14.0/24 | Router4 – Router7 |
| 192.168.15.0/24 | Router5 – Router8 |
| 192.168.16.0/24 | Router3 – Router6 |
| 192.168.17.0/24 | Router0 – Router2 |

## Langkah Konfigurasi

1. **Pengalamatan PC** – Setiap PC diberi IP statis sesuai jaringan LAN-nya, dengan interface router di LAN tersebut sebagai default gateway.
2. **Pengalamatan interface router** – Setiap interface FastEthernet (ke LAN) dan Serial (ke router lain) diberi IP sesuai tabel di atas, lalu diaktifkan dengan `no shutdown`. Clock rate diatur di sisi kabel serial DCE.
3. **Routing RIP** – Di setiap router, RIP diaktifkan dan seluruh jaringan yang terhubung langsung ke router tersebut didaftarkan dengan perintah `network`.
4. **Menyimpan konfigurasi** – `copy running-config startup-config` di setiap router.

### Contoh Konfigurasi (Router1)

```
enable
configure terminal
hostname R1

interface FastEthernet0/0
 ip address 192.168.6.1 255.255.255.0
 no shutdown

interface Serial0/0/0
 ip address 192.168.10.1 255.255.255.0
 clock rate 64000
 no shutdown

! ulangi untuk link serial lainnya (192.168.11.0, 12.0, 13.0)

router rip
 version 2
 network 192.168.6.0
 network 192.168.10.0
 network 192.168.11.0
 network 192.168.12.0
 network 192.168.13.0
 no auto-summary
end

copy running-config startup-config
```

## Pengujian

Konektivitas diuji dengan `ping` dan `tracert` dari satu PC ke PC di jaringan lain, misalnya dari PC1 (Router6) ke PC6 (Router8), yang melewati Router6 → Router3 → Router1 → Router5 → Router8.

![Hasil ping](hasil-ping.png)

Tabel routing yang dipelajari melalui RIP dapat dilihat dengan `show ip route` (rute bertanda `R`).

## Cara Membuka

1. Install Cisco Packet Tracer.
2. Buka file `Routing.pkt`.
3. Tunggu hingga semua link berwarna hijau, lalu lakukan ping antar-PC.
