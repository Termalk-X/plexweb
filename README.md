# PlexWeb

Ruang situs komunitas PleXity di https://plexweb.podu.dev/<nama>/

## Menerbitkan

```sh
export GITHUB_TOKEN=tokenmu
plexity terbitkan situs --plexweb namamu --ajukan
```

Pull request diperiksa otomatis oleh `.github/workflows/gabung-plexweb.yml`. Kalau lolos, langsung digabung.

## Aturan penggabungan otomatis

- Satu PR menambah tepat satu folder baru `<nama>/`; nama 1-40 huruf kecil, angka, atau tanda hubung, dan belum dipakai.
- Maksimal 200 berkas dan 5 MB.
- Jenis berkas: html, css, json, svg, txt, xml, md, webmanifest, png, jpg, gif, webp, ico.
- Berkas tanpa JavaScript: hanya `<script src="/plexity-runtime.js">` yang dibolehkan. Selain itu (skrip, `onclick`, `javascript:`, `<object>`, `<embed>`, iframe bukan https) ditinjau manual.

## Berkas di akar repo

`index.html`, `404.html`, `robots.txt`, `CNAME`, `.nojekyll`, dan `plexity-runtime.js` (dipakai situs yang dibangun dengan `--plexweb`). Folder situs ada di samping berkas-berkas ini.
