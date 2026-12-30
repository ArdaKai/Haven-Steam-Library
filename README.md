# Haven Steam Library

Haven Steam Library — Steam kütüphanesi yöneticisi.

## Otomatik güncelleme

Haven Steam Library uygulaması her açılışta:

1. `steamclient64.dll` ve `steamui.dll` dosyalarının SHA-256'sını hesaplar,
2. uygulamayla gelen yerel `opensteamtool/` klasörüne bakar,
3. yoksa bu depodan (`main` dalı) ve upstream kaynaklardan ilgili TOML'u indirir,
4. dosyayı `Steam/opensteamtool/...` altına kurar.

Böylece Steam güncellendiğinde TOML dosya adlarını elle değiştirmek gerekmez.

## Lisans

Apache-2.0 — bkz. [LICENSE](LICENSE).
