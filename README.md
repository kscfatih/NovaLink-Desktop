# NovaLink · Windows için uzaktan destek

**0.1.0 Beta** · Türkçe arayüz · Tek kullanımlık davet · İsteğe bağlı fare ve klavye kontrolü

[**Windows x64 indir**](https://github.com/kscfatih/NovaLink-Desktop/releases/download/v0.1.0-beta/NovaLink-0.1.0-win-x64.zip) · [Windows x86 indir](https://github.com/kscfatih/NovaLink-Desktop/releases/download/v0.1.0-beta/NovaLink-0.1.0-win-x86.zip) · [Windows ARM64 indir](https://github.com/kscfatih/NovaLink-Desktop/releases/download/v0.1.0-beta/NovaLink-0.1.0-win-arm64.zip)

![NovaLink ana ekranı](NovaLink.png)

## Hangi paketi seçmeliyim?

| Bilgisayar | Paket | Test durumu |
| --- | --- | --- |
| Intel veya AMD işlemcili Windows 11 | x64 | Windows 11 Pro üzerinde denendi |
| 64 bit Windows 10, güncel 22H2 veya LTSC | x64 | Hedef platform, ayrıca test edilmedi |
| 32 bit Windows 10 | x86 | Paket Windows 11 x64 üzerinde açıldı |
| ARM işlemcili Windows 11 | ARM64 | Derlendi, cihaz testi yapılmadı |
| Windows Server 2016, 2019, 2022, 2025 | x64 | Masaüstü Deneyimi hedefleniyor, sunucuda test edilmedi |

Mimariyi **Ayarlar → Sistem → Hakkında → Sistem türü** bölümünden kontrol edin. Güncel ve güvenlik desteği alan bir işletim sistemi kullanın. [WebView2 işletim sistemi bilgileri](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-supported-operating-systems) ve [.NET 10 platform bilgileri](https://github.com/dotnet/core/blob/main/release-notes/10.0/supported-os.md) bileşenlere aittir. NovaLink için uyumluluk garantisi vermez.

## İlk bağlantı

1. İki bilgisayarda da uygun ZIP dosyasını indirin. **Tümünü ayıkla** ile çıkartın ve **NovaLink.exe** dosyasını normal kullanıcı olarak açın. .NET uygulamayla birlikte gelir. Eksikse Microsoft’tan [WebView2 Evergreen Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) kurun.
2. **Destek alan kişi** “Davet oluştur”a tıklar ve kodu kopyalar. Kod 10 dakika geçerlidir. Kodu yalnızca güvendiğiniz kişiye, özel bir kanaldan gönderin.
3. **Destek veren kişi** kodu “Başka cihaza bağlan” alanına yapıştırır ve “Bağlan”a tıklar.
4. İki ekranda görünen altı rakamı tanıdığınız kişiyi telefonla arayarak karşılaştırın. Rakamlar farklıysa veya isteği beklemiyorsanız reddedin. Kod, karşınızdaki kişinin gerçek kimliğini kanıtlamaz.
5. Destek alan kişi özel bilgileri ve bildirimleri kapatır, **Ekran seç ve paylaş** düğmesine tıklar ve paylaşımı onaylar. Bir pencere seçerseniz karşı taraf yalnızca görüntüyü alır.
6. **Kontrol isteğe bağlıdır.** Bir monitörün tamamını paylaşıyorsanız üst çubuktan **Kontrol izni ver** seçeneğini kullanın. Windows onayını okuyun. Birden fazla monitörde kısa süreli siyah-beyaz kareler görünür. NovaLink seçili monitörü doğrulayamazsa kontrol kapalı kalır. Destek veren kişi görüntüye tıklayarak klavye odağını alabilir.
7. **Kontrolü kapat** izni geri alır, görüntü paylaşımı sürer. **Bitir** bağlantıyı iki tarafta da kapatır. Paylaşan bilgisayarda **Ctrl + Alt + F12** NovaLink’i kapatır. Yeni bir oturum için yeni davet gerekir.

## Güvenli kullanım

- Kontrol izni verdiğiniz kişi açık hesaplarınıza ve dosyalarınıza erişebilir, ayarları değiştirebilir. Klavye, başka bir monitörde odakta olan pencereyi de etkileyebilir. Oturumu başından sonuna kadar takip edin. Parola veya doğrulama kodu girmeden önce bağlantıyı kapatın.
- Program Windows hizmeti kurmaz. Oturum açma ekranı, kilitli masaüstü, UAC güvenli masaüstü, Server Core ve gözetimsiz erişim desteklenmez. Yönetici yetkisiyle çalışan pencerelere giriş iletilemeyebilir. Sunucuda etkin, kilidi açık, grafik arayüzlü bir kullanıcı oturumu ve o oturumda onay verecek kişi gerekir.
- Bu beta kod imzası taşımaz. Windows yayımlayıcıyı doğrulayamayabilir. Güvenlik denetimlerini devre dışı bırakmayın. [Sürüm sayfasındaki](https://github.com/kscfatih/NovaLink-Desktop/releases/tag/v0.1.0-beta) SHA-256 değerini indirdiğiniz ZIP ile karşılaştırın. PowerShell örneği `Get-FileHash .\NovaLink-0.1.0-win-x64.zip -Algorithm SHA256`. Değerler farklıysa dosyayı açmayın.
- Uygulama bağımsız güvenlik denetiminden geçmedi. İlk denemeyi hassas bilgi içermeyen bir ortamda yapın. Güncellemeler elle indirilir.

## Bağlantı ve gizlilik

NovaLink, internet üzerinden eşleştirme için [PeerJS Cloud](https://peerjs.com/server/getting-started) hizmetini, ağ adresi keşfi için Google STUN hizmetini kullanır. Bu hizmetler IP adresi ve bağlantı zamanları gibi ağ bilgilerini görebilir. Eşleştirme mesajlarının oturum açıklamaları davet kodundan türetilen anahtarla AES-GCM kullanılarak şifrelenir. Görüntü ve kontrol olayları [WebRTC](https://www.rfc-editor.org/rfc/rfc8833.html) üzerinden şifreli iletilir. Doğrudan bağlantıda diğer katılımcı ağ adresinizi öğrenebilir.

NovaLink ekran görüntülerini dosyaya kaydetmez. Karşı taraf kendi cihazında kayıt yapabilir. Kopyaladığınız davet kodu Windows panosunda veya pano geçmişinde kalabilir. WebView2 profil dosyaları kullanıcı hesabının yerel uygulama verisi dizininde saklanır.

## Sorun giderme

| Durum | Yapılacak işlem |
| --- | --- |
| Kod bulunamıyor | İki cihazın çevrimiçi olduğunu doğrulayın. Yeni bir davet oluşturun ve kodu tümüyle kopyalayın. |
| Onaydan sonra bağlantı kurulamıyor | Bazı şirket ağları ve NAT türleri doğrudan bağlantıyı engeller. [TURN](https://webrtc.org/getting-started/turn-server) gerekebilir. Ayarlar bölümünde güvenilir bir sunucunun adresini, kullanıcı adını ve parolasını iki cihaza girin. Örnek adres `turns:turn.example.com:5349`. TURN hesabı pakete dahil değildir ve ek ücret gerektirebilir. Uygulama kapatıldığında girilen bilgiler korunmaz. |
| Ekran seçilemiyor veya siyah | WebView2 Runtime’ı güncelleyin. Kilidi açık, etkin masaüstünde deneyin. Sunucu ilkeleri veya sonlandırılmış RDP oturumu ekran paylaşımını engelleyebilir. |
| Kontrol düğmesi yok | Tek bir pencere yerine monitörün tamamını seçerek yeniden bağlanın. Ekran eşleştirmesi sırasında karelerin üzerini kapatmayın. |
| Yazılar küçük veya akış yavaş | Görüntüleyen cihazda “Net görüntü” ya da “Hızlı” seçin. Sağ alt düğme tam ekranı açar. Esc ile çıkın. |
| Acil çıkış kısayolu kullanılamıyor | Başka bir uygulama Ctrl + Alt + F12 kısayolunu kullanıyorsa paylaşım başlamaz. Çakışmayı giderip yeni davet oluşturun. |

## Test kapsamı

Windows 11 Pro’da aynı bilgisayardaki iki uygulama örneği ile internet üzerinden eşleştirme, doğrulama numaraları, sentetik görüntü aktarımı, örnek monitör işareti, izin durumları ve bağlantının kapanması sınandı. 1280 × 720 test akışı yaklaşık 25 kare/sn gösterdi. Bu değer iki ayrı bilgisayar veya farklı internet bağlantıları için performans garantisi değildir. Gerçek masaüstünde uçtan uca fare ve klavye kullanımı, farklı ağlar, TURN, Windows Server ve ARM64 donanımı henüz doğrulanmadı.

Bu depoda uygulamanın indirme paketleri ve kullanım kılavuzu bulunur. GitHub’ın otomatik oluşturduğu “Source code” arşivleri yalnızca kılavuz dosyalarını içerir. Çalıştırmak için üstteki **NovaLink** paketlerinden birini seçin.
