# AY.edu Content

Repository konten untuk platform **AY.edu**.

## Struktur

```text
courses/
  index.json
  <course-slug>/
    course.json
    content/
      *.md
    assets/
```

## Tambah mata kuliah baru

1. Buat folder `courses/<slug>/`.
2. Tambahkan `course.json`.
3. Tambahkan file materi `.md` di subfolder menu (mis. `materi/`).
4. Push ke GitHub. Workflow akan memperbarui `courses/index.json`.
