# Turquaz Resurrected

[![Build](https://github.com/mioe-tr/Turquaz-Resurrected/actions/workflows/standalone-resurrected.yml/badge.svg)](https://github.com/mioe-tr/Turquaz-Resurrected/actions/workflows/standalone-resurrected.yml)

Revival of **Turquaz Financial Accounting**, an open-source accounting
application from Türkiye. The original project was registered on
SourceForge on 1 May 2003 and developed through 2010. This repository
keeps that source and packages it so it builds again.

Maintainer: **İbrahim Uslu**.

License: **GNU GPL version 3** ([LICENSE](LICENSE)). The original files
say "GPL version 2 or any later version", which permits this. Original
copyright headers are unchanged. See [NOTICE](NOTICE).

---

## English

### What Turquaz is

Turquaz is a Java desktop accounting application: chart of accounts,
journal, general ledger, trial balance, current accounts, cash, bank,
cheques, inventory, invoices, orders, and delivery notes, with Turkish
and English message bundles.

It is one of the earliest open-source accounting applications written in
Türkiye. Development was hosted on SourceForge
(<https://sourceforge.net/projects/turquaz/>), registered 1 May 2003. On
15 October 2003 it took first place in IBM Türk's Linux Başarı Ödülleri
(the second year of that university contest). Contemporary reports name
the team as Önsel Armağan, Hüseyin Ergün, and Murat Kumaç of Sabancı
University. CVS development continued until 2010; the commit names and
counts are in the Turkish section below.

### What "Resurrected" adds

The application code is still the original Java. The resurrection is the
outer layer that makes a current machine able to build and start it:

- A Docker build (JDK 8 for the original sources, JDK 17 for the small
  SWT compatibility stubs).
- Eclipse SWT 3.131 and the JFace 3.14 line, in place of the 2005 SWT
  that shipped with the program.
- Hibernate 3.6.10 and HSQLDB 2.7.2, in place of Hibernate 3.0.3 and
  HSQLDB 1.7.3, which do not start on a modern JVM.
- A bundled Eclipse Temurin JRE 17, so a person running a package does
  not install Java first.
- Packages for five targets: Linux x86_64, Linux aarch64, Windows
  x86_64, macOS Intel, and macOS Apple Silicon.
- The original 0.8 Beta 4 chart of accounts and menus, loaded on first
  launch, plus the SQL views the account-plan screen needs.

Patches that the old source needs (class loader, paths, Base64, menu
permissions, seed import) are applied by `docker/build.sh` to a copy of
the tree. The files committed from CVS stay as the original authors left
them.

### Install and run

Download a package from the
[latest release](https://github.com/mioe-tr/Turquaz-Resurrected/releases),
or build it yourself (Docker required):

```bash
git clone https://github.com/mioe-tr/Turquaz-Resurrected.git
cd Turquaz-Resurrected
docker build -t turquaz-legacy-build docker/
docker run --rm -v "$PWD":/src:ro -v "$PWD/dist":/out turquaz-legacy-build
```

`dist/` then contains:

| Target | File |
|--------|------|
| Linux x86_64 | `turquaz-standalone-resurrected-linux.tar.gz` |
| Linux aarch64 | `turquaz-standalone-resurrected-linux-aarch64.tar.gz` |
| Windows x86_64 | `turquaz-standalone-resurrected-windows.zip` |
| macOS Intel | `turquaz-standalone-resurrected-macos.tar.gz` |
| macOS Apple Silicon | `turquaz-standalone-resurrected-macos-aarch64.tar.gz` |

Linux and macOS:

```bash
tar -xzf turquaz-standalone-resurrected-linux.tar.gz
cd turquaz-standalone
./turquaz.sh
```

Windows: unzip the archive and run `turquaz.bat`.

The first launch creates `database/` and loads the original 0.8 Beta 4
seed. The seeded login is user `admin`, password `admin`. Change it
before putting real books in the database. The database is embedded
HSQLDB, one user at a time, which is how the standalone edition worked.

To build a subset: `-e TARGETS=linux,windows`.

### Status

The default branch is this packaged revival, not a rewrite. GitHub
Actions builds the five packages when `main` changes and when a
`standalone-v*` tag is pushed. A green build means the packages were
produced, including the bundled JRE. It does not start the SWT window.

Known limits, tracked as issues:

- Menu permission checks are turned off in the build so every menu is
  visible. The original permission seed is not loaded.
- PDF and spreadsheet reports still use the 2005 JasperReports, iText,
  and Apache POI jars. Some reports fail.
- `lib/` still contains libraries from that era, including log4j 1.2.8.
- There is no automated test that the window opens.
- GİB e-Arşiv / e-invoice support is an open pull request. It is not in
  the packages on `main`, and it is not ready to send a real invoice.

### Roadmap

The near-term work is to make this desktop build trustworthy: restore
real permissions, replace the report stack, retire the oldest libraries,
and add a test that does more than compile. A separate modern rewrite
(new UI, new server) is not what `main` is. e-Arşiv stays off `main`
until the provider calls are checked against the integrators' own
documentation and secrets are not stored in clear text.

Development uses AI coding assistants. The maintainer reviews what is
merged. Details are in [CONTRIBUTING.md](CONTRIBUTING.md).

---

## Türkçe

Turquaz Financial Accounting Software (2003–2010) için arşiv ve diriliş
deposu. Türkiye'de yazılmış ilk açık kaynak ön muhasebe yazılımlarından
birini modern bir derleme zinciriyle yeniden çalışır hâle getirme ve
tarihi koruma projesi.

Orijinal kod CVS'den Git'e dönüştürüldü. SourceForge sürüm paketleri
`releases/` altında duruyor. `main` dalı, orijinal Java kaynak kodunu
modern SWT 3.131, Hibernate 3.6, HSQLDB 2.7 ve gömülü Java 17 ile
paketleyen diriliş ağacıdır.

### Hemen çalıştırmak

Yayımlanmış paketi [Releases](https://github.com/mioe-tr/Turquaz-Resurrected/releases)
sayfasından indirin, ya da Docker ile kendiniz üretin:

```bash
git clone https://github.com/mioe-tr/Turquaz-Resurrected.git
cd Turquaz-Resurrected
docker build -t turquaz-legacy-build docker/
docker run --rm -v "$PWD":/src:ro -v "$PWD/dist":/out turquaz-legacy-build
ls dist/
```

Her paket gömülü Temurin JRE 17 içerir. Harici Java kurulumu gerekmez.

Linux / macOS: arşivi açın, `turquaz-standalone` içine girin, `./turquaz.sh`.
Windows: zip'i açın, `turquaz.bat`.

İlk açılışta orijinal 0.8 Beta 4 tohum verisi yüklenir. Tohumdaki giriş
`admin` / `admin` şeklindedir; gerçek kayıt tutmadan önce değiştirin.

### Bu depoda ne var

Beş modül (Turquaz2, yaklaşık 2007–2010):

- `TurquazCommon/` — sabitler, i18n, RPC sözleşmeleri
- `TurquazServer/` — servlet ve servis eşlemesi
- `TurquazBusinessLogic/` — iş kuralları (Hibernate 3)
- `TurquazStandAlone/` — süreç içi Hibernate, ServiceCaller
- `TurquazClient/` — SWT istemcisi

Eski monolit (Turquaz1, 2004–2005): `Turquaz/`.

SourceForge Linux paketlerinin içeriği `releases/` altındadır
(0.4.2 alpha4, 2004-12-20, ile 0.8.1 Beta 5, 2006-05-06, arası). Gömülü
JRE'ler yer kaplamasın diye o arşivlere konmamıştır.

Derleme: `docker/Dockerfile`, `docker/build.sh`. Ayrıntı:
[`docker/README.md`](docker/README.md).

### Dal haritası

`main` bu çalışan paketin dalıdır. Aşağıdaki dallar CVS dönüşümünün
ayrı kopyalarıdır; tarih incelemesi için dururlar.

| Dal | İçerik |
|-----|--------|
| `main` | Diriliş: orijinal kaynak + Docker paketleme |
| [`legacy/standalone-resurrected`](../../tree/legacy/standalone-resurrected) | `main`'e alınmadan önceki diriliş dalı |
| [`legacy/sourceforge-releases`](../../tree/legacy/sourceforge-releases) | CVS içe aktarımı + beş SourceForge paketi |
| [`legacy/cvs-import`](../../tree/legacy/cvs-import) | Altı CVS modülünün birleşik tarihi, 1860 commit, 2004–2010 |
| [`legacy/cvs-Turquaz`](../../tree/legacy/cvs-Turquaz) | Eski monolit, 2004–2005 |
| [`legacy/cvs-TurquazCommon`](../../tree/legacy/cvs-TurquazCommon) | Common modülü |
| [`legacy/cvs-TurquazServer`](../../tree/legacy/cvs-TurquazServer) | Server modülü |
| [`legacy/cvs-TurquazBusinessLogic`](../../tree/legacy/cvs-TurquazBusinessLogic) | BusinessLogic modülü |
| [`legacy/cvs-TurquazStandAlone`](../../tree/legacy/cvs-TurquazStandAlone) | StandAlone modülü |
| [`legacy/cvs-TurquazClient`](../../tree/legacy/cvs-TurquazClient) | Client modülü |

### Orijinal geliştiriciler

2004–2010 CVS commit'lerinden çıkarılmış katkı dağılımı. Kod onların
eseridir. Diriliş tarafı derleme ve paketlemeyi bugünün makinelerinde
çalışır hâle getirir.

| Geliştirici | Commit | Aktif dönem |
|-------------|--------|-------------|
| **onsel** (Önsel Armağan) | 1038 | 2004-08 → 2005-06 |
| **cem** / **cemdayanik** (Cem Dayanık) | 1193 | 2004-10 → 2005-06 |
| **huseyin** / **huseyiner** (Hüseyin Ergün) | 346 | 2004-09 → 2010-01 |
| **ehad** | 10 | 2004-11 → 2004-12 |
| **erhanb** | 8 | 2005-04 |

2003 IBM Türk Linux Başarı Ödülleri duyurusunda Turquaz ekibi Önsel
Armağan, Hüseyin Ergün ve Murat Kumaç olarak geçer. Murat Kumaç bu CVS
içe aktarımında commit yazarı olarak görünmez.

SourceForge: <https://sourceforge.net/projects/turquaz/>

### Felsefe

Orijinal kaynak kodu en az değişiklikle koru. Dış katmanları (JRE, SWT,
paketleme, derleme araçları) bugüne taşı. Kod arkeolojisi ile çalışan
uygulama aynı depoda dursun.

### Lisans

Orijinal Turquaz dosyaları **GNU GPL sürüm 2 veya sonrası** der. Bu depo
**GNU GPL sürüm 3** ile dağıtılır. "veya sonrası" izni, o dosyaların
GPLv3 altında dağıtılmasına izin verir. Orijinal telif satırları
silinmez. Gerekçe: [NOTICE](NOTICE). Tam metin: [LICENSE](LICENSE).

Katkı için [CONTRIBUTING.md](CONTRIBUTING.md). Geliştirmede yapay zekâ
araçları kullanılır; neyin birleşeceğine bakıcı karar verir.
