# Traversal pada Binary Tree

Traversal adalah proses mengunjungi seluruh node pada sebuah Binary Tree dengan urutan tertentu. Setiap node dikunjungi tepat satu kali hingga seluruh node dalam tree selesai diproses.

Terdapat tiga metode traversal yang paling umum:

1. Preorder Traversal
2. Inorder Traversal
3. Postorder Traversal

---

# Contoh Struktur Tree

```text
        A
       / \
      B   C
     / \   \
    D   E   F
```

---

# 1. Preorder Traversal

## Konsep

Pada metode Preorder, node akar (root) dikunjungi terlebih dahulu, kemudian subtree kiri, dan terakhir subtree kanan.

Urutan:

```text
Root → Left → Right
```

## Algoritma

```text
Algoritma PREORDER(Node)

1. Mulai.
2. Periksa apakah node saat ini kosong (NULL).
3. Jika node kosong:
      a. Hentikan proses pada node tersebut.
      b. Kembali ke node sebelumnya.
4. Jika node tidak kosong:
      a. Kunjungi atau tampilkan data pada node saat ini.
      b. Lakukan PREORDER pada anak kiri.
      c. Setelah seluruh subtree kiri selesai,
         lakukan PREORDER pada anak kanan.
5. Ulangi langkah tersebut hingga seluruh node selesai dikunjungi.
6. Selesai.
```

## Simulasi Traversal

```text
Mulai dari A

Kunjungi A
↓
Kunjungi B
↓
Kunjungi D
↓
Kembali ke B
↓
Kunjungi E
↓
Kembali ke A
↓
Kunjungi C
↓
Kunjungi F
```

## Hasil Traversal

```text
A → B → D → E → C → F
```

---

# 2. Inorder Traversal

## Konsep

Pada metode Inorder, subtree kiri dikunjungi terlebih dahulu, kemudian root, lalu subtree kanan.

Urutan:

```text
Left → Root → Right
```

## Algoritma

```text
Algoritma INORDER(Node)

1. Mulai.
2. Periksa apakah node saat ini kosong (NULL).
3. Jika node kosong:
      a. Hentikan proses pada node tersebut.
      b. Kembali ke node sebelumnya.
4. Jika node tidak kosong:
      a. Lakukan INORDER pada anak kiri.
      b. Setelah subtree kiri selesai,
         kunjungi atau tampilkan data node saat ini.
      c. Lakukan INORDER pada anak kanan.
5. Ulangi proses hingga seluruh node selesai dikunjungi.
6. Selesai.
```

## Simulasi Traversal

```text
Mulai dari A

Pergi ke kiri → B
Pergi ke kiri → D
Kunjungi D
↓
Kembali ke B
Kunjungi B
↓
Pergi ke kanan → E
Kunjungi E
↓
Kembali ke A
Kunjungi A
↓
Pergi ke kanan → C
Kunjungi C
↓
Pergi ke kanan → F
Kunjungi F
```

## Hasil Traversal

```text
D → B → E → A → C → F
```

---

# 3. Postorder Traversal

## Konsep

Pada metode Postorder, subtree kiri dikunjungi terlebih dahulu, kemudian subtree kanan, dan root dikunjungi terakhir.

Urutan:

```text
Left → Right → Root
```

## Algoritma

```text
Algoritma POSTORDER(Node)

1. Mulai.
2. Periksa apakah node saat ini kosong (NULL).
3. Jika node kosong:
      a. Hentikan proses pada node tersebut.
      b. Kembali ke node sebelumnya.
4. Jika node tidak kosong:
      a. Lakukan POSTORDER pada anak kiri.
      b. Setelah subtree kiri selesai,
         lakukan POSTORDER pada anak kanan.
      c. Setelah subtree kanan selesai,
         kunjungi atau tampilkan data node saat ini.
5. Ulangi langkah tersebut hingga seluruh node selesai diproses.
6. Selesai.
```

## Simulasi Traversal

```text
Mulai dari A

Pergi ke kiri → B
Pergi ke kiri → D
Kunjungi D
↓
Kembali ke B
Pergi ke kanan → E
Kunjungi E
↓
Kunjungi B
↓
Kembali ke A
Pergi ke kanan → C
Pergi ke kanan → F
Kunjungi F
↓
Kunjungi C
↓
Kunjungi A
```

## Hasil Traversal

```text
D → E → B → F → C → A
```

---

# Perbandingan Ketiga Traversal

| Metode | Urutan Kunjungan |
|---------|------------------|
| Preorder | Root → Left → Right |
| Inorder | Left → Root → Right |
| Postorder | Left → Right → Root |

---

# Hasil Traversal pada Tree Contoh

```text
Preorder  : A B D E C F
Inorder   : D B E A C F
Postorder : D E B F C A
```

## Cara Mengingat

```text
PREORDER
Root → Left → Right

INORDER
Left → Root → Right

POSTORDER
Left → Right → Root
```

Atau dapat diingat dengan posisi Root:

Preorder  = Root di awal

Inorder   = Root di tengah

Postorder = Root di akhir
