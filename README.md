Ruby on Rails – İlişkiler ve Hello World

Bu proje, Ruby on Rails üzerinde temel "Hello World" uygulamasını ve modeller arası ilişkilerin (associations) nasıl kurulduğunu göstermek amacıyla hazırlanmıştır.
Proje, eğitim ve deneme amaçlıdır.

🚀 Kullanılan Teknolojiler ve Sürümler

Ruby sürümü: 3.3.9

Ruby on Rails: (Proje ortamına göre otomatik belirlenir)

Veritabanı: SQLite3

Editör: Visual Studio Code

💻 Sistem Gereksinimleri

Projeyi çalıştırmak için ortalama bir bilgisayar yeterlidir.
Önerilen minimum özellikler:

İşlemci: Intel i3 veya muadili

RAM: 4 GB veya üzeri

Depolama: En az 2 GB boş alan

İşletim Sistemi: Windows, macOS veya Linux (Ubuntu önerilir)

İnternet bağlantısı: Gem paketlerinin kurulumu için gereklidir

⚙️ Kurulum ve Çalıştırma Adımları

Aşağıdaki adımları izleyerek projeyi kendi ortamınızda çalıştırabilirsiniz.

1️⃣ Gerekli bağımlılıkları yükleyin

Ruby ve Rails sisteminizde kurulu değilse, aşağıdaki komutlarla kurabilirsiniz:

gem install rails

2️⃣ Proje dizinine gidin
cd RubyOnRails_-li-kilerVeHelloWord

3️⃣ Gerekli kütüphaneleri yükleyin
bundle install

4️⃣ Veritabanını oluşturun ve başlatın

SQLite3 veritabanı kullanılmaktadır. Aşağıdaki komutları çalıştırın:

rails db:create
rails db:migrate


💡 Rails, varsayılan olarak db/development.sqlite3 dosyasını kullanır.
Eğer özel bir yapılandırma gerekirse config/database.yml dosyasını düzenleyebilirsiniz.

5️⃣ Uygulamayı başlatın
rails server


Tarayıcınızdan http://localhost:3000
 adresine giderek uygulamayı görüntüleyebilirsiniz.

🧩 Proje İçeriği

Bu proje şunları göstermektedir:

Ruby on Rails’te temel "Hello World" uygulaması

Model ilişkileri (örneğin: has_many, belongs_to)

Temel controller ve view yapısı

🧠 Notlar

Proje eğitim amaçlıdır, üretim ortamına uygun değildir.

Visual Studio Code, geliştirme ortamı olarak kullanılmıştır.

Gerekli Ruby eklentileri (Ruby, Rails, Solargraph vb.) önerilir.

📜 Lisans

Bu proje açık kaynaklıdır. Dilediğiniz gibi inceleyebilir, değiştirebilir ve kendi projelerinizde kullanabilirsiniz.
