# RUNNER QUEST – instalace

## Co aplikace umí
- Ruční zápis data, vzdálenosti, tempa a pocitu z běhu.
- XP, levely, hodnosti a 8 achievementů.
- Ukládání v tomto zařízení přes localStorage.
- Export a import JSON zálohy.
- Offline cache po prvním načtení přes service worker.

## Bezplatné zveřejnění přes GitHub Pages
1. Přihlas se na https://github.com/ a vytvoř nový veřejný repozitář, např. `runner-quest`.
2. Nahraj do kořene repozitáře všechny čtyři soubory: `index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`.
3. V repozitáři otevři Settings → Pages.
4. V části Build and deployment zvol Deploy from a branch, branch `main`, folder `/ (root)` a Save.
5. Po zveřejnění otevři adresu `https://TVUJ-UCET.github.io/runner-quest/`.

## Přidání na iPhone
1. Otevři zveřejněnou adresu v Safari.
2. Klepni na Sdílet → Přidat na plochu.
3. Zapni „Otevřít jako webovou aplikaci“ a klepni na Přidat.

## Důležité k datům
Záznamy jsou uloženy lokálně v Safari/webové aplikaci na tomto zařízení a v tomto webovém původu. Nejsou automaticky synchronizovány s jiným telefonem. Vymazání dat webu nebo ztráta zařízení může záznamy odstranit; pravidelně používej „Exportovat zálohu“ a soubor si ulož do iCloudu/Files. Import zálohy nahradí současnou historii.

GitHub Pages hosting statického webu je pro tento osobní projekt dostupný zdarma. Repozitář je veřejný, proto do něj neukládej žádné osobní běžecké záznamy – ty se ukládají pouze v prohlížeči.
