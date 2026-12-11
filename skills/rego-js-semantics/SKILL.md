# Skill: Semantik Rego untuk implementasi JavaScript

## Nama
`rego-js-semantics` — semantik bahasa Rego (OPA) yang harus benar saat
mengimplementasikannya di JavaScript, mis. leaf Desk "Rego in JavaScript".
Dipelajari 11 Des 2026 dari dokumentasi resmi OPA + lab model semantik
`~/workspace/riset/rego-lab/` (28/28 cek lolos). Catatan lengkap:
`~/workspace/riset/catatan-rego-semantik-untuk-desk-js.md`.

## Kapan dipakai
- Membangun/menilai interpreter atau evaluator Rego subset apa pun.
- Membaca kit bounty berbahasa Rego: petakan subset kit ke daftar di bawah.
- TIDAK menggantikan kit: subset, format I/O, dan builtin yang dinilai
  ditentukan kit bounty, bukan skill ini.

## Aturan semantik yang tidak boleh salah
1. **Undefined ≠ false ≠ null.** Complete rule yang body-nya tak pernah
   true = undefined. `default` hanya berlaku bila tak ada definisi cocok.
   Sentinel terpisah di JS, jangan pakai `undefined`/`null` JS yang bocor.
2. **Conflict adalah error**, bukan "ambil yang pertama": complete rule
   dua nilai beda, partial object kunci sama nilai beda, fungsi definisi
   ganda hasil beda — semuanya conflict.
3. **Body = AND + pencarian binding** (semua binding yang memenuhi, bukan
   berhenti di yang pertama untuk partial rule/comprehension).
   Banyak definisi rule sama = OR. Urutan definisi tidak bermakna.
4. **`not expr` sukses bila expr false ATAU undefined.**
   Perbandingan menyentuh undefined ikut undefined, termasuk `!=`.
5. **Builtin error runtime → undefined** (default), bukan throw.
6. **Empat bentuk rule**: complete (satu nilai), partial set `contains`
   (dedup), partial object (conflict per kunci), fungsi (satu output,
   tak cocok = undefined/default, tanpa overload aritas).
7. **Comprehension**: array jaga urutan+duplikat; set dedup; object
   conflict seperti partial object; variabel lokal tidak bocor.
8. **`every` atas koleksi kosong = true** (vacuous). `some x in xs`
   eksistensial. Variabel head = input sekaligus output.
9. **Tiga kesetaraan**: `:=` ikat sekali, `==` banding, `=` unification
   (ikat bila bebas, cek bila terikat).
10. **Safety (compile-time)**: variabel di head/negasi/builtin harus
    muncul di ekspresi positif non-builtin di body.
11. **Nilai**: set tak berindeks & unik; `{}` object kosong ≠ `set()`;
    kunci object boleh non-string (ke JSON jadi string); string raw
    backtick tanpa escape; interpolasi `$"{...}"` undefined →
    `"<undefined>"` (tidak menggagalkan rule, beda dari `sprintf`).
12. **Negasi modern** (`future.keywords.not`/rego.v2): seluruh ekspresi
    majemuk di dalam `not` dibungkus; sub-ekspresi undefined membuat
    `not` sukses, bukan menggagalkan rule.

## Urutan bangun leaf
Lexer/parser subset kit → evaluator sentinel UNDEF → empat bentuk rule +
conflict → comprehension → builtin yang disebut kit saja → tes
undefined/conflict/every-kosong PERTAMA sebelum fitur lain.
Audit Ninda sebelum submit; jangan copy implementasi orang.
