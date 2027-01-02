# Temel Git Komutları

Günlük kullanımda en çok işime yarayan temel Git komutları ve görevleri.

| Komut | Ne İşe Yarar? |
| :--- | :--- |
| `git status` | Klasördeki değişen, eklenen veya silinen dosyaların durumunu gösterir. |
| `git add dosya-adi` | Belirli bir dosyayı commit için hazırlık (stage) alanına ekler. |
| `git add .` | Değişen tüm dosyaları tek seferde hazırlık alanına ekler. |
| `git commit -m "mesaj"` | Hazırlanan değişiklikleri açıklayıcı bir mesajla kaydeder. |
| `git push` | Yereldeki commit'leri GitHub reposuna gönderir. |
| `git pull` | GitHub'daki güncel değişiklikleri bilgisayara çeker. |
| `git log` | Yapılan commit geçmişini listeler. |
| `git clone <url>` | Uzaktaki bir GitHub reposunu bilgisayara kopyalar. |
| `git diff` | Henüz `git add` yapılmamış dosyalardaki satır satır değişiklikleri gösterir. |
| `git stash` | Henüz commit atmadığın geçici değişiklikleri rafa kaldırır ve çalışma alanını temizler. |
| `git checkout -b yeni-dal` | Yeni bir dal (branch) oluşturur ve doğrudan o dala geçiş yapar. |
| `git merge dal-adi` | Belirtilen daldaki (branch) değişiklikleri bulunduğun aktif dala birleştirir. |
| `git reset HEAD dosya-adi` | `git add` ile hazırlık (stage) alanına aldığın bir dosyayı geri çıkarır, değişikliklerin silinmez. |
| `git log --oneline` | Commit geçmişini her commit tek bir satırda olacak şekilde özet halinde listeler. |
| `git stash` | Henüz commit'lemediğin geçici değişiklikleri rafa kaldırıp çalışma dizinini temizler (geri almak için `git stash pop`). |
| `git diff` | Henüz `git add` ile sahneye almadığın değişiklikleri satır satır karşılaştırarak gösterir. |
| `git status` | Çalışma dizinindeki ve hazırlık (stage) alanındaki değişmiş veya takip edilmeyen dosyaları gösterir. |
