# 📚 SınıfHarita

Anaokulu ve kreşler için profesyonel günlük aktivite takip sistemi. Öğretmen aktiviteleri (yemek, uyku, etkinlik, notlar) hızlıca giriyor, veliler paylaşılabilir koddaki sınıfı izleyip çocuklarının günlük raporunu görüyor.

## 🎯 Özellikler

### 👩‍🏫 Öğretmen Paneli
- ✅ Günlük aktivite ekleme (Yemek 🍽️, Uyku 😴, Etkinlik 🎨, Not 📝)
- ✅ Başlık, detay ve saat kaydı
- ✅ Aktivite silme / düzenleme
- ✅ İstatistik dashboard (gün içinde kaç aktivite)
- ✅ Velilere paylaşılabilir kod üretimi
- ✅ Geçmiş günleri görüntüleme

### 👨‍👩‍👧 Veli Paneli
- ✅ Kod ile sınıfa erişim (örn: `NALAN2605`)
- ✅ Günlük aktiviteleri okuma (read-only)
- ✅ Tarih seçimi ile geçmiş rapor görüntüleme
- ✅ Günlük istatistikler
- ✅ Otomatik oturum (bir kez kod girildi mi, sayfa yenilense de kalmaz)

## 💾 Teknoloji

- **HTML5** + **Vanilla CSS** + **Vanilla JavaScript**
- **localStorage** — Veri kalıcılığı, backend gerekmiyor
- **Responsive Design** — Mobile, tablet, desktop
- **Türkçe** — Tüm arayüz Türkçe
- **Dark Mode** — Tasarlanmış koyu tema

## 🚀 Kullanım

### Tarayıcıdan Aç
```
index.html dosyasını tarayıcıda aç — hepsi bu!
```

### Öğretmen Akışı
1. Sınıf adı gir (default: "Ayıcıklar Sınıfı")
2. Kategori seç (Yemek, Uyku, Etkinlik, Not)
3. Aktivite başlığı ve detayları yaz
4. Saati seç
5. "➕ Aktivite Ekle" butonu
6. Velilere kodunu paylaş (📋 Kopyala butonu)

### Veli Akışı
1. "👨‍👩‍👧 Veli" sekmesine tıkla
2. Öğretmenden aldığı kodunu gir
3. "✓ Erişim Sağla" butonu
4. Aktiviteleri görüntüle, tarih değiştir

## 📊 Veri Yapısı

```json
{
  "className": "Ayıcıklar Sınıfı",
  "shareCode": "NALAN2605",
  "activities": [
    {
      "id": "act_1234567890",
      "date": "2026-03-28",
      "category": "yemek",
      "title": "Kahvaltı - Sütlü gözleme",
      "detail": "Çok severek yedi, bitti",
      "time": "09:30",
      "createdAt": 1234567890
    }
  ],
  "createdAt": "2026-03-28T10:00:00.000Z"
}
```

## 🎨 Renk Paleti

- **Primary**: `#7c3aed` (Mor)
- **Background**: `#0a0a0a` (Koyu siyah)
- **Card**: `#1a1a1a` (Gri)
- **Success**: `#22c55e` (Yeşil)
- **Danger**: `#ef4444` (Kırmızı)

## 📱 Responsive Breakpoints

- **Mobile**: 0–767px (1 kolon)
- **Tablet**: 768–1023px (2 kolon)
- **Desktop**: 1024px+ (2–3 kolon)

## 🔒 Güvenlik

- ⚠️ **Uyarı**: localStorage tarayıcıda saklandığı için, aynı cihazı kullanan herkes verileri görebilir
- ✅ **MVP Seviyesi**: Hobiler, küçük kreşler için uygun
- 🔐 **Production İçin**: Backend + JWT authentication eklenebilir

## 🚧 Gelecek Özellikleri

- [ ] Fotoğraf yükleme
- [ ] Çoklu sınıf yönetimi
- [ ] Backend entegrasyonu (Supabase/Firebase)
- [ ] PDF rapor indirme
- [ ] WhatsApp bildirimleri
- [ ] Real-time senkronizasyon

## 📝 Lisans

MIT — Özgürce kullan ve düzenle

## 👤 Yaratıcı

Nalan Yetim Öğretmen için yapıldı — SınıfHarita MVP

---

**Sorular?** Kodu lokalde açıp test et, feedback ver! 💪
