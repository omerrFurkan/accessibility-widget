# Katkı Rehberi

Bu projeye katkıda bulunduğunuz için teşekkürler. Erişilebilirlik, gerçek kullanıcıların günlük deneyimini doğrudan etkilediği için küçük düzeltmeler bile değerlidir.

## Geliştirme ortamı

- Node.js 18+ (önerilen: 22 LTS)
- npm 9+

```bash
npm ci
npm run dev        # demo uygulaması (Vite)
npm test           # Vitest birim testleri
npm run typecheck  # tsc --noEmit
npm run build      # dist/ (ESM + CJS + .d.ts + style.css)
npm run test:e2e   # Playwright (sistemde Microsoft Edge gerekir)
```

## Değişiklik gönderme

1. Repoyu fork edin veya bir branch açın: `feat/...`, `fix/...`, `docs/...`.
2. Değişikliğinizi ve gerekli testleri ekleyin.
3. Yerelde şu komutların geçtiğinden emin olun:

   ```bash
   npm test
   npm run typecheck
   npm run build
   ```

4. Pull request açın. Açıklamada şunları belirtin:
   - Ne değişti ve neden?
   - Hangi ekran okuyucu / tarayıcı / klavye senaryoları test edildi?
   - Varsa ekran görüntüsü veya kısa ekran kaydı.

## Erişilebilirlik kontrol listesi

Yeni bir özellik veya UI değişikliği için:

- [ ] Klavye ile tam kullanılabilir (Tab / Shift+Tab / Enter / Space / Escape)
- [ ] Odak görünür ve odak tuzağı doğru çalışıyor
- [ ] `aria-*` etiketleri ve canlı bölge anonsları doğru
- [ ] Renk kontrastı WCAG 2.2 AA (normal metin ≥ 4.5:1, büyük metin ≥ 3:1)
- [ ] `prefers-reduced-motion` destekleniyor
- [ ] Yeni metinler hem Türkçe hem İngilizce
- [ ] Ana site stillerini etkilemiyor (`a11y-` öneki, portal render)
- [ ] Test eklendi veya güncellendi

## Kod stili

- TypeScript strict mod; `any` yerine dar tipler.
- Mevcut `a11y-` sınıf önekini ve Tailwind yardımcılarını koruyun.
- Bileşenlerde mevcut Context API ve `localStorage` desenlerini izleyin.
- Commit mesajları için Conventional Commits önerilir: `feat:`, `fix:`, `docs:`, `test:`, `chore:`.

## Lisans

Katkılarınız [MIT](./LICENSE) lisansı kapsamında kabul edilir.
