# tofun.app — sayt

Statik sayt: quraşdırma, build, backend yoxdur. Sunucuda `git pull` kifayətdir;
nginx ayarı `deploy/nginx/` altındadır (dəyişəndə `sudo bash deploy/nginx/setup.sh`).

## Səhifələr

| Ünvan | Fayl | Qeyd |
|---|---|---|
| `/` | `index.html` | landing (AZ) |
| `/ru/` | `ru/index.html` | landing (RU) — AZ mətni dəyişəndə bu da yenilənməlidir |
| `/privacy.html` | `privacy.html` | Məxfilik Siyasəti — **mağazalarda bu ünvan yazılıb, dəyişmə** |
| `/terms.html` | `terms.html` | İstifadə Şərtləri — **eyni səbəbdən dəyişmə** |
| `/support/` | `support/index.html` | Dəstək; `#delete-account` (`-en`, `-ru`) — Google Play-in "hesabı sil" linki |
| `/privacy/`, `/terms/` | `privacy/index.html`, `terms/index.html` | yalnız köhnə ünvanlara yönləndirir |
| `/v/N` `/s/N` `/x/N` | `link.html` | paylaşım linkləri (nginx) — tətbiq yoxdursa **vebdə rezervasiya** (aşağıda) |
| `/c/KOD` `/b/KOD` | `invite.html` | dəvət linkləri (nginx) |
| 404 | `404.html` | nginx `error_page` |

## Deeplink — TOXUNMA

- `.well-known/apple-app-site-association` — iOS universal link (`/v/*`, `/s/*`, `/x/*`, `/c/*`).
- `.well-known/assetlinks.json` — Android app link: paket `com.tofun.tofun`, Play-in imza açarının SHA-256-sı.
- Bu iki fayl yönləndirmə olmadan, `application/json` ilə verilməlidir (`deploy/nginx/tofun.app.locations.conf`).
- Tətbiq quraşdırılıbsa telefon bu linkləri sayta getmədən tətbiqə verir; brauzerə yazılanda və
  Instagram/Facebook-un daxili brauzerində isə sayt açılır — orada yuxarıda "Tətbiqdə aç" düyməsi var,
  Android bir dəfə özü intent sınayır (tətbiq yoxdursa Chrome `?app=0` ilə qaytarır), iOS Safari-də
  `apple-itunes-app` zolağı çıxır. Tətbiq yoxdursa adam elə bu səhifədə rezervasiya edir.

## Vebdə rezervasiya (`link.html`)

Tətbiqi olmayan adam linkdən **qeydiyyatsız və kodsuz** rezervasiya edir: xidmət → mütəxəssis
(və ya "fərq etməz") → gün və saat → ad, soyad, mobil nömrə. Uclar müştəri API-sindədir
(`https://api.tofun.app/api/v1/web/*`, açıq) — qaydalar, limitlər və hesab məntiqi:
`schedy_client/docs/api-web-booking.md`. Səhifə tək fayldır (CSS və JS içində), build yoxdur.

- **"ToFun-da avtomatik qeydiyyatdan keçin" qutusu** (susmaqla işarəsiz): işarələnibsə nömrə ToFun
  hesabı olur və ad + nömrə bu cihazda saxlanır — növbəti dəfə nə form, nə kod. Tətbiqə ilk girişdə
  SMS kodu bir dəfə istənir (başqası nömrəni yazıb hesaba girə bilməsin), rezervasiyalar oradadır.
- Cihazda (`localStorage`): `tofun.web.v1.bookings` — edilən rezervasiyaların açarları (göstərmək,
  ləğv etmək, salonun "başqa vaxt" təklifinə cavab), `tofun.web.v1.profile` — qutu işarəlidirsə ad
  və nömrə, `tofun.web.v1.lang` — seçilən dil (az / en / ru).
- Kartla ödəniş vebdə yoxdur: ödəniş salonda. Salonun siyasəti kart istəyən xidmət "Yalnız
  tətbiqdə" görünür.
- Yeniləmədən sonra telefonda köhnə səhifə görünürsə: Cloudflare → Caching → Purge Everything.

## site.webmanifest

`display: browser` — sayt telefona "tətbiq kimi" quraşdırılmır. Quraşdırılsaydı, Android
`tofun.app` linklərini əsl tətbiqə yox, o veb-tətbiqə verə bilərdi və deeplink sınardı.
`related_applications` Chrome-a mağazadakı tətbiqləri göstərir.

## Zəng formu

`index.html` və `ru/index.html`-dəki `#callbackForm` FormSubmit ilə `info@tofun.app`-a göndərir.
İlk göndərişdən sonra həmin poçta aktivləşdirmə məktubu gəlir — bir dəfə "Activate" basılmalıdır.

## Mağaza linkləri

- Tofun (müştəri): App Store `id6814100201`, Google Play `com.tofun.tofun`
- Tofun Business: App Store `id6814100044`, Google Play `com.tofun.tofun_business`
