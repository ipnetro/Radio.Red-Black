# Actualizarea versiunii pentru updater

Aplicația Radio Ip-NeT citește versiunea disponibilă din:

`https://update.ip-net.ro/version.json`

Fișierul `version.json` din repository este pregătit pentru versiunea **1.1.47** și codul **1001047**. Acest lucru nu confirmă ce versiune este servită acum de endpoint-ul public; serverul de actualizări este administrat separat și trebuie verificat după încărcare.

Fișierul [version.json](version.json) din acest director conține valorile pentru versiunea **1.1.47**. După publicarea APK-ului, încarcă-l pe serverul care găzduiește `update.ip-net.ro`, înlocuind fișierul `version.json`, apoi verifică URL-ul public și asigură-te că afișează 1.1.47 / 1001047.

`apkUrl` folosește linkul permanent către APK-ul ultimului GitHub Release. La următoarea versiune, actualizează `latestVersion`, `versionCode` și `message` și publică Release-ul înainte de a înlocui acest fișier.
