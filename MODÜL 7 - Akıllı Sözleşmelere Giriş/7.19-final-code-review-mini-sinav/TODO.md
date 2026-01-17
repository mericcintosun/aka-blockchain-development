# 7.19 - Final Code Review + Mini Sınav TODO

## Yapılacaklar:

- [ ] Code Review Checklist'i doldurma
  ```javascript
  // code-review-checklist.md dosyasına yaz:
  // - Sözleşmeler doğru compile oluyor mu?
  // - Deploy edilebiliyor mu?
  // - Fonksiyonlar doğru çalışıyor mu?
  // - Hata yönetimi var mı? (require statements)
  // - Gas optimizasyonu yapılabilir mi?
  // - Kod okunabilir mi? (comments, naming)
  ```

- [ ] Best Practices kontrolü
  ```solidity
  // SPDX-License-Identifier kullanıldı mı?
  // pragma solidity versiyonu belirtildi mi?
  // Access control doğru mu? (onlyOwner, etc.)
  // Reentrancy koruması gerekli mi?
  // Events emit edildi mi? (opsiyonel ama iyi practice)
  ```

- [ ] Her sözleşmeyi gözden geçirme
  ```javascript
  // HelloWorld.sol - Basitlik ve doğruluk
  // ParticipationList.sol - Mapping ve array kullanımı
  // Voting.sol - Struct, modifier, loop kullanımı
  // Her birini kontrol et ve notlar al
  ```

- [ ] Mini sınav sorularını cevaplama
  ```javascript
  // quiz.md dosyasına yaz:
  // 1. Solidity'de view ve pure fonksiyonlar arasındaki fark nedir?
  // 2. mapping ve array arasındaki farklar nelerdir?
  // 3. require() ve assert() arasındaki fark nedir?
  // 4. msg.sender nedir? Ne zaman kullanılır?
  // 5. constructor() ne zaman çalışır?
  // 6. public, private, internal, external arasındaki farklar?
  // 7. Event nedir? Neden kullanılır?
  ```

- [ ] Öz değerlendirme yapma
  ```javascript
  // Kendi kodlarınızı değerlendirin:
  // - Hangi kavramları öğrendiniz?
  // - Hangi konularda zorlandınız?
  // - İyileştirilebilecek noktalar neler?
  // - Sonraki adımlar neler olmalı?
  ```

- [ ] Kod iyileştirmeleri (opsiyonel)
  ```solidity
  // Events ekle
  // NatSpec comments ekle
  // Gas optimizasyonu yap
  // Error handling iyileştir
  ```
