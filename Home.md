 # Akilli Kilit Sistemleri
Kapı kilitleri tarih boyunca insanların güvenliğini sağlayan sistemlerdir. Akıllı kapı kilitleri sayesinde güvenlikle beraber konfor da sağlanması amaçlanmıştır. Akıllı ev öğelerinin bazıları akıllı kapı ve akıllı kilit olarak sunulmuştur. Dünyada akıllı kilit sistemleri konusunda geliştirme projeleri devam etmektedir fakat yüksek kullanım sayısına erişememiştir. <br/> Düşük maliyetli ve güvenlik ihtiyaçları gözetilerek geliştirilmiş, pratik olarak uygulanabilir bir çalışmadır.
# Blynk Server Kurulumu
 Blynk, IOT sistemler için tasarlanmış bir programdır. Bu programla donanımlarınızı uzaktan kontrol edebilir, sensör verileri alabilir, veri depolayabilir, bu verileri    görselleştirebilir ve bunun gibi birçok şeyi yapabilirsiniz.
 
![Blynk](https://github.com/ufukderin12/Akilli-Kilit-Sistemleri/blob/main/Ekran%20Al%C4%B1nt%C4%B1s%C4%B1.PNG)

# Blynk Kullanımı
 Widgetları kullanarak projeleriniz için bir kontrol arayüzü oluşturmanızı sağlar.
# Blynk Server
Telefonunuz ve kontrol edeceğiniz donanım arasındaki tüm iletişimden sorumludur. Bunu yaparken Blynk Cloud'u kullanabilir veya özel Blynk sunucunuzu yerel olarak çalıştırabilirsiniz. 
# Blynk Kütüphanesi
Tüm popüler donanım platformları için sunucu ile iletişimi etkinleştirip ve gelen ve giden komutları işlemenizi sağlar. <br/>
Blynk her uygulamamız için bize bir “Auth Token” tanımlıyor ve bunu mail adresimize gönderiyor. Auth Token sizin için üretilmiş özel bir imza ve haberleşme sağlanırken bu imzaların uygulama ve donanımla eşleşmesi gerekiyor.
# Server Kurulumu için Gerekli Kodlar
### wget https://github.com/shivasiddharth/blynk-server/releases/download/v0.41.16/pi-local-server-setup.sh
### sudo chmod +x ./pi-local-server-setup.sh
### sudo ./pi-local-server-setup.sh
Autostart kurulumunu yaptığınız zaman raspberry her ayağa kalktığında serveri otomatik olarak başlatır.
### Do you wish to set the server to autostart on boot? y
Sistem başlatılır.
### sudo nano /etc/rc.local
Bu adımdan sonra raspberrynize Blynk isminde bir klasör oluşturulur ve klasör içerisindeki mail.properties düzenlenir. Admin sayfasına raspberryi üzerindeki tarayıcadan bağlanabilir ve tokenınıza bağlı projeleri görüp bu admin sayfası üzerinden yönetebilirsiniz. Bu adımlar başarıyla tamamlandıktan sonra Blynk Server başarılı bir şekilde kurulmuş olacaktır. 
# Reed Switch ile Kapı Kontrolü
Reed Switchler ya da diğer adıyla Manyetik Reed Kontaklar, elektronik devreyi açarak ya da kapatarak tasarlanmış olan işlevlerini yerine getirirler. <br/>
NO bacağı raspberry pi’nin 10. GPIO suna bağlanmıştır. Bu durumda kapalı kapalıdır ve mıknatıs reed röle kontağını NC durumundan NO durumuna alarak raspberry’e 3.3V gider. <br/>
Eğer kapı açılırsa mıknatıs reed röleden uzaklaşır ve NC durumuna geçer bu durumda raspberry’e 3.3V gitmez.
Bu çalışma prensibine göre kapının açılıp kapatıldığı kontrol edilir. <bt/>
Kapının sabit kısmında duran reed röle ve kapı üzerindeki hareketli mıknatıs resimdeki mantıkta çalışmaktadır. Kapı açıldığında röle kontak değiştir, kapı kapandığında röle kontak değiştirir bu iş akışı ile kapının açık veya kapalı olduğu kontrolü yapılır. 

![Reed Switch](https://github.com/ufukderin12/Akilli-Kilit-Sistemleri/blob/main/rr.PNG)

 # Blynk Ekran Görüntüleri
![Blynk Kapı Açıldı](https://github.com/ufukderin12/Akilli-Kilit-Sistemleri/blob/main/WhatsApp%20Image%202022-05-19%20at%2017.40.40%20(2).jpeg)
![Blynk Kapı Kapandı](https://github.com/ufukderin12/Akilli-Kilit-Sistemleri/blob/main/WhatsApp%20Image%202022-05-19%20at%2017.40.41.jpeg)

 # Source Code
Sistemin kontrolünü sağlayan Python Koduna ulaşmak için linke tıklayabilirsiniz >> [Source Code](https://github.com/ufukderin12/Akilli-Kilit-Sistemleri/blob/main/door1.py) <br/>

Teşekkürler.





