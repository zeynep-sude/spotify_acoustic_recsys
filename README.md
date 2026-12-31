# spotify_acoustic_recsys
Spotify Çalma Listelerinde Akustik ve Duygu Tutarlılığını Koruyan Sıralı Öneri Sistemi 
# Spotify Çalma Listelerinde Akustik ve Duygu Tutarlılığını Koruyan Sıralı Öneri Sistemi

## Proje Hakkında

Bu proje, Spotify çalma listelerinin devamında önerilecek
şarkıların yalnızca tahmin doğruluğunu değil, mevcut listenin
akustik ve duygusal özellikleriyle uyumunu da dikkate alan
bir sıralı öneri sistemi geliştirmeyi amaçlamaktadır.

Çalışmada SASRec mimarisi temel alınarak akustik özelliklerin
model girdisine ve kayıp fonksiyonuna dahil edildiği
AcousticSASRec modeli geliştirilmiştir.

**Hazırlayan:** Zeynep Sude Kırmacı  
**Üniversite:** Atatürk Üniversitesi  
**Program:** Yapay Zeka ve Veri Mühendisliği - Tezli Yüksek Lisans  
**Ders:** Öneri Sistemleri (RecSys)  
**Öğretim Üyesi:** Dr. Öğr. Üyesi Resul Tugay

## 1. Projenin Gelişim Süreci

### Version 1

Projenin ilk aşamasında veri hazırlama, temel öneri modelleri
ve akustik özellikleri dikkate alan öneri yöntemleri
üzerine çalışmalar gerçekleştirilmiştir.

Bu aşamaya ait kodlar [version1](./version1) klasöründe
korunmaktadır.

### Version 2 - Nihai Çalışma

İlk aşamanın ardından veri seti, veri hazırlama süreci,
model mimarisi ve değerlendirme yaklaşımı yeniden ele
alınmıştır.

- Spotify Million Playlist Dataset kullanılmıştır.
- Gerçek çalma listesi sıralamaları korunmuştur.
- Akustik özellikler Spotify şarkı kimlikleriyle eşleştirilmiştir.
- Eğitim, doğrulama ve test ayrımı yeniden tasarlanmıştır.
- Veri sızıntısı riskini azaltmak için model kataloğu
  eğitim verisi üzerinden oluşturulmuştur.
- Akustik tutarlılık için özel bir kayıp fonksiyonu geliştirilmiştir.
- Model bileşenleri ve farklı lambda değerleri karşılaştırılmıştır.

## 2. Kullanılan Veri Setleri

- [Spotify Million Playlist Dataset](https://www.kaggle.com/datasets/himanshuwagh/spotify-million)
- [Spotify Audio Features](https://huggingface.co/datasets/ozefe/spotify_audio_features)

| Veri Özelliği | Değer |
|---|---:|
| Çalma listesi sayısı | 10.000 |
| Toplam şarkı etkileşimi | 658.301 |
| Benzersiz şarkı sayısı | 170.684 |
| Geçerli akustik eşleşme oranı | %99,91 |
| Nihai model kataloğu | 26.889 |
| Eğitim etkileşimi | 453.639 |
| Doğrulama örneği | 6.335 |
| Test örneği | 6.208 |

### Kullanılan Akustik Özellikler

- **Valence:** Şarkının duygusal pozitifliği
- **Energy:** Algılanan enerji ve yoğunluk
- **Danceability:** Dans edilebilirlik
- **Tempo:** Dakikadaki vuruş sayısı (BPM)

Özellikler, ölçek farklılıklarının etkisini azaltmak
amacıyla standardize edilmiştir.

## 3. Kullanılan Modeller

### Karşılaştırma Modelleri

- ItemKNN
- GRU4Rec
- SASRec

### Geliştirilen Model Varyantları

- SASRec + Acoustic Fusion
- SASRec + Acoustic Loss
- AcousticSASRec

## 4. Önerilen Model: AcousticSASRec

Standart SASRec modeli iki temel bileşenle geliştirilmiştir.

### Akustik Füzyon

Dört akustik özellik, öğrenilebilir bir doğrusal katman
aracılığıyla 64 boyutlu bir temsile dönüştürülmüş ve
şarkı embedding'lerine eklenmiştir.

Bu yöntem temel SASRec mimarisine yalnızca 320 ek
öğrenilebilir parametre kazandırmıştır.

### Akustik Kayıp Fonksiyonu

Standart Cross-Entropy kaybına, son bilinen şarkı ile
aday şarkılar arasındaki olasılık ağırlıklı karesel Öklid
mesafesi eklenmiştir.

Toplam kayıp:

$$
L_{total} = L_{CE} + \lambda L_{acoustic}
$$

Lambda parametresi, tahmin doğruluğu ile akustik
tutarlılık arasındaki dengeyi kontrol etmektedir.

## 5. Lambda Deneyleri

Doğrulama aşamasında 0.05, 0.10 ve 0.20 lambda
değerleri karşılaştırılmıştır.

| Model | Recall@10 | NDCG@10 | Akustik Mesafe | Varyans |
|---|---:|---:|---:|---:|
| ItemKNN | 0.0802 | 0.0406 | 2.2761 | 0.8709 |
| GRU4Rec | 0.1088 | 0.0615 | 2.1909 | 0.8368 |
| SASRec | 0.1367 | 0.0799 | 2.1414 | 0.8196 |
| SASRec + Fusion | 0.1340 | 0.0784 | 2.1697 | 0.8379 |
| SASRec + Acoustic Loss | 0.1328 | 0.0784 | 1.9607 | 0.7000 |
| AcousticSASRec (0.05) | 0.1361 | 0.0802 | 2.0242 | 0.7312 |
| AcousticSASRec (0.10) | 0.1332 | 0.0789 | 1.9096 | 0.6612 |
| AcousticSASRec (0.20) | 0.1318 | 0.0768 | 1.7525 | 0.5855 |

Doğrulama sonuçlarına göre lambda = 0.20 nihai model
olarak seçilmiştir.

## 6. Nihai Test Sonuçları

| Metrik (K=10) | SASRec | AcousticSASRec |
|---|---:|---:|
| Recall@10 | 0.1187 | 0.1140 |
| NDCG@10 | 0.0693 | 0.0659 |
| Ortalama Akustik Mesafe | 2.1415 | 1.7446 |
| Akustik Mesafe Varyansı | 0.8046 | 0.5640 |

Standart SASRec modeline göre:

- Ortalama akustik mesafe %18.53 azalmıştır.
- Akustik mesafe varyansı %29.90 azalmıştır.
- Recall@10 değerinde %3.93 göreli düşüş gerçekleşmiştir.
- NDCG@10 değerinde %4.83 göreli düşüş gerçekleşmiştir.

Sonuçlar, sınırlı tahmin doğruluğu kaybı karşılığında
akustik özellikler bakımından daha tutarlı öneriler
üretilebildiğini göstermektedir.

Değerlendirme, filtreleme koşullarını sağlayan 6.208
test örneği üzerinde gerçekleştirilmiştir. Akustik
ölçümler için gerçek ardışıklığı koruyan 4.894 örnek
kullanılmıştır.

## 7. Proje Yapısı

- [version1](./version1): Projenin ilk sürümüne ait çalışmalar.
- [notebooks](./notebooks): Nihai veri hazırlama, model
  eğitimleri, lambda deneyleri ve test sonuçları.
- configs: Yapılandırma dosyaları için ayrılan klasör.
- data: Veri dosyaları için ayrılan klasör.
- models: Model ağırlıkları için ayrılan klasör.

### Notebook İnceleme Sırası

1. V2 veri hazırlama ve model eğitimleri
2. Lambda deneyleri
3. Nihai test değerlendirmesi

Notebook'lar çalışmanın farklı aşamalarındaki kayıtları
içermektedir ve birikimli kod hücreleri bulunabilir.

## 8. Kullanılan Teknolojiler

- Python
- Pandas
- NumPy
- SciPy
- Scikit-learn
- PyTorch
- RecBole
- Google Colab
- NVIDIA Tesla T4 GPU

Ham veri dosyaları ve eğitilmiş model ağırlıkları,
boyutları nedeniyle repoda paylaşılmamıştır.
Notebook'larda kullanılan Google Drive yolları,
yeniden çalıştırma sırasında kullanıcı ortamına
göre düzenlenmelidir.

## 9. Çalışmanın Sınırlılıkları

- MPD veri setinin 10.000 çalma listelik alt kümesi
  kullanılmıştır.
- Akustik tutarlılık dört özellik üzerinden ölçülmüştür.
- Model deneyleri tek rastgelelik tohumu ile yürütülmüştür.
- Kullanıcı memnuniyeti doğrudan ölçülmemiştir.
- Sonuçlar filtreleme koşullarını sağlayan test
  örnekleriyle sınırlıdır.

## 10. Temel Kaynaklar

- [SASRec - Self-Attentive Sequential Recommendation](https://arxiv.org/abs/1808.09781)
- [GRU4Rec - Session-based Recommendations with Recurrent Neural Networks](https://arxiv.org/abs/1511.06939)
- [RecBole Recommendation Framework](https://arxiv.org/abs/2011.01731)
- [The Impact of Playlist Characteristics on Coherence in User-Curated Music Playlists](https://doi.org/10.1140/epjds/s13688-025-00531-3)
