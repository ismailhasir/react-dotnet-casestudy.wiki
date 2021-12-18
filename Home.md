# Welcome to the react-dotnet-casestudy wiki!

Bu repositoryde modern backend ve frontend teknolojilerini kavramak için öğrenci, öğretmen ve veliler için okul yönetimi otomasyonu geliştirilmektedir.

## Mimari

Uygulama ön tarafta modern stateful javascript framework uygulamasının, backend tarafında ise restful olarak kaynaklar sunan bir web api uygulmasının koşacağı şekilde tasarlanacaktır.

## Teknoloji stack

### Backend stacks 
* .Net Core web api
* SQL Server
### Frontedn stack
* React.js


***

## Case Study

Uygulama içinde birçok sınıf bulunan bir okul için öğretmen, öğrenci, veli, yöneticiler için yönetim hizmeti sunmaktadır.

Temel olarak uygulamada 4 tip kullanıcı rolü olacaktır.
* Öğrenci
* Öğretmen
* Veli
* Admin

### Admin

Admin okuldaki tüm sınıfları, sınıflara ait öğrencileri ve öğrencilerin velilerini görüntülyebilme, silme, düzenleme ve ekleme yetkisine sahiptir.

### Öğretmen

Her öğretmenin yalnızca bir adet sınıfı bulunmaktadır ve öğretmenler sadece kendi sınıfının öğrencilerini ve velileri görüntüleyebilmektedir.

### Öğrenci

Her öğrencinin yalnızca bir adet sınıfı ve bir adet öğretmeni bulunmaktadır. Öğrencilerin en az bir en fazla iki adet velisi bulunmaktadır. Öğrenciler sadece sınıf arkadaşlarını görüntüleyebilmektedir. Öğrenciler kendi velilerini ekleyebilir ve düzenleyebilir.

### Veli

Veliler sadece kendi öğrencilerini, öğretmeni ve sınıf hakkında temel bilgileri görüntüleyebilmektedir.

Uygulamada her rol tipi authenticate olmak zorundadır. Authenticate olamayan hiçbir kullanıcı uygulama içindeki verilere erişemez. Uygulamada her rol için dinamik bir menu bulunmaktadır. Admin rolüne sahip kullanıcılar sınıflar sayfasına menüden ulaşabilirken diğer roller bu sayfayı kendi menülerinde göremezler.

***

Devamı gelecek..
