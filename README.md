# Free Kick Blast — Legal (deployment copy)

Öffentliche Auslieferung der Rechtsdokumente über GitHub Pages:
https://duossam.github.io/freekick-blast-legal/

Diese Adresse steht im Play-Store-Eintrag und im AdMob-App-Profil, und das
Spiel verlinkt sie im Pause-Menü (`LEGAL_BASE_URL` in `src/state.js`).

## Nicht hier bearbeiten

Die Quelle liegt im Spiel-Repository unter `docs/legal/`. Dieses Repository
ist reine Auslieferung, weil das Spiel-Repo privat ist und GitHub Pages von
privaten Repos ein bezahltes Konto verlangt.

Änderungen also dort machen und mit

    bash tools/publish-legal.sh

herüberspielen. Wer direkt hier editiert, erzeugt genau den Zustand, den die
Trennung verhindern soll: zwei Fassungen, von denen die öffentlich sichtbare
die ungeprüfte ist.
