# iGo — idinGrowcode

> A small original language for interfaces that grow.

**Creator:** Idin Iskandar,S.kom  
**Meaning:** iGo = **idinGrowcode**  
**Version:** 0.2.0  
**File extension:** `.igo`  
**Implementation:** original lexer, recursive-descent parser, AST interpreter and standalone HTML compiler.

iGo adalah bahasa pemrograman baru untuk membuat website modern dan modular. iGo bukan fork JavaScript, bukan JSX dengan nama keyword yang diganti, dan bukan wrapper React. Source di dalam kit ini memuat implementasi lexer, parser, compiler, dan runtime-nya sendiri. Playground pada website menjalankan source compiler yang sama.

Proyek ini masih berstatus **experimental language release 0.2**. Desain grammar dan implementasinya orisinal, tetapi tidak ada klaim bahwa sebuah bahasa baru tidak dapat memiliki konsep umum seperti variabel, fungsi, atau komponen. Ciri khas iGo terletak pada kombinasi grammar `state / derive / action / view`, view tree non-JSX, event `on press`, kondisi `when / otherwise`, iterasi `each / in`, dan keluaran HTML mandiri.

## Pengembangan 0.2.0 — dari kit asli 0.1.0

Bahasa dan identitas **iGo / idinGrowcode** tetap karya **Idin Iskandar,S.kom**. Rilis ini mengembangkan implementasi yang diberikan pengguna; bukan mengganti iGo dengan React, JSX, atau JavaScript `eval`. Pengembangan implementasi dan pengujian rilis ini dibantu Lovable atas permintaan penciptanya.

### Ringkasan perubahan

1. **Lambda native di AST:** `n => n * 2`, `(item, index) => ...`, dan `() => ...`. Parser menghasilkan node `lambda`; interpreter mengevaluasinya dalam lexical scope. Lambda dapat menangkap state/variabel luar dan dapat bersarang. Parameter ganda ditolak parser. Body berupa satu expression, bukan blok statement; gunakan `action` untuk beberapa statement.
2. **12 helper baru:** `filter`, `map`, `find`, `some`, `every`, `reduce`, `sortBy`, `slice`, `unique`, `split`, `startsWith`, dan `endsWith` ditambah perluasan `format` dengan locale/currency. Nama helper lama tetap tersedia.
3. **Action sebagai callback:** action didaftarkan sebelum `derive`, sehingga `derive doubled = map(numbers, twice)` dapat memakai action lokal. Callback pada `derive` sebaiknya murni: jangan mengubah state saat menghitung derive. Tidak ada pemeriksaan kemurnian otomatis.
4. **Format Indonesia:** `format(98000, "currency", "id-ID", "IDR")`; locale juga berlaku untuk number, percent, dan date. Pemanggilan dua argumen tetap memakai default `en-US` / `USD`. Format akhir mengikuti implementasi `Intl` browser, termasuk spasi non-breaking.
5. **Runtime lebih aman:** dictionary scope tidak punya prototype; akses properti hanya milik object sendiri; `constructor`, `prototype`, dan `__proto__` diblok saat dibaca/ditulis. URL `javascript:`, `vbscript:`, dan `data:` ditolak pada `href`/`src`, termasuk obfuscation whitespace/control ASCII. Link `_blank` mendapat `noopener noreferrer`. Teks view tetap memakai text node, bukan HTML mentah.
6. **Batas kerja runtime:** `range` menerima bilangan finite dan maksimal 10.000 item; interpreter/event memiliki budget 100.000 langkah; nesting komponen dibatasi 150 segmen path. Batas ini membantu menangani kesalahan program, bukan jaminan sandbox atau perlindungan terhadap semua input berbahaya. Tidak ada isolasi proses atau batas waktu eksekusi universal.
7. **Perbaikan DOM:** `button` default `type="button"` (pakai `type="submit"` bila perlu), select menerima value setelah option dibuat, pemulihan fokus input number/date tidak mencoba selection API yang tidak didukung, dan prop eksplisit `null` tidak lagi diganti default parameter. `role`, `tabindex`, `loading`, `decoding`, `fetchpriority`, `autocomplete`, dan `for` diteruskan ke DOM.
8. **Compiler dan CLI:** deteksi module path ternormalisasi ganda, alias import ganda, nama komponen bentrok alias, serta parameter action ganda. Metadata HTML di-escape. Konten CSS tidak dapat menyisipkan penutup `</style>` ke dokumen. Keluaran standalone juga menyertakan helper lokal untuk transformasi nama fungsi `tsx`, sehingga HTML hasil CLI Node tidak membutuhkan `__name` dari luar.
9. **Tooling:** versi paket dan extension lokal menjadi 0.2.0, syntax highlighting mengenali `=>` dan helper baru, ada demo `examples/catalog`, serta regression suite yang dapat dijalankan ulang.

### Contoh native iGo baru

```igo
module collection.demo
component App() {
  state query = ""
  state books = [
    { id: 1, title: "Belajar iGo", price: 75000 },
    { id: 2, title: "Cerita dari Rak", price: 98000 }
  ]
  derive visible = filter(books, book => has(lower(book.title), lower(trim(query))))
  derive ordered = sortBy(visible, book => book.price, "asc")
  derive total = reduce(visible, (amount, book) => amount + book.price, 0)
  view {
    page {
      input(query, aria="Cari buku", placeholder="Cari buku") on input { query = event.value }
      each book in ordered {
        card(key=book.id) {
          title(book.title, level=2)
          text(format(book.price, "currency", "id-ID", "IDR"))
        }
      }
      when len(ordered) == 0 { text("Buku tidak ditemukan.") }
      text("Total: " + format(total, "currency", "id-ID", "IDR"))
    }
  }
}
mount App()
```

### Kontrak helper

| Helper | Perilaku |
| --- | --- |
| `filter(items, predicate)` | Array baru; callback `(item, index)`, pilih hasil truthy. |
| `map(items, transform)` | Array baru hasil callback `(item, index)`. |
| `find(items, predicate)` | Item pertama yang cocok; `null` bila tidak ada. |
| `some(items, predicate)` | Boolean; berhenti setelah ada match. Array kosong → false. |
| `every(items, predicate)` | Boolean; berhenti setelah ada non-match. Array kosong → true. |
| `reduce(items, reducer, initial)` | Callback `(accumulator, item, index)`; initial wajib eksplisit, `null` diperbolehkan. Array kosong mengembalikan initial. |
| `sortBy(items, selector, direction="asc")` | Salinan array; selector dihitung sekali per item. `asc`/`desc` saja, urutan stabil untuk key yang sama. Gunakan key string atau number dengan tipe konsisten; string mengikuti perbandingan kode karakter, bukan locale collation. |
| `slice(items, start=0, end)` | Salinan rentang array; end eksklusif, indeks negatif didukung. |
| `unique(items)` | Array baru, mempertahankan kemunculan pertama; deep equality seperti operator `===` iGo. |
| `split(text, separator=",")` | Array bagian string; separator string, bukan regex. |
| `startsWith(text, prefix)` / `endsWith(text, suffix)` | Boolean, case-sensitive. |
| `format(value, style="number", locale="en-US", currency="USD")` | Menjaga API lama dan menambahkan konfigurasi `Intl`. |

Helper array mengikuti kebiasaan helper 0.1: input bukan array diperlakukan sebagai array kosong. Callback harus lambda atau action; callback yang bukan fungsi menghasilkan pesan runtime. Helper tidak menyimpan data dan bukan fitur penyimpanan permanen.

### Menjalankan dan memverifikasi

Diperlukan **Node.js 20 atau lebih baru**. Dari folder `iGo`:

```sh
npm install
npm run typecheck
npm test
npm run igo -- check examples/catalog/app.igo --json
npm run igo -- build examples/catalog/app.igo --out dist/catalog --title "Rak yang bertumbuh" --lang id --description "Demo katalog native iGo"
npm run igo -- dev examples/catalog/app.igo --port 4173 --lang id
```

Alternatif memakai Bun: `bun install`, `bun run typecheck`, `bun run test`, dan `bun run igo -- ...`. Lockfile Bun disertakan; pengguna npm tidak wajib memakai Bun.

**Hasil pemeriksaan rilis:** 51 pengujian otomatis lulus (lambda/closure, helper, format IDR, regresi DOM, penolakan akses prototype/URL, CSS breakout, metadata, compiler, CLI, dan contoh bawaan), typecheck sumber dan tes lulus. Contoh asli `counter`, `nova`, dan `pulse` tetap dapat dikompilasi dan dirender. Demo `catalog` juga diperiksa di Chromium: pencarian, urutan harga, reset, dan empty state.

Pesan error yang sengaja dipicu oleh tes keamanan dapat muncul di console tes; itu bukan kegagalan bila suite melaporkan seluruh tes lulus.

### Kompatibilitas dan batas yang perlu diketahui

- Grammar lama tetap didukung. Perubahan disengaja: URL data/javascript ditolak, properti prototype tidak terbuka, button default tidak submit, prop null eksplisit tetap null, dan range terlalu besar/non-finite ditolak.
- `--json` hanya untuk `check`; mengeluarkan `{ ok, diagnostics, stats }` ke stdout, exit 0 bila valid atau 1 bila gagal. Diagnostic syntax mempunyai line/column dari lexer; diagnostic validasi semantik yang lama/baru masih menggunakan line 1 column 1, bukan lokasi AST presisi.
- `build`/`dev` menerima `--title`, `--lang`, `--description`. Server dev bind localhost dan mengompilasi ulang saat refresh, bukan HMR. Compile error pada dev mengembalikan HTTP 422. Server dev bukan server production atau server file statis umum.
- HTML hasil build memuat runtime, AST, dan CSS. Tidak membutuhkan Node/React/CDN untuk runtime. Referensi gambar/font eksternal tetap harus tersedia sendiri; compiler belum membundel file media.
- Type annotation masih dokumentasi grammar, **belum static type checker iGo**. Typecheck paket memeriksa implementasi TypeScript, bukan tipe program `.igo`.
- Tidak menambahkan async/await, database, autentikasi, registry, SSR, source map, atau virtual DOM. Program besar tetap perlu profil performa; runtime merender ulang tree setelah event.
- Pembaruan ini dikemas sebagai kit unduhan terpisah; landing page Aksara yang sebelumnya dibuat tidak diubah dalam permintaan ini.

---

## 1. Quick start

Persyaratan: Node.js 20 atau lebih baru.

```bash
npm install
npm run igo -- init my-site
npm run igo -- check my-site/app.igo
npm run igo -- build my-site/app.igo --out my-site/dist
npm run igo -- dev my-site/app.igo --port 4173
```

Buka `my-site/dist/index.html` setelah build. Hasil build adalah satu HTML yang sudah memuat AST, runtime, CSS, dan seluruh modul. Tidak ada CDN, React, atau server produksi yang dibutuhkan oleh hasil akhir.

Mode `dev` adalah server preview lokal berbasis Node HTTP. Compiler dijalankan ulang pada setiap request; refresh browser setelah mengubah source. Mode ini tidak mengklaim memiliki hot-module replacement.

## 2. Program pertama

Simpan sebagai `app.igo`:

```igo
module hello

export component Counter(start: number = 0) {
  state count: number = start
  derive doubled = count * 2
  derive status = count >= 0 ? "Growing" : "Resting"

  action change(amount: number = 1) {
    count += amount
  }

  view {
    app(class="counter") {
      badge(status, tone="green")
      title("Count: " + count, level=1)
      text("Doubled: " + doubled)
      row(gap=12) {
        button("Decrease") on press { change(-1) }
        button("Increase", tone="primary") on press { change(1) }
      }
    }
  }
}

mount Counter(start=3)
```

Compile:

```bash
npm run igo -- check app.igo
npm run igo -- build app.igo --out dist
```

## 3. Mengapa sintaksnya berbeda?

### Tidak memakai JSX

View iGo adalah tree dari node dengan named argument dan positional content. Tidak ada tag `<Component />`, `className`, `return` JSX, atau JavaScript expression yang diselipkan ke markup.

```igo
view {
  panel(class="profile", pad=24) {
    title("Idin", level=2)
    text("Language creator")
    badge("Available", tone="green")
  }
}
```

### Empat bagian komponen yang eksplisit

- `state`: data yang dapat berubah dan memicu render ulang.
- `derive`: nilai yang dihitung ulang dari state/props setiap render.
- `action`: unit behavior dengan parameter, local variable, branch, assignment, dan return.
- `view`: deklarasi antarmuka yang membaca scope komponen.

### Event yang terbaca sebagai behavior

```igo
input(draft, placeholder="Task name") on input {
  draft = event.value
}

button("Save") on press {
  save()
}
```

Event yang tersedia: `press` (alias DOM click), `click`, `input`, `change`, `submit`, dan `keydown`. Object `event` menyediakan `value`, `checked`, `key`, dan `name`.

## 4. Modul dan komponen

Satu file adalah satu module. Gunakan `export` agar component dapat diimpor.

`components/Note.igo`:

```igo
module notes.note

export component Note(title = "Untitled", copy = "") {
  view {
    card(class="note") {
      title(title, level=3)
      text(copy)
    }
  }
}
```

`app.igo`:

```igo
module notes.app
use "components/Note.igo" as Note

component App() {
  view {
    page {
      Note(title="First idea", copy="Start small, keep growing.")
    }
  }
}

mount App()
```

Namespace import juga tersedia:

```igo
use "components/Note.igo" as UI

// di dalam view
UI.Note(title="Namespaced component")
```

Path relatif `./Note.igo` dan `../ui/Note.igo` dinormalisasi oleh compiler. Import yang hilang, component yang tidak diekspor, mount yang tidak ditemukan, duplikasi member, dan syntax error dilaporkan sebagai diagnostik.

## 5. Conditional dan collection

```igo
when len(tasks) == 0 {
  text("No tasks yet.")
} otherwise {
  each task, index in tasks {
    row(key=task.id) {
      checkbox(checked=task.done) on change { toggle(index) }
      text(task.title)
      button("Remove") on press { tasks = remove(tasks, index) }
    }
  }
}
```

- `when / otherwise` memilih branch view.
- `each item in collection` mengulang view.
- `each item, index in collection` juga menyediakan index.
- Object `{ id: 1, done: false }` dan array `[1, 2, 3]` adalah literal native iGo.
- `key` pada komponen di dalam loop menjaga identity instance berdasarkan `id` object.

## 6. Expression dan statement

Operator dari prioritas rendah ke tinggi:

1. `??`
2. `||`
3. `&&`
4. `== != === !==`
5. `< > <= >=`
6. `+ -`
7. `* / %`
8. unary `! - +`
9. call, member, index

`==` membandingkan strict value. `===` melakukan deep equality untuk array/object. Ternary memakai `condition ? first : second`.

Statement di dalam `action` dan event:

```igo
action rename(next = "Untitled") {
  let clean = trim(next)
  if clean != "" {
    title = clean
  } else {
    title = "Untitled"
  }
  return title
}
```

Mendukung `let`, assignment `= += -= *= /= %=`, function call, `if / else if / else`, dan `return`. Semicolon opsional. Komentar memakai `//`, `#`, atau `/* ... */`.

## 7. Built-in functions

### Text dan number

`text`, `number`, `len`, `upper`, `lower`, `capitalize`, `trim`, `round`, `floor`, `ceil`, `abs`, `min`, `max`, `clamp`, `format`.

`format(value, "number")`, `format(value, "currency")`, `format(value, "percent")`, dan `format(value, "date")` tersedia.

### Collection

`append`, `prepend`, `remove`, `replaceAt`, `range`, `sum`, `join`, `pluck`, `keys`, `has`, `first`, `last`, `reverse`.

Collection update bersifat immutable kecuali assignment property explicit. Contoh: `tasks = append(tasks, newTask)`.

### Time

`now()` menghasilkan timestamp milliseconds. `today()` menghasilkan ISO date.

## 8. View nodes

Layout: `app`, `page`, `panel`, `card`, `stack`, `column`, `row`, `grid`, `spacer`, `div`.

Content: `title`, `text`, `metric`, `badge`, `code`, `quote`, `image`, `link`, `divider`, `progress`.

Input: `button`, `input`, `textarea`, `select`, `option`, `checkbox`, `label`, `form`.

Semantic: `nav`, `header`, `footer`, `list`, `item`.

Property layout `gap`, `pad`, `columns`, `align`, `justify`, `width`, dan `height` dipetakan runtime ke style. Property umum meliputi `class`, `id`, `tone`, `href`, `src`, `alt`, `type`, `placeholder`, `value`, `checked`, `disabled`, `required`, `min`, `max`, `step`, `aria`, dan `aria-*`.

Gunakan positional argument untuk content:

```igo
title("A clear title", level=2)
text("A paragraph")
button("Save", tone="primary")
badge("New")
```

Dynamic child expression juga tersedia dengan block expression:

```igo
panel() {
  { "Visible total: " + total }
}
```

## 9. Styling

Semua file `.css` dalam project digabung compiler secara alfabetis setelah base style iGo. Class dari `class="..."` diteruskan ke DOM. Setiap node juga mendapat class stabil seperti `igo-card`, `igo-row`, dan `igo-button`.

```css
.profile { max-width: 720px; margin: 40px auto; }
.igo-button[data-tone="primary"] { background: #183f2b; }
```

## 10. CLI

Versi 0.2 menambahkan `check --json` serta opsi `--title`, `--lang`, dan `--description` untuk `build` dan `dev`. Server dev bind ke `127.0.0.1` dan hanya untuk pengembangan lokal.

```text
igo init <directory>
igo check <entry.igo>
igo build <entry.igo> --out <directory>
igo dev <entry.igo> --port <number>
```

Dengan npm script, gunakan `npm run igo -- <command>`.

- `init`: membuat starter hanya jika file target belum ada; tidak menimpa source.
- `check`: parse dan validasi seluruh `.igo` dalam directory project.
- `build`: compile ke satu `index.html`; diagnostic error menyebabkan exit code 1.
- `dev`: HTTP preview lokal dan compile ulang per request.

## 11. VS Code

Folder `editor/vscode` berisi TextMate grammar untuk `.igo`, comment rules, bracket matching, dan snippet dasar melalui grammar. Untuk mencoba secara lokal, salin folder tersebut ke `~/.vscode/extensions/idin-growcode-igo-0.1.0`, lalu restart VS Code. Ini syntax highlighting lokal, bukan extension yang diklaim sudah terbit di Marketplace.

## 12. Batas versi 0.2

- Type annotation seperti `count: number` saat ini merupakan dokumentasi grammar; static type checker belum diimplementasikan.
- Belum ada package registry, async/await, server-side rendering, atau source map.
- Runtime melakukan component-tree render ulang setelah event dengan cache state dan focus restoration; ini bukan virtual DOM React.
- Belum ada JSX, JavaScript eval, atau eksekusi expression sebagai JS. AST dievaluasi oleh runtime iGo sendiri.
- Hasil build cocok untuk website interaktif client-side. Autentikasi/database tetap membutuhkan backend dan integrasi native yang direncanakan untuk versi berikutnya.

Batasan ini ditulis secara eksplisit agar kemampuan compiler tidak dilebih-lebihkan.

## 13. Struktur kit

```text
src/lexer.ts       tokenization dan source position
src/parser.ts      grammar dan AST builder
src/runtime.ts     evaluator, state, events, renderer
src/compiler.ts    module validation dan standalone HTML
cli/igo.ts         init, check, build, dev
tests/             regression tests bahasa, runtime, dan CLI
examples/          project multi-file yang dapat dijalankan
examples/catalog/  demo baru filter, sortBy, reduce, dan IDR
editor/vscode/     TextMate grammar
workspace/         source dari playground saat ZIP diunduh (jika disertakan)
```

## 14. Kredit dan lisensi

iGo / idinGrowcode diciptakan oleh **Idin Iskandar,S.kom**.

Dirilis dengan MIT License. Silakan pelajari, modifikasi, dan kembangkan dengan tetap menyertakan atribusi lisensi.

---

“Small syntax. Ideas that keep growing.”
