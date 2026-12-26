# FALNOK Android App — Setup Guide (Roman Hindi)

## Is version mein kya hai
- Purchase entry: farmer/supplier, rubber type, kg, rate, total.
- Sale entry: buyer/customer, rubber type, kg, rate, total.
- Stock: purchase kg minus sale kg.
- Profit/Loss: total sale minus estimated cost of sold quantity (average purchase rate).
- Customer ledger: sales se due banta hai; payment receive entry se due kam hota hai.
- Offline database: data phone par SQLite mein save hota hai.
- Manual backup/restore: JSON file export/import. Backup ko Drive ya kisi safe jagah par rakh sakte hain.

## APK banane ka aasaan cloud tareeqa (GitHub Actions)
1. GitHub account banayein/sign in karein: https://github.com
2. Naya **public ya private repository** banayein, naam `FALNOK` rakh sakte hain.
3. ZIP ko computer par extract karke project ki files repository mein upload karein. `.github/workflows/build-apk.yml` file bhi upload honi chahiye.
4. GitHub repository mein **Actions** tab kholein. `Build FALNOK APK` workflow select karke **Run workflow** dabayein. Main branch ka naam `main` hona chahiye.
5. Build complete hone par workflow run ke neeche **Artifacts** section mein `FALNOK-debug-APK` download karein.
6. Artifact ZIP extract karein; usmein `app-debug.apk` hoga. Phone par bhejkar install karein. Android aapse browser/file manager ke liye “Install unknown apps” permission maang sakta hai.

## Android Studio se APK
1. Android Studio install karein: https://developer.android.com/studio
2. ZIP extract karein aur Android Studio se `FALNOK_Android_Project` folder open karein.
3. JDK 17 aur Android SDK Platform 35 install/sync hone dein.
4. **Build > Build APK(s)** select karein. APK `app/build/outputs/apk/debug/app-debug.apk` mein aana chahiye.

## Backup kaise karein
App > Backup > Export Backup (JSON). File ko Google Drive ya safe folder mein save karein.
Naye phone par FALNOK install karein > Backup > Restore Backup (JSON) > file select karein.
Restore current entries replace karta hai; pehle current data ka backup bana lein.

## Important limitations
- Source project abhi is environment mein Android compiler se build/verify nahi kiya gaya.
- GitHub Actions workflow APK build karne ke liye included hai, lekin aapko project apne GitHub repository mein upload karke workflow chalana hoga.
- Backup manual hai; automatic cloud sync abhi nahi hai.
- Customer ledger sale amount ko credit sale maanta hai. Cash sale/payment ko ledger mein alag payment entry se settle karna hoga.
- Profit estimate average purchase rate par based hai. Latex drying yield, quality deductions, transport, labour, GST aur purchase/sale batch matching abhi advanced accounting ke roop mein included nahi hain.
- Production use se pehle test data se verify karein aur regular backup rakhein.

## APK cloud build (sirf Android mobile se)
1. GitHub app ya browser mein github.com par account banayein/sign in karein.
2. New repository `FALNOK` banayein.
3. ZIP extract karein. Project folder ke andar ki files/folders repository mein upload karein; `.github/workflows/build.yml` bhi zaroor upload ho.
4. Agar mobile upload screen `.github` hidden folder nahin dikhati, Chrome menu se Desktop site try karein.
5. Commit changes karein. `main` branch par push hone ke baad workflow run hoga.
6. Repository ke Actions tab > latest `Build FALNOK APK` run > Artifacts > `FALNOK-debug-APK` download karein.
7. Artifact ZIP ko Files app se extract karein, phir `app-debug.apk` tap karein. Zarurat par Install unknown apps permission allow karein, sirf apne GitHub build ke liye.
