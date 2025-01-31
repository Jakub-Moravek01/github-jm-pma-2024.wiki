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

# Vytvoření layoutu pro registraci uživatelů
Nyní vytvoříme XML layout pro RegisterActivity, kde budou obsaženy všechny potřebné elementy, jako EditText pro jméno, příjmení, email, uživatelské jméno, heslo, potvrzení hesla, Spinner pro výběr oblasti a tlačítko pro registraci.

`<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".RegisterActivity">

    <EditText
        android:id="@+id/etFirstName"
        android:layout_width="288dp"
        android:layout_height="wrap_content"
        android:layout_marginTop="72dp"
        android:hint="Jméno"
        android:padding="12dp"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintHorizontal_bias="0.495"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintWidth_percent="0.7" />

    <EditText
        android:id="@+id/etLastName"
        android:layout_width="288dp"
        android:layout_height="wrap_content"
        android:layout_marginTop="128dp"
        android:hint="Příjmení"
        android:padding="12dp"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@id/etFirstName"
        app:layout_constraintWidth_percent="0.7" />

    <EditText
        android:id="@+id/etUsername"
        android:layout_width="288dp"
        android:layout_height="wrap_content"
        android:layout_marginTop="8dp"
        android:hint="Uživatelské jméno"
        android:padding="12dp"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintHorizontal_bias="0.504"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@id/etLastName"
        app:layout_constraintWidth_percent="0.7" />

    <EditText
        android:id="@+id/etPassword"
        android:layout_width="288dp"
        android:layout_height="wrap_content"
        android:layout_marginTop="64dp"
        android:hint="Zadejte heslo"
        android:inputType="textPassword"
        android:padding="12dp"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintHorizontal_bias="0.504"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@id/etUsername"
        app:layout_constraintWidth_percent="0.7" />

    <EditText
        android:id="@+id/etConfirmPassword"
        android:layout_width="288dp"
        android:layout_height="wrap_content"
        android:layout_marginTop="8dp"
        android:hint="Potvrdit heslo"
        android:inputType="textPassword"
        android:padding="12dp"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintHorizontal_bias="0.504"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@id/etPassword"
        app:layout_constraintWidth_percent="0.7" />

    <EditText
        android:id="@+id/etEmail"
        android:layout_width="288dp"
        android:layout_height="wrap_content"
        android:layout_marginTop="8dp"
        android:hint="Email"
        android:inputType="textEmailAddress"
        android:padding="12dp"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintHorizontal_bias="0.495"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@id/etConfirmPassword"
        app:layout_constraintWidth_percent="0.7" />

    <Spinner
        android:id="@+id/spinnerArea"
        android:layout_width="288dp"
        android:layout_height="wrap_content"
        android:layout_marginTop="8dp"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintHorizontal_bias="0.504"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@id/etEmail"
        app:layout_constraintWidth_percent="0.7" />

    <Button
        android:id="@+id/btnRegister"
        android:layout_width="288dp"
        android:layout_height="wrap_content"
        android:layout_marginTop="8dp"
        android:padding="12dp"
        android:text="Registrovat"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@id/spinnerArea"
        app:layout_constraintWidth_percent="0.7" />

</androidx.constraintlayout.widget.ConstraintLayout>`

# Aktivita RegisterActivity
Vytvoříme novou Activity, kde budeme používat ViewBinding k přístupu k jednotlivým widgetům. S ViewBinding již nemusíme používat findViewById(), což znamená čistší a přehlednější kód.

`package com.example.knowledgemanagement

import android.content.Intent
import android.os.Bundle
import android.widget.ArrayAdapter
import android.widget.Toast
import androidx.appcompat.app.AppCompatActivity
import com.example.knowledgemanagement.databinding.ActivityRegisterBinding

class RegisterActivity : AppCompatActivity() {

    private lateinit var binding: ActivityRegisterBinding

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        binding = ActivityRegisterBinding.inflate(layoutInflater)
        setContentView(binding.root)

        // Nastavení Spinneru s možnostmi A, B, C
        val areas = arrayOf("A", "B", "C")
        val spinnerAdapter = ArrayAdapter(this, android.R.layout.simple_spinner_item, areas)
        spinnerAdapter.setDropDownViewResource(android.R.layout.simple_spinner_dropdown_item)
        binding.spinnerArea.adapter = spinnerAdapter

        // Tlačítko pro registraci
        binding.btnRegister.setOnClickListener {
            val firstName = binding.etFirstName.text.toString()
            val lastName = binding.etLastName.text.toString()
            val username = binding.etUsername.text.toString()
            val email = binding.etEmail.text.toString()
            val password = binding.etPassword.text.toString()
            val confirmPassword = binding.etConfirmPassword.text.toString()
            val area = binding.spinnerArea.selectedItem.toString()

            // Kontrola, zda jsou všechna pole vyplněná
            if (firstName.isEmpty() || lastName.isEmpty() || username.isEmpty() || 
                email.isEmpty() || password.isEmpty() || confirmPassword.isEmpty()) {
                Toast.makeText(this, "Vyplňte všechna pole", Toast.LENGTH_SHORT).show()
                return@setOnClickListener
            }

            // Kontrola, zda se hesla shodují
            if (password != confirmPassword) {
                Toast.makeText(this, "Hesla se neshodují", Toast.LENGTH_SHORT).show()
                return@setOnClickListener
            }

            // TODO: Zde můžeš přidat logiku pro uložení uživatele do databáze

            // Zobrazíme potvrzení o registraci
            Toast.makeText(this, "Registrace úspěšná pro $firstName $lastName", Toast.LENGTH_SHORT).show()

            // Přesměrování zpět na hlavní aktivitu
            val intent = Intent(this, MainActivity::class.java)
            startActivity(intent)
            finish() // Zavře aktuální aktivitu, aby uživatel nemohl jít zpět
        }
    }
}
`