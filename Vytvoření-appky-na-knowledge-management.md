# Založení základního layoutu
* Prvním prvkem na obrazovce je textová zpráva uvítání:

`<TextView
    android:id="@+id/tvWelcome"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="Vítejte v aplikace knowledge managementu"
    android:textSize="20sp"
    android:textStyle="bold"
    android:layout_marginTop="50dp"
    app:layout_constraintTop_toTopOf="parent"
    app:layout_constraintStart_toStartOf="parent"
    app:layout_constraintEnd_toEndOf="parent" />`

android:id="@+id/tvWelcome": Identifikátor pro TextView, abychom se na něj později mohli odkazovat.
android:text="Vítejte v aplikace knowledge managementu": Text, který se zobrazí uživateli.
android:textSize="20sp" a android:textStyle="bold": Nastavení velikosti textu a tučného písma.
android:layout_marginTop="50dp": Přidání odsazení od horního okraje obrazovky pro lepší umístění.
app:layout_constraintTop_toTopOf="parent": Umístění textu na horní okraj layoutu.

**Přidání textových polí pro uživatelské jméno a heslo**
* Dalšími prvky jsou dvě textová pole (EditText) pro uživatelské jméno a heslo.

`<EditText
    android:id="@+id/etUsername"
    android:layout_width="0dp"
    android:layout_height="wrap_content"
    android:hint="Uživatelské jméno"
    android:padding="12dp"
    android:layout_marginTop="20dp"
    app:layout_constraintWidth_percent="0.7"
    app:layout_constraintTop_toBottomOf="@id/tvWelcome"
    app:layout_constraintStart_toStartOf="parent"
    app:layout_constraintEnd_toEndOf="parent"
    app:layout_constraintVertical_bias="0.3" />`

android:layout_width="0dp" a app:layout_constraintWidth_percent="0.7": Nastavení šířky pole na 70% šířky obrazovky.
android:hint="Uživatelské jméno": Text, který se zobrazí, když pole není vyplněné.
Podobně je přidáno Heslo pole, které obsahuje atribut android:inputType="textPassword" pro skrytí zadaného textu.

**Přidání tlačítek pro přihlášení a registraci**
* Dvě tlačítka pro registraci a přihlášení jsou umístěná pod textovými poli.

`<Button
    android:id="@+id/btnRegister"
    android:layout_width="0dp"
    android:layout_height="wrap_content"
    android:text="Registrovat"
    android:padding="12dp"
    app:layout_constraintWidth_percent="0.3"
    app:layout_constraintTop_toBottomOf="@id/etPassword"
    app:layout_constraintStart_toStartOf="parent"
    app:layout_constraintEnd_toStartOf="@id/btnLogin"
    android:layout_marginTop="24dp"/>`

Tlačítka mají podobné vlastnosti, ale jsou zarovnána vedle sebe.

**Kompletní kód tohoto layoutu:**

`<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/main"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">

    <!-- Vítejte text -->
    <TextView
        android:id="@+id/tvWelcome"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Vítejte v aplikace knowledge managementu"
        android:textSize="20sp"
        android:textStyle="bold"
        android:layout_marginTop="50dp"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent" />

    <!-- Uživatelské jméno -->
    <EditText
        android:id="@+id/etUsername"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:hint="Uživatelské jméno"
        android:padding="12dp"
        android:layout_marginTop="20dp"
        app:layout_constraintWidth_percent="0.7"
        app:layout_constraintTop_toBottomOf="@id/tvWelcome"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintVertical_bias="0.3" />

    <!-- Heslo -->
    <EditText
        android:id="@+id/etPassword"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:hint="Heslo"
        android:inputType="textPassword"
        android:padding="12dp"
        app:layout_constraintWidth_percent="0.7"
        app:layout_constraintTop_toBottomOf="@id/etUsername"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        android:layout_marginTop="16dp"/>

    <!-- Registrovat tlačítko -->
    <Button
        android:id="@+id/btnRegister"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:text="Registrovat"
        android:padding="12dp"
        app:layout_constraintWidth_percent="0.3"
        app:layout_constraintTop_toBottomOf="@id/etPassword"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toStartOf="@id/btnLogin"
        android:layout_marginTop="24dp"/>

    <!-- Přihlásit tlačítko -->
    <Button
        android:id="@+id/btnLogin"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:text="Přihlásit"
        android:padding="12dp"
        app:layout_constraintWidth_percent="0.3"
        app:layout_constraintTop_toBottomOf="@id/etPassword"
        app:layout_constraintStart_toEndOf="@id/btnRegister"
        app:layout_constraintEnd_toEndOf="parent"
        android:layout_marginTop="24dp"/>

</androidx.constraintlayout.widget.ConstraintLayout>`

# Založení MainActivity
V této části vytváříme hlavní aktivitu, která se stará o zobrazení našeho layoutu. Využíváme View Binding, což je bezpečný způsob práce s UI prvky, který eliminuje chyby typu NullPointerException.

`class MainActivity : AppCompatActivity() {
    private lateinit var binding: ActivityMainBinding

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        // Inicializace View Binding
        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)
    }
}`
private lateinit var binding: ActivityMainBinding: Deklarace objektu pro View Binding.
binding = ActivityMainBinding.inflate(layoutInflater): Inicializace View Bindingu a připojení layoutu k aktivitě.
setContentView(binding.root): Nastavení kořenového prvku layoutu jako obsah aktivity.