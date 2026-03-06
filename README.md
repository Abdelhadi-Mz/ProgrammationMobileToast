# HelloToast : Manipuler les Composants et les Evenements

Une application Android simple qui affiche un message Toast et incremente un compteur via deux boutons.

---

## Description

Cette application Android illustre les interactions de base entre l'utilisateur et l'interface :

- Afficher un **message Toast** au clic d'un bouton
- **Incrementer un compteur** affiche a l'ecran via un second bouton

---

## Objectif du Lab

Comprendre et mettre en pratique :
- La creation d'une interface XML Android
- La liaison entre les composants XML et le code Java
- La gestion des evenements (clics) avec `setOnClickListener()`

---

## Creation du Projet

1. Ouvrir **Android Studio**
2. Choisir **New Project** → **Empty Activity**
3. Nom du projet : `HelloToast`
4. Langage : **Java**
5. API minimum : **24 (Android 7.0)**

---

## Structure du Projet

```
app/
├── src/
│   └── main/
│       ├── java/
│       │   └── com.example.hellotoast/
│       │       └── MainActivity.java
│       └── res/
│           └── layout/
│               └── activity_main.xml
```

---

## Interface Utilisateur — `activity_main.xml`

L'interface est construite avec un `LinearLayout` vertical contenant :

| Composant | ID | Role |
|---|---|---|
| `TextView` | `text_count` | Affiche la valeur du compteur |
| `Button` | `button_toast` | Affiche un message Toast |
| `Button` | `button_count` | Incremente le compteur |

```xml
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:gravity="center"
    android:padding="16dp">

    <!-- Texte affichant la valeur du compteur -->
    <TextView
        android:id="@+id/text_count"
        android:text="0"
        android:textSize="36sp"
        android:layout_marginBottom="24dp" />

    <!-- Bouton pour afficher un Toast -->
    <Button
        android:id="@+id/button_toast"
        android:text="Afficher un message"
        android:layout_marginBottom="12dp" />

    <!-- Bouton pour incrementer le compteur -->
    <Button
        android:id="@+id/button_count"
        android:text="Incrementer le compteur" />
</LinearLayout>
```

---

## Logique Metier — `MainActivity.java`

```java
public class MainActivity extends AppCompatActivity {

    // Declaration d'une variable pour stocker la valeur du compteur
    private int count = 0;

    // Reference vers le composant TextView
    private TextView textCount;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        // Liaison des composants XML avec le code Java
        textCount = findViewById(R.id.text_count);
        Button buttonToast = findViewById(R.id.button_toast);
        Button buttonCount = findViewById(R.id.button_count);

        // Lorsque l'utilisateur clique sur "Afficher un message"
        buttonToast.setOnClickListener(v -> {
            Toast.makeText(this, "Bonjour !", Toast.LENGTH_SHORT).show();
        });

        // Lorsque l'utilisateur clique sur "Incrementer le compteur"
        buttonCount.setOnClickListener(v -> {
            count++;
            textCount.setText(String.valueOf(count));
        });
    }
}
```

---

## Concepts Cles

- **`onCreate()`** — methode appelee au demarrage de l'activite
- **`findViewById()`** — recupere un composant defini dans le fichier XML
- **`setOnClickListener()`** — ecoute et reagit au clic sur un bouton
- **`Toast.makeText(...).show()`** — affiche un petit message temporaire a l'ecran
- **`setText()`** — modifie dynamiquement le contenu d'un `TextView`

---

## Lancer le Projet

1. Cloner le depot :
   ```bash
   git clone https://github.com/votre-utilisateur/hello-toast.git
   ```
2. Ouvrir le projet dans **Android Studio**
3. Lancer sur un emulateur ou un appareil physique (API 24+)

---

## Technologies

![Android](https://img.shields.io/badge/Android-3DDC84?style=flat&logo=android&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![XML](https://img.shields.io/badge/XML-Layout-blue?style=flat)

---

## Resume

Ce premier exercice montre comment interagir avec des boutons et mettre a jour l'interface. Il constitue la base de toutes les applications Android.

---

## Licence

Ce projet est realise dans le cadre d'un laboratoire pedagogique.

---

## Screenshot


<img width="1196" height="911" alt="image" src="https://github.com/user-attachments/assets/30a3794f-7a4d-49d7-87d5-bd4486741bce" />
