📝 Dockerize Flask Not Defteri Uygulaması

Bu proje, Python'un Flask framework'ü ile geliştirilmiş, verilerini PostgreSQL veritabanında saklayan ve Docker konteynerleri üzerinde çalışan tam kapsamlı bir web uygulamasıdır.

🛠️ Mimari ve Teknolojiler

Proje üç ana bileşenden oluşmaktadır:

1.  Web (Flask): Kullanıcı arayüzünü ve not ekleme/listeleme mantığını yönetir.
2.  Veritabanı (PostgreSQL 13)**: Notların kalıcı olarak saklandığı ilişkisel veritabanıdır.
3.  Yönetim (Adminer): Veritabanı tablolarını görsel olarak yönetmek için kullanılan web arayüzüdür.


🚀 Hızlı Başlangıç

Projeyi kendi bilgisayarınızda çalıştırmak için aşağıdaki adımları izleyin:

1. Ön Koşullar
Bilgisayarınızda **Docker Desktop** ve **Docker Compose** yüklü olmalıdır.

2. Uygulamayı Ayağa Kaldırın
Proje dizininde terminali açın ve şu komutu çalıştırın:

docker-compose up --build

eğer sorun olursa veya kapatmak isterseniz: 

docker-compose stop  komutunu terminale yazabilirsiniz.

Eğer tekrar açmak isterseniz bu sefer de bu komutu yazabilirsiniz:
docker-compose up

3. Erişim Adresleri
Uygulama ayağa kalktıktan sonra tarayıcınızdan şu adreslere erişebilirsiniz:

Uygulama: http://localhost:5001 (Docker üzerinden 5000 portuna yönlendirilmiştir)

Adminer (DB Yönetim): http://localhost:8080
