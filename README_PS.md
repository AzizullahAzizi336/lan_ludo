# د LAN Ludo APK پرته له کمپيوټر نه جوړول (یوازې د موبايل څخه)

## لومړی: يوه مهمه خبره
ستا لوبه لا مخکې د موبايل لوبه ده (Flutter/Android). کله چې لوبه پيل شي، **هېڅ کمپيوټر ته اړتيا نشته**:
- يو موبايل Host (سرور) کېږي او نور موبايلونه ورسره Hotspot/Wi-Fi له لارې نښلېږي.
- په يو موبايل کې "Local game" هم شته (۲-۴ کسان په يو موبايل).

کمپيوټر يوازې د APK **جوړولو** لپاره په README کې ليکل شوی و. دا لاندې لار هغه هم له کمپيوټر پرته، د GitHub په وريځ (cloud) کې کوي.

## په دې يو فايل کې څه دي
دا zip درې شيان لري: `lan_ludo.zip` (بشپړه لوبه)، `build.yml` (د cloud build فايل)، او دا لارښود. لومړی دا ټول zip په File Manager کې Extract کړه.

## ګامونه (ټول په موبايل کې)

1. په موبايل کې Chrome خلاص کړه، `github.com` ته ورشه او account جوړ کړه. (که پاڼه ستونزه کوي: د Chrome menu → "Desktop site" فعال کړه.)
2. نوی repository جوړ کړه: نوم `lan-ludo`، **Public** وټاکه، Create.
3. په repository کې: **Add file → Create new file**.
   - د فايل په نوم کې دقيق دا ولیکه: `.github/workflows/build.yml`
   - د `build.yml` فايل منځپانګه (چې زه درکوم) دلته Paste کړه → **Commit changes**.
4. بيا: **Add file → Upload files** → خپل `lan_ludo.zip` وټاکه (نوم بايد همداسې `lan_ludo.zip` وي، zip مه خلاصوه) → **Commit changes**.
   - لومړی run کېدای شي ناکام شي (ځکه zip نه و). مهم نه دی؛ د zip له پورته کولو وروسته بيا په اتومات پيل کېږي.
5. **Actions** tab ته ورشه → "Build APK" ووينه. ۵-۱۰ دقيقې انتظار وکړه تر څو شنه ✔ شي.
   - که پيل نه شو: Actions → Build APK → **Run workflow**.
6. په بشپړ شوي run کې ښکته ولاړ شه → **Artifacts** → `LAN-Ludo-APK` ډاونلوډ کړه. دا يو zip دی؛ په File Manager کې يې Extract کړه، `app-release.apk` به ترلاسه کړې.
7. APK انسټال کړه (که پوښتنه وشوه "Install unknown apps" اجازه ورکړه). بيا APK نورو موبايلونو ته په Bluetooth/SHAREit/Quick Share ولېږه.

## په ۲ موبايلونو لوبه
- موبايل A: Hotspot روښانه کړه → LAN Ludo → CREATE ROOM.
- موبايل B: د A په Hotspot وصل شه → JOIN ROOM → د Host IP، Port (4040) او Room code وليکه.
- موبايل A کې START GAME.

## که build ناکام شو
په Actions کې په سره ✖ run کلیک وکړه، د ناکامې مرحلې ليکنه (error) ماته راولېږه، زه به يې سم کړم.

## يادونه
ما دلته Flutter نه درلود، نو APK مې پخپله نه دی جوړ کړی او کوډ مې compile نه دی کړی. که په cloud build کې error راغی، ماته يې راولېږه.
