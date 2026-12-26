---
name: motion-montaj
description: Mavzudan tayyor motion-video yasaydi (Remotion) - yirtilgan qog'oz yorliqlar, bounce animatsiya, aralash fonlar, flat hazil sahnalari, so'zma-so'z sinxron ovoz, yuklash paketi. Foydalanuvchi "motion video", "montaj yo'riqnomasi bo'yicha", "yirtilgan yorliqli video", "YouTube uchun mavzu bo'yicha video", "faktli video qil" desa yoki shu uslubda ssenariy, ovoz yoki montaj so'rasa ishlat.
---

# Motion-video montaj yo'riqnomasi (universal)

> **Bu faylni o'qiyotgan Claude Code uchun.** Foydalanuvchi bu faylni senga bergan, chunki u shu uslubdagi
> videolar yasamoqchi: yirtilgan qog'oz yorliqlar, bounce animatsiya, aralash fonlar, flat uslubdagi hazil
> sahnalari va so'zma-so'z sinxronlangan ovoz. Fayl o'z-o'zidan to'liq: loyihani noldan qurish uchun
> kerakli hamma narsa shu yerda.
>
> **Tartib:**
> 1. 1-bo'limdagi savollarni ber.
> 2. Javoblarni `loyiha.md` fayliga yoz.
> 3. 3-bo'lim bo'yicha loyihani qur.
> 4. Foydalanuvchi bergan birinchi mavzu bo'yicha ishni boshla.
>
> Foydalanuvchi bilan **uning tilida** (odatda o'zbekcha), sodda va qisqa gaplash.

---

## 0. Ish tartibi (har bir video uchun)

Foydalanuvchi faqat **mavzu** beradi. Qolgan hammasini sen qilasan:

1. **Faktlar:** ishonchli manbadan tekshir. Raqam va sanalarni ochib o'qilgan sahifadan ol, xotiradan emas.
2. **Ssenariy:** `## ` sarlavhali bo'limlarga bo'lingan bo'lsin. Har bo'lim 2–6 jumla, ozgina hazil va emotsiya bilan.
3. **Ovoz:** avval 10–15 soniyalik namuna, tasdiqlangach to'liq ovoz.
4. **Rasmlar:** topasan, foni kerak bo'lsa kesasan.
5. **Montaj:** Remotion'da.
6. **Tekshiruv:** har kadrni render qilib ko'zdan kechirasan.
7. **Render** qilasan.
8. **Yuklash paketi:** sarlavha, tavsif, vaqt belgilari, teglar, muqova uchun AI-promptlar.

Foydalanuvchi "faqat ovoz" yoki "faqat ssenariy" desa, **faqat o'shani** qil. Uzun video bo'lsa, avval 1 daqiqalik qismini ko'rsat.

---

## 1. Boshlashdan oldin beriladigan savollar

Hammasini **bir martada** ber (AskUserQuestion vositasi bo'lsa, shu bilan). Javob berilmagan savolga qavs ichidagi standart qiymatni ol va buni foydalanuvchiga ayt.

1. **Kanal nomi** va **yo'nalishi:** nima haqida? Masalan: o'yinlar, tarix, fan, kino, sport, biznes, texnologiya.
2. **Platforma va format:**
   - YouTube oddiy video: 16:9, 1920×1080, 3–15 daqiqa *(standart)*;
   - YouTube Shorts, TikTok yoki Reels: 9:16, 1080×1920, 60 soniyagacha.
3. **Video tili** va subtitr kerakmi *(foydalanuvchi tili, subtitrsiz)*.
4. **Ovoz:** qaysi usul?
   - ElevenLabs *(standart)*: tayyor ovoz yoki Voice Design bilan yangi ovoz;
   - boshqa TTS xizmati (masalan, o'z tiliga ixtisoslashgan mahalliy xizmat);
   - foydalanuvchining o'z yozuvi.
5. **Ovoz xarakteri:** jinsi, yoshi, ohangi *(yosh, energik, lekin oddiy odamdek tezlikda; qo'rqinchli emas; studiya sifatida toza)*.
6. **API kalitlari:** qaysi xizmatlarda akkaunt bor (ElevenLabs va boshqalar), tarifi qanday (limit).
7. **Rasm va kadr manbalari:**
   - siz yuborasiz;
   - men internetdan topaman *(standart)*;
   - AI bilan generatsiya.
8. **Maskot yoki sharhlovchi personaj** bormi? Bo'lsa, rasmini so'ra.
9. **Rang uslubi:** standart palitra *(standart)* yoki brend ranglari.
10. **Fon musiqasi** kerakmi *(yo'q, faqat effekt tovushlari)*.
11. **Birinchi video mavzusi.**

**Kalitlar bo'yicha qoida:** API kalitini **hech qachon chatga yozdirma.**
- Kompyuterda ishlayotgan bo'lsang, foydalanuvchidan kalitni `.env` fayliga yoki muhit o'zgaruvchisiga (`ELEVENLABS_API_KEY` va hokazo) qo'yishini so'ra, `.env` ni `.gitignore` ga qo'sh.
- Claude Code'ning bulut versiyasida bo'lsang, kalitni muhit sozlamalaridagi "network secret" sifatida saqlashni so'ra.

---

## 2. Foydalanuvchining doimiy qoidalari (har doim amal qil)

1. **Faqat so'ralgan narsani qil.** "To'xta" desa, darhol to'xta.
2. **Pullik limitlarni asra.**
   - avval qisqa namuna, keyin to'liq versiya;
   - xato faqat bitta bo'limda bo'lsa, faqat o'shani qayta generatsiya qil;
   - yig'ishdagi (montaj) xatolarni qayta generatsiyasiz, lokal tuzat;
   - bir xil so'rovni "qayta urinish" uchun takrorlama.
3. **Elementlar ustma-ust tushmasin.**
   - har kadrning oxirgi (to'la) holatini `remotion still` bilan render qilib, ko'zdan kechir;
   - matn ekran chetidan chiqib ketmasin: chetdan kamida 80–110 px bo'sh joy qoldir;
   - **bitta personaj kadrda ikki marta chiqmasin** (masalan, rasm va xuddi shu rasmdan kesilgan stiker birga).
4. **Fonlar aralash bo'lsin:** fon turi har kadrda almashsin, faqat rangi emas.
5. **Hazil joylarida flat uslubdagi hikoya sahnalari** bo'lsin (6-bo'lim).
6. **Obuna animatsiyasi** videoning o'rtasida (burchakda kartochka) va oxirida (to'liq ekran) chiqsin.
7. **Bo'limlar orasida keskin kesilish bo'lmasin** (5-bo'limdagi ovoz yig'ish retsepti).
8. **Taniqli personaj, brend va logotiplarni** kod bilan o'xshatib chizma. Kerak bo'lsa, haqiqiy kadr yoki rasmni ishlat. O'zimizning umumiy chizmalarimiz (odamcha, ulkan qo'l, devor, ikonka) mumkin.
9. Mualliflik huquqi: begona kadrlarni qisqa, sharh va ta'lim maqsadida ishlat. Tavsifda huquq egalarini ko'rsat.

---

## 3. Loyihani qurish (birinchi marta)

```bash
npx create-video@latest --blank video   # yoki qo'lda: npm i remotion @remotion/cli @remotion/transitions @remotion/google-fonts react react-dom
cd video
pip install faster-whisper "rembg[cpu]" filetype pillow
mkdir -p public/sfx public/img public/voice content
```

`.gitignore` ga quyidagilarni qo'sh: `node_modules`, `out`, `.env`. Begona rasmlar git'ga tushmasligi uchun `public/img/` ni ham qo'sh.

### Papka tuzilmasi
```
src/
  style.ts            ranglar va shriftlar
  kit/Pop.tsx         bounce + effekt tovushi (asosiy o'rovchi)
  kit/Labels.tsx      Torn, Outline, QCard, Check, XMark
  kit/Media.tsx       Snap (polaroid), Sticker, Emo, Meter, Arrow, useCount
  kit/Bgs.tsx         fonlar (Bg komponenti + B to'plami)
  flat/Person.tsx     flat odamcha
  flat/Scenes.tsx     hazil sahnalari, obuna kartochkasi, yakuniy ekran
  videos/<mavzu>/Video.tsx   kadrlar ro'yxati
  Root.tsx
content/<mavzu>/ssenariy.md, ovoz/, yuklash.md
scripts/            tts, tekshiruv, rasm yuklash skriptlari
```

### Shriftlar va palitra (`style.ts`)
```ts
import { loadFont as oswald } from "@remotion/google-fonts/Oswald";
import { loadFont as courier } from "@remotion/google-fonts/CourierPrime";
export const HEAD = oswald("normal", { weights: ["700"], subsets: ["latin", "latin-ext"] }).fontFamily;
export const MONO = courier("normal", { weights: ["700"], subsets: ["latin", "latin-ext"] }).fontFamily;
export const A = {
  ink: "#0B0F1E", dark: "#0A0E1A", white: "#FFFFFF", paper: "#ECE6D6",
  red: "#E8352A", orange: "#FF6A1F", blue: "#1450F0", lime: "#D6F03A",
  yellow: "#FFC21A", green: "#2DB84C", navyCard: "#0E1A4A",
};
```
Kirill yozuvi kerak bo'lsa, shrift subsetlariga `"cyrillic"` qo'sh.

### Effekt tovushlari (o'zimiz sintez qilamiz, mualliflik huquqi muammosi yo'q)
```bash
cd public/sfx
ffmpeg -y -f lavfi -i "aevalsrc='0.9*sin(2*PI*t*(1400-5200*t))*exp(-28*t)':s=44100:d=0.16" pop.wav
ffmpeg -y -f lavfi -i "anoisesrc=color=pink:d=0.4:a=0.6" -af "highpass=f=400,lowpass=f=3500,afade=t=in:d=0.18,afade=t=out:st=0.2:d=0.2" whoosh.wav
ffmpeg -y -f lavfi -i "aevalsrc='0.7*sin(2*PI*t*880)*exp(-12*t)+0.5*sin(2*PI*t*1320)*exp(-14*t)':s=44100:d=0.35" ding.wav
ffmpeg -y -f lavfi -i "aevalsrc='0.8*sin(2*PI*t*(220-300*t))*exp(-10*t)':s=44100:d=0.3" buzz.wav
ffmpeg -y -f lavfi -i "anoisesrc=color=brown:d=2.6:a=0.9" -af "lowpass=f=140,afade=t=in:d=0.4,afade=t=out:st=1.8:d=0.8,volume=2.5" rumble.wav
ffmpeg -y -f lavfi -i "aevalsrc='0.9*sin(2*PI*t*(70-40*t))*exp(-5*t)+0.3*sin(2*PI*t*140)*exp(-9*t)':s=44100:d=0.8" boom.wav
```

---

## 4. Vizual uslub: komponentlar

### 4.1 `Pop`: hamma narsa shu bilan chiqadi
Har bir element 0 dan 100% gacha **bounce** bilan chiqadi: biroz kattalashib ketib, joyiga qaytadi va burchagi to'g'rilanadi. Bunda past "pop" tovushi chalinadi.
```tsx
export const useBounce = (delay: number) => {
  const frame = useCurrentFrame(); const { fps } = useVideoConfig();
  return spring({ frame: frame - delay, fps, config: { damping: 9, stiffness: 190, mass: 0.7 } });
};
export const Pop: React.FC<{ at: number; x: number; y: number; rotate?: number; sfx?: Sfx; origin?: string; volume?: number; children: React.ReactNode }> =
({ at, x, y, rotate = 0, sfx = "pop", origin = "center", volume = 0.3, children }) => {
  const frame = useCurrentFrame(); const s = useBounce(at);
  return (<>
    <div style={{ position: "absolute", left: x, top: y, transformOrigin: origin, opacity: frame >= at ? 1 : 0,
      transform: `scale(${s}) rotate(${rotate + (1 - Math.min(s, 1)) * -12}deg)` }}>{children}</div>
    {sfx ? <Sequence from={at} durationInFrames={20} layout="none"><Audio src={staticFile(`sfx/${sfx}.wav`)} volume={volume} /></Sequence> : null}
  </>);
};
```

### 4.2 Yorliqlar va sarlavhalar
- **`Torn`:** yirtilgan qog'oz yorliq. Har bir yorliq biroz qiyshiq qo'yiladi (`rotate` −3…+3).
```tsx
const tornPath = (seed: string, teeth = 28, depth = 6) => {
  const p: string[] = [];
  for (let i = 0; i <= teeth; i++) p.push(`${(i / teeth) * 100}% ${random(`${seed}t${i}`) * depth}%`);
  for (let i = 0; i <= 6; i++) p.push(`${100 - random(`${seed}r${i}`) * 1.2}% ${(i / 6) * 100}%`);
  for (let i = teeth; i >= 0; i--) p.push(`${(i / teeth) * 100}% ${100 - random(`${seed}b${i}`) * depth}%`);
  for (let i = 6; i >= 0; i--) p.push(`${random(`${seed}l${i}`) * 1.2}% ${(i / 6) * 100}%`);
  return `polygon(${p.join(",")})`;
};
// <div style={{filter:"drop-shadow(0 6px 0 rgba(0,0,0,.25))"}}><div style={{background:bg,color,fontFamily:HEAD,fontWeight:700,
//   fontSize:size,lineHeight:1.1,padding:"10px 34px",whiteSpace:"nowrap",textTransform:"uppercase",clipPath:tornPath(text)}}>{text}</div></div>
```
- **`Outline`:** katta sarlavha. Oq matn, qalin ko'k yoki qizil kontur: `WebkitTextStroke: ${size*0.1}px ${stroke}`, `paintOrder: "stroke fill"`, `textTransform: "uppercase"`, `filter: drop-shadow(0 8px 0 rgba(0,0,0,.35))`.
- **`QCard`:** "?" kartochka. To'q fon, lime chegara va lime "?", sekin tebranadi.
- **`Check` / `XMark`:** yashil ✓ (SVG doira) va qizil ✗. ✗ qo'lda chizilgandek ikki chiziq bilan paydo bo'ladi (`strokeDashoffset`).
- **Matn uzunligi:** Oswald 700'da bitta harf taxminan `0.5 × fontSize` piksel egallaydi. Shu formula bilan matn ekranga sig'ishini hisobla.

### 4.3 Rasmlar
- **`Snap` (polaroid):**
  - oq ramka (padding 18), ostida Courier yozuvi (KATTA HARFLAR);
  - tepasida sariq yarim shaffof skotch (`rgba(255,214,80,.88)`, −3°);
  - soya `drop-shadow(0 14px 16px rgba(0,0,0,.35))`;
  - ichidagi rasm sekin kattalashadi (Ken Burns): `scale(1 + min(frame,240)*0.00028)`.
- **`Sticker`:** foni kesilgan PNG va qalin oq kontur. Kontur 8 yo'nalishli `drop-shadow(… 0 white)` bilan qilinadi:
```ts
const ring = [0,45,90,135,180,225,270,315].map(d => { const r = d*Math.PI/180;
  return `drop-shadow(${(Math.cos(r)*9).toFixed(1)}px ${(Math.sin(r)*9).toFixed(1)}px 0 white)`; }).join(" ");
// <Img src={staticFile(src)} style={{height:h, filter:`${ring} drop-shadow(0 14px 10px rgba(0,0,0,.35))`}} />
```
- **`Emo`:** katta emoji (150–380 px). Sekin tebranadi (`rotate(sin(f/9)*5)`), `shake` rejimida tez titraydi.

### 4.4 Ma'lumot vizuallari
- **`Meter` (o'lchagich):**
  - chizg'ich va bo'linmalar. Qadam: max ≤8 bo'lsa 1, ≤20 bo'lsa 3, ≤60 bo'lsa 10, undan katta bo'lsa 20. Yozuvlar `whiteSpace: nowrap`;
  - yonida taqqoslash uchun 1.7 m odam silueti;
  - spring bilan o'sib boruvchi ustun va 0 dan sanab chiqadigan katta raqam (oq matn, qora kontur).

  Bo'y, narx, foiz, yil kabi har qanday raqamli taqqoslashga yaraydi.
- **`useCount`:** raqam 0 dan qiymatgacha 0.5–0.6 soniyada sanab chiqadi (masalan, "100 YIL").
- **Tematik ikonkalar** SVG bilan chiziladi: kalendar (varaqlari aylanadi), kristall (`crackAt` da yoriladi), soat, o'qlar (yuqoriga o'sadigan va o'ngga), kubok, "?" va hokazo.

### 4.5 Fonlar (`Bgs.tsx`): kadrdan kadrga almashtir
| Tur | Retsept |
|---|---|
| **Quyosh nurlari** | `repeating-conic-gradient(ray 0 7deg, transparent 7deg 18deg)` 3200 px kvadratda, `rotate(f*0.08deg)`, opacity .55. Chetlari vinyetka bilan qoraytiriladi, ikki burchakda halftone nuqtalar (`radial-gradient` 5px/28px + mask). Ranglar: to'q sariq, ko'k, yashil, sariq, qizil, binafsha |
| **Katak daftar** | `#ECE6D6` + 64 px to'r chiziqlari, o'ng yuqori burchakda halftone |
| **To'q halftone** | `#0E1424` (yoki qizg'ish `#2A0E12`), nuqtalar sekin suriladi, markazi tozaroq |
| **Manga tezlik chiziqlari** | markazdan chiqadigan 90 ta uchburchak chiziq, har 2 kadrda `random()` bilan titraydi (oq/qora, qizil/to'q qizil, to'q/ko'k) |
| **Probka doska** | `#C99A63` + ikki qatlam nuqta teksturasi, 26 px yog'och ramka |
| **Chizma (blueprint)** | `#1F5FBF` + katta (160 px) va kichik (32 px) oq to'r |
| **Diagonal chiziqlar** | `repeating-linear-gradient(45deg, a 0 60px, b 60px 120px)`, siljiydi. Pushti va moviy juftlar |
| **Flat muhitlar** | osmon gradienti, shahar binolari, ofis xonasi (derazalar, pol), tosh devor (6-bo'lim) |

### 4.6 Kadr qurish qoidalari
- Har kadrning o'z `from` va `to` vaqti, o'z foni va elementlari bor:
  `{ from, to, bg, body: (a) => <> <Pop at={a(12.4)} .../> </> }`.
  Bu yerda `a(t)` umumiy videodagi soniyani kadr ichidagi lokal kadrga o'giradi.
- **Kadr uzunligi 2–6 soniya.** Bitta kadrda ko'pi bilan 4–6 element bo'lsin. Ko'p bo'lsa, kadrni ikkiga bo'l.
- **Tipik joylashuv:**
  - chap yuqorida yorliq;
  - chapda katta sarlavha yoki polaroid;
  - o'ngda stiker, o'lchagich yoki emoji;
  - pastda xulosa yorlig'i.
- **9:16 format:** elementlar ustma-ust (vertikal) joylashadi. Shriftlar 1.2–1.4 barobar katta bo'ladi. Yuqori 220 px va pastki 380 px platforma tugmalari uchun bo'sh qoladi.
- **Kamera silkinishi** (zarba, portlash): `translate(sin(f*2.1)*amt, cos(f*2.7)*amt*0.6)`. `amt` 3 kadrda 16 gacha ko'tariladi, 25 kadrda 0 ga tushadi. Bunda "boom" tovushi chalinadi.
- **Effekt tovushlari ovoz ostida** bo'lsin (volume 0.3). Kadr almashganda "whoosh", muhim fakt chiqqanda "ding", xato yoki "yo'q" deganda "buzz".

---

## 5. Ovoz

### 5.1 Tanlash
- Tanlov uchun **avval 3–7 ta qisqa namuna** qil va foydalanuvchiga yubor (har biri ~12 soniya, bir xil matnda).
- Har namunani `faster-whisper` bilan matnga o'girib, so'zlar tushunarli ekanini o'zing ham tekshir.
- **ElevenLabs Voice Design** ko'pincha eng toza "studiya" ovozini beradi. Tavsif namunasi:
  > A young man in his mid-twenties, a <yo'nalish> expert and YouTube reviewer, speaking <til>. Energetic, enthusiastic and confident, but knowledgeable and articulate. Medium pitch, clear diction, natural pacing. Professional studio recording with a close condenser microphone, crisp and warm, no background noise, no reverb.

  Tanlangan preview'ni `/v1/text-to-voice` bilan doimiy ovoz qilib saqla.
- **Til qo'llab-quvvatlanishini tekshir.** Model tilni rasman qo'llamasa, `language_code` ni yuborma: model matnni baribir o'qiydi, lekin aksent bo'lishi mumkin. Buni foydalanuvchiga ayt.
- **Emotsiya** (masalan, eleven_v3'da) matn ichidagi teglar bilan beriladi: `[excited] [laughs] [chuckles] [sighs] [curious] [mischievously] [serious] [dramatic] [softly]`.
  - `[whispers]` ni faqat qisqa jumlaga qo'y: butun bo'lim pichirlansa, so'zlar tushunarsiz chiqadi.
- **Klonlash** (foydalanuvchining o'z ovozi): faqat u rozi bo'lsa. Ko'pincha toza Voice Design ovozidan yomonroq chiqadi.

### 5.2 Generatsiya
- Ssenariyni `## ` sarlavhalari bo'yicha **bo'limma-bo'lim** generatsiya qil: har bo'lim alohida faylga.
- Har bo'limni matnga o'girib tekshir:
  - teg so'zlari ("excited" kabi) ovozda aytilmaganmi;
  - so'zlar tushunarlimi.
  - Yomon chiqqan bo'limni teg yoki matnni o'zgartirib, faqat o'zini qayta yarat.

### 5.3 Yig'ish (bo'limlar orasida keskin kesilish bo'lmasligi uchun)
- Chetdagi jimlikni yumshoq kes: `silenceremove=start_periods=1:start_threshold=-60dB:start_silence=0.03` (oldidan va `areverse` bilan oxiridan).
- Har bo'limga `afade=t=in:d=0.025` va oxiriga `afade in d=0.16 curve=qsin` ber (`areverse` orqali), keyin `apad=pad_dur=0.12`.
- Bo'limlar orasida 0.5 s pauza qoldir.
- Butun ovoz ostiga deyarli eshitilmaydigan xona fon shovqinini qo'sh: `anoisesrc=color=brown:a=0.0009`, `lowpass=f=1800`, `amix normalize=0`.
- Yakunda: `highpass=f=70, loudnorm=I=-14:TP=-1.5:LRA=11` (YouTube standarti), mp3 192k.
- Yakuniy ovoz faylini repoga saql: u pullik va qayta yaratib bo'lmaydi.

### 5.4 So'zma-so'z sinxronlash
```python
from faster_whisper import WhisperModel
m = WhisperModel("small", device="cpu", compute_type="int8")
segs, _ = m.transcribe(audio, language="<til kodi>", word_timestamps=True, condition_on_previous_text=False)
```
- `condition_on_previous_text=False` **majburiy**: busiz model uzun bo'laklarni tashlab ketadi.
- Bo'limlar boshlanish vaqtini sec*.wav uzunliklari va pauzalardan hisobla.
- Har elementning `at` vaqti shu so'z aytilgan payt bo'ladi (± 0.1 s).

---

## 6. Flat uslubdagi hikoya sahnalari (hazil joylari uchun)

**Odamcha (`Person.tsx`, SVG, viewBox 0 0 120 200):**
- qora dumaloq bosh (r=36), chetida yaltiroq dog', tepasida soch uchi;
- oq oval ko'zlar, oq tabassum chizig'i;
- rangli ko'ylak, oq yoqa, tugmalar; qora qo'l va oyoqlar, dumaloq qo'l-oyoq uchlari; pastida soya.

**Props:**

| Prop | Vazifasi |
|---|---|
| `walk` | yurish fazasi: oyoq ±22° (yugurganda ±38°), qo'llar va tana tebranadi |
| `run` | yugurish |
| `mood` | `happy` / `shocked` (katta ko'z, "O" og'iz) / `tired` (yarim yumuq ko'z) / `dizzy` (X ko'z, to'lqinli og'iz) |
| `phone` | qo'l yuzga yaqin ko'tarilgan (−128°), qo'lda telefon |
| `mug` | qo'lda krujka |
| `wave` | qo'l silkitish: qo'l yuqorida, ±22° tebranadi |
| `lookUp` | boshni orqaga tashlab yuqoriga qarash |
| `sweat` | ko'k ter tomchisi |
| `facing` | qaysi tomonga qaraydi (−1 chapga) |
| `shirt` | ko'ylak rangi |

**Sahna g'oyalari** (mavzuga moslab qayta ishlat):
- **"Boshni ko'taring":** odam yuqoriga qaraydi, "KRAK!", boshi atrofida yulduzchalar aylanadi.
- **"Dushanba kuni ofisda":** ofis xonasi, charchagan yuz, qo'lda kofe, "zzz", soat.
- **"Ulkan narsa keladi":** devor yoki bino ortidan ulkan obyekt chiqadi, odam terlab qochadi, telefoni havoga uchadi.
- **"Odam sezmaydi":** odam choy ichib turadi, orqasida dahshatli narsa sodir bo'ladi (yoriq, ko'z, soya), u esa bexabar.
- **"Zarba":** chetdan ulkan qo'l yoki oyoq kirib keladi, odam yulduzchalar bilan uchib ketadi, 💥 chiqadi.

**"Cut-out" qo'g'irchoq usuli:** taniqli personaj yoki obyektni kod bilan o'xshatma. Uning **rasmini kesib** (rembg), kodda chizilgan tana yoki muhitga qo'y va harakatlantir: ko'tarilish, nafas olgandek tebranish (`sin(f/14)*6`), bosh egish. Masalan, yuz rasmi devor ortidan ko'tariladi, qo'llar esa kodda chizilgan.

**Obuna animatsiyalari:**
- **O'rtada:** pastki o'ng burchakdan 3.5 soniyalik oq kartochka chiqadi (avatar, qizil "OBUNA BO'LING" tugmasi, 🔔). Kursor kelib bosadi, tugma kulrang "OBUNA BO'LINDI ✓" bo'ladi va qo'ng'iroqcha chayqaladi. Bu vaqtda kadrning o'ng past burchagini bo'sh qoldir.
- **Oxirida:** flat xona, qo'l silkitayotgan odamcha. "Kommentariyada yozing" pufakchasi, 👍, obuna tugmasi bosiladi va "Ko'rishguncha!" yozuvi chiqadi.

---

## 7. Rasm va kadrlar
- **Manbalar** (yo'nalishga qarab):
  - fan-wiki'lar (`<mavzu>.fandom.com/api.php`): o'yin, kino, serial, anime;
  - Wikimedia Commons: tarix, fan, geografiya;
  - rasmiy press-kitlar;
  - foydalanuvchi yuborgan rasmlar;
  - AI generatsiya.
- **Fandom yoki MediaWiki API:**
  - fayl qidirish: `action=query&list=search&srnamespace=6&srsearch=...`;
  - URL olish: `prop=imageinfo&iiprop=url`;
  - sahifaning asosiy rasmi: `prop=pageimages&piprop=original`.
  - Python urllib'ning standart User-Agent'i ko'pincha bloklanadi, `curl -A "Mozilla/5.0 ..."` ishlat.
- **Rasm tanlash:** manga yoki eskiz emas, rangli va aniq kadrni tanla. Natijani 3×4 "contact sheet" qilib ko'zdan kechir. Mos kelmagan kadr bo'lsa, almashtir.
- **Fonni kesish:** `rembg`. Anime yoki multfilm uchun `isnet-anime`, real foto uchun `u2net` yoki `isnet-general-use`.
  - Natijani yashil fonda tekshir.
  - Fon qolib ketsa yoki shakl buzilsa, rasmni **polaroidda** ishlat.
  - Kesilganni bbox bo'yicha qirq.
- Rasm yuklash va kesishni skript qilib saqla (fayl nomi → manba sarlavhasi). Shunda yangi kompyuterda bitta buyruq bilan hammasi tiklanadi.
- Server (bulut) muhitida YouTube'dan video yuklash odatda bloklanadi. Kliplar kerak bo'lsa, foydalanuvchidan so'ra.

---

## 8. Tekshirish va render
```bash
npx remotion still <ID> out/check.png --frame=<N> --scale=0.33     # har kadr oxiri uchun
npx remotion render <ID> out/video.mp4
```
- Har kadrning **oxirgi to'la holatini** va flat sahnalarning **eng muhim lahzalarini** (zarba, kulminatsiya) render qil.
- Ularni 3×4 contact sheet qilib ko'zdan kechir va quyidagilarni qidir:
  - ustma-ust tushgan elementlar;
  - chetdan chiqib ketgan matn;
  - takrorlangan personaj;
  - to'q fonda ko'rinmay qolgan qora chiziqlar.
- Tuzatgach, faqat o'zgargan kadrlarni qayta tekshir. Keyin to'liq render qil.
- Renderdan keyin `ffprobe` bilan uzunlikni va audio oqimi borligini tekshir. `volumedetect` bilan cho'qqi −1 dB dan oshmasligini tekshir.

---

## 9. Yuklash paketi (`content/<mavzu>/yuklash.md`)
- **3 ta sarlavha varianti:** savol, raqam yoki intriga bilan, emoji bilan.
- **Tavsif:**
  - 2 qatorlik kirish;
  - **vaqt belgilari** (bo'limlar boshlanishi bo'yicha, 0:00 dan; har bo'lim ≥10 s, kamida 3 ta);
  - kommentariyaga savol;
  - layk va obuna chaqirig'i;
  - manbalar va mualliflik huquqi eslatmasi;
  - 5–8 heshteg.
- **Teglar:** 10–15 ta, vergul bilan.
- **Sozlamalar:**
  - Audience: "Not made for kids";
  - til;
  - kategoriya;
  - AI ovoz ishlatilgan bo'lsa, "Altered or synthetic content: Yes".
- **Muqova uchun 3 ta prompt** (Gemini yoki boshqa rasm generatoriga, inglizcha):
  - YouTube 1280×720, video uslubida: sunburst yoki katak daftar, yirtilgan yorliqlar, katta konturli matn (video tilida), stiker konturli asosiy obyekt;
  - matn 2–4 so'zdan oshmasin;
  - "readable on a phone screen" deb yoz.
- **Maskot uchun** (agar bor bo'lsa): 1:1 dumaloq avatarka prompti ("circle-crop safe", "THIS exact character", ko'pi bilan 48 px'da ham o'qiladigan) va 12 ta stikerli to'plam prompti (4×3 grid, toza yashil `#00FF00` yoki magenta fon, oq die-cut kontur). Stiker to'plami kelgach, har stikerni kesib, shaffof PNG qil.

---

## 10. Birinchi marta boshlaganda: qisqa reja
1. 1-bo'limdagi savollarni ber va javoblarni `loyiha.md` ga yoz.
2. Loyihani qur (3-bo'lim) va effekt tovushlarini yarat.
3. 10 soniyalik **uslub testi** qil: 3 kadr, 3 xil fon, Pop + Torn + Outline + Snap/Sticker + flat odamcha. Uni render qilib ko'rsat va foydalanuvchidan uslub ma'qulmi, so'ra.
4. Ovoz namunalarini ko'rsat va ovozni tanlat.
5. Birinchi mavzu: avval ssenariy, tasdiqdan keyin ovoz, keyin 1 daqiqalik montaj qismi va oxirida to'liq video.
6. Har bosqich oxirida natija faylini foydalanuvchiga yubor va keyingi qadamni qisqa taklif qil.
