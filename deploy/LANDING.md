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
| `/v/N` `/s/N` `/x/N` | `link.html` | paylaşım linkləri (nginx) |
| `/c/KOD` `/b/KOD` | `invite.html` | dəvət linkləri (nginx) |
| 404 | `404.html` | nginx `error_page` |

## Deeplink — TOXUNMA

- `.well-known/apple-app-site-association` — iOS universal link (`/v/*`, `/s/*`, `/x/*`, `/c/*`).
- `.well-known/assetlinks.json` — Android app link: paket `com.tofun.tofun`, Play-in imza açarının SHA-256-sı.
- Bu iki fayl yönləndirmə olmadan, `application/json` ilə verilməlidir (`deploy/nginx/tofun.app.locations.conf`).
- Tətbiq quraşdırılıbsa telefon bu linkləri sayta getmədən tətbiqə verir; brauzerə yazılanda və
  Instagram/Facebook-un daxili brauzerində isə sayt açılır — orada "Tətbiqdə aç" düyməsi var.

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
