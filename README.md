# Pokedex

![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![PokéAPI](https://img.shields.io/badge/Pok%C3%A9API-Data%20Source-ffcb05?style=for-the-badge)

Pokémon verilerini [PokéAPI](https://pokeapi.co) üzerinden çeken bir Pokédex uygulaması.

## Durum

Bu depo şu anda projenin **yapılandırma iskeletini** içeriyor: Vite + React + TypeScript derleme ayarları,
Tailwind/shadcn teması, Drizzle veritabanı yapılandırması ve Firebase Hosting/Firestore kuralları.
Uygulama kaynak kodu (`src/`) henüz bu depoda değil; eklenmesi planlanıyor.

## Planlanan özellikler

- İsim veya ID ile Pokémon arama
- Türe göre filtreleme
- Pokémon detayları: istatistikler, yetenekler, evrim zinciri
- Nesil (generation) bazlı gezinme
- Mobil uyumlu arayüz

## Teknolojiler

- **Dil / derleme:** TypeScript, Vite, esbuild
- **Arayüz:** React, Tailwind CSS, shadcn/ui (Radix primitives), lucide-react
- **Veri:** PokéAPI (REST), TanStack Query
- **Sunucu:** Express (TSX ile geliştirme)
- **Veritabanı:** PostgreSQL + Drizzle ORM
- **Dağıtım:** Firebase Hosting, Firestore kuralları (`firestore.rules`, `firestore.indexes.json`)

## Kurulum

```bash
git clone https://github.com/AnilGulacti01/Pokedex.git
cd Pokedex
npm install
```

```bash
npm run dev     # geliştirme sunucusu (tsx server/index.ts)
npm run build   # üretim derlemesi
npm start       # derlenmiş sunucuyu çalıştır
npm run check   # TypeScript tip kontrolü
```

> `src/` dizini eklenene kadar `dev`/`build` komutları çalışmaz.

## Firebase

```bash
firebase use --add     # proje seç
firebase deploy        # hosting + kurallar
```

Firestore güvenlik kuralları `firestore.rules`, indeksler `firestore.indexes.json` dosyasında.

## Lisans

MIT — bkz. [LICENSE](LICENSE).
