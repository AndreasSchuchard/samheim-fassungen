# Samheim Dokumente: signierte Fassungen

Hier liegen nur die Fassungen von Samheim Dokumente, wie jede Installation sie bekommt, mit Signatur. Kein Quelltext.

- `fassungen.json`: die neueste Fassung (Paket mit Prüfsumme und Größe, Image mit Digest), signiert in `fassungen.json.minisig`
- `samheim-dokumente-<fassung>.tgz`: das Paket für Debian, mit `.sha256` und `.minisig`
- `fassungen.pub`: der öffentliche Schlüssel (ID B827BA68D46B726A); jedes Paket bringt ihn selbst mit

Von Hand prüfen:

    minisign -Vm fassungen.json -p fassungen.pub

Das Image: `ghcr.io/andreasschuchard/samheim-dokumente:<fassung>` (Intel und ARM).
