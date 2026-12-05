XMS-Bingo V160 - Versi GitHub
==============================
CARA UPLOAD:
1. Buat repo baru di github.com, nama: xms-bingo, Public
2. Upload SEMUA isi folder ini (index.html, functions/, .github/)
   - Bisa via Upload files di website GitHub
   - Atau via git: git init, git add ., git commit -m V160, git push
3. Aktifkan Pages: Settings > Pages > Source: Deploy from a branch > Branch: main / (root) > Save
4. Link game: https://USERNAME-KAMU.github.io/xms-bingo/
5. Edit index.html, isi firebaseConfig dengan config project kamu, Commit.
6. Untuk auto-deploy Functions: Settings > Secrets > Actions > New secret FIREBASE_SERVICE_ACCOUNT = isi file JSON Service Account dari Firebase Console > Project settings > Service accounts
7. Ganti PROJECT_ID di .github/workflows/deploy.yml dengan projectId Firebase kamu (default: xms-bingo)

ADMIN LOGIN:
Username: admin
Password: admin12345
