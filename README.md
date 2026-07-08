# K-REGEN </BR>
AI Platform for Autonomous Border Surveillance &amp; Intrusion Detection KÖREGEN: An Old Turkish term meaning "the sharp-eyed, all-seeing guardian."</BR>

</BR>
Proje Modülleri ve Teknik Mimarisi (KÖREGEN) </BR>
Sistem şu 3 ana başlıktan oluşmaktadır.</BR>

KÖREGEN-Vision: YOLOv8/v10 ve DeepSORT entegrasyonu ile sınır
ihlali (Line Crossing), insan/araç takibi ve anomali tespiti yapan çekirdek bilgisayarlı görü modülü.</BR>

KÖREGEN-SecOps: Torchattacks / IBM ART kütüphaneleri kullanılarak 
sisteme yönelik adversarial (yanıltıcı) saldırıların simüle edildiği,
modelin kararsızlık bölgelerinin (Instability Regions) haritalandırıldığı 
ve Adversarial Training ile siber-dayanıklılığın sağlandığı savunma modülü.</BR>

KÖREGEN-Sentinel: FastAPI tabanlı çalışan, kamera akışlarından gelen 
anormallikleri Loguru ile yapılandırılmış loglara dönüştüren ve Streamlit arayüzü üzerinden operatöre anlık coğrafi alarm üreten yönetim paneli.
</BR>
</BR>
</BR>
</BR>
