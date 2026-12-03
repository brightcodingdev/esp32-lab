# Explication détaillée du code ESP32 (Clignotement LED)

![Blink led with esp32](image.png)

Ce programme fait clignoter une LED branchée sur la broche **GPIO 27** de l'ESP32 toutes les $500\text{ ms}$ ($0,5\text{ s}$) tout en envoyant des messages d'état sur le moniteur série.

---

## Code complet

```cpp
int LED1 = 27;

void setup() {
  // put your setup code here, to run once:
  Serial.begin(115200);
  Serial.println("Hello, INSTINCT, I'm Mohamed IDBRAHIM, this is my first day with ESP32");
  pinMode(LED1, OUTPUT);
}

void loop() {
  digitalWrite(LED1, HIGH);
  Serial.println("Led ON");
  delay(500);
  digitalWrite(LED1, LOW);
  Serial.println("OFF");
  delay(500);
}
```

---

## 1. Déclaration globale

* `int LED1 = 27;` : Crée une variable entière nommée `LED1` et lui affecte la valeur `27`. Cela représente le numéro de broche GPIO utilisée pour la LED. Comme elle est placée hors des fonctions, elle est accessible partout dans le programme.

---

## 2. Section `void setup()` (Initialisation)

La fonction `setup()` s'exécute **une seule fois** au démarrage ou après un reset de l'ESP32.

* `// put your setup code here, to run once:` : Commentaire ignoré par le compilateur, servant d'indication pour l'utilisateur.
* `Serial.begin(115200);` : Démarre la communication série entre l'ESP32 et l'ordinateur à une vitesse de **$115200\text{ bauds}$** (bits par seconde). C'est la vitesse standard recommandée sur ESP32.
* `Serial.println("Hello, INSTINCT, I'm Mohamed IDBRAHIM, this is my first day with ESP32");` : Affiche ce texte suivi d'un retour à la ligne dans le moniteur série.
* `pinMode(LED1, OUTPUT);` : Configure la broche `27` (`LED1`) en mode **sortie** (`OUTPUT`) afin qu'elle puisse fournir un signal électrique pour commander la LED.

---

## 3. Section `void loop()` (Boucle principale)

La fonction `loop()` s'exécute **en continu** tant que l'ESP32 est alimenté.

* `digitalWrite(LED1, HIGH);` : Met la broche `27` à l'état **HAUT** (`HIGH`, soit environ $3,3\text{ V}$ sur un ESP32), ce qui allume la LED.
* `Serial.println("Led ON");` : Envoie le message `Led ON` sur le moniteur série avec un retour à la ligne.
* `delay(500);` : Met le programme en pause pendant **$500\text{ millisecondes}$** ($0,5\text{ s}$). La LED reste allumée pendant cette durée.
* `digitalWrite(LED1, LOW);` : Met la broche `27` à l'état **BAS** (`LOW`, soit $0\text{ V}$ / masse), ce qui éteint la LED.
* `Serial.println("OFF");` : Envoie le message `OFF` sur le moniteur série avec un retour à la ligne.
* `delay(500);` : Attend encore **$500\text{ millisecondes}$** avant que la boucle `loop()` ne recommence depuis le début.

---

## Remarques pratiques sur ESP32

* **Résistance de limitation :** Pensez toujours à placer une résistance en série avec la LED (souvent entre $220\ \Omega$ et $1\text{ k}\Omega$ selon la LED) pour limiter le courant sur le GPIO.
* **Vitesse du moniteur série :** Dans votre logiciel (Arduino IDE ou autre), réglez le débit du moniteur série sur **$115200$** pour lire le message de démarrage sans caractères illisibles.
* **Utilisation de `delay()` :** `delay()` bloque l'exécution du reste du code pendant la pause. Pour des projets plus complexes avec plusieurs tâches en parallèle, l'utilisation de `millis()` est préférable.