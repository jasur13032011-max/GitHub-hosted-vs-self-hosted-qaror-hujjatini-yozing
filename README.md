# GitHub-hosted-vs-self-hosted-qaror-hujjatini-yozing
> **Eslatma:** So‘rovda tahlil qilinadigan **uchta workflow fayli** (`.github/workflows/*.yml`) va repozitoriy tafsilotlari keltirilmagan. Quyida berilgan shartlarga (**prod server resurslari cheklangan**, **GitHub-hosted runner minutlari tugagan**, **SSH**, **secrets**, **deploy strategiyasi**) tayangan holda tayyor **ADR** (Architecture Decision Record — Arxitektura qarori yozuvi) keltirilgan; workflow fayllaringizdagi aniq *job*, *runner* va *step* nomlarini mos joylarga qo‘yib to‘ldirishingiz mumkin.

---

# ADR-001: Cheklangan prod resurslari va tugagan runner byudjeti sharoitida self-hosted runner’ga o‘tish

* **Sana:** 2026-12-30
* **Holat:** Taklif etilgan (Proposed)
* **Kontekst:** Prod server resurslari juda cheklangan; GitHub-hosted runner minutlari uchun oylik byudjet tugagan; CI/CD jarayoni SSH ulanish, secret’lar va deploy strategiyasiga tayanadi.

## 1. Muammo va savol

Agar production server resurslari juda cheklangan bo‘lsa va GitHub-hosted runner minutlari uchun oylik byudjet tugab qolsa, **self-hosted runner**’ga o‘tishimiz kerakmi?

## 2. Repo konteksti (SSH, secrets, deploy strategiyasi) tahlili

Uchta workflow fayli (masalan: test/lint, build/artifact, va deploy workflow’lari) mavjud bo‘lgan holatda runner joylashuvi ushbu uch jihatga bevosita ta’sir qiladi:

* **SSH:** GitHub-hosted runner’dan prod serverga SSH orqali ulanishda tashqi tarmoqdan kirish va `SSH_PRIVATE_KEY` secret’i ishlatiladi. Runner aynan o‘sha prod serverning o‘zida ishga tushirilsa, SSH orqali tashqi ulanish zarurati kamayishi mumkin, ammo runner jarayoni to‘g‘ridan-to‘g‘ri prod muhiti bilan bitta mashinada turadi.
* **Secrets:** GitHub-hosted runner’da secret’lar job bajarilgach vaqtinchalik muhit tozalanishi bilan cheklanadi. Self-hosted runner’da esa runner muhiti, keshlangan fayllar va ishchi kataloglar diskda qolib ketishi mumkin — bu esa environment o‘zgaruvchilari, tokenlar yoki build artefaktlari orqali secret’larning sızish xavfini oshiradi.
* **Deploy strategiyasi:** Cheklangan resursli prod serverda build (kompilyatsiya, Docker image yig‘ish, dependency o‘rnatish) va deploy (servisni qayta ishga tushirish/almashtirish) bitta mashinada yursa, CPU va RAM uchun raqobat paydo bo‘ladi. Bu esa mavjud ishlab turgan servislarda sekinlashuv, OOM (Out Of Memory) yoki qisqa muddatli uzilishlarga olib kelishi mumkin.

## 3. Ijobiy jihatlar (Kamida 3 ta)

1. **GitHub runner minutlari xarajatining yo‘qligi:** Oylik GitHub-hosted minut limiti tugaganda build va deploy pipeline’lari to‘xtab qolmaydi; qo‘shimcha pullik minut sotib olmasdan ishni davom ettirish mumkin.
2. **SSH kalitlari va tashqi tarmoq yuzasining qisqarishi:** Agar deploy bevosita runner turgan mashinada amalga oshirilsa, tashqi CI serverdan prod’ga SSH ochish va tashqi SSH private key’ni saqlash ehtiyoji kamayadi.
3. **Lokal kesh va tezkor qayta ishga tushirish:** Dependency va build keshlari (masalan, paket keshlari yoki image qatlamlari) runner mashinasida saqlanib, tarmoq orqali qayta yuklab olish vaqtini qisqartiradi.
4. **Ichki tarmoq va resurslarga to‘g‘ridan-to‘g‘ri kirish:** Agar prod muhitidagi ichki servislar yoki ma’lumotlar bazasi migratsiyalari faqat ichki tarmoq orqali ko‘rinsa, runner’ni shu muhitga yaqin joylashtirish ulanishni soddalashtiradi.

## 4. Salbiy jihatlar (Kamida 3 ta)

1. **Cheklangan prod resurslariga bosim (CPU/RAM/Disk):** Prod server resurslari allaqachon juda cheklangan bo‘lsa, build jarayonlari va runner agenti xotira hamda protsessorni tortib olib, asosiy ilovani ishdan chiqarishi yoki sekinlatishi mumkin.
2. **Secret’lar va ishchi muhitning diskda qolishi:** Ephemeral (har safar yangidan yaratiladigan) GitHub-hosted runner’dan farqli o‘laroq, self-hosted runner’da workspace va keshlar saqlanadi; to‘g‘ri tozalanmasa, maxfiy ma’lumotlar yoki artefaktlar lokal diskda qolishi mumkin.
3. **Deploy strategiyasining mo‘rtlashuvi:** Build va deploy bitta cheklangan serverda kechsa, zero-downtime yoki xavfsiz rollback strategiyalarini qo‘llash qiyinlashadi; bitta muvaffaqiyatsiz build butun server resursini band qilib qo‘yishi mumkin.
4. **Texnik xizmat va boshqaruv yuki:** Runner versiyasini yangilash, xizmat (systemd/service) holatini kuzatish, disk to‘lib ketishining oldini olish va loglarni boshqarish jamoa zimmasiga tushadi.

## 5. Xavfsizlik xavfi: public repo va ishonchsiz PR

Self-hosted runner’ga o‘tishda **public repozitoriy** va **ishonchsiz pull request’lar (untrusted PR)** eng jiddiy xavfsizlik tahdididir:

* **Ishonchsiz PR orqali kod bajarilishi:** Public repozitoriyda tashqi foydalanuvchilar ochgan PR’lardagi workflow yoki build skriptlari self-hosted runner’da ishga tushsa, tajovuzkor runner muhitida ixtiyoriy buyruqlar bajarishi mumkin.
* **Prod server va secret’larning kompromitatsiyasi:** Agar self-hosted runner prod serverda yoki prod secret’lariga/SSH kalitlariga kirish huquqi bilan ishlasa, ishonchsiz PR orqali runner’ni egallash to‘g‘ridan-to‘g‘ri prod server va maxfiy ma’lumotlarga yo‘l ochadi.
* **Doimiy (persistent) izlar:** GitHub-hosted runner har job’dan keyin yo‘q qilinadi, self-hosted runner esa saqlanib qoladi — bu esa zararli o‘zgarishlar yoki o‘g‘irlangan tokenlarning keyingi job’larga ham ta’sir qilish xavfini kuchaytiradi.

*(Amaliy qoida: public repozitoriy va ishonchsiz PR’lar ishlaydigan workflow’larda self-hosted runner’dan foydalanmaslik, `pull_request` o‘rniga xavfsiz triggerga o‘tish yoki build’ni alohida izolyatsiyalangan mashinaga chiqarish zarur.)*

## 6. Yakuniy tavsiya

**Yo‘q — hozirgi sharoitda to‘g‘ridan-to‘g‘ri cheklangan prod serverga self-hosted runner o‘rnatib o‘tish tavsiya etilmaydi.**

**Nima uchun?**

1. **Prod barqarorligi ustuvor:** Prod server resurslari juda cheklangan holatda build va runner jarayonlarini shu serverga yuklash asosiy servisning ishlashiga bevosita xavf soladi.
2. **Xavfsizlik va secret xavfi:** Doimiy ishlaydigan self-hosted runner muhitida secret’larning qolib ketish ehtimoli va (ayniqsa public repo / ishonchsiz PR holatida) kod bajarish xavfi yuqori.
3. **Muqobil yechim:** Oylik GitHub runner minutlari tugagan bo‘lsa, muammoni prod serverni zo‘riqtirmasdan hal qilish uchun avval uchta workflow’ni optimallashtirish (keraksiz job’larni qisqartirish, keshlash, faqat kerakli branch’larda ishga tushirish), zarurat tug‘ilsa esa runner’ni **prod’dan alohida** kichik/arzon mashinada (yoki faqat ishonchli `main`/`deploy` branch’lari uchun alohida izolyatsiyada) ishga tushirish ma’qul.
4. Uchta workflow faylingiz hali ulashilmagani uchun aniq *job*, *trigger* va `runs-on` sozlamalarini ko‘ra olmadim.

ADR’ni to‘liq aniqlashtirish uchun quyidagilarni yuboring:

1. Uchta workflow faylining (`.github/workflows/*.yml`) matni yoki asosiy qismlari (ayniqsa `on:` triggerlari, `jobs:` va `runs-on:` qiymatlari).
2. Repozitoriy **public** yoki **private** ekanligi.

Shundan so‘ng har bir workflow’dagi trigger va job’larga tayangan holda ADR’ni yakuniy ko‘rinishga keltiraman.
