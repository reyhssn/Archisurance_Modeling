Model *Enterprise Architecture* untuk studi kasus **ArchiSurance** (perusahaan asuransi fiktif) yang dibuat dengan **[Archi](https://www.archimatetool.com/)** menggunakan notasi **ArchiMate**. Model ini disimpan dalam format *folder* (satu file XML per elemen), sehingga lebih mudah dilacak perubahannya di Git.

> Nama model: `Test` · Versi format Archi: `5.0.0`

## Daftar Isi

- [Gambaran Umum](#gambaran-umum)
- [Struktur Repositori](#struktur-repositori)
- [Isi Model](#isi-model)
- [Diagram](#diagram)
- [Cara Membuka Model](#cara-membuka-model)
- [Catatan Penggunaan](#catatan-penggunaan)

## Gambaran Umum

Repositori ini memodelkan arsitektur ArchiSurance, perusahaan asuransi hasil penggabungan tiga perusahaan (PRO-FIT, Home & Away, dan LegallyYours), dengan pembagian unit bisnis sebagai berikut:

- **Front Office**
- **Auto Back Office**
- **Homeowner's & Travel Back Office**
- **Legal Expense Back Office**
- **Shared Service Center**

Susunan diagramnya mengikuti fase-fase **TOGAF ADM**: *Preliminary* (prinsip), *Vision*, *Baseline*, *Target*, dan *Gap Analysis*.

## Struktur Repositori

```
Test_Archisurance/
└── model/
    ├── folder.xml                 # Metadata model (nama, versi)
    ├── strategy/                  # Layer strategi (kosong)
    ├── motivation/                # Stakeholder, driver, goal, principle, requirement, assessment
    ├── business/                  # Aktor, role, fungsi, proses, event, service bisnis
    ├── application/               # Komponen & layanan aplikasi
    ├── technology/                # Node, device, artifact, jaringan
    ├── implementation_migration/  # Layer implementasi & migrasi (kosong)
    ├── other/                     # Grouping, location, junction
    ├── relations/                 # Seluruh relasi antar elemen
    └── diagrams/                  # Diagram ArchiMate, dikelompokkan per fase
```

## Isi Model

Jumlah file XML per folder (di luar `folder.xml`):

| Layer / Folder | Jumlah elemen | Isi utama |
|---|---:|---|
| Motivation | 35 | 2 Stakeholder, 2 Driver, 3 Goal, 17 Principle, 7 Requirement, 4 Assessment |
| Business | 60 | 15 Actor, 2 Role, 22 Function, 14 Process, 4 Event, serta Service, Interface, dan Object |
| Application | 24 | 18 Application Component, 6 Application Service |
| Technology | 29 | 11 Node, 4 Device, 4 Communication Network, 10 Artifact |
| Other | 11 | 5 Grouping, 5 Location, 1 Junction |
| Relations | 221 | Flow, Assignment, Association, Triggering, Aggregation, Realization, Composition, Serving, Access |
| Diagrams | 16 | Lihat bagian [Diagram](#diagram) |

### Motivation

- **Stakeholder:** Board, Customer
- **Driver:** Customer Satisfaction, Profit
- **Goal:** Reduction of Maintenance Cost, Reduce Manual Works, Importance of Data Consistency
- **Assessment:** Inaccurate Customer Data, High Maintenance Cost, High Personnel Cost, High Overhead Cost
- **Principle:** Security, Interoperability, Data Quality and Consistency, Business Continuity, Service Orientation, Scalability and Flexibility, dan lainnya
- **Requirement:** dukungan *policy administration*, *financial transaction*, pengelolaan data CRM terpusat, dan *shared back office application* untuk semua produk asuransi

### Business

- **Proses utama:** Handle Claim (Register, Accept, Valuate, Pay), Issue New Policy (Capture Information, Underwrite Risk, Accept Policy, Produce Policy), Investigation, Validate, Notify Additional Stakeholders
- **Fungsi bisnis:** Claims, Claim Handling, Claim Administration, Underwriting, Actuarial, Finance, Investment Management, Marketing, Customer Relations, Document Processing
- **Event:** Request for Insurance Received, Claim Received, Claim Rejected

### Application

Aplikasi seperti **Web Portal**, **Call Center Application**, **General CRM System**, **Legal Expense CRM System**, **Document Management System**, **Home & Away Policy Administration**, **Home & Away Financial Application**, **Auto Insurance Application**, **ArchiSurance Backoffice Suite**, **Legal Expense Back-Office System**, serta beberapa aplikasi lama seperti P-ADMIN, P-CONFIG, AUTO-U, VERSA-CLAIM, dan BRIMS.

Layanan aplikasi: Policy Administration Service, Financial Service, CRM Data Access, Scanning, dan Printing.

### Technology

Server dan klaster (mis. *FO web hosting server*, *Document management server*, *ArchiSurance general-purpose server cluster*, *Legal Expense general-purpose server*), jaringan (**PRO-FIT LAN**, **Home & Away LAN**, **ArchiSurance WAN**), serta artifact untuk tiap aplikasi.

## Diagram

Diagram berada di `model/diagrams/`, dikelompokkan per fase:

| Folder | Diagram |
|---|---|
| **Preliminary** | 05 Business Principles · 13 Application Principle · 14 Data Principle · 15 Technology Principles |
| **Vision Architecture** | 16 Vision Architecture · 17 Vision Architecture |
| **Baseline** | 01 Organization Decomposition · 02 Functional Decomposition · 03 Process Flow Diagram · 08 Application Communication Diagram · 09 Technology Architecture |
| **Target** | 18 Business Architecture · 19 Application Architecture · 21 Technology Architecture |
| **Gap Analysis** | 20 Application Architecture · 22 Technology Architecture |

## Cara Membuka Model

1. Pasang **Archi** dari <https://www.archimatetool.com/download/>.
2. Clone repositori ini:
   ```bash
   git clone https://github.com/reyhssn/Test_Archisurance.git
   ```
3. Buka Archi, lalu impor model. Karena modelnya berformat folder, gunakan **File → Open Model…** dan pilih folder `model/`.
   Jika Archi hanya menerima file `.archimate`, gunakan plugin **coArchi** (kolaborasi berbasis Git) untuk membuka model dari repositori ini.
4. Buka folder **Views** di *Model Tree* untuk melihat diagram.

> Peringatan: untuk mengedit model, gunakan Archi/coArchi dan hindari mengubah file XML secara manual. ID antar-elemen saling terkait dan mudah rusak jika diedit tangan.

## Catatan Penggunaan

- Beberapa elemen ber-nama sama atau berakhiran `(copy)`, karena model dipakai ulang di beberapa diagram atau fase.
- Layer *Strategy* dan *Implementation & Migration* belum terisi.
- Repositori ini berisi satu *commit* awal dan belum memiliki lisensi. Tambahkan file `LICENSE` jika ingin dibagikan secara terbuka.

## Referensi

- [Archi — ArchiMate Modelling Tool](https://www.archimatetool.com/)
- [ArchiMate Specification — The Open Group](https://pubs.opengroup.org/architecture/archimate3-doc/)
- [TOGAF Standard — The Open Group](https://www.opengroup.org/togaf)
