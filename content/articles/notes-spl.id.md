---
title: "Notes SPL"
date: 2025-10-14T08:32:33+07:00
draft: false
---

## Representasi Pengetahuan dan Argumen

### 1. Representasi Pengetahuan

#### Pengertian

Representasi pengetahuan adalah teknik untuk menggambarkan **basis pengetahuan** dalam suatu skema atau diagram sehingga relasi antar data dapat dipahami.

Tujuan utamanya:

- Membantu **knowledge engineer** dalam memahami struktur pengetahuan.
- Menjadi dasar bagi sistem pakar untuk melakukan **inferensi** atau penalaran.

---

#### 1.1 Bentuk-bentuk Representasi Pengetahuan

Menurut Turban (2005), model representasi pengetahuan dapat berupa:

1. **Logika (Logic Representation)**
2. **Jaringan Semantik (Semantic Network)**
3. **Kaidah Produksi (Production Rules)**
4. **Bingkai, Skrip, List, dan Pohon (Frame, Script, List, Tree)**

---

### 2. Representasi Bentuk Logika

#### a. Logika Proposisional

Merepresentasikan pengetahuan menggunakan **proposisi**, yaitu kalimat yang bernilai **benar (T)** atau **salah (F)**.

Contoh:

> “Bujur sangkar memiliki empat sisi.” → proposisi bernilai benar.

Notasi:

- Jika $p$ adalah proposisi “Bujur sangkar memiliki empat sisi” maka nilai $p = T$.
    

Hubungan logika yang digunakan:

- **AND ($\land$)**
- **OR ($\lor$)**
- **NOT ($\neg$)**
- **Implikasi ($\rightarrow$)**
- **Ekuivalensi ($\leftrightarrow$)**

---

#### b. Logika Predikat

Digunakan untuk menganalisis struktur internal kalimat dengan **kuantor (quantifier)**:

- Universal: $\forall$ (“semua”)
- Eksistensial: $\exists$ (“beberapa”)

Contoh:

> “Semua pemain basket adalah tinggi”  
> Ditulis sebagai:  
> $\forall x (PemainBasket(x) \rightarrow Tinggi(x))$

---

#### c. Bentuk Silogisme

|Tipe|Kalimat|Representasi|
|---|---|---|
|A|Semua S adalah P|$(\forall x)(S(x) \rightarrow P(x))$|
|E|Tidak ada S adalah P|$(\forall x)(S(x) \rightarrow \neg P(x))$|
|I|Beberapa S adalah P|$(\exists x)(S(x) \land P(x))$|
|O|Beberapa S bukan P|$(\exists x)(S(x) \land \neg P(x))$|

---

#### 🧩 Studi Kasus Logika

**Kasus:**  
Premis 1: Semua kucing adalah pemanjat.  
Premis 2: Garfield adalah kucing.  
Kesimpulan: Garfield adalah pemanjat.

Representasi:

1. $\forall x (Cat(x) \rightarrow Climber(x))$
2. $Cat(Garfield)$
3. $\therefore Climber(Garfield)$

Hasil inferensi: **sahih (valid)**, karena bentuknya sesuai dengan _modus ponens_.

---

### 3. Jaringan Semantik (Semantic Network)

#### a. Pengertian

Struktur grafis yang terdiri atas:

- **Node (simpul):** objek atau konsep
- **Arc (busur):** relasi antar objek

Jenis relasi:

- **IS-A:** hubungan keanggotaan (“merupakan contoh dari”)
- **AKO (A Kind Of):** hubungan antar kelas (“termasuk jenis dari”)
- **HAS-A:** relasi kepemilikan
- **CAUSES:** hubungan sebab-akibat

#### b. Contoh Relasi

- `Pinguin IS-A Bird`
- `Bird AKO Animal`
- `Car HAS-A Engine`
- `Heat CAUSES Bubble`

---

#### 🧩 Studi Kasus Jaringan Semantik

**Kasus Diagnosa Penyakit Demam Berdarah (DBD)**

```
[Demam Berdarah] 
   IS-A [Penyakit Virus]
   CAUSES [Demam Tinggi]
   HAS-A [Gejala Bintik Merah]
   HAS-A [Nyeri Sendi]
```

Jika sistem bertanya **“Apa penyebab demam tinggi?”**, maka node **Demam Berdarah** akan diakses melalui hubungan **CAUSES**.

---

### 4. Kaidah Produksi (Production Rules)

Kaidah berbentuk pasangan **IF–THEN**:  
$$  
\text{IF Premis THEN Kesimpulan}  
$$

Contoh:

> IF hewan suka meloncat dan hidup di air serta darat  
> THEN hewan itu katak.

#### 🧩 Studi Kasus

**Diagnosis DBD:**

```
IF pasien mengalami demam tinggi dan bintik merah
THEN kemungkinan penyakit adalah demam berdarah
```

---

### 5. Bingkai (Frame) dan Skrip (Script)

#### a. Frame

Struktur data berbentuk kumpulan **slot (atribut)** yang menyimpan informasi tentang suatu objek.

Contoh Frame Pohon:

|Slot|Nilai|
|---|---|
|Spesialisasi dari|Tumbuhan|
|Jumlah batang|1|
|Jenis kulit|Halus|
|Bentuk daun|Berlekuk|

#### b. Script

Representasi urutan kejadian yang berulang (stereotipe).

Contoh:  
**Script “Makan di Restoran”**

- Kondisi: lapar
    
- Props: makanan, meja
    
- Roles: pelanggan, pelayan
    
- Scene: memesan → makan → membayar
    

---

### 6. List dan Tree

- **List:** urutan atau hierarki pengetahuan dalam bentuk linear.
    
- **Tree:** digunakan sebagai _decision tree_ atau _hierarchical structure_ untuk inferensi logis.
    

Contoh pohon keputusan sederhana:

```
Gejala demam tinggi?
│
├── Ya → Bintik merah?
│        ├── Ya → DBD
│        └── Tidak → Influenza
└── Tidak → Sembuh
```

---

## ⚖️ Catatan Materi Argumen

### 1. Pengertian Argumen

Argumen adalah deret proposisi dengan **premis** dan **konklusi**:  
$$  
p_1, p_2, \ldots, p_n \therefore q  
$$

Sebuah argumen **sahih (valid)** jika:  
$$  
(p_1 \land p_2 \land \ldots \land p_n) \rightarrow q  
$$  
adalah **tautologi** (selalu benar).

---

### 2. Hukum-hukum Logika (Aljabar Proposisi)

1. **Identitas:**  
    $p \lor F \equiv p$, $p \land T \equiv p$
    
2. **Negasi:**  
    $p \lor \neg p \equiv T$, $p \land \neg p \equiv F$
    
3. **De Morgan:**  
    $\neg(p \land q) \equiv \neg p \lor \neg q$  
    $\neg(p \lor q) \equiv \neg p \land \neg q$
    
4. **Distributif:**  
    $p \lor (q \land r) \equiv (p \lor q) \land (p \lor r)$
    

---

### 3. Bentuk Argumen Sahih (Valid)

|Bentuk|Struktur|Contoh|
|---|---|---|
|**Modus Ponens**|$p \rightarrow q$, $p$ → $\therefore q$|Jika hujan maka jalan basah. Hujan. Jadi, jalan basah.|
|**Modus Tollens**|$p \rightarrow q$, $\neg q$ → $\therefore \neg p$|Jika api menyala maka panas. Tidak panas → tidak ada api.|
|**Silogisme Disjungtif**|$p \lor q$, $\neg p$ → $\therefore q$|Aku belajar atau tidur. Aku tidak belajar → aku tidur.|
|**Simplifikasi**|$p \land q$ → $\therefore p$|Aku makan dan minum → aku makan.|
|**Penjumlahan**|$p$ → $\therefore p \lor q$|Aku datang → aku datang atau pergi.|

---

### 🧩 Studi Kasus Argumen

**Kasus 1 (Valid):**

> Jika air laut surut setelah gempa di laut, maka tsunami datang.  
> Air laut surut setelah gempa di laut.  
> Karena itu tsunami datang.

Bentuk:  
$$  
p \rightarrow q,\ p \therefore q  
$$  
→ **Modus Ponens**, valid.

---

**Kasus 2 (Tidak Valid):**

> Jika air laut surut setelah gempa di laut, maka tsunami datang.  
> Tsunami datang.  
> Jadi, air laut surut setelah gempa di laut.

Bentuk:  
$$  
p \rightarrow q,\ q \therefore p  
$$  
→ **Fallacy**, karena bukan tautologi.

---

## 📘 Ringkasan

|Konsep|Fokus|Contoh Representasi|
|---|---|---|
|Logika Proposisional|Hubungan antar proposisi|$p \rightarrow q$|
|Logika Predikat|Struktur internal kalimat|$\forall x (S(x) \rightarrow P(x))$|
|Jaringan Semantik|Relasi antar konsep|IS-A, HAS-A, CAUSES|
|Kaidah Produksi|IF–THEN|IF gejala THEN penyakit|
|Frame & Script|Struktur pengetahuan dan kejadian|Frame “Pohon”, Script “Makan di restoran”|
|Argumen Logika|Validasi penalaran|Modus ponens, tollens, dll|

---

## Sistem Berbasis Aturan (Rule-Based System)

### 🎯 Tujuan

Mahasiswa mampu:

- Menjelaskan representasi pengetahuan dalam bentuk **Rule-Based System**.
    
- Memahami **forward chaining** dan **backward chaining** sebagai metode inferensi.
    

---

### 📘 Konsep Dasar

Sistem berbasis aturan menggunakan **Modus Ponens**:

Jika

- Fakta $A$ benar, dan
    
- Aturan $(A \rightarrow B)$ benar,  
    maka dapat disimpulkan bahwa **$B$ benar**.
    

---

### ⚙️ Proses Penalaran (Reasoning)

- **Forward Chaining (Data-driven):**  
    Dimulai dari data/fakta menuju kesimpulan.
    
- **Backward Chaining (Goal-driven):**  
    Dimulai dari kesimpulan (goal), kemudian mencari fakta pendukung.
    

---

### 📚 Contoh Kasus 1: Identifikasi Binatang

#### Aturan:

1. IF menyusui = tidak AND kaki > 4 AND warna bulu = polos  
    THEN binatang = belalang
    
2. IF menyusui = ya AND kaki = 4 AND berdarah = panas  
    THEN kelas = mamalia
    
3. IF makanan = binatang THEN kategori = karnivora
    
4. IF makanan = tumbuhan THEN kategori = herbivora
    
5. IF kelas = mamalia AND warna bulu = berbintik AND tinggi > 80 cm  
    THEN binatang = harimau
    
6. IF kelas = mamalia AND warna bulu = polos AND tinggi > 80 cm  
    THEN binatang = kuda
    
7. IF kelas = mamalia AND kategori = herbivora AND warna bulu = bergaris AND tinggi > 80 cm  
    THEN binatang = zebra
    
8. IF kelas = mamalia AND kategori = karnivora AND warna bulu = polos/berbintik/bergaris AND tinggi < 80 cm  
    THEN binatang = kucing
    

---

### 🔄 Forward Reasoning

Langkah-langkah:

1. **Matching:** mencocokkan fakta dengan rule.
    
2. **Conflict Resolution:** memilih rule prioritas tertinggi.
    
3. **Execution:** menurunkan fakta baru.
    

#### Contoh:

Fakta awal:

```text
Menyusui = ya
Jumlah kaki = 4
Berdarah = panas
Warna bulu = berbintik
Tinggi = 20 cm
Makanan = binatang
```

Hasil inferensi:

1. Rule 2 aktif → kelas = mamalia
    
2. Rule 3 aktif → kategori = karnivora
    
3. Rule 8 aktif → binatang = kucing
    

**Kesimpulan:** Binatang = **kucing** 🐈

---

### 🔙 Backward Reasoning

Dimulai dari _goal_ (misal: binatang = ?), lalu sistem menelusuri rule yang dapat mencapai goal tersebut.

#### Langkah:

1. Tentukan goal → cari rule yang menghasilkan goal tersebut.
    
2. Jika premise tidak diketahui → sistem bertanya ke pengguna.
    
3. Update database fakta.
    
4. Jalankan rule jika semua premise terpenuhi.
    

#### Contoh:

Goal: Binatang = ?  
Fakta diperoleh melalui pertanyaan sistem:

```text
Menyusui = ya
Kaki = 4
Berdarah = panas
Kelas = mamalia
Warna bulu = berbintik
Tinggi = 20 cm
Kategori = karnivora
```

Hasil → Rule 8 terpenuhi → **Binatang = kucing**

---

### 🌊 Kasus 2: Flood Identification

Diberikan 10 parameter dan 18 aturan.  
Contoh aturan:

- $R_1:$ If month ∈ [May, Oct] → season = wet
    
- $R_6:$ If upstream = heavy → change = higher
    
- $R_{12}:$ If change = higher AND level = high AND rain = heavy  
    → flood = yes, evac = yes $(CF = 0.8)$
    

Misal input sensor:

```text
month = may
upstream = light
forecast = cloudy
height = 15
```

Hasil inferensi:

```text
season = wet
change = none
level = normal
rain = light
flood = no
evac = no
```

---

## 🧩 Konsep Frame

### 💡 Definisi

Menurut **Minsky**, _frame_ adalah jaringan dari **node** dan **relasi** yang menyimpan pengetahuan tentang objek.

Struktur hierarki:

- Level atas → atribut umum (selalu benar)
    
- Level bawah → terminal/slot berisi data spesifik
    

---

### 🧱 Struktur Frame

Frame terdiri dari:

- **Slot** → atribut atau properti objek
    
- **Subslot (facet)** → berisi detail tambahan:
    
    - `value`: nilai atribut
        
    - `default`: nilai bawaan
        
    - `range`: batas nilai
        
    - `if-added`: aksi jika nilai diisi
        
    - `if-needed`: aksi jika nilai belum ada
        

---

### 🏷️ Frame Class

Merepresentasikan karakteristik umum dari objek.

- **Properti statis:** tidak berubah (mis. warna, jumlah sayap)
    
- **Properti dinamis:** dapat berubah (mis. lapar, aktivitas)
    

#### Contoh Frame “Bird”

|Properti|Tipe|Nilai|
|---|---|---|
|Color|Statis|variatif|
|No. Wings|Statis|2|
|Hungry|Dinamis|unknown|
|Activity|Dinamis|flying / resting|

---

### 💻 Studi Kasus: Diagnosa Kerusakan Komputer

Frame “PC_Error”:

```text
Frame: PC_Error
Slot:
  - Symptom: komputer tidak menyala
  - Default Cause: kabel power longgar
  - If-Added: cek PSU, motherboard, atau RAM
  - If-Needed: panggil teknisi
```

Frame ini bisa dihubungkan ke subframe seperti:

- `Frame: PowerIssue`
    
- `Frame: BIOSFailure`
    

---

## 🎬 Konsep Script

### 🧠 Definisi

Dikembangkan oleh **Schank & Abelson (Yale University)**.  
Script menggambarkan **urutan stereotip peristiwa** dalam konteks tertentu.

> Jika _frame_ menggambarkan **objek**, maka _script_ menggambarkan **urutan kejadian**.

---

### ⚙️ Elemen Script

1. **Kondisi Masukan:** prasyarat peristiwa
    
2. **Properti:** objek yang digunakan
    
3. **Role:** pelaku yang terlibat
    
4. **Hasil:** kondisi setelah kejadian
    
5. **Track:** variasi kejadian
    
6. **Scene:** urutan peristiwa aktual
    

---

### 🌍 Keunggulan Script

- Representasi alami dari pengalaman umum.
    
- Dapat menebak kejadian yang tidak disebutkan (**predict unobserved events**).
    
- Menyusun cerita yang koheren dari potongan informasi.
    

---

### 💼 Studi Kasus: Script "Makan di Restoran"

|Elemen|Contoh|
|---|---|
|Kondisi Masukan|Pelanggan lapar dan memiliki uang|
|Role|Pelanggan, pelayan, kasir|
|Properti|Menu, meja, uang|
|Scene|Datang → Memesan → Makan → Membayar → Pergi|
|Hasil|Pelanggan kenyang, uang berkurang|
|Track|Self-service restaurant, fine dining, fast food|

---

### 🧩 Persamaan & Perbedaan

|Aspek|Frame|Script|
|---|---|---|
|Fokus|Objek|Peristiwa|
|Struktur|Slot dan Facet|Scene dan Role|
|Contoh|Frame: Bird|Script: Eating at Restaurant|

---

### ✍️ Aplikasi Modern

- Pemahaman teks & laporan berita
    
- Chatbot percakapan (misalnya skrip percakapan layanan pelanggan)
    
- Sistem antarmuka cerdas (intelligent interface)
    

---

## Catatan Materi: Kaidah Produksi

### 📘 Definisi

Kaidah produksi adalah bentuk representasi pengetahuan dalam sistem kecerdasan buatan (_Artificial Intelligence_), yang dinyatakan sebagai kumpulan aturan:

$$  
\text{IF [kondisi]} ; \text{THEN [aksi]}  
$$

Kaidah ini menjadi dasar sistem berbasis aturan (_rule-based system_) seperti _expert system_.

- **Kontrol sistem** berfungsi untuk menerjemahkan dan mengurutkan eksekusi kaidah.
    
- **Basis data** menyimpan fakta dan konteks yang dievaluasi oleh kaidah.
    

---

### ⚙️ Jenis Kaidah dalam AI

1. **Kaidah Pengetahuan (Declarative Rules)**  
    Menyatakan fakta dan hubungan antar-objek dalam domain masalah.  
    Contoh bentuk umum:  
    $$  
    \text{IF } A \text{ THEN } B  
    $$  
    Artinya: jika fakta $A$ benar, maka fakta $B$ juga benar.
    
2. **Kaidah Inferensi (Procedural Rules)**  
    Menjelaskan cara menyelesaikan masalah berdasarkan fakta yang ada.  
    Contoh bentuk umum:  
    $$  
    \text{IF } \text{data tidak tersedia} \text{ THEN } \text{minta input pengguna}  
    $$
    

Kaidah pengetahuan → **basis pengetahuan**  
Kaidah inferensi → **mesin inferensi**

---

### 💡 Contoh Penerapan Kaidah

#### Kaidah Pengetahuan (Contoh Dunia Nyata)

Konteks: Bisnis jual beli emas

|No|Kaidah|Notasi|
|---|---|---|
|1|IF konflik internasional dimulai THEN harga emas naik|$K_1: C \Rightarrow P_{\uparrow}$|
|2|IF tingkat inflasi menurun THEN harga emas turun|$K_2: I_{\downarrow} \Rightarrow P_{\downarrow}$|
|3|IF konflik > 7 hari AND lokasi = Timur Tengah THEN beli emas|$K_3: (C_{>7} \land L_{TM}) \Rightarrow A_{\text{beli}}$|

#### Kaidah Inferensi (Meta-Rule)

|No|Kaidah|Notasi|
|---|---|---|
|1|IF data dibutuhkan tidak tersedia THEN minta dari pengguna|$I_1: \neg D \Rightarrow R_u$|
|2|IF lebih dari satu kaidah aktif THEN nonaktifkan yang tidak menambah data baru|$I_2: (R_1, R_2, ...) \Rightarrow \neg R_i$|

---

### 📊 Kelebihan Kaidah Produksi

1. **Mudah dimengerti** — format _IF–THEN_ intuitif
    
2. **Inferensi dan penjelasan mudah ditelusuri**
    
3. **Modifikasi dan pemeliharaan sederhana**
    
4. **Dapat menangani ketidakpastian** dengan penambahan bobot kepercayaan:  
    $$  
    \text{IF } A \text{ THEN } B ; [CF = 0.8]  
    $$  
    di mana $CF$ adalah _certainty factor_.
    
5. **Modular dan independen**, setiap kaidah bisa berdiri sendiri.
    
6. **Pengetahuan intensif**, fokus pada isi pengetahuan, bukan pada kontrol program.
    

---

### ⚠️ Kekurangan Kaidah Produksi

1. Sistem kompleks membutuhkan ribuan aturan → sulit dikelola.
    
2. Waktu pencarian (_search space_) membesar → efisiensi menurun.
    
3. Kesulitan mengevaluasi konflik antar kaidah.
    
4. Inferensi bisa lambat jika aturan tidak dioptimalkan.
    

---

### 🧩 Ciri-Ciri Kaidah Produksi yang Baik

- **Expressive**: mudah mengekspresikan tindakan dalam kondisi tertentu.
    
- **Simple**: struktur IF–THEN seragam.
    
- **Modular**: mudah dihapus/diganti tanpa mengganggu sistem lain.
    
- **Modifiable**: mudah diperbarui sesuai pengetahuan baru.
    

---

## 🔍 Studi Kasus: Sistem Pakar Diagnosis Penyakit

### 📌 Deskripsi

Sebuah sistem pakar digunakan untuk mendiagnosis penyakit berdasarkan gejala pasien.

### 🧠 Basis Pengetahuan

|No|Kaidah|Notasi|
|---|---|---|
|1|IF demam tinggi AND batuk kering THEN kemungkinan influenza|$R_1: (D \land B) \Rightarrow P_{\text{flu}}$|
|2|IF sakit kepala AND nyeri otot THEN kemungkinan demam berdarah|$R_2: (H \land N) \Rightarrow P_{\text{DBD}}$|
|3|IF flu AND trombosit rendah THEN konfirmasi DBD|$R_3: (P_{\text{flu}} \land T_{\downarrow}) \Rightarrow P_{\text{DBD}}$|

### ⚙️ Proses Inferensi (Forward Chaining)

1. Fakta awal: pasien memiliki **demam tinggi ($D$)** dan **batuk kering ($B$)**.
    
2. Dari $R_1$, sistem menyimpulkan $P_{\text{flu}}$.
    
3. Jika ditemukan **trombosit rendah ($T_{\downarrow}$)**, maka dari $R_3$, sistem menyimpulkan $P_{\text{DBD}}$.
    

$$  
(D \land B) \Rightarrow P_{\text{flu}} \  
(P_{\text{flu}} \land T_{\downarrow}) \Rightarrow P_{\text{DBD}}  
$$

Hasil akhir inferensi: pasien **kemungkinan besar DBD**.

---

### 📈 Kesimpulan

- Representasi **kaidah produksi** memungkinkan sistem meniru penalaran manusia secara modular dan terstruktur.
    
- Dapat diimplementasikan dalam sistem pakar, game AI, dan sistem rekomendasi.
    
- Tantangannya adalah pada manajemen aturan dan efisiensi inferensi.
    

---

## 🧠 Pengertian Inferensi dalam Sistem Pakar

**Inferensi** adalah proses menghasilkan pengetahuan baru dari pengetahuan yang telah diketahui.  
Dalam sistem pakar, proses ini dijalankan oleh **Inference Engine** yang bekerja di atas **Knowledge Base**.

$$  
\text{Inference Engine} = f(\text{Knowledge Base}, \text{Fakta})  
$$

Hasilnya berupa **kesimpulan baru (konklusi)**.

---

## 💡 Jenis Penalaran (Reasoning)

|Jenis|Arah Penalaran|Contoh Logika|Contoh Kasus|
|---|---|---|---|
|**Deductive Reasoning**|Umum → Khusus|$A \to B$, $A$ benar ⇒ $B$ benar|Jika “hujan deras menyebabkan basah” dan “sedang hujan deras” → maka “akan basah”.|
|**Inductive Reasoning**|Khusus → Umum|Menggeneralisasi fakta|Monyet Ragunan dan Bogor makan pisang ⇒ semua monyet makan pisang.|
|**Abductive Reasoning**|Sebab mungkin|$A \to B$, $B$ benar ⇒ mungkin $A$ benar|Tanah basah ⇒ mungkin hujan.|
|**Analogical Reasoning**|Hubungan kesamaan|$A:B = C:D$|Struktur atom seperti tata surya.|
|**Common Sense Reasoning**|Berdasarkan pengalaman|Heuristik|Menyalakan lampu saat ruangan gelap tanpa berpikir panjang.|

---

## 🧩 Representasi Pengetahuan: Rule-Based System

Bentuk dasar aturan:  
$$  
\text{IF } \langle \text{antecedent} \rangle \text{ THEN } \langle \text{consequent} \rangle  
$$

Contoh:

```text
IF traffic_light = "red"
THEN action = "stop"
```

Aturan bisa mengandung lebih dari satu kondisi:  
$$  
\text{IF } A_1 \land A_2 \to B \quad \text{atau} \quad \text{IF } A_1 \lor A_2 \to B  
$$

---

## ⚙️ Struktur Sistem Pakar

1. **Knowledge Base (Basis Pengetahuan)**  
    → Berisi fakta dan aturan.
    
2. **Inference Engine (Mesin Inferensi)**  
    → Menjalankan aturan berdasarkan fakta.
    
3. **Working Memory**  
    → Tempat menyimpan fakta yang sedang diproses.
    
4. **User Interface**  
    → Antarmuka interaksi antara sistem dan pengguna.
    

Sistem ini menggunakan **siklus Match–Fire**:  
$$  
\text{Match (pencocokan fakta)} \to \text{Fire (jalankan rule)} \to \text{Update fakta}  
$$

---

## 🔁 Inferensi dengan Logika Formal

### a. **Modus Ponen**

$$  
(A \to B) \land A \Rightarrow B  
$$

**Contoh:**  
Jika udara cerah maka pergi ke pantai.  
Udara cerah → maka pergi ke pantai.

---

### b. **Resolusi**

Digunakan untuk membuktikan kebenaran proposisi dengan kontradiksi.  
Jika $(A \lor B)$ dan $(\neg B \lor C)$, maka resolventnya adalah $(A \lor C)$.

---

## 🔄 Jenis Mesin Inferensi

### a. Forward Chaining (Data-Driven Reasoning)

Mulai dari data/fakta awal → menuju kesimpulan.  
Cocok untuk **perencanaan, pemantauan, dan interpretasi**.

Algoritma:

1. Ambil fakta awal $F_0$.
    
2. Cari aturan dengan antecedent cocok dengan $F_0$.
    
3. Tambahkan consequent ke **Working Memory**.
    
4. Ulangi sampai tidak ada aturan yang dapat dijalankan.
    

**Rumus logika:**  
$$  
\forall R_i = (A_i \to B_i), \quad A_i \in F \Rightarrow B_i \text{ ditambahkan ke } F  
$$

---

### Contoh Kasus Forward Chaining: Pasar Obligasi

Aturan:

1. $R_1$: IF suku bunga turun THEN harga obligasi naik
    
2. $R_2$: IF suku bunga naik THEN harga obligasi turun
    
3. $R_4$: IF dolar naik THEN suku bunga turun
    
4. $R_5$: IF dolar turun THEN suku bunga naik
    
5. $R_6$: IF harga obligasi turun THEN beli obligasi
    

**Fakta awal:** dolar turun.  
**Inferensi:**  
$$  
\text{dolar turun} \Rightarrow \text{suku bunga naik} \Rightarrow \text{harga obligasi turun} \Rightarrow \text{beli obligasi}  
$$

---

### b. Backward Chaining (Goal-Driven Reasoning)

Mulai dari **goal (hipotesis)** → bekerja mundur mencari fakta pendukung.  
Cocok untuk **diagnosa dan sistem medis**.

Algoritma:

1. Tentukan tujuan $G$.
    
2. Cari rule dengan consequent = $G$.
    
3. Jadikan antecedent sebagai subgoal.
    
4. Ulangi hingga semua subgoal terbukti.
    

**Rumus logika:**  
$$  
G \Leftarrow (A_1 \land A_2 \land \dots \land A_n)  
$$

---

### Contoh Kasus Backward Chaining: Diagnosa Penyakit

Aturan:

1. IF demam tinggi THEN infeksi virus
    
2. IF bintik merah AND trombosit rendah THEN demam berdarah
    
3. IF infeksi virus AND bintik merah THEN kemungkinan demam berdarah
    

**Goal:** apakah pasien mengalami _demam berdarah_?  
Langkah:  
$$  
\text{Goal} = \text{demam berdarah} \Leftarrow (\text{bintik merah}, \text{trombosit rendah})  
$$  
Jika fakta ini benar, maka sistem menyimpulkan:  
$$  
\text{Demam Berdarah} = \text{True}  
$$

---

## 📚 Perbandingan Forward vs Backward Chaining

|Atribut|Forward Chaining|Backward Chaining|
|---|---|---|
|Dikenal sebagai|Data-driven|Goal-driven|
|Arah|Fakta → Kesimpulan|Kesimpulan → Fakta|
|Cocok untuk|Perencanaan, kendali, interpretasi|Diagnosis, debugging|
|Jenis pencarian|Breadth-first|Depth-first|
|Penentuan pencarian|Dari antecedent|Dari consequent|
|Contoh aplikasi|Sistem peramalan cuaca|Sistem medis, sistem hukum|

---

## 🧪 Studi Kasus Komparatif

### Kasus: Diagnosa Mobil Tidak Bisa Menyala

Aturan:

1. IF engine tidak berputar AND lampu mati THEN masalah = baterai
    
2. IF engine tidak berputar AND lampu menyala THEN masalah = starter
    
3. IF engine berputar AND ada bensin THEN masalah = busi
    

### a. Forward Chaining

Fakta awal:

```text
Lampu menyala
Engine tidak berputar
```

→ Rule 2 aktif → masalah = starter.

### b. Backward Chaining

Goal:

```text
Apakah masalahnya starter?
```

Sistem mencari rule yang punya THEN = starter (Rule 2), lalu memeriksa premisnya:  
“engine tidak berputar” dan “lampu menyala” → jika keduanya benar, goal terbukti.

---

## 🧠 Penjelasan (Explanation Facility)

Dalam backward chaining, sistem dapat menjawab dua pertanyaan:

- **WHY:** Mengapa sistem menanyakan suatu hal.  
    → Berdasarkan rule yang digunakan.
    
- **HOW:** Bagaimana sistem memperoleh hasil.  
    → Menunjukkan urutan rule yang dilalui.
    

Contoh dialog:

```text
User : WHY menanyakan "engine will turn over?"
System : Karena jika engine berputar dan mendapat bensin, maka masalah ada di busi.
```

---

## 🧭 Kapan Menggunakan Forward atau Backward?

|Situasi|Pilihan|
|---|---|
|Ingin menemukan berbagai kemungkinan dari data yang banyak|Forward Chaining|
|Ingin membuktikan hipotesis tertentu (diagnosa)|Backward Chaining|
|Sistem menghasilkan banyak kesimpulan dari sedikit data|Forward Chaining|
|Sistem hanya menguji sedikit hipotesis dari banyak data|Backward Chaining|

---

## 📘 Kesimpulan Akhir

- **Inferensi** adalah jantung sistem pakar.
    
- **Rule-Based System** bekerja dengan aturan IF–THEN.
    
- **Forward Chaining**: fakta → kesimpulan.
    
- **Backward Chaining**: kesimpulan → fakta.
    
- Kedua metode penting untuk **AI berbasis pengetahuan (Knowledge-Based AI)**.
    

---
