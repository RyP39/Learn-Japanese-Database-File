# Lisensi Data

Rilis akhir perbaikan 44 database v3.3.26 format 4 (1 Januari 2027 atas perintah RyP; data persis sama v3.3.25, hanya versi + catatan manifest/LICENSE diluruskan dari kandidat lokal perbaikan 42; penunjuk digeser sesudah program, belum digeser dalam paket ini, program_min 0.14.31) memuat atribusi lengkap di `manifest.json` dan meta tiap berkas. Database lama v1.4.1 (`app/data/vocabulary.json`, `kanji.json`, `strokes.json`) tetap ada untuk program lama. Rilis database lama tidak disimpan sebagai rollback: bila versi ini bermasalah, jalan keluarnya maju ke versi berikut, bukan mundur.

- Kosakata 11.469 kata dan arti bahasa Inggris berasal dari
  **JMdict** oleh Electronic Dictionary Research and Development
  Group (**EDRDG**), lisensi **CC BY-SA 4.0**. Atribusi ini wajib
  tampil di aplikasi/Space (Pengaturan → Tentang / Sumber Data)
  dan data turunan berlisensi sama.
- Contoh kalimat dari **Tatoeba** melalui JMdict examples
  (CC BY 2.0 FR / CC BY-SA sesuai kalimatnya).
- Potongan bacaan per kanji (segmentasi) dicek silang terhadap
  **JmdictFurigana** 2.3.1+2026-12-25 oleh **Doublevil**
  (https://github.com/Doublevil/JmdictFurigana), data turunan
  JMdict (EDRDG) berlisensi **CC BY-SA 4.0**; entri yang dibuka
  menjadi `boleh_soal_target=true` sesudah cek silang itu
  berprovenans per entri di `segmentasi.json`. Atribusi
  Doublevil/JMdict-EDRDG wajib tampil di aplikasi/Space.
- Pemetaan tingkat JLPT adalah perkiraan kurikulum dari daftar
  Jonathan Waller (tanos.co.uk) via open-anki-jlpt-decks; JLPT
  tidak menerbitkan daftar resmi kosakata sejak 2010. Kata di
  luar daftar itu ditandai **Umum**, bukan tingkat JLPT.
- Data kanji 2.097 (cara baca on/kun, arti Inggris, goresan,
  grade) berasal dari **KANJIDIC2** oleh EDRDG, lisensi
  **CC BY-SA 4.0**, berkas paket `kanji.json`. Atribusi tampil
  di aplikasi/Space.
- Materi Dasar/Siap N5/topik N5–N1, 995 pola tata bahasa,
  listening, reading, dan bank soal ditulis orisinal untuk
  Learn-Japanese / Space Belajar Jepang; tingkat JLPT
  pola/materi adalah perkiraan kurikulum, bukan daftar resmi,
  dan soal bukan soal ujian JLPT resmi. Pasangan keigo (`keigo_pasangan`, kurasi orisinal perbaikan 26) menautkan entri kosakata yang sudah ada di paket ini.
- Arti bahasa Indonesia (kosakata 11.469 `arti_id`, pasangan
  Indonesia/Inggris materi, bank soal, listening, reading,
  practice, grammar, kanji, kana; database v3.3.26) adalah
  terjemahan batch orisinal untuk database ini, diterjemahkan
  dari arti Inggris JMdict + konteks kata/kana. Sumber kamus
  Jepang–Indonesia eksternal dievaluasi 25 Desember 2026 tetapi
  **tidak ada data dari sumber-sumber itu yang diimpor** ke paket
  ini, jadi tidak ada atribusi tambahan untuk mereka. Terjemahan
  batch ini bukan review penutur asli.
- Data urutan goresan 2.461 karakter kana/kanji: 2.354 karakter berasal dari
  **KanjiVG** oleh Ulrich Apel (https://kanjivg.tagaini.net),
  rilis r20250816, lisensi **CC BY-SA 3.0**. Berkas turunan paket
  `coretan.json` berlisensi CC BY-SA 3.0 yang sama. Atribusi
  tampil di aplikasi/Space (Settings → About / Data Sources).
- Arti Indonesia kanji langka diverifikasi terhadap
  **Wiktionary** (CC BY-SA), **Unicode Unihan**, dan kamus
  klasik domain publik; gloss Indonesia dirumuskan ulang, bukan
  disalin.
- Bacaan kun pengisi kekosongan KANJIDIC2 (227 kanji, field
  `bacaan_sumber_unihan`) berasal dari **Unicode Unihan Database**
  (kJapanese, Unicode 18.0.0, © 2026 Unicode, Inc.), lisensi
  **Unicode License v3** (https://www.unicode.org/terms_of_use.html):
  bebas dipakai/disalin/diubah/didistribusikan dengan pemberitahuan
  hak cipta dan izin ini serta atribusi sumber. Data kJapanese
  Unihan bersumber dari Moji Joho Kiban / CITPC yang dilisensikan
  ke Unicode.
- Coretan tambahan 107 kanji kamus (daftar aksara di
  `coretan.json` meta `aksara_animcjk`) berasal dari **AnimCJK**
  (parsimonhi/animCJK, graphicsJa; turunan MakeMeAHanzi dan font
  Arphic PL KaitiM GB/Big5), lisensi **Arphic Public License**
  (APL). Path paket adalah turunan median AnimCJK yang dihaluskan
  dan diskalakan ke viewBox 109 (diubah 30 Desember 2026,
  patch-v314-c); turunan itu tersedia bebas di bawah APL yang
  sama. Teks APL utuh ada di lampiran berkas ini dan wajib ikut
  disertakan dalam setiap salinan; atribusi AnimCJK/Arphic tampil
  di aplikasi/Space. Coretan KanjiVG di atas tetap CC BY-SA 3.0;
  kedua lisensi berlaku per aksara sesuai daftarnya.
- Contoh kata label popup radikal dan 嘗て/一旒/个 berasal dari
  **JMdict penuh** (EDRDG, CC BY-SA 4.0) kata nama radikal Jepang;
  nama radikal `nama_radikal` 14 kanji di paket inti ini berasal
  dari **KANJIDIC2** `rad_name` (EDRDG, CC BY-SA 4.0).


- Data pitch accent (nomor aksen per kata) berasal dari **kanjium**
  (https://github.com/mifunetoshiro/kanjium), lisensi **CC BY-SA 4.0**;
  data turunan pitch berlisensi sama. Atribusi wajib tampil di
  aplikasi/Space (Tentang / Sumber Data): "The pitch accent notation,
  verb particle data, phonetics, homonyms and other additions or
  modifications to EDICT, KANJIDIC or KRADFILE were provided by Uros O.
  through his free database."
- Data pitch accent pengisi (nomor aksen per kata untuk kata yang kosong
  di kanjium) berasal dari **UniDic kana-accent 2.1.2** (National Institute
  for Japanese Language and Linguistics / UniDic Consortium,
  https://unidic.ninjal.ac.jp/), dipakai di bawah **BSD-3-Clause**
  (dipilih dari triple-license GPL/LGPL/BSD): Copyright (c) 2011-2013,
  The UniDic Consortium. Redistribution and use in source and binary forms,
  with or without modification, are permitted provided the copyright
  notice, conditions, and disclaimer are retained; neither the name of
  the UniDic Consortium nor contributor names may be used to endorse
  derived products without prior written permission.
- Sebagian nomor aksen, gloss verifikasi, dan potongan ruby berasal dari
  **Wiktionary** edisi Inggris/Prancis/Tionghoa (https://en.wiktionary.org/, https://fr.wiktionary.org/, https://zh.wiktionary.org/), lisensi
  **CC BY-SA 4.0**; data turunan bagian itu berlisensi sama. Halaman dan
  revid per kata tercatat di patch referensi-kosong naik-inti 2026-12-29
  dan sidecar perbaikan7 pitch-mungkin.json 2026-12-30.
- Data pitch accent pengisi tambahan (31 kata perbaikan 7) berasal dari
  **NAIST-jdic v0.1.3** (jpreprocess/naist-jdic), lisensi **BSD-3-Clause**:
  Copyright (c) 2009 Nara Institute of Science and Technology;
  (c) 2011-2017 The UniDic Consortium; (c) 2008-2016 Nagoya Institute
  of Technology. Redistribution and use in source and binary forms,
  with or without modification, are permitted provided the copyright
  notice, conditions, and disclaimer are retained; neither the names
  of the copyright holders nor contributor names may be used to endorse
  derived products without prior written permission. Atribusi tampil di
  aplikasi/Space (Tentang / Sumber Data).

- Bacaan kun表外 (hyogai) 課・区・冗・繊・府・魅・翌・塔 berasal dari **Wiktionary** Inggris/Jepang (halaman kanji itu sendiri, bentuk kanji persis), lisensi **CC BY-SA 4.0**, field `kun` + `kun_status.jenis=hyogai` di `kanji.json` (bukan kun tabel常用漢字表); data turunan berlisensi sama. Contoh label popup radikal 几（つくえ）/辰（しんのたつ） dan `nama_radikal` 乙 （おつにょう） dari nama部首 tercatat KANJIDIC2 (EDRDG, CC BY-SA 4.0) di basis.
- Label popup kanji (`label_popup`, 528 kanji inti): fakta kata/bacaan pendek diverifikasi terhadap **Wiktionary/Wikipedia** (CC BY-SA 4.0, Wiktionary juga GFDL) dan contoh kata radikal dari **JMdict penuh** (EDRDG, CC BY-SA 4.0); gloss dirumuskan ulang, data turunan bagian Wiktionary berlisensi sama. Atribusi tampil di aplikasi/Space.
- Label bidang (`label_bidang`): 746 kata + 59 pola grammar berlabel kerja/bisnis/manajemen adalah label kurikulum orisinal Learn-Japanese (bukan data sumber eksternal, bukan paket/pool terpisah); tidak ada atribusi eksternal untuk label ini.
- Gloss Indonesia lanjutan arsip (7.197 entri) adalah sidecar terpisah di luar paket inti dan arsip keputusan tetap RyP; sidecar itu tidak ikut lisensi paket ini dan tidak masuk aplikasi/Space.

---

# Lampiran: Arphic Public License (teks utuh, tidak diubah)

ARPHIC PUBLIC LICENSE

Copyright (C) 1999 Arphic Technology Co., Ltd.
11Fl. No.168, Yung Chi Rd., Taipei, 110 Taiwan
All rights reserved except as specified below.

Everyone is permitted to copy and distribute verbatim copies of this license document, but changing it is forbidden.

Preamble

   The licenses for most software are designed to take away your freedom to share and change it. By contrast, the ARPHIC PUBLIC LICENSE specifically permits and encourages you to use this software, provided that you give the recipients all the rights that we gave you and make sure they can get the modifications of this software.

Legal Terms

0. Definitions:
   Throughout this License, "Font" means the TrueType fonts "AR PL Mingti2L Big5", "AR PL KaitiM Big5" (BIG-5 character set) and "AR PL SungtiL GB", "AR PL KaitiM GB" (GB character set) which are originally distributed by Arphic, and the derivatives of those fonts created through any modification including modifying glyph, reordering glyph, converting format, changing font name, or adding/deleting some characters in/from glyph table.

   "PL" means "Public License".

   "Copyright Holder" means whoever is named in the copyright or copyrights for the Font.

   "You" means the licensee, or person copying, redistributing or modifying the Font.

   "Freely Available" means that you have the freedom to copy or modify the Font as well as redistribute copies of the Font under the same conditions you received, not price. If you wish, you can charge for this service.

1. Copying & Distribution
   You may copy and distribute verbatim copies of this Font in any medium, without restriction, provided that you retain this license file (ARPHICPL.TXT) unaltered in all copies.

2. Modification
   You may otherwise modify your copy of this Font in any way, including modifying glyph, reordering glyph, converting format, changing font name, or adding/deleting some characters in/from glyph table, and copy and distribute such modifications under the terms of Section 1 above, provided that the following conditions are met:

   a) You must insert a prominent notice in each modified file stating how and when you changed that file.

   b) You must make such modifications Freely Available as a whole to all third parties under the terms of this License, such as by offering access to copy the modifications from a designated place, or distributing the modifications on a medium customarily used for software interchange.

   c) If the modified fonts normally reads commands interactively when run, you must cause it, when started running for such interactive use in the most ordinary way, to print or display an announcement including an appropriate copyright notice and a notice that there is no warranty (or else, saying that you provide a warranty) and that users may redistribute the Font under these conditions, and telling the user how to view a copy of this License.

   These requirements apply to the modified work as a whole. If identifiable sections of that work are not derived from the Font, and can be reasonably considered independent and separate works in themselves, then this License and its terms, do not apply to those sections when you distribute them as separate works. Therefore, mere aggregation of another work not based on the Font with the Font on a volume of a storage or distribution medium does not bring the other work under the scope of this License.

3. Condition Subsequent
   You may not copy, modify, sublicense, or distribute the Font except as expressly provided under this License. Any attempt otherwise to copy, modify, sublicense or distribute the Font will automatically retroactively void your rights under this License. However, parties who have received copies or rights from you under this License will keep their licenses valid so long as such parties remain in full compliance.

4. Acceptance
   You are not required to accept this License, since you have not signed it. However, nothing else grants you permission to copy, modify, sublicense or distribute the Font. These actions are prohibited by law if you do not accept this License. Therefore, by copying, modifying, sublicensing or distributing the Font, you indicate your acceptance of this License and all its terms and conditions.

5. Automatic Receipt
   Each time you redistribute the Font, the recipient automatically receives a license from the original licensor to copy, distribute or modify the Font subject to these terms and conditions. You may not impose any further restrictions on the recipients' exercise of the rights granted herein. You are not responsible for enforcing compliance by third parties to this License. 

6. Contradiction
   If, as a consequence of a court judgment or allegation of patent infringement or for any other reason (not limited to patent issues), conditions are imposed on you (whether by court order, agreement or otherwise) that contradict the conditions of this License, they do not excuse you from the conditions of this License. If you cannot distribute so as to satisfy simultaneously your obligations under this License and any other pertinent obligations, then as a consequence you may not distribute the Font at all. For example, if a patent license would not permit royalty-free redistribution of the Font by all those who receive copies directly or indirectly through you, then the only way you could satisfy both it and this License would be to refrain entirely from distribution of the Font.

   If any portion of this section is held invalid or unenforceable under any particular circumstance, the balance of the section is intended to apply and the section as a whole is intended to apply in other circumstances. 

7. NO WARRANTY
   BECAUSE THE FONT IS LICENSED FREE OF CHARGE, THERE IS NO WARRANTY FOR THE FONT, TO THE EXTENT PERMITTED BY APPLICABLE LAW. EXCEPT WHEN OTHERWISE STATED IN WRITING THE COPYRIGHT HOLDERS OR OTHER PARTIES PROVIDE THE FONT "AS IS" WITHOUT WARRANTY OF ANY KIND, EITHER EXPRESSED OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE. THE ENTIRE RISK AS TO THE QUALITY AND PERFORMANCE OF THE FONT IS WITH YOU. SHOULD THE FONT PROVE DEFECTIVE, YOU ASSUME THE COST OF ALL NECESSARY SERVICING, REPAIR OR CORRECTION.

8. DAMAGES WAIVER
   UNLESS REQUIRED BY APPLICABLE LAW OR AGREED TO IN WRITING, IN NO EVENT WILL ANY COPYRIGHTT HOLDERS, OR OTHER PARTIES WHO MAY COPY, MODIFY OR REDISTRIBUTE THE FONT AS PERMITTED ABOVE, BE LIABLE TO YOU FOR ANY DIRECT, INDIRECT, CONSEQUENTIAL, INCIDENTAL, SPECIAL OR EXEMPLARY DAMAGES ARISING OUT OF THE USE OR INABILITY TO USE THE FONT (INCLUDING BUT NOT LIMITED TO PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA OR PROFITS; OR BUSINESS INTERRUPTION), EVEN IF SUCH HOLDERS OR OTHER PARTIES HAVE BEEN ADVISED OF THE POSSIBILITY OF SUCH DAMAGES.
