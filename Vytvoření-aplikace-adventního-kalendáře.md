# Založení projektu a příprava layoutu

Při zakládání aplikace zvolíme "Empty views Activity" a aplikaci pojmenujeme (v mém případě se aplikace bude jmenovat "MyApp016AdventniKalendar")

## activity_main.xml

V layoutu si připravíme textové pole, do kterého vložíme název naší aplikace (tento název je napsaný námi a nebere se podle názvu aplikace, který jsme zvolili na začátku), dále vytvoříme 2 tlačítka, jedno bude sloužit k otevření adventního kalendáře a druhé bude sloužit k zavření aplikace, a jako poslední přidáme textové pole, které bude vypisovat aktuální datum. Tyto prvky vhodně umístíme do aplikace.

**Kompletní kód layoutu:**

<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:padding="16dp"
    android:background="@color/white">

    <!-- Název aplikace v levém horním rohu -->
    <TextView
        android:id="@+id/tvAppTitle"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Adventní kalendář"
        android:textSize="24sp"
        android:textStyle="bold"
        android:textColor="@color/black"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        android:layout_marginTop="16dp"
        android:layout_marginStart="16dp"/>

    <!-- Výpis dnešního data v levém dolním rohu -->
    <TextView
        android:id="@+id/tvCurrentDate"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text=""
        android:textSize="18sp"
        android:textColor="@color/black"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        android:layout_marginBottom="16dp"
        android:layout_marginStart="16dp"/>

    <!-- Layout pro tlačítka vedle sebe -->
    <LinearLayout
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:orientation="horizontal"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent">

        <!-- Otevření kalendáře -->
        <Button
            android:id="@+id/btnOpenCalendar"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Otevřít kalendář"
            android:textSize="16sp"
            android:layout_marginEnd="8dp"
            android:backgroundTint="@color/green"
            android:textColor="@color/white"/>

        <!-- Zavření aplikace -->
        <Button
            android:id="@+id/btnExitApp"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Zavřít aplikaci"
            android:textSize="16sp"
            android:backgroundTint="@color/red"
            android:textColor="@color/white"/>

    </LinearLayout>
</androidx.constraintlayout.widget.ConstraintLayout>


Poznámka: Barvy tlačítek mohou být libovolné, pokud však chcete využít mých barev, je nutné přidat do "res -> values -> colors.xml" tyto 2 řádky:
`<color name="green">#8BC34A</color> <color name="red">#F44336</color>`

## MainActivity.kt

Nyní se vrhneme na tvorbu samotné MainActivity, která zobrazí aktuální datum a obsahuje naše dvě tlačítka:

**Otevřít kalendář:** Spustí novou aktivitu nazvanou AdventniKalendar.

**Ukončit aplikaci:** Zavře všechny aktivity a ukončí aplikaci.

Použijeme View Binding pro jednodušší přístup k prvkům UI a SimpleDateFormat pro zobrazení aktuálního data.

**Kompletní kód:**

`package com.example.myapp016adventnikalendar

import android.content.Intent
import android.os.Bundle
import androidx.appcompat.app.AppCompatActivity
import com.example.myapp016adventnikalendar.databinding.ActivityMainBinding
import java.text.SimpleDateFormat
import java.util.*

class MainActivity : AppCompatActivity() {

    private lateinit var binding: ActivityMainBinding

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        // Inicializace bindingu
        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)

        // Nastavení aktuálního data
        val currentDate = SimpleDateFormat("d. MMMM yyyy", Locale.getDefault()).format(Date())
        binding.tvCurrentDate.text = "Datum: $currentDate"

        // Nastavení akcí na tlačítka
        binding.btnOpenCalendar.setOnClickListener {
            // Otevře AdventniKalendar aktivitu
            val intent = Intent(this, AdventniKalendar::class.java)
            startActivity(intent)
        }

        binding.btnExitApp.setOnClickListener {
            finishAffinity() // Zavře všechny aktivity a skutečně ukončí aplikaci
        }

    }
}`

**Inicializace View Bindingu:** `binding = ActivityMainBinding.inflate(layoutInflater)`
`setContentView(binding.root)`
Zajišťuje propojení layoutu XML s kódem v Kotlinu.

**Zobrazení aktuálního data:** `val currentDate = SimpleDateFormat("d. MMMM yyyy", Locale.getDefault()).format(Date())`
`binding.tvCurrentDate.text = "Datum: $currentDate"`
Používá SimpleDateFormat k vygenerování formátovaného data a nastaví ho do TextView.

**Spuštění jiné aktivity:** `val intent = Intent(this, AdventniKalendar::class.java)`
`startActivity(intent)`
Po kliknutí na tlačítko se spustí nová aktivita AdventniKalendar.

**Ukončení aplikace:** `finishAffinity()`
Zavře všechny aktivity a ukončí aplikaci.

## activity_adventni_kalendar.xml

Tento layout vytváří grafickou strukturu pro adventní kalendář. Obsahuje GridLayout s 24 poli, které budou reprezentovat jednotlivé dny, a tlačítko pro návrat zpět na hlavní obrazovku aplikace.

### Hlavní komponenty:
* GridLayout: Obsahuje 24 buněk uspořádaných do 4 sloupců a 6 řádků.
* Tlačítko Zpět: Slouží k návratu na hlavní obrazovku aplikace.

**Kompletní kód:**

`<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/main"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".AdventniKalendar">

    <!-- GridLayout pro 24 dny -->
    <android.widget.GridLayout
        android:id="@+id/gridLayout"
        android:layout_width="0dp"
        android:layout_height="0dp"
        android:columnCount="4"
        android:rowCount="6"
        android:layout_margin="16dp"
        android:orientation="horizontal"
        android:stretchMode="columnWidth"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintBottom_toTopOf="@+id/btnBack"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent">
    </android.widget.GridLayout>

    <!-- Tlačítko pro návrat na MainActivity -->
    <Button
        android:id="@+id/btnBack"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Zpět"
        android:layout_marginBottom="32dp"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent" />

</androidx.constraintlayout.widget.ConstraintLayout>`


**GridLayout pro 24 dnů adventního kalendáře:**
`<android.widget.GridLayout
    android:id="@+id/gridLayout"
    android:layout_width="0dp"
    android:layout_height="0dp"
    android:columnCount="4"
    android:rowCount="6"
    android:layout_margin="16dp"
    android:orientation="horizontal"
    android:stretchMode="columnWidth"
    app:layout_constraintTop_toTopOf="parent"
    app:layout_constraintBottom_toTopOf="@+id/btnBack"
    app:layout_constraintStart_toStartOf="parent"
    app:layout_constraintEnd_toEndOf="parent" />`

**Tlačítko pro návrat na hlavní obrazovku:**
`<Button
    android:id="@+id/btnBack"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="Zpět"
    android:layout_marginBottom="32dp"
    app:layout_constraintBottom_toBottomOf="parent"
    app:layout_constraintStart_toStartOf="parent"
    app:layout_constraintEnd_toEndOf="parent" />`

## AdventniKalendar.kt

* Tato aktivita AdventniKalendar generuje 24 tlačítek, která reprezentují jednotlivé dny v adventním kalendáři. Po kliknutí na tlačítko se zobrazí toast zpráva s informací o zvoleném dni.
* Aplikace obsahuje také tlačítko zpět, které umožňuje návrat na hlavní obrazovku (MainActivity).


**Kompletní kód:**
`package com.example.myapp016adventnikalendar

import android.content.Intent
import android.os.Bundle
import android.util.TypedValue
import android.widget.Button
import android.widget.GridLayout
import android.widget.Toast
import androidx.appcompat.app.AppCompatActivity
import com.example.myapp016adventnikalendar.databinding.ActivityAdventniKalendarBinding
import com.example.myapp016adventnikalendar.databinding.ActivityMainBinding

class AdventniKalendar : AppCompatActivity() {
    private lateinit var binding: ActivityAdventniKalendarBinding

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        // Inicializace bindingu
        binding = ActivityAdventniKalendarBinding.inflate(layoutInflater)
        setContentView(binding.root)

        // Generování 24 tlačítek pro jednotlivé dny
        for (i in 1..24) {
            val button = Button(this).apply {
                text = i.toString()  // Text odpovídá dni v kalendáři
                setTextSize(TypedValue.COMPLEX_UNIT_SP, 18f)
                setPadding(16, 16, 16, 16)
            }

            // Přidání tlačítka do GridLayoutu
            val params = GridLayout.LayoutParams().apply {
                width = 0  // Umožní roztáhnout na šířku sloupce
                height = GridLayout.LayoutParams.WRAP_CONTENT
                rowSpec = GridLayout.spec(GridLayout.UNDEFINED, 1f) // Flexibilní řádky
                columnSpec = GridLayout.spec(GridLayout.UNDEFINED, 1f) // Flexibilní sloupce
            }
            button.layoutParams = params

            // Přidání tlačítka do GridLayout
            binding.gridLayout.addView(button)

            // Nastavení akcí pro tlačítka
            button.setOnClickListener {
                // Zobrazení toastu s číslem okénka
                Toast.makeText(
                    this,
                    "Otevřel jsi okénko: $i",
                    Toast.LENGTH_SHORT
                ).show()
            }
        }

        // Nastavení tlačítka pro návrat na MainActivity
        binding.btnBack.setOnClickListener {
            val intent = Intent(this, MainActivity::class.java)
            startActivity(intent)
            finish() // Zavře aktuální aktivitu
        }
    }
}`

**Generování 24 tlačítek:** `for (i in 1..24) {
    val button = Button(this).apply {
        text = i.toString()
        setTextSize(TypedValue.COMPLEX_UNIT_SP, 18f)
        setPadding(16, 16, 16, 16)
    }`
* Dynamicky vytvoří tlačítka s čísly odpovídajícími dnům kalendáře.

**Nastavení tlačítek v GridLayout:** `val params = GridLayout.LayoutParams().apply {
    width = 0
    height = GridLayout.LayoutParams.WRAP_CONTENT
    rowSpec = GridLayout.spec(GridLayout.UNDEFINED, 1f)
    columnSpec = GridLayout.spec(GridLayout.UNDEFINED, 1f)
}`
* Používá flexibilní rozložení s rovnoměrným roztažením tlačítek.

**Interakce s tlačítky (zobrazení toast zprávy):** `button.setOnClickListener {
    Toast.makeText(this, "Otevřel jsi okénko: $i", Toast.LENGTH_SHORT).show()
}`
* Po kliknutí na tlačítko zobrazí zprávu s číslem dne.

**Tlačítko pro návrat na hlavní aktivitu:** `binding.btnBack.setOnClickListener {
    val intent = Intent(this, MainActivity::class.java)
    startActivity(intent)
    finish()
}`
* Přepne uživatele zpět na hlavní obrazovku a zavře aktuální aktivitu.


