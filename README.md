# NovaLink · Windows için uzaktan destek ve sunucu erişimi

**0.2.1 Beta** · Sabit sunucu ID’si · Windows hesabıyla giriş · Tek kullanımlık destek daveti

[**Windows x64 indir**](https://github.com/kscfatih/NovaLink-Desktop/releases/download/v0.2.1-beta/NovaLink-0.2.1-win-x64.zip) · [Windows x86 indir](https://github.com/kscfatih/NovaLink-Desktop/releases/download/v0.2.1-beta/NovaLink-0.2.1-win-x86.zip) · [Windows ARM64 indir](https://github.com/kscfatih/NovaLink-Desktop/releases/download/v0.2.1-beta/NovaLink-0.2.1-win-arm64.zip)

![Sunucularım sekmesi ve örnek kayıtlar](NovaLink.png)

**Sunucularım** sekmesinde kaydettiğiniz bir sunucuda Windows hesabınızla oturum açabilirsiniz. Sunucu tarafında her seferinde ekran paylaşımı onayı gerekmez. **Destek** sekmesi, ekranını sizinle paylaşan kişinin onay verdiği tek kullanımlık oturumlar içindir.

## Hangi paketi seçmeliyim?

| Bilgisayar | Paket | Test durumu |
| --- | --- | --- |
| Intel veya AMD işlemcili Windows 11 | x64 | Windows 11 Pro üzerinde denendi |
| 64 bit Windows 10, güncel 22H2 veya LTSC | x64 | Hedef platform, ayrıca test edilmedi |
| 32 bit Windows 10 | x86 | Paket Windows 11 x64 üzerinde açıldı |
| ARM işlemcili Windows 11 | ARM64 | Derlendi, cihaz testi yapılmadı |
| Windows Server 2016, 2019, 2022, 2025 | x64 | Masaüstü Deneyimi hedefleniyor, sunucuda test edilmedi |

Mimariyi **Ayarlar → Sistem → Hakkında → Sistem türü** bölümünden kontrol edin. Güncel ve güvenlik desteği alan bir işletim sistemi kullanın. [WebView2 işletim sistemi bilgileri](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-supported-operating-systems) ve [.NET 10 platform bilgileri](https://github.com/dotnet/core/blob/main/release-notes/10.0/supported-os.md) bileşenlere aittir. NovaLink için uyumluluk garantisi vermez.

## Sunucularım · sabit ID ve parola

1. **Bir defalık hazırlık.** Sunucuya bağlanacağınız bilgisayarda ZIP dosyasını ayıklayıp **NovaLink.exe** dosyasını açın. Uygulama güncel [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) ve Windows Uzak Masaüstü Bağlantısı istemcisini kullanır. Sunucuda NovaLink kurulumu gerekmez.
2. **Windows erişimi.** Yönetme yetkiniz olan sunucuda [Uzak Masaüstü](https://learn.microsoft.com/tr-tr/windows-server/remote/remote-desktop-services/clients/remote-desktop-allow-access) etkin olmalı ve hesabınız oturum açma iznine sahip olmalıdır. Ağ düzeyinde kimlik doğrulamayı (NLA) açık tutun. Sunucunun güvenlik duvarında erişimi yalnızca güvenilen özel ağ veya VPN ile sınırlandırın. NovaLink bu ayarları kendisi değiştirmez.
3. **Ağ.** Aynı özel ağda olun veya [VPN kullanın](https://learn.microsoft.com/en-us/windows-server/remote/remote-desktop-services/clients/remote-desktop-allow-outside-access). İnternetten bağlanırken TCP 3389’u herkese açmayın. Örneğin [Tailscale üzerinde RDP](https://tailscale.com/docs/solutions/access-remote-desktops-using-windows-rdp) kullanıyorsanız sunucunun VPN adresini kaydedebilirsiniz. WebRTC ve TURN ayarları bu sekmeyi etkilemez.
4. **İlk kayıt.** **Sunucularım → Sunucu ekle** yolunu izleyin. Görünen adı ve sunucunun özel IPv4 adresini veya DNS adını yazın. Gerekirse adresin sonuna bağlantı noktasını ekleyin. Örnek değerler `sunucu-01`, `10.0.0.20` ve `10.0.0.20:3389`. Kaydettiğinizde dokuz haneli sabit bir ID atanır.
5. **Sonraki girişler.** ID’yi yazıp **Bağlan** düğmesine veya kayıt satırındaki **Bağlan** düğmesine tıklayın. Windows penceresinde hedefi doğrulayın. Yetkili Windows kullanıcı adınızı ve parolanızı oraya girin. Beklenmedik bir sertifika uyarısı alırsanız kimliği doğrulamadan devam etmeyin. [Windows istemcisi](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/mstsc) parola istemi ve ortak kullanım moduyla açılır. NovaLink parolayı almaz veya saklamaz.
6. **Çıkış.** Oturum Windows Uzak Masaüstü penceresinde açılır. Etkin oturumu sona erdirmek için uzak Windows’ta **Oturumu kapat** seçeneğini kullanın. NovaLink’i kapatmak veya sunucu kaydını silmek RDP oturumunu sonlandırmaz.

### ID nerede geçerli?

ID, bu Windows kullanıcı profilindeki bir adres defteri kaydıdır. İnternet üzerinde otomatik cihaz keşfi veya yetkilendirme sağlamaz. Sunucu adresi değişirse **Düzenle** ile ID’yi koruyarak adresi güncelleyin. Adresleri güncel tutun ve DNS adlarının güvenilir özel ağınızdaki doğru cihaza karşılık geldiğini doğrulayın.

Başka bir bilgisayara geçerken kayıt satırındaki kopyalama düğmesiyle **ID ve adresi** alın. Diğer bilgisayarda **Kartı içe aktar** seçeneğini kullanın ve kaydetmeden önce adresi doğrulayın. Kart, parola içermez ancak ağ detaylarını açığa çıkarabilir. ID çakışmasında mevcut kayıt korunur. En fazla 500 kayıt `%LOCALAPPDATA%\NovaLink\servers.json` dosyasında tutulur. Bu dosyayı silmek kayıtları kaldırır.

RDP, sunucu ilkelerine göre ayrı bir Windows oturumu açabilir veya daha önce kullandığınız oturuma dönebilir. Mevcut fiziksel ekranı birlikte görüntülemek için aşağıdaki destek modunu kullanın.

## Destek · onaylı ekran paylaşımı

1. İki bilgisayarda da uygun ZIP dosyasını indirin. **Tümünü ayıkla** ile çıkartın ve **NovaLink.exe** dosyasını normal kullanıcı olarak açın. .NET uygulamayla birlikte gelir. Eksikse Microsoft’tan [WebView2 Evergreen Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) kurun.
2. **Destek alan kişi** “Davet oluştur”a tıklar ve kodu kopyalar. Kod 10 dakika geçerlidir. Kodu yalnızca güvendiğiniz kişiye, özel bir kanaldan gönderin.
3. **Destek veren kişi** kodu “Başka cihaza bağlan” alanına yapıştırır ve “Bağlan”a tıklar.
4. İki ekranda görünen altı rakamı tanıdığınız kişiyi telefonla arayarak karşılaştırın. Rakamlar farklıysa veya isteği beklemiyorsanız reddedin. Kod, karşınızdaki kişinin gerçek kimliğini kanıtlamaz.
5. Destek alan kişi özel bilgileri ve bildirimleri kapatır, **Ekran seç ve paylaş** düğmesine tıklar ve paylaşımı onaylar. Bir pencere seçerseniz karşı taraf yalnızca görüntüyü alır.
6. **Kontrol isteğe bağlıdır.** Bir monitörün tamamını paylaşıyorsanız üst çubuktan **Kontrol izni ver** seçeneğini kullanın. Windows onayını okuyun. Birden fazla monitörde kısa süreli siyah-beyaz kareler görünür. NovaLink seçili monitörü doğrulayamazsa kontrol kapalı kalır. Destek veren kişi görüntüye tıklayarak klavye odağını alabilir.
7. **Kontrolü kapat** izni geri alır, görüntü paylaşımı sürer. **Bitir** bağlantıyı iki tarafta da kapatır. Paylaşan bilgisayarda **Ctrl + Alt + F12** NovaLink’i kapatır. Yeni bir oturum için yeni davet gerekir.

## Güvenli kullanım

- Kontrol izni verdiğiniz kişi açık hesaplarınıza ve dosyalarınıza erişebilir, ayarları değiştirebilir. Klavye, başka bir monitörde odakta olan pencereyi de etkileyebilir. Oturumu başından sonuna kadar takip edin. Parola veya doğrulama kodu girmeden önce bağlantıyı kapatın.
- Destek modunda NovaLink Windows hizmeti kurmaz. Oturum açma ekranı, kilitli masaüstü, UAC güvenli masaüstü, Server Core ve gözetimsiz erişim desteklenmez. Yönetici yetkisiyle çalışan pencerelere giriş iletilemeyebilir. Sunucuda etkin, kilidi açık, grafik arayüzlü bir kullanıcı oturumu ve o oturumda onay verecek kişi gerekir.
- Bu beta kod imzası taşımaz. Windows yayımlayıcıyı doğrulayamayabilir. Güvenlik denetimlerini devre dışı bırakmayın. [Sürüm sayfasındaki](https://github.com/kscfatih/NovaLink-Desktop/releases/tag/v0.2.1-beta) SHA-256 değerini indirdiğiniz ZIP ile karşılaştırın. PowerShell örneği `Get-FileHash .\NovaLink-0.2.1-win-x64.zip -Algorithm SHA256`. Değerler farklıysa dosyayı açmayın.
- Uygulama bağımsız güvenlik denetiminden geçmedi. İlk denemeyi hassas bilgi içermeyen bir ortamda yapın. Güncellemeler elle indirilir.

## Bağlantı ve gizlilik

Destek modunda NovaLink, internet üzerinden eşleştirme için [PeerJS Cloud](https://peerjs.com/server/getting-started) hizmetini, ağ adresi keşfi için Google STUN hizmetini kullanır. Bu hizmetler IP adresi ve bağlantı zamanları gibi ağ bilgilerini görebilir. 0.2.1 sürümünden itibaren oturum açıklamaları PeerJS’in kabul ettiği standart biçimde, şifrelenmeden iletilir. PeerJS bu açıklamalardaki ağ adreslerini görebilir. İki taraf davet kodundan türetilen anahtarla (AES-GCM) birbirini doğrular. Açıklama yolda değiştirilirse bağlantı kurulmaz. Görüntü ve kontrol olayları [WebRTC](https://www.rfc-editor.org/rfc/rfc8833.html) üzerinden şifreli iletilir. Doğrudan bağlantıda diğer katılımcı ağ adresinizi öğrenebilir.

NovaLink ekran görüntülerini dosyaya kaydetmez. Karşı taraf kendi cihazında kayıt yapabilir. Kopyaladığınız davet kodu Windows panosunda veya pano geçmişinde kalabilir. WebView2 profil dosyaları kullanıcı hesabının yerel uygulama verisi dizininde saklanır.

## Sorun giderme

| Durum | Yapılacak işlem |
| --- | --- |
| “Eşleştirme sunucusuna ulaşılamadı” (0.2.0) | PeerJS 0.2.0’ın mesaj biçimini artık kabul etmiyor. İki cihazda da 0.2.1 sürümünü kullanın. 0.2.0 ile 0.2.1 birbirine bağlanamaz. |
| Kod bulunamıyor | İki cihazın çevrimiçi olduğunu doğrulayın. Yeni bir davet oluşturun ve kodu tümüyle kopyalayın. |
| Onaydan sonra bağlantı kurulamıyor | Bazı şirket ağları ve NAT türleri doğrudan bağlantıyı engeller. [TURN](https://webrtc.org/getting-started/turn-server) gerekebilir. Ayarlar bölümünde güvenilir bir sunucunun adresini, kullanıcı adını ve parolasını iki cihaza girin. Örnek adres `turns:turn.example.com:5349`. TURN hesabı pakete dahil değildir ve ek ücret gerektirebilir. Uygulama kapatıldığında girilen bilgiler korunmaz. |
| Ekran seçilemiyor veya siyah | WebView2 Runtime’ı güncelleyin. Kilidi açık, etkin masaüstünde deneyin. Sunucu ilkeleri veya sonlandırılmış RDP oturumu ekran paylaşımını engelleyebilir. |
| Kontrol düğmesi yok | Tek bir pencere yerine monitörün tamamını seçerek yeniden bağlanın. Ekran eşleştirmesi sırasında karelerin üzerini kapatmayın. |
| Yazılar küçük veya akış yavaş | Görüntüleyen cihazda “Net görüntü” ya da “Hızlı” seçin. Sağ alt düğme tam ekranı açar. Esc ile çıkın. |
| Acil çıkış kısayolu kullanılamıyor | Başka bir uygulama Ctrl + Alt + F12 kısayolunu kullanıyorsa paylaşım başlamaz. Çakışmayı giderip yeni davet oluşturun. |

## Test kapsamı

Sürüm 0.2.1’de yeni eşleştirme biçimi, aynı bilgisayardaki iki uygulama örneğiyle internet üzerinden sınandı. Bağlantı, doğrulama numaraları, sentetik görüntü ve kontrol izninin açılıp kapanması çalıştı. Windows Server ve iki ayrı bilgisayar denenmedi.

Sürüm 0.2.0 için Windows 11’de sunucu kaydı oluşturma, adres düzenleme, silme, kart aktarma, ID çakışması, yeniden açma ve Windows istemcisine verilecek bağlantı parametreleri test edildi. Bu testte istemciyi çalıştırmak yerine parametreler kaydedildi. Gerçek bir sunucuda oturum açma ve VPN üzerinden erişim henüz denenmedi.

Destek modunun ilk sürümünde Windows 11 Pro’da aynı bilgisayardaki iki uygulama örneği ile internet üzerinden eşleştirme, doğrulama numaraları, sentetik görüntü aktarımı, örnek monitör işareti, izin durumları ve bağlantının kapanması sınandı. 1280 × 720 test akışı yaklaşık 25 kare/sn gösterdi. Bu değer iki ayrı bilgisayar veya farklı internet bağlantıları için performans garantisi değildir. Gerçek masaüstünde uçtan uca fare ve klavye kullanımı, farklı ağlar, TURN, Windows Server ve ARM64 donanımı henüz doğrulanmadı.

Bu depoda uygulamanın indirme paketleri ve kullanım kılavuzu bulunur. GitHub’ın otomatik oluşturduğu “Source code” arşivleri yalnızca kılavuz dosyalarını içerir. Çalıştırmak için üstteki **NovaLink** paketlerinden birini seçin.

