# npm Yayınlama

Paket adı: **`accessibility-widget-tr`**

## Ön koşullar

- npm hesabı (2FA önerilir)
- `npm login`
- `npm whoami` ile doğrulama

## Yayın öncesi kontrol

```bash
npm ci
npm test
npm run typecheck
npm run build
npm pack --dry-run
```

`npm pack --dry-run` çıktısında yalnızca `dist/`, `README.md`, `LICENSE` ve `package.json` görünmelidir.

## Sürüm ve yayın

```bash
npm version patch   # veya minor / major
git push --follow-tags
npm publish
```

Paket unscoped olduğu için `--access public` gerekmez. İleride scoped bir ada geçerseniz:

```bash
npm publish --access public
```

`prepublishOnly` betiği yayın öncesinde `npm run build` çalıştırır.

## Yayın sonrası doğrulama

```bash
npm view accessibility-widget-tr version
npm view accessibility-widget-tr dist.tarball
```

## Adı değiştirme

Paket adını değiştirirseniz:

1. `package.json` içindeki `name` alanını güncelleyin.
2. `README.md` içindeki `npm install` ve `import` örneklerini güncelleyin.
3. `npm install --package-lock-only` ile `package-lock.json` adını yenileyin.

## Notlar

- `files` alanı yalnızca `dist` klasörünü yayınlar; kaynak dosyalar npm paketine girmez.
- `sideEffects` CSS dosyalarının tree-shaking sırasında korunmasını sağlar.
- Yayın öncesi `npm test` ve `npm run build` hatasız olmalıdır.
