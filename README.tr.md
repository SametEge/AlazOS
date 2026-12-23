<div align="center">

<img src="assets/logo/alazos-logo.svg" width="120" alt="AlazOS" />

# AlazOS

**Masaüstü ortamı Rust ile yazılmış, hızlı ve hafif, Linux tabanlı bir işletim sistemi.**

AlazOS, Linux çekirdeğini kendi Rust masaüstüyle bir araya getiriyor.<br>
Bugünkü masaüstlerinden daha hızlı hissettirmesi ve daha az bellek kullanması için tasarlanıyor.

[![Lisans](https://img.shields.io/badge/lisans-MIT%20%2F%20Apache--2.0-informational)](#lisans)
![Çekirdek](https://img.shields.io/badge/%C3%A7ekirdek-Linux-f5c211)
![Masaüstü](https://img.shields.io/badge/masa%C3%BCst%C3%BC-Rust-b7410e)
![Durum](https://img.shields.io/badge/durum-erken%20geli%C5%9Ftirme-lightgrey)

[English](README.md) · **Türkçe** · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [العربية](README.ar.md) · [हिन्दी](README.hi.md) · [Português](README.pt.md) · [Русский](README.ru.md)

</div>

---

## İçindekiler

- [Nedir](#nedir)
- [Vizyon](#vizyon)
- [Hedefler](#hedefler)
- [Durum](#durum)
- [Yol haritası](#yol-haritası)
- [Derleme](#derleme)
- [Katkı](#katkı)
- [Lisans](#lisans)

## Nedir

AlazOS, Linux çekirdeği üzerine kurulu açık kaynaklı bir işletim sistemi. Linux tabanı, herkesin
zaten güvendiği donanım desteğini, sürücüleri ve kararlılığı getiriyor. Üstündeki katman ise yeni:
baştan hızlı ve RAM konusunda hafif olacak şekilde tasarlanan, Rust ile yazılmış bir masaüstü ortamı.

## Vizyon

Linux masaüstleri çoğu zaman ne kadar özelleştirilebildikleriyle yarışıyor. AlazOS tersini
yapıyor: Windows kadar sade ve tanıdık, ihtiyacın olan her şeyin zaten içinde olduğu bir masaüstü.
İndir, kur ve hemen kullanmaya başla.

- **Sade ve tanıdık** — öğrenmesi zaman almayan, temiz ve bildik bir düzen.
- **Kurulur kurulmaz çalışır** — günlük ihtiyaçlar ilk açılıştan itibaren hazır ve ayarlı.
- **Terminal gerekmez** — günlük kullanımda hiçbir şey için komut yazmak gerekmemeli.
- **Her şey için grafik araçlar** — sürücüler, güncellemeler, uygulama kurma, yazıcılar ve Wi-Fi,
  yapılandırma dosyaları yerine anlaşılır ayar ekranlarıyla masaüstünden yönetilir.

## Hedefler

- **Hızlı** — masaüstü beklemeden açılmalı, geçiş yapmalı ve tepki vermeli.
- **Belleği az kullanan** — RAM'in olabildiğince fazlası gerçekten kullandığın uygulamalara kalmalı.
- **Gereken yerde Rust** — masaüstü, hız ve bellek güvenliği için Rust ile yazılıyor.
- **Açık kaynak** — her parça açıkta, bu depoda geliştiriliyor.

Performans, ölçülecek bir şey olduğunda ölçülüp burada paylaşılacak.

## Durum

AlazOS erken geliştirme aşamasında ve bu depoda henüz kod yok.

| Bitti | Henüz değil |
|---|---|
| Depo oluşturuldu | Yol haritasındaki her şey |

## Yol haritası

Planlanan, çalışma ilerledikçe değişebilir:

1. **Temel sistem** — Linux tabanının nasıl kurulacağına karar vermek ve derlemeyi hazırlamak.
2. **Masaüstü çekirdeği** — Rust ile compositor ve kabuk: pencereler, panel ve başlatıcı.
3. **Temel uygulamalar** — dosya yöneticisi, ayarlar ve isteyenler için terminal gibi günlük araçlar.
4. **Grafik sistem araçları** — sürücüler, güncellemeler, uygulama mağazası, yazıcılar ve Wi-Fi, hepsi masaüstünden yönetilir.
5. **Kurulabilir imaj** — sanal makinede denenebilen ya da kurulabilen, açılabilir bir imaj.

## Derleme

Derleme talimatları, AlazOS'un ilk parçaları geldikçe buraya eklenecek.

```
git clone https://github.com/SametEge/AlazOS.git
cd AlazOS
```

## Katkı

Fikirler, hata bildirimleri ve katkılar [issue](https://github.com/SametEge/AlazOS/issues)
ve pull request olarak memnuniyetle karşılanır.

## Lisans

Rust projelerinde yaygın olduğu gibi, tercihe bağlı olarak [MIT](LICENSE-MIT) ya da
[Apache-2.0](LICENSE-APACHE) çift lisansıyla sunulur. Linux çekirdeği ve dahil edilen diğer
bileşenler kendi lisanslarını korur.
