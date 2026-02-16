 (cd "$(git rev-parse --show-toplevel)" && git apply --3way <<'EOF' 
diff --git a/README.md b/README.md
index 727522172abeaba6b124bc069658e796c1e6709b..eecffcd48b015507e55a675e041aceb2fd9af97c 100644
--- a/README.md
+++ b/README.md
@@ -1 +1,33 @@
-# Ai
\ No newline at end of file
+# AI Plus (Kotlin + C++)
+
+Kevyt Android-sovellus, jossa on:
+- Kotlin-käyttöliittymä.
+- C++:lla tehty natiivi "AI-vastaaja" (JNI).
+- Yksinkertainen muistikerros, joka oppii käyttäjän syötteitä ajon aikana.
+- Androidin TextToSpeech-vastaus ääneen.
+
+## Käynnistys
+
+1. Avaa projekti Android Studiossa.
+2. Anna Gradlen synkata.
+3. Käynnistä emulaattorilla tai puhelimella.
+
+## Rakenne
+
+- `app/src/main/java/com/example/aiplus/MainActivity.kt`: UI + syöte + TTS.
+- `app/src/main/java/com/example/aiplus/LearningMemory.kt`: kevyt oppiva muisti.
+- `app/src/main/java/com/example/aiplus/NativeAi.kt`: JNI-silta Kotlinista C++:aan.
+- `app/src/main/cpp/native-lib.cpp`: C++-vastelogiikka.
+
+## GitHub-julkaisu
+
+Voit julkaista tämän GitHubiin näin:
+
+```bash
+git init
+git add .
+git commit -m "Initial AI Plus Android app"
+git branch -M main
+git remote add origin https://github.com/<oma-käyttäjä>/<repo>.git
+git push -u origin main
+```
 
EOF
)# Ai
