# Efe Güçlütürk

Bilişim Güvenliği Teknolojisi öğrencisi (Ondokuz Mayıs Üniversitesi) · Offensive Security & Security Automation geliştiricisi · Samsun, Türkiye

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

## Odak Alanları

Öğrenme sürecindeyim; aşağıdakiler CTF/lab pratiği ve kendi yazdığım araçlarla ilerlettiğim konular:

- **Linux Yönetimi & Privilege Escalation:** yetki yükseltme temelleri, SUID/sudo/cron yanlış yapılandırmaları, CTF makineleri
- **Web Uygulama Pentesting:** OWASP Top 10, Burp Suite ile manuel test, PortSwigger ve TryHackMe odaları
- **Ağ Keşfi & Recon:** Nmap, servis/port keşfi, DNS ve HTTP başlık analizi, saldırı yüzeyi haritalama
- **Python ile Güvenlik Araçları:** recon, log analizi ve tespit araçları; güvenli CLI ve API tasarımı
- **SIEM / Tespit Mühendisliği (yan odak):** log normalizasyonu, YAML tespit kuralları, MITRE ATT&CK temelleri

## Öne Çıkan Projeler

| Proje | Açıklama |
|---|---|
| [`vigilhub`](https://github.com/efe-gucluturk/vigilhub) | VigilSIEM, GitVigil ve ReconVigil bulgularını ortak varlıklar üzerinde ilişkilendiren merkezi komuta paneli ve korelasyon motoru. |
| [`vigilsiem`](https://github.com/efe-gucluturk/vigilsiem) | FastAPI ve YAML kurallarıyla çalışan mini SIEM; log anomali tespiti ve OWASP API Top 10 sertleştirmesi. |
| [`gitvigil`](https://github.com/efe-gucluturk/gitvigil) | Git geçmişinde gizli anahtar ve IaC yanlış yapılandırma tarayıcısı; SARIF/HTML raporlama, pre-commit desteği. |
| [`reconvigil`](https://github.com/efe-gucluturk/reconvigil) | Saldırı yüzeyi yönetimi ve web recon aracı; DNS takeover tespiti, drift takibi, XSS-güvenli raporlar. |
| [`sec-learning-lab`](https://github.com/efe-gucluturk/sec-learning-lab) | Python ile güvenlik ve ağ pratikleri; ayrıca günlük otomatik üretilen mikro-modüller. |
| [`sec-learning-30days`](https://github.com/efe-gucluturk/sec-learning-30days) | 30 günlük Python güvenlik programı: ağ, log analizi, web güvenliği, kriptografi. |

## SOC Araç Seti (savunma odaklı)

Hepsi yalnızca Python standart kütüphanesi kullanır, çevrimdışı çalışır ve testlidir.

| Konu | Araç | Ne yapar |
|---|---|---|
| SSH log analizi | [authwatch](https://github.com/efe-gucluturk/authwatch) | Kaba kuvvet, parola püskürtme ve "başarısızdan sonra başarılı giriş" |
| Web log analizi | [web-saldiri](https://github.com/efe-gucluturk/web-saldiri) | SQLi, XSS, dizin gezme ve tarayıcı izleri |
| Tehdit avı | [beaconing-bak](https://github.com/efe-gucluturk/beaconing-bak) | Bağlantı aralığının düzenliliğiyle C2 beacon adayları |
| Windows olayları | [windows-olay](https://github.com/efe-gucluturk/windows-olay) | 4625, 4624, 4688, 1102 gibi olay kimlikleri |
| E-posta analizi | [phishlens](https://github.com/efe-gucluturk/phishlens) | Oltalama belirtileri ve risk puanı |
| Sır sızıntısı | [sir-tara](https://github.com/efe-gucluturk/sir-tara) | Sızmış anahtarları bulur, değerleri asla yazdırmaz |
| Tespit mühendisliği | [sigma-esle](https://github.com/efe-gucluturk/sigma-esle) | Sigma kuralı mantığını olaylara uygular |
| CTI | [iocayikla](https://github.com/efe-gucluturk/iocayikla) | IOC çıkarma, defang desteği |
| Olay müdahalesi | [olay-zaman-cizelgesi](https://github.com/efe-gucluturk/olay-zaman-cizelgesi) | Farklı logları tek UTC çizelgesinde birleştirir |
| Pratik | [soc-simulator](https://github.com/efe-gucluturk/soc-simulator) | Alarm triyajı alıştırması |

## Araçlar birlikte nasıl kullanılıyor?

[portfoy-rehber](https://github.com/efe-gucluturk/portfoy-rehber) içindeki **Vaka-001**, sentetik bir olayı baştan sona işler: SSH kaba kuvvet, ele geçirme, beacon şüphesi. Araçlar sırayla çalıştırılır, bulgular yorumlanır ve olay raporu yazılır. Araçların kaçırdıklarını da dürüstçe belirtiyorum.

## Çalışma şeklim

- Her araç için çöp girdi, derin JSON ve ReDoS testleri yaparım; bulduğum hataları testle kayıt altına alırım.
- Geliştirme sürecinde yapay zekâ asistanlarından yararlanıyorum. Kodu okuyup anlamadan portföye koymuyorum; her aracın eşiklerini ve sınırlarını açıklayabilirim.
- Gerçek veri kullanmam: örnek loglar sentetiktir ve belge amaçlı IP aralıklarını kullanır.

## Platformlar & İletişim

[![TryHackMe](https://img.shields.io/badge/TryHackMe-efew45-212C42?style=flat&logo=tryhackme&logoColor=white)](https://tryhackme.com/p/efew45)
[![Hack The Box](https://img.shields.io/badge/Hack_The_Box-4314805-9FEF00?style=flat&logo=hackthebox&logoColor=black)](https://app.hackthebox.com/users/4314805)
[![GitHub](https://img.shields.io/badge/GitHub-efe--gucluturk-181717?style=flat&logo=github&logoColor=white)](https://github.com/efe-gucluturk)

### CTF & Lab İlerlemesi

<a href="https://app.hackthebox.com/users/4314805"><img src="https://www.hackthebox.eu/badge/image/4314805" alt="Hack The Box rozeti" height="50"></a>
