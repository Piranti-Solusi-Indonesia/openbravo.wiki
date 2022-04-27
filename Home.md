# Daftar hadir training dan diskusi teknis

## Pelatihan
| Tanggal     | Peserta | Catatan |
| ----------- | ------- | ------- |
| 14-02-2022 start 11.30 WITA, break 13.30-14.30 WITA, end 18.00 WITA  | Jan, Wilbert, William   | ip server 206.189.145.0:8080 username: psiadmin password: Aqua12345Aqua alternative ip server fisik: http://202.59.169.83:8090/openbravo/  |

## Sesi telekonferensi diskusi teknis

### Minggu 1

| Tanggal     | Jam Mulai | Jam Selesai | Durasi | Peserta | Catatan |
| ----------- | ------- | ------- | ------- | ------- | ------- |
| 15-02-2022  | 14.15 WITA | 15.00 WITA | 45 min | wilbert, jan | <ul><li>Perhitungan nominal Pph21 menggunakan [modul penghitung pajak](https://gitlab.com/zaienaji/payroll).</li><li> Modul Pph21 belum termasuk csv untuk lapor pajak dan cetak SPT.</li><li> Informasi tambahan pada karyawan dibuat menggunakan attribute set.</li><li> Import data menggunakan [Pentaho Data Integration](pentaho-data-integration)</li><ul> |
| 16-02-2022  | 10.45 WITA   | 12.00 WITA   | 1 jam 15 min   | Punawarman, Wilbert   | Pengenalan apache superset   |

### Minggu 2

| Tanggal     | Jam Mulai | Jam Selesai | Durasi | Peserta | Catatan |
| ----------- | ------- | ------- | ------- | ------- | ------- |
| 13-04-2022  | 16.00 WITA | 17.00 WITA | 60 min | wilbert, jan | demo implementasi pph21 |
| 19-04-2022  | 16.00 WITA | 17.30 WITA | 90 min | wilbert, jan | demo implementasi pph21 |
| 27-04-2022  | 15.00 WITA   | 16.00 WITA   | 1 jam   | Wilbert   | pull repo dan compile   |
| <TBD>  | <TBD>   | <TBD>   | <TBD>   | <TBD>   | <TBD>   |

### Minggu 3

| Tanggal     | Jam Mulai | Jam Selesai | Durasi | Peserta | Catatan |
| ----------- | ------- | ------- | ------- | ------- | ------- |
| <TBD>  | <TBD>   | <TBD>   | <TBD>   | <TBD>   | <TBD>   |
| <TBD>  | <TBD>   | <TBD>   | <TBD>   | <TBD>   | <TBD>   |
| <TBD>  | <TBD>   | <TBD>   | <TBD>   | <TBD>   | <TBD>   |

### Minggu 4

| Tanggal     | Jam Mulai | Jam Selesai | Durasi | Peserta | Catatan |
| ----------- | ------- | ------- | ------- | ------- | ------- |
| <TBD>  | <TBD>   | <TBD>   | <TBD>   | <TBD>   | <TBD>   |
| <TBD>  | <TBD>   | <TBD>   | <TBD>   | <TBD>   | <TBD>   |
| <TBD>  | <TBD>   | <TBD>   | <TBD>   | <TBD>   | <TBD>   |


# Referensi untuk training pengembangan Openbravo

* [Application dictionary](https://www.dropbox.com/s/zmpq9lf9wya41iw/TT1_Chapter_07_Application_Dictionary.pdf?dl=0)
* [Reporting](https://www.dropbox.com/s/ghibt6teo4ft3v6/TT1_Chapter_08_Reporting.pdf?dl=0)
* [Alert and Widget](https://www.dropbox.com/s/y67obtsuxbf9tjw/TT1_Chapter_09_Other_Interesting_Topics.pdf?dl=0)
* [Advanced Application dictionary](https://www.dropbox.com/s/1jnhbpr5yti3ojg/05.%20TT2_Chapter_04_Advanced_AD.pdf?dl=0)
* [Java DAL Process](https://www.dropbox.com/s/gjjw64mxtegvx4s/07.%20TT2_Chapter_06_Java_Processes_DAL.pdf?dl=0)
* [Callout](https://www.dropbox.com/s/a8g2myueobq8r1x/08.%20TT2_Chapter_07_Callouts.pdf?dl=0)
* [Evend Handler](https://www.dropbox.com/s/qx3vezqk3r0w8p6/09.%20TT2_Chapter_08_Event_Handlers.pdf?dl=0)
* [Background process](https://www.dropbox.com/s/57n510otuasfkd4/10.%20TT2_Chapter_09_Background_Processes.pdf?dl=0)
* [Web service](https://www.dropbox.com/s/rebndzmqvpaq65u/11.%20TT2_Chapter_10_Webservices.pdf?dl=0)
* [Navigation and toolbar](https://www.dropbox.com/s/6ic2ev6wr2maaax/12.%20TT2_Chapter_11_Toolbar_and_Navigation_Bar.pdf?dl=0)
* [Manual view](https://www.dropbox.com/s/5se1l5zrrd55lg3/13.%20TT2_Chapter_12_Manual_View.pdf?dl=0)

# Aplikasi external pendukung Openbravo
* [Pentaho Data Integration](pentaho-data-integration)
* [Apache superset](Reporting-menggunakan-Apache-Superset)

# Link-link menarik untuk pengembangan Openbravo
* [Mengirim email menggunakan custom java code](http://wiki.openbravo.com/wiki/How_to_send_emails_on_events). Wiki page ini menunjukkan cara membuat business event handler yang bisa mengirim email. Namun demikian, konsep yang sama bisa diterapkan untuk artefak yang lain, misalnya DAL based process yang bisa berupa button atau background process.

# HRIS module from Zaien

* [exported - old](https://www.dropbox.com/s/7519ozby451t22q/org.wirabumi.hris-1.0.48.obx?dl=0)
* [zipped - new](https://www.dropbox.com/s/cfuy66gpvgspvh9/hris-module.zip?dl=0)