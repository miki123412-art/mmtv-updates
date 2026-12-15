# mmTV Updates

Hier holt die mmTV-App (ab 0.38.0) automatisch neue Versionen.

- `update.json`: aktuelle Version, signiert (ECDSA P-256). Die App prüft Signatur, SHA-256, Paketname und App-Zertifikat.
- `apk/`: die APK-Dateien.

Neue Version veröffentlichen: APK nach `apk/` legen, `update.json` mit `tools/make-update.sh` aus dem mmTV-Quellcode neu erzeugen, beides committen.
Der private Signaturschlüssel gehört niemals in dieses Repo.
