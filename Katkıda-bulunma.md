# 🧩 1C:Jet (Türkçe Yerelleştirme) Projesine Katkıda Bulunma

*[👉 Jump to English version](https://github.com/1Ci-Company/Jet-TR/wiki/Contributing)*

**1C:Jet (Türkçe)** projesine katkıda bulunmak istediğiniz için teşekkür ederiz!
Bu proje, açık kaynaklı **1C:Jet** eğitim uygulamasının Türkçe yerelleştirilmiş versiyonudur ve geliştiricilerin 1C:Enterprise platformunu öğrenmelerine yardımcı olmayı amaçlar.
İster küçük bir hata düzeltmesi, ister çeviri geliştirmesi ya da yeni bir özellik olsun — katkınız herkes için projeyi daha iyi hale getirir. 💛

---

## 🚀 Başlangıç

1. **GitHub projesini açın:**
   👉 [https://github.com/1Ci-Company/Jet-TR](https://github.com/1Ci-Company/Jet-TR)

2. **Açık görevleri inceleyin:**
   **[Issues](https://github.com/1Ci-Company/Jet-TR/issues)** sekmesine gidin.
   Burada fikirleri, hata raporlarını ve geliştirme görevlerini bulabilirsiniz.
   Tüm görev açıklamaları hem Türkçe 🇹🇷 hem İngilizce 🇬🇧 olarak yazılmıştır.

3. **Bir görev seçin veya kendi fikrinizi önerin:**

   * Yeni başlayanlar için `good first issue` etiketiyle işaretlenmiş görevler idealdir.
   * Kendi fikrinizi de önerebilirsiniz (aşağıya bakın).
   * Çalışmak istediğiniz görevin altına şu şekilde yorum bırakın:

     > Bu görev üzerinde çalışmak istiyorum 👍

Bu, katkıların çakışmasını önlememize yardımcı olur.

---

## 💡 Yeni Fikirler Önermek

Yeni fikirler ve geliştirme önerileri sunabilirsiniz!
Bunu yapmak için:

1. **Issues → New issue** yolunu izleyin.
2. Net bir başlık seçin ve mümkünse hem Türkçe hem İngilizce açıklama yazın.
3. Hangi modülü etkilediğini, neyi geliştirdiğini ve kullanıcıya nasıl fayda sağlayacağını açıklayın.

Proje yöneticileri önerinizi inceleyecek, etiketleyecek ve başlamanıza yardımcı olacaktır.

---

## 🧠 Git ve 1C:Designer ile Çalışma

Katkıda bulunmak için **GitHub** ve **1C:Enterprise Designer** kullanmanız gerekir.
Aşağıdaki adımları izleyerek çalışma ortamınızı kolayca ayarlayabilirsiniz 👇

---

### 1️⃣ Çalışma için yeni bir dal (branch) oluşturun

1. **Depoyu fork edin:**
   GitHub’da **Fork → Create fork** seçeneğini tıklayın.
2. **Fork’unuzu bilgisayarınıza klonlayın:**

   ```bash
   git clone https://github.com/<kullanıcı-adınız>/Jet-TR.git
   ```
3. **Ana topluluk dalına geçin:**

   ```bash
   git checkout community-tr
   ```
4. **Yeni bir özellik dalı oluşturun:**

   ```bash
   git checkout -b feature/yeni-özellik
   ```

---

### 2️⃣ Projeyi 1C Designer’da açın ve yapılandırın

Bu dal ile **1C:Designer** ortamında çalışmaya başlamak için:

1. **Yeni bir 1C bilgi tabanı (infobase) oluşturun**

   * **1C:Enterprise → Add → Create infobase** menüsünü açın
   * Şablon listenizde mevcutsa “Create infobase from template” seçeneğini kullanabilirsiniz
   * Ancak, temiz bir kurulum için **with no configuration** seçeneğini kullanmanız önerilir

2. **Bilgi tabanını Designer modunda açın** (`Конфигуратор`)
   Menüden **Configuration → Open configuration** seçeneğine gidin

3. **Kaynak kodunu çalışma dalınızdan yükleyin:**

   * **Configuration → Restore configuration from files** komutunu seçin
   * **Import from XML files** seçeneğini işaretleyin
   * Depo klasörünüzdeki `cf` dizinini seçin
   * **Import** butonuna tıklayın

4. **Her şey hazır!**
   Şimdi yapılandırmayı güncelleyin:
   **Configuration → Update database configuration**

---

### 3️⃣ Özelliğinizi veya düzeltmenizi geliştirin

Artık 1C Designer ortamında çalışmaya başlayabilirsiniz.

📚 **Önerilen kaynaklar:**
1C geliştirmeye yeni başlıyorsanız, şu kaynaklar faydalıdır:

* [Pratik Geliştirici Rehberi 8.3 (Türkçe)](https://kb.1ci.com/1C_Enterprise_Platform/Tutorials/Practical_developer_guide_8.3/?language=tr)
* [Geliştirme SSS ve ipuçları (Türkçe)](https://kb.1ci.com/1C_Enterprise_Platform/FAQ/Development/?language=tr)

---

### 4️⃣ Değişikliklerinizi test edin

Geliştirdiğiniz özelliğin düzgün çalıştığından ve mevcut işlevleri bozmadığından emin olun.

---

### 5️⃣ Güncellenmiş yapılandırmayı Git dalınıza aktarın

Testten sonra yapılandırmayı tekrar dosyalara aktarın:

1. **Configuration → Dump configuration to files** komutunu seçin
2. **Export to XML files** seçeneğini işaretleyin
3. Depodaki dalınızın `cf` klasörünü belirtin
4. **Export** butonuna tıklayın

Artık değişiklikleriniz yerel depoda kaydedildi, commit atabilirsiniz.

---

## 🔁 Pull Request Oluşturma

1. Değişikliklerinizi commit edin:

   ```bash
   git add .
   git commit -m "Tedarikçi fiyat raporu eklendi"
   ```
2. Dalınızı gönderin:

   ```bash
   git push origin feature/yeni-özellik
   ```
3. GitHub’da kendi fork’unuzdan **“Compare & pull request”** düğmesine tıklayın.
4. PR açıklamasına kısa ve net bir bilgi yazın:

   * Ne yaptınız
   * Neden önemli
   * İlgili issue varsa belirtin (örnek: “Fixes #42”)

Yöneticiler PR’nizi inceleyecek ve uygun olduğunda birleştirecektir.

---

## 🗣️ İletişim ve Sorular

Sorularınız, fikirleriniz veya yardım talepleriniz varsa:
👉 **Telegram topluluğumuza katılın:**
**[t.me/jet1ci](https://t.me/jet1ci)**

Burada:

* Sorularınızı sorabilir
* Çalışmalarınız hakkında geri bildirim alabilir
* Yeni fikirlerinizi paylaşabilirsiniz

Ekibimiz size yardımcı olmaktan memnuniyet duyar! 🙌

---

## ✅ Özet

| Adım | Açıklama                                       |
| ---- | ---------------------------------------------- |
| 1️⃣  | `community-tr` dalından yeni bir dal oluşturun |
| 2️⃣  | Projeyi 1C Designer’da açın                    |
| 3️⃣  | Özelliğinizi geliştirin ve test edin           |
| 4️⃣  | Yapılandırmayı dışa aktarın ve commit atın     |
| 5️⃣  | Dalınızı gönderin ve Pull Request oluşturun    |
| 💬   | Yardım ve destek için Telegram grubuna katılın |

Her katkı değerlidir — ister çeviri düzeltmesi, ister yeni bir özellik olsun.
💛 **1C:Jet (Türkçe)** projesini geliştirmemize yardım ettiğiniz için teşekkür ederiz!
