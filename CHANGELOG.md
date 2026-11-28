# Changelog

Bu proje [Semantic Versioning](https://semver.org/) kullanır.

## [Unreleased]

### Added

- MIT `LICENSE` dosyası ve GitHub lisans algılaması.
- GitHub Actions CI: typecheck, birim testleri ve build.
- npm yayın metadata'sı: `repository`, `homepage`, `bugs`, `author`, `engines`, `publishConfig`.
- `CONTRIBUTING.md`, `PUBLISHING.md` ve bu changelog.
- README'ye İngilizce özet, CI/lisans rozetleri ve canlı kullanım bağlantısı.

### Fixed

- React StrictMode altında ilk mount'ta varsayılan ayarların `localStorage`'a yazılıp kayıtlı tercihleri ezmesi engellendi (sayfa yenilendikten sonra koyu mod/metin ölçeğinin kaybolması).
- Playwright kabul testleri güncel büyüme odaklı metin ölçeği döngüsüne ve `low-vision` profilinin `1.5` ölçeğine uyarlandı.
- Erken uygulama (FOUC) testi, snippet `<body>` oluşmadan çalıştığında tekrar deneyecek şekilde düzeltildi.

## [0.1.0] - 2026-08-20

### Added

- React 18+ / TypeScript / Vite kütüphane modu.
- WCAG 2.2 AA odaklı erişilebilirlik araçları: metin büyütme, TTS, kontrast modları, renk körlüğü filtreleri, disleksi fontu, okuma araçları, odak yönetimi ve skip-link.
- TR/EN dil desteği, altı tek tık profil ve `localStorage` kalıcılığı.
- 94 Vitest birim testi ve Playwright kabul testleri.
