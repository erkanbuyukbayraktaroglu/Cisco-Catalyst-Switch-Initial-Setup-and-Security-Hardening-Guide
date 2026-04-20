# Cisco Catalyst Switch İlk Kurulum ve Güvenlik Sıkılaştırma Rehberi

> Kurumsal access switch kurulumları için referans doküman Dummy bilgilerle örneklenmiştir

## Doküman Bilgisi

| Alan | Değer |
|---|---|
| Doküman Tipi | Teknik Standart / Operasyon Rehberi |
| Hedef Cihazlar | Cisco Catalyst 2960X / 3560CX |
| Yönetim VLAN | 1000 |
| Uzak Erişim | SSH |

---

## 1. Amaç

Bu dokümanın amacı, fabrika ayarına döndürülmüş veya yeni devreye alınacak Cisco Catalyst switch cihazlarının kurumsal standartlara uygun şekilde yapılandırılmasını sağlamaktır.

Doküman; temel cihaz kimliklendirmesi, yönetim erişimi, SSH, AAA/RADIUS, zaman senkronizasyonu, SNMP, DNS, Layer 2 güvenlik önlemleri, access port profilleri ve yazılım güncelleme adımlarını kapsar.

---

## 2. Kapsam

Bu standart ağırlıklı olarak Cisco Catalyst 2960X ve 3560CX serileri için hazırlanmıştır. IOS tabanlı benzer access katman switch cihazlarında da referans olarak kullanılabilir.

Model bazlı küçük komut farklılıkları olabilmekle birlikte, kurumsal yaklaşım ve güvenlik prensipleri sabittir.

---

## 3. Genel Prensipler

- Dokümantasyonda gerçek parola, shared secret, community string veya özel erişim bilgileri paylaşılmaz.
- Yönetim erişimi management VLAN üzerinden yapılır. Bu standartta management VLAN olarak VLAN 1000 kullanılmaktadır.
- Uzak erişimde yalnızca SSH kullanılacaktır. Telnet ve HTTP/HTTPS aktif edilmeyecektir.
- SNMP tarafında mevcut izleme yapısı ile uyumlu olacak şekilde SNMPv2c Read-Only yaklaşımı kullanılacaktır.
- AAA/RADIUS erişimi merkezi kimlik doğrulama mantığı ile çalışacaktır.
- NAC tarafında doğrulama başarısız olduğunda karantina VLAN’ı olacak şekilde tasarlanmış olup, erişim sorunlarına manuel müdahale ile çözüm sağlanılacaktır.

---

## 4. Örnek Parametre Seti

Aşağıdaki değerler dummy bilgi olarak verilmiştir. Üretim ortamında gerçek lokasyon ve servis bilgileri ile değiştirilmelidir.

| Parametre | Örnek Değer |
|---|---|
| Hostname | SW-IST-ACC-01 |
| Domain Name | example.local |
| Management VLAN | 1000 |
| Management IP | 192.168.99.253 / 24 |
| Default Gateway | 192.168.99.1 |
| Local Admin | localadmin |
| NTP Sunucuları | 192.168.20.123, 192.168.20.124 |
| DNS Sunucuları | 192.168.10.11, 192.168.10.12 |
| NAC Sunucusu | 192.168.30.10 |
| SNMP Community | MONITOR-RO-STRING |
| NMS / Zabbix IP | 192.168.30.12 |

---

## 5. Ön Kontroller

Kuruluma başlamadan önce cihazın mevcut durumu ve fiziksel rolü doğrulanmalıdır.

- Cihaz modeli, port sayısı ve varsa stack yapısı kontrol edilmelidir.
- Mevcut IOS sürümü, flash alanı ve startup-config varlığı görülmelidir.
- Kurulacak dolap, lokasyon, uplink topolojisi ve hostname standardı netleştirilmelidir.

### 5.1 Temel kontrol komutları

İlk kontrol için aşağıdaki komutlar yeterlidir.

```bash
show version
show inventory
show switch
show running-config
dir flash:
```

- `show version` cihaz modeli, IOS sürümü, uptime ve lisans durumunu gösterir.
- `show inventory` donanım envanterini doğrulamak için kullanılır.
- `show switch` stack yapısı olan cihazlarda üye bilgisini gösterir.
- `dir flash:` flash alanı ve mevcut imaj dosyalarının kontrolünü sağlar.

---

## 6. Temel Cihaz Kimliklendirme

Kurulumun ilk adımı cihaz kimliğinin standart hale getirilmesidir.

### 6.1 Hostname tanımı

```bash
conf t
hostname SW-IST-ACC-01
end
```

`hostname` komutu cihazın sistem adını belirler. SSH oturumlarında, log kayıtlarında, NMS ekranlarında ve yedekleme sistemlerinde cihazın doğru şekilde ayırt edilmesini sağlar.

### 6.2 Hatalı DNS sorgularını kapatma

```bash
conf t
no ip domain-lookup
end
```

Bu komut, IOS üzerinde yanlış yazılan komutların DNS üzerinden isim çözmeye çalışmasını engeller. Özellikle saha kurulumlarında gereksiz bekleme sürelerini ortadan kaldırır.

---

## 7. Yerel Yönetici Kullanıcısının Oluşturulması

Lokal kullanıcı günlük operasyon için değil, merkezi AAA yapısı devre dışı kaldığında acil erişim amacıyla tanımlanmalıdır.

```bash
conf t
username localadmin privilege 15 algorithm-type sha256 secret Str0ngDummyP@ss!
end
```

- `privilege 15` tam yetki verir.
- `algorithm-type sha256 secret` parolanın cihaz üzerinde güvenli biçimde saklanmasını sağlar.

---

## 8. Management VLAN ve Yönetim IP Tanımı

Bu standartta management VLAN olarak VLAN 1000 kullanılmaktadır.

```bash
conf t
vlan 1000
name MANAGEMENT_VLAN
exit
interface vlan 1000
ip address 192.168.99.253 255.255.255.0
no shutdown
exit
ip default-gateway 192.168.99.1
end
```

- `vlan 1000` yönetim VLAN’ını oluşturur.
- `interface vlan 1000` cihazın yönetim için kullanacağı SVI arayüzünü açar.
- `ip default-gateway` Layer 2 switch’in farklı subnet’lere erişebilmesi için varsayılan geçidi tanımlar.

---

## 9. Enable Secret ve Parola Görünürlüğü

Privilege mode erişimi güvenli şekilde sınırlandırılmalıdır.

### 9.1 Enable secret tanımı

```bash
conf t
enable secret An0therStr0ngDummy!
end
```

`enable secret`, `enable password` yerine tercih edilmelidir. Güvenlik açısından standart yöntem budur.

### 9.2 Parola maskeleme

```bash
conf t
service password-encryption
end
```

Bu komut, düz metin görünen bazı parola alanlarını obfuscate eder. Tek başına güçlü güvenlik sağlamaz; ancak temel konfigürasyon hijyeni açısından uygulanmalıdır.

---

## 10. Console ve VTY Hatlarının Yapılandırılması

Console erişimi operasyonel kurtarma yöntemidir. VTY hatlarında ise yalnızca SSH kabul edilmelidir.

### 10.1 Console erişimi

```bash
conf t
line con 0
login local
exec-timeout 10 0
logging synchronous
end
```

`exec-timeout 10 0`, 10 dakika işlem yapılmadığında oturumu sonlandırır. Bu değer güvenlik ve operasyon kolaylığı arasında dengeli bir süredir.

### 10.2 SSH altyapısının hazırlanması

```bash
conf t
ip domain name example.local
crypto key generate rsa modulus 2048
ip ssh version 2
ip ssh time-out 60
ip ssh authentication-retries 3
end
```

RSA key üretimi ve SSHv2 tanımı olmadan güvenli uzak erişim standardı tamamlanmış sayılmaz. 2048 bit anahtar, access katman için makul ve kurumsal kabul gören seviyedir.

### 10.3 VTY hatları

```bash
conf t
line vty 0 4
transport input ssh
login local
exec-timeout 10 0
logging synchronous
end
```

Bu yapı ile telnet kapatılır, uzak erişim yalnızca SSH üzerinden yapılır. Ortamda PAM ve merkezi kimlik doğrulama bulunduğundan ayrıca access-class zorunlu tutulmamaktadır.

---

## 11. NTP ve DNS Tanımları

Saat senkronizasyonu ve isim çözümleme temel işletim servisleridir.

### 11.1 NTP tanımı

```bash
conf t
ntp server 192.168.20.123
ntp server 192.168.20.124
end
```

NTP doğru log zamanı, olay korelasyonu, AAA kayıtları ve NAC izleri için gereklidir.

### 11.2 DNS tanımı

```bash
conf t
ip name-server 192.168.10.11
ip name-server 192.168.10.12
end
```

DNS tanımı özellikle merkezi servislerin isim ile çağrıldığı yapılarda kolaylık sağlar.

### 11.3 Saat dilimi ve syslog timestamp standardı

Türkiye operasyonlarında cihaz saati sabit olarak UTC+3 (TRT) olacak şekilde tanımlanmalıdır. Yaz/kış saati uygulaması kullanılmayacağından `clock summer-time` satırı konfigürasyonda yer almamalıdır. Aksi durumda log zamanlarında bir saat kayma oluşabilir ve olay korelasyonu hatalı hale gelir.

```bash
conf t
clock timezone TRT 3 0
no clock summer-time TRT recurring
service timestamps debug datetime msec localtime show-timezone
service timestamps log datetime msec localtime show-timezone
end
```

- `clock timezone TRT 3 0` cihazın yerel saat dilimini Türkiye için sabit UTC+3 olarak tanımlar.
- `no clock summer-time TRT recurring` varsa eski yaz saati tanımını kaldırır.
- `service timestamps ... localtime show-timezone` log ve debug kayıtlarının cihazın lokal saati ile ve saat dilimi bilgisiyle yazılmasını sağlar.

### 11.4 Saat senkronizasyonu doğrulama komutları

Aşağıdaki komutlar saat ve log tarafındaki doğrulamayı tamamlamak için kullanılmalıdır.

```bash
show clock
show clock detail
show ntp status
show ntp associations
show running-config | include clock
show running-config | include service timestamps
```

Özellikle sahada NTP senkronizasyonu doğru olsa dahi eski `clock summer-time` satırı unutulmuşsa log saatlerinde kayma görülebilir. Bu nedenle saat kontrolü yalnızca `show clock` ile sınırlı bırakılmamalı; hem running-config hem de syslog timestamp ayarları birlikte doğrulanmalıdır.

---

## 12. SNMPv2c Yapılandırması

SNMPv2c Read-Only olarak kullanılmaktadır.

```bash
conf t
ip access-list standard SNMP-ACL
permit 192.168.30.12
deny any
exit
snmp-server community MONITOR-RO-STRING RO SNMP-ACL
end
```

- `SNMP-ACL` SNMP sorgusu yapabilecek kaynak IP’leri sınırlar.
- `RO` ifadesi community string’in yalnızca okuma amaçlı olduğunu gösterir.

---

## 13. AAA ve RADIUS Yapılandırması

Kurumsal erişim denetiminin merkezi yönetilmesi için AAA ve RADIUS altyapısı devreye alınmalıdır. Ortamınızda NAC çözümünün olduğu varsayılarak bu bilgiler iletilmiştir. NAC Çözümünüz yoksa diğer maddeye geçebilirsiniz.

### 13.1 AAA modelini aktif etme

```bash
conf t
aaa new-model
end
```

`aaa new-model`, cihaz üzerinde merkezi kimlik doğrulama ve yetkilendirme mekanizmalarının kullanılmasını sağlar.

### 13.2 NAC sunucusu tanımı

```bash
conf t
radius server nac01
address ipv4 192.168.30.10 auth-port 1812 acct-port 1813
key RadiusSharedSecretDummy!
timeout 2
exit
end
```

Bu tanım ile NAC sunucusunun IP adresi, portları ve shared secret bilgisi cihaz tarafına eklenir.

### 13.3 AAA grup ve politika tanımları

```bash
conf t
aaa group server radius nac
server name nac01
exit
aaa authentication login default group nac local
aaa authorization exec default group nac if-authenticated
aaa accounting exec default start-stop group nac
aaa accounting system default start-stop group nac
aaa authentication dot1x default group nac
aaa authorization network default group nac
dot1x system-auth-control
end
```

- `aaa authentication login default group nac local` önce RADIUS, sorun halinde lokal kullanıcı ile login denemesini mümkün kılar.
- `aaa accounting` satırları erişim hareketlerinin kayıt altına alınmasını sağlar.
- `dot1x system-auth-control` 802.1X mekanizmasını cihaz genelinde aktif eder.

### 13.4 RADIUS test komutu

```bash
test aaa group radius kullanici.adi KullaniciSifreDummy legacy
```

Bu komut, NAC tarafına geçmeden önce temel authentication doğrulaması yapmak için kullanılır.

---

## 14. VLAN Oluşturma Standardı

İhtiyaca göre VLAN’lar toplu veya açıklamalı biçimde tanımlanabilir.

### 14.1 Toplu VLAN oluşturma

```bash
conf t
vlan 100,116,132,148,164,228,260,1000
end
```

### 14.2 Açıklamalı VLAN oluşturma

```bash
conf t
vlan 100
name KARANTINA_VLAN
vlan 116
name KABLOLU_VLAN
vlan 132
name KABLOSUZ_VLAN
vlan 148
name YAZICI_VLAN
vlan 164
name MISAFIR_VLAN
vlan 228
name TV_VLAN
vlan 260
name VOIP_VLAN
vlan 1000
name MGMT_VLAN
end
```

`show vlan brief` komutu ile oluşturulan VLAN’lar ve port atamaları hızlı şekilde doğrulanabilir.

---

## 15. Uplink Güvenliği: DHCP Snooping ve ARP Inspection

Layer 2 seviyesinde sahte DHCP cevapları ve ARP spoofing risklerini azaltmak için güvenlik mekanizmaları aktif edilmelidir.

### 15.1 VLAN bazlı aktif etme

```bash
conf t
ip dhcp snooping
ip dhcp snooping vlan 100,116,132,148,164,228,260
ip arp inspection vlan 100,116,132,148,164,228,260
end
```

### 15.2 Uplink portu trusted yapma

```bash
conf t
interface GigabitEthernet1/0/48
description UPLINK_TO_DISTRIBUTION
ip dhcp snooping trust
ip arp inspection trust
end
```

Bu komutlar yalnızca gerçek uplink veya güvenilen trunk portlarda kullanılmalıdır. Kullanıcı portlarında trusted tanımı yapılmamalıdır.

---

## 16. Standart NAC Access Port Profili

Standart kullanıcı access portu için referans profil olarak aşağıdaki komut dizimini kullanabilirsiniz.

```bash
interface GigabitEthernet1/0/10
description USER_PORT
switchport mode access
switchport access vlan 100
switchport protected
authentication order dot1x mab
authentication priority dot1x mab
authentication port-control auto
authentication event fail action next-method
authentication host-mode single-host
authentication violation restrict
mab
dot1x pae authenticator
dot1x timeout tx-period 5
dot1x max-reauth-req 2
spanning-tree portfast
spanning-tree bpduguard enable
```

| Komut | Açıklama |
|---|---|
| `switchport mode access` | Portu access moduna alır ve tek VLAN taşıyacak şekilde çalıştırır. |
| `switchport access vlan 100` | Porta bağlanan istemcinin varsayılan kullanıcı VLAN’ını belirler. |
| `switchport protected` | Aynı switch üzerindeki protected portlar arasında doğrudan Layer 2 iletişimi engeller. |
| `authentication order dot1x mab` | İlk doğrulama yöntemini 802.1X, ikinci yöntemi MAB olarak belirler. |
| `authentication event fail action next-method` | İlk doğrulama yöntemi başarısız olduğunda sıradaki yönteme geçilmesini sağlar. |
| `authentication host-mode single-host` | Port üzerinde tek istemci mantığını uygular; standart kullanıcı portu için uygundur. |
| `authentication violation restrict` | Politika ihlalinde portu doğrudan kapatmak yerine trafiği kısıtlayarak olayı kontrol altında tutar. |
| `dot1x pae authenticator` | Switch’in 802.1X authenticator rolünü üstlenmesini sağlar. |
| `spanning-tree bpduguard enable` | Yanlışlıkla switch bağlanması gibi durumlarda access portu koruma altına alır. |

Bu profilde fallback VLAN kullanılmamaktadır. Doğrulama başarısız olduğunda erişim verilmez; olay operasyon ekibi tarafından manuel olarak değerlendirilir.

---

## 17. STP Koruması

Access portlarda minimum olarak PortFast ve BPDU Guard kullanılmalıdır.

```bash
spanning-tree portfast
spanning-tree bpduguard enable
```

PortFast, uç cihaz portunun hızlı şekilde forwarding durumuna geçmesini sağlar. BPDU Guard ise access porta yanlışlıkla başka bir switch bağlanması gibi durumlarda portu err-disable durumuna alarak ağ topolojisini korur.

---

## 18. Yazılım Güncelleme Standardı

Yazılım güncellemeleri planlı bakım kapsamında ve model uyumu doğrulanarak yapılmalıdır.

### 18.1 Güncelleme öncesi kontroller

```bash
show version
dir flash:
show boot
```

Güncelleme öncesi mevcut sürüm, flash boş alanı ve boot değişkeni görülmeden işlem başlatılmamalıdır.

### 18.2 Örnek güncelleme komutu

```bash
archive download-sw /safe /reload ftp://192.168.20.132/ftp/48-Port-TDL/c2960x-universalk9-tar.152-7.E12.tar
```

`archive download-sw` komutu yazılım paketini indirip cihaza kurar. `/reload` parametresi işlem sonunda cihazı yeniden başlatır. Üretim ortamında bakım penceresi onayı olmadan doğrudan çalıştırılmamalıdır.

---

## 19. Dosya Temizleme ve Flash Yönetimi

Eski imajların kontrollü kaldırılması, flash alanının verimli kullanılması açısından önemlidir.

```bash
dir flash:
delete /force /recursive flash:c2960x-universalk9-mz.152-2.E5
squeeze flash:
```

`delete /force /recursive` komutu klasörü onay istemeden siler. `squeeze flash:` ise silinen dosyalardan kalan parçalı alanı toparlar.

---

## 20. Konfigürasyon Yedekleme ve Geri Yükleme

Yazılım değişikliği veya büyük konfigürasyon revizyonu öncesinde mutlaka yedek alınmalıdır.

```bash
copy startup-config ftp:
copy ftp://backupuser:DummyP@ss123@192.168.20.132/devicecfg.txt startup-config
```

Bu örnek yalnızca komut mantığını göstermek içindir. Üretim dokümanında gerçek kullanıcı adı ve parola bilgileri açık biçimde yer almamalıdır.

---

## 21. Kurulum Sonrası Kontrol Listesi

Kurulum tamamlandıktan sonra aşağıdaki doğrulama adımları uygulanmalıdır.

### 21.1 Temel doğrulama

```bash
show running-config
show ip interface brief
show vlan brief
show users
show clock
show clock detail
show running-config | include clock
show running-config | include service timestamps
```

### 21.2 SSH ve erişim doğrulama

```bash
show ip ssh
show line
```

### 21.3 AAA / RADIUS doğrulama

```bash
show aaa servers
show radius statistics
test aaa group radius kullanici.adi KullaniciSifreDummy legacy
```

### 21.4 802.1X / NAC doğrulama

```bash
show authentication sessions
show dot1x all
show access-session interface GigabitEthernet1/0/10 details
```

### 21.5 Layer 2 güvenlik doğrulama

```bash
show ip dhcp snooping
show ip arp inspection
show spanning-tree interface GigabitEthernet1/0/10 detail
show interfaces status err-disabled
```

### 21.6 SNMP doğrulama

```bash
show snmp community
show access-lists SNMP-ACL
```

---

## 22. Örnek Tam Kurulum Akışı

Aşağıdaki blok, ilk kurulumun sahada tek parça düşünülmesi için referans niteliğinde hazırlanmıştır.

```bash
conf t
hostname SW-IST-ACC-01
no ip domain-lookup
username localadmin privilege 15 algorithm-type sha256 secret Str0ngDummyP@ss!
enable secret An0therStr0ngDummy!
service password-encryption
vlan 1000
name MANAGEMENT_VLAN
exit
interface vlan 1000
ip address 192.168.99.253 255.255.255.0
no shutdown
exit
ip default-gateway 192.168.99.1
ip domain name example.local
crypto key generate rsa modulus 2048
ip ssh version 2
ip ssh time-out 60
ip ssh authentication-retries 3
line con 0
login local
exec-timeout 10 0
logging synchronous
exit
line vty 0 4
transport input ssh
login local
exec-timeout 10 0
logging synchronous
exit
clock timezone TRT 3 0
no clock summer-time TRT recurring
service timestamps debug datetime msec localtime show-timezone
service timestamps log datetime msec localtime show-timezone
ntp server 192.168.20.123
ntp server 192.168.20.124
ip name-server 192.168.10.11
ip name-server 192.168.10.12
ip access-list standard SNMP-ACL
permit 192.168.30.12
deny any
exit
snmp-server community MONITOR-RO-STRING RO SNMP-ACL
aaa new-model
radius server nac01
address ipv4 192.168.30.10 auth-port 1812 acct-port 1813
key RadiusSharedSecretDummy!
timeout 2
exit
aaa group server radius nac
server name nac01
exit
aaa authentication login default group nac local
aaa authorization exec default group nac if-authenticated
aaa accounting exec default start-stop group nac
aaa accounting system default start-stop group nac
aaa authentication dot1x default group nac
aaa authorization network default group nac
dot1x system-auth-control
ip dhcp snooping
ip dhcp snooping vlan 100,116,132,148,164,228,260
ip arp inspection vlan 100,116,132,148,164,228,260
end
write memory
```

---

## 23. Sonuç

Bu standart ile access switch kurulumları yalnızca cihazı ayağa kaldıran bir işlem olmaktan çıkmakta; güvenlik, izlenebilirlik, erişim kontrolü ve operasyon standardı içeren bir yapıya kavuşmaktadır.

- Yönetim VLAN olarak VLAN 1000 kullanılmaktadır.
- Uzak erişim yalnızca SSH üzerinden sağlanmaktadır.
- Saat ve log standardında cihazlar Türkiye için sabit UTC+3 (TRT) ile çalışmakta; yaz saati uygulaması kapalı tutulmaktadır.
- Log timestamp’leri lokal saat ve saat dilimi bilgisi ile üretilmektedir.
- SNMP tarafında SNMPv2c Read-Only yaklaşımı uygulanmaktadır.
- AAA ve NAC altyapısı merkezi olarak çalışmaktadır.
- Standart kullanıcı portu için 802.1X öncelikli, MAB ikincil NAC profili esas alınmaktadır.
