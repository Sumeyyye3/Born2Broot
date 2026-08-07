*💖 This project has been created as part of the 42 curriculum by [sumdogan]. 🎀*

# 🎀 Born2beRoot 💖

## TANITIM

Born2beRoot projesi, Sistem Yönetimi (System Administration) konusundaki temel kavramları anlamak ve pratik uygulamak amacıyla tasarlanmış bir 42 müfredatı projesidir. Projenin ana amacı; sanallaştırma teknolojilerini kullanarak güvenli, sıkılaştırılmış (hardened) ve belirli güvenlik politikalarına sahip bir Linux sunucusu kurmak ve yapılandırmaktır.

Bu proje kapsamında grafik arayüz (GUI) bulunmayan, yalnızca komut satırı (CLI) üzerinden yönetilen bir sanal makine oluşturulmuş; SSH güvenliği, LVM bölümleme, parola politikaları, güvenlik duvarı (firewall) yapılandırması ve periyodik sistem izleme betikleri (monitoring script) hayata geçirilmiştir.

---

### 💖 İşletim Sistemi Seçimi: Debian vs Rocky Linux

Bu projede **Debian** işletim sistemi tercih edilmiştir.

* 🎀 **Debian Avantajları:**
  * Son derece kararlı (stable), geniş topluluk desteğine sahip ve güvenilirdir.
  * `apt` paket yöneticisi kullanımı oldukça pratik ve geniş bir yazılım deposuna sahiptir.
  * Sistem kaynaklarını minimal düzeyde tüketir.
  * Başlangıç seviyesindeki sistem yönetimi süreçleri için belgelendirmesi çok zengindir.
* 💖 **Debian Dezavantajları:**
  * Paket güncellemeleri kararlılık odaklı olduğu için yazılımların en son sürümleri depolara daha geç gelebilir.
* 🎀 **Rocky Linux Avantajları:**
  * Red Hat Enterprise Linux (RHEL) tabanlı olduğu için kurumsal (enterprise) ortamlara tam uyumludur.
  * Güvenlik odaklı SELinux varsayılan olarak entegre gelir.
* 💖 **Rocky Linux Dezavantajları:**
  * Kurulum ve yapılandırma Debian'a kıyasla biraz daha dik bir öğrenme eğrisine sahiptir.

---

### 🎀 Ana Tasarım Seçenekleri (Design Choices)

1. 💖 **Disk Bölümleme (LVM & LVM Encrypted):**
   * Esnek alan yönetimi sağladığı için LVM (Logical Volume Manager) yapısı kullanılmıştır.
   * `/`, `/home`, `/var`, `/tmp`, `/var/log` gibi kritik dizinler ayrı mantıksal birimlere (Logical Volume) bölünerek bir dizindeki aşırı doluluğun tüm sistemi kilitlemesi engellenmiştir.
2. 🎀 **Güvenlik Politikaları (Security Policies):**
   * `sudo` erişimleri sınırlandırılmış, hatalı şifre denemelerine kısıtlama getirilmiştir.
   * Parola karmaşıklığı (`pam_pwquality`) zorunlu kılınmış; şifre ömrü, minimum uzunluk ve karakter çeşitliliği kuralları tanımlanmıştır.
   * `root` kullanıcısının SSH üzerinden doğrudan giriş yapması engellenmiştir (`PermitRootLogin no`).
3. 💖 **Kullanıcı Yönetimi:**
   * Sadece gerekli yetkilere sahip kullanıcılar oluşturulmuş ve uygun gruplara (`sudo`, `user42`) eklenmiştir.
4. 🎀 **Yüklenen Hizmetler:**
   * **SSH:** 4242 portu üzerinden güvenli uzak bağlantı için yapılandırılmıştır.
   * **UFW:** Sadece gerekli portların (varsayılan olarak SSH için 4242) trafiğine izin veren güvenlik duvarı aktifleştirilmiştir.

---

### 💖 Teknik Karşılaştırmalar

#### 🎀 1. Debian vs Rocky Linux
* **Debian:** Community-driven (topluluk odaklı), `.deb` paket formatı ve `apt` paket yöneticisini kullanır. Genel amaçlı sunucular ve hafif sistemler için idealdir.
* **Rocky Linux:** RHEL/CentOS alternatifi, `.rpm` paket formatı ve `dnf`/`yum` paket yöneticisini kullanır. Kurumsal şirket altyapılarında yaygındır.

#### 💖 2. AppArmor vs SELinux
* **AppArmor:** Yol tabanlı (path-based) erişim kontrolü sağlar. Profiller dosya yollarına göre tanımlanır. Okuması, yazması ve yönetimi Debian/Ubuntu sistemlerde daha kolaydır.
* **SELinux:** Etiket tabanlı (label-based) Zorunlu Erişim Kontrolü (MAC) sağlar. Nesnelere ve süreçlere güvenlik etiketleri atar. Çok daha esnek ve güçlüdür ancak yapılandırması oldukça karmaşıktır (RHEL/Rocky tarafında standarttır).

#### 🎀 3. UFW vs firewalld
* **UFW (Uncomplicated Firewall):** `iptables` için geliştirilmiş, kullanımı son derece basit ve anlaşılır bir komut satırı arayüzüdür. Debian/Ubuntu ekosisteminde yaygındır.
* **firewalld:** Bölge (zone) tabanlı dinamik güvenlik duvarı yönetim aracıdır. Servisleri ve portları anlık olarak yeniden başlatmadan güncelleyebilir. Red Hat ailesinde standarttır.

#### 💖 4. VirtualBox vs UTM
* **VirtualBox:** x86/x64 mimarilerinde yaygın olarak kullanılan, cross-platform (Windows, Linux, macOS) destekli açık kaynaklı bir tip-2 hipervizördür.
* **UTM:** Apple Silicon (M1/M2/M3) mimarisine sahip Mac bilgisayarlar için QEMU tabanlı optimize edilmiş, hafif ve yüksek performanslı bir sanallaştırma aracıdır.

---

## TALİMATLAR

### 💖 Kurulum ve Çalıştırma

1. 🎀 **Sanal Makineyi İçe Aktarma / Çalıştırma:**
   * Kullanılan sanallaştırma yazılımını (VirtualBox veya UTM) açın.
   * Hazırlanan `.vdi` veya `.utm` uzantılı sanal disk dosyasını içe aktarın/seçin.
   * Sanal makineyi başlatın.

2. 💖 **SSH İle Bağlanma:**
   * Sunucu açıkken kendi yerel terminalinizden aşağıdaki komutu çalıştırarak SSH bağlantısı sağlayın:
     ```bash
     ssh <sumdogan>@localhost -p 4242
     ```

3. 🎀 **Sistem İzleme Betiğini (Monitoring Script) Test Etme:**
   * Betiği manuel çalıştırmak için:
     ```bash
     sudo /usr/local/bin/monitoring.sh
     ```

4. 💖 **UFW Port Durumunu Kontrol Etme:**
   * ```bash
     sudo ufw status numbered
     ```

---

## KAYNAKLAR

* 💖 [Debian Official Documentation](https://www.debian.org/doc/)
* 🎀 [Sudoers Configuration Guide](https://www.sudo.ws/docs/man/1.8.15/sudoers.man/)
* 💖 [UFW (Uncomplicated Firewall) Basics](https://wiki.debian.org/UncomplicatedFirewall)
* 🎀 [LVM (Logical Volume Manager) Tutorial](https://wiki.debian.org/LVM)

---

### Yapay Zeka (AI) Kullanımı

Bu projede Yapay Zeka (AI) araçları aşağıdaki konularda destekleyici olarak kullanılmıştır:

* 🎀 **Konsept Doğrulama:** AppArmor - SELinux ve UFW - firewalld arasındaki teknik farkların netleştirilmesi ve karşılaştırma özetlerinin hazırlanması.
* 💖 **Betik İyileştirme:** `monitoring.sh` dosyasında bellek ve disk kullanımını hesaplayan `awk` / `bash` komut dizilimlerinin syntax kontrolünün yapılması.
* 🎀 **Dokümantasyon:** 42 müfredatının README standartlarına uygun metin yapısının ve Markdown formatının düzenlenmesi.

*(💖 Not: Tüm sistem kurulum adımları, konfigürasyon dosyalarının yazılması ve güvenlik politikalarının uygulanması şahsen manuel olarak gerçekleştirilmiştir. 🎀)*
