# Git Hooks

Koleksi git hooks untuk menjaga kualitas kode dan konsistensi commit di proyek InvoiceFlow AI.

## Hooks yang Tersedia

| Hook | Trigger | Fungsi |
|---|---|---|
| `pre-commit` | Sebelum commit | ESLint (TS/JS), Ruff (Python), deteksi secrets |
| `commit-msg` | Saat menulis commit message | Validasi format Conventional Commits |
| `pre-push` | Sebelum push ke remote | TypeScript type check, unit tests |

## Instalasi

Jalankan script berikut dari root proyek untuk mengaktifkan semua hooks:

```bash
chmod +x git-hooks/*
git config core.hooksPath git-hooks
```

Atau install secara manual:

```bash
chmod +x git-hooks/pre-commit git-hooks/commit-msg git-hooks/pre-push
cp git-hooks/pre-commit .git/hooks/pre-commit
cp git-hooks/commit-msg .git/hooks/commit-msg
cp git-hooks/pre-push .git/hooks/pre-push
```

## Conventional Commits Format

Semua commit harus mengikuti format:

```
<type>(<scope>): <description>
```

**Types yang valid:**

| Type | Kapan digunakan |
|---|---|
| `feat` | Fitur baru |
| `fix` | Bug fix |
| `docs` | Perubahan dokumentasi |
| `style` | Formatting, tidak ada perubahan logika |
| `refactor` | Refactoring kode |
| `test` | Menambah atau memperbaiki tests |
| `chore` | Build process, dependency updates |
| `perf` | Peningkatan performa |
| `ci` | Perubahan CI/CD |
| `build` | Perubahan build system |
| `revert` | Revert commit sebelumnya |

**Contoh commit message yang valid:**

```
feat(ocr-service): add PaddleOCR fallback to AWS Textract
fix(auth-service): resolve JWT refresh token rotation bug
docs(readme): update getting started section
chore(deps): upgrade NestJS to v10.3
test(validation-engine): add property tests for math consistency
```

## Menonaktifkan Hook (Sementara)

```bash
# Skip pre-commit dan commit-msg
git commit --no-verify -m "your message"

# Skip pre-push
git push --no-verify
```

> Gunakan `--no-verify` hanya dalam kondisi darurat. Jangan jadikan kebiasaan.
