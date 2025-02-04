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