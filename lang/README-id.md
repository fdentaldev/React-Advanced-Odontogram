# 🦷 React Advanced Odontogram

[![Version](https://img.shields.io/badge/version-2.10.0-green?style=for-the-badge)](https://github.com/ZoliQua/React-Advanced-Odontogram)

> 🌐 **Languages:** 🇬🇧 [English](README-en.md) | 🇪🇸 [Español](README-es.md) | 🇩🇪 [Deutsch](README-de.md) | 🇭🇺 [Magyar](README-hu.md) | 🇮🇹 [Italiano](README-it.md) | 🇸🇰 [Slovenčina](README-sk.md) | 🇵🇱 [Polski](README-pl.md) | 🇷🇺 [Русский](README-ru.md) | 🇧🇷 [Português (BR)](README-pt-br.md) | 🇸🇦 [العربية](README-ar.md) | 🇨🇳 [简体中文](README-zh.md) | 🇫🇷 [Français](README-fr.md) | 🇯🇵 [日本語](README-ja.md) | 🇮🇩 [Bahasa Indonesia](README-id.md) | 🇰🇷 [한국어](README-ko.md)

## 🇮🇩 Bahasa Indonesia

React Advanced Odontogram adalah komponen React untuk mencatat kondisi gigi dan periodontal melalui bagan interaktif berbasis SVG. Antarmuka mendukung bahasa Indonesia (`id`); terjemahan ini belum ditinjau oleh penutur asli.

### Penggunaan

Pasang paket dan stylesheet:

```bash
npm install react-advanced-odontogram react react-dom
```

```tsx
import { OdontogramShell } from "react-advanced-odontogram";
import "react-advanced-odontogram/style.css";

export function Chart() {
  return <OdontogramShell language="id" numberingSystem="FDI" />;
}
```

Prop `language` juga dapat dikontrol oleh aplikasi host. Bahasa Indonesia dimuat sebagai chunk terpisah saat dipilih; bahasa Inggris tetap menjadi fallback untuk kunci terjemahan yang belum tersedia.

### Dokumentasi lengkap

Lihat [README bahasa Inggris](README-en.md) untuk dokumentasi API, ekspor JSON/FHIR/PDF, fitur chart periodontal, dan pengaturan lainnya.
