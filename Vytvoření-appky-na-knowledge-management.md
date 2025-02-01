# Gradle
* Tento soubor build.gradle.kts se používá k definování konfigurace pro modul aplikace v Android Studiu, včetně verzí SDK, závislostí, a nastavení pro kompilaci. Obsahuje také konfigurace pro různé knihovny, jako je Room pro práci s databázemi a KSP pro zpracování kódu pomocí anotací.
* Je také nutné upravit i gradle, který operuje na úrovni projektu

Kompletní kódy:

## Gradle - projektová úroveň
`// Top-level build file where you can add configuration options common to all sub-projects/modules.
plugins {
    alias(libs.plugins.android.application) apply false
    alias(libs.plugins.kotlin.android) apply false
    id("com.google.devtools.ksp") version "1.9.24-1.0.20" apply false
}
`

## Gradle - aplikační úroveň
`plugins {
    alias(libs.plugins.android.application)
    alias(libs.plugins.kotlin.android)
    id("com.google.devtools.ksp")
}

android {
    namespace = "com.example.knowledgemanagement2"
    compileSdk = 35

    defaultConfig {
        applicationId = "com.example.knowledgemanagement2"
        minSdk = 24
        targetSdk = 34
        versionCode = 1
        versionName = "1.0"

        testInstrumentationRunner = "androidx.test.runner.AndroidJUnitRunner"
    }

    buildTypes {
        release {
            isMinifyEnabled = false
            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro"
            )
        }
    }
    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_1_8
        targetCompatibility = JavaVersion.VERSION_1_8
    }
    kotlinOptions {
        jvmTarget = "1.8"
    }
    viewBinding{
        enable = true
    }
}

dependencies {
    val room_version = "2.6.1"

    implementation("androidx.room:room-runtime:$room_version")
    implementation("androidx.room:room-ktx:$room_version")

    ksp("androidx.room:room-compiler:$room_version")

    implementation(libs.androidx.core.ktx)
    implementation(libs.androidx.appcompat)
    implementation(libs.material)
    implementation(libs.androidx.activity)
    implementation(libs.androidx.constraintlayout)
    testImplementation(libs.junit)
    androidTestImplementation(libs.androidx.junit)
    androidTestImplementation(libs.androidx.espresso.core)
}
`
# Layout pro přihlášení uživatele
## Přihlašovací obrazovka:

* TextView zobrazuje uvítací text.
* EditText pro uživatelské jméno a heslo.
* Button pro registraci a přihlášení (dohromady tvoří tlačítka pro interakci s uživatelem).
* ConstraintLayout je použit pro uspořádání těchto prvků s relativními constraints.

## Obrazovka pro správu poznámek:

* Button pro odhlášení.
* RecyclerView pro zobrazení seznamu poznámek.
* Button pro přidání nové poznámky.
* Layout využívá ConstraintLayout pro flexibilní rozložení komponent.

Kompletní kód:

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
        android:layout_marginTop="24dp"
        android:backgroundTint="@color/red"/>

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
        android:layout_marginTop="24dp"
        android:backgroundTint="@color/green"/>

</androidx.constraintlayout.widget.ConstraintLayout>

<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <!-- Tlačítko pro odhlášení -->
    <Button
        android:id="@+id/btnLogout"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Odhlásit"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        android:layout_margin="16dp"
        android:backgroundTint="@color/red"/>

    <!-- RecyclerView pro seznam poznámek -->
    <androidx.recyclerview.widget.RecyclerView
        android:id="@+id/rvNotes"
        android:layout_width="0dp"
        android:layout_height="0dp"
        android:layout_margin="16dp"
        app:layout_constraintTop_toBottomOf="@id/btnLogout"
        app:layout_constraintBottom_toTopOf="@id/btnAddNote"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent"/>

    <!-- Tlačítko pro přidání poznámky -->
    <Button
        android:id="@+id/btnAddNote"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Přidat poznámku"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        android:layout_marginBottom="16dp"
        android:backgroundTint="@color/green"/>
</androidx.constraintlayout.widget.ConstraintLayout>`

# Layout pro registraci uživatelů

* EditText pro jméno, příjmení, uživatelské jméno, email, heslo a potvrzení hesla.
* Spinner pro výběr oblasti.
* Button pro odeslání formuláře a registraci uživatele.
* ConstraintLayout slouží k uspořádání těchto prvků na obrazovce s použitím relativních závislostí (constraints).

Kompletní kód:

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
        app:layout_constraintTop_toTopOf="parent"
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
        app:layout_constraintTop_toBottomOf="@+id/etEmail"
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
        app:layout_constraintTop_toBottomOf="@+id/etEmail"
        app:layout_constraintWidth_percent="0.7" />

    <EditText
        android:id="@+id/etConfirmPassword"
        android:layout_width="288dp"
        android:layout_height="wrap_content"
        android:layout_marginTop="356dp"
        android:hint="Potvrdit heslo"
        android:inputType="textPassword"
        android:padding="12dp"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintWidth_percent="0.7" />

    <EditText
        android:id="@+id/etEmail"
        android:layout_width="288dp"
        android:layout_height="wrap_content"
        android:layout_marginTop="184dp"
        android:hint="Email"
        android:inputType="textEmailAddress"
        android:padding="12dp"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintHorizontal_bias="0.495"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintWidth_percent="0.7" />

    <Spinner
        android:id="@+id/spinnerArea"
        android:layout_width="297dp"
        android:layout_height="58dp"
        android:layout_marginTop="8dp"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintHorizontal_bias="0.504"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/etConfirmPassword"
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
        app:layout_constraintTop_toBottomOf="@+id/spinnerArea"
        app:layout_constraintWidth_percent="0.7" />


</androidx.constraintlayout.widget.ConstraintLayout>`

# Layout pro vytváření a upravování poznámek

* LinearLayout se používá k seřazení komponent ve vertikálním směru.
* EditText pro zadání názvu a popisu poznámky.
* Dvě tlačítka: jedno pro uložení poznámky a druhé pro zrušení.

Kompletní kód:

`<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="vertical"
    android:padding="16dp"
    android:background="@android:color/white">

    <EditText
        android:id="@+id/etNoteTitle"
        android:layout_width="383dp"
        android:layout_height="58dp"
        android:hint="Název poznámky"
        android:inputType="text" />

    <EditText
        android:id="@+id/etNoteDescription"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Popis poznámky"
        android:inputType="textMultiLine"
        android:minHeight="100dp"
        android:gravity="top"
        android:paddingTop="8dp"/>

    <Button
        android:id="@+id/btnSaveNote"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Uložit poznámku"
        android:layout_marginTop="10dp"/>

    <Button
        android:id="@+id/btnCancelNote"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Zrušit"
        android:layout_marginTop="5dp"/>

</LinearLayout>`

# Layout pro editaci a mazání poznámek

* CardView s kulatými rohy a lehkým stínem pro vizuálně oddělený prvek.
* TextView pro název poznámky, popis a autora poznámky.
* ImageView pro tlačítka pro úpravu a smazání poznámky umístěná v pravém horním rohu.

Kompletní kód:

`<?xml version="1.0" encoding="utf-8"?>
<androidx.cardview.widget.CardView
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:layout_margin="8dp"
    app:cardCornerRadius="8dp"
    app:cardElevation="4dp">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="vertical"
        android:padding="12dp">

        <TextView
            android:id="@+id/tvNoteTitle"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:textSize="18sp"
            android:textStyle="bold"/>

        <TextView
            android:id="@+id/tvNoteDescription"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:textSize="14sp"
            android:layout_marginTop="4dp"/>

        <TextView
            android:id="@+id/tvNoteCreatedBy"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:textSize="12sp"
            android:textColor="@android:color/darker_gray"
            android:layout_marginTop="4dp"/>

        <LinearLayout
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:orientation="horizontal"
            android:gravity="end"
            android:layout_marginTop="8dp">

            <ImageView
                android:id="@+id/btnEditNote"
                android:layout_width="32dp"
                android:layout_height="32dp"
                android:src="@android:drawable/ic_menu_edit"
                android:contentDescription="Upravit poznámku"
                android:padding="4dp"/>

            <ImageView
                android:id="@+id/btnDeleteNote"
                android:layout_width="32dp"
                android:layout_height="32dp"
                android:src="@android:drawable/ic_menu_delete"
                android:contentDescription="Smazat poznámku"
                android:padding="4dp"
                android:layout_marginStart="16dp"/>
        </LinearLayout>

    </LinearLayout>
</androidx.cardview.widget.CardView>`

# Definice room database

Tento kód definuje RoomDatabase pro aplikaci, která používá dvě tabulky: User a Note. Tato databáze poskytuje přístup k DAO (Data Access Objects), která umožňují manipulaci s těmito tabulkami.

* AppDatabase je abstraktní třída, která dědí z RoomDatabase a obsahuje definici dvou DAO: UserDao a NoteDao.
* Používá se singleton pattern pro zajištění, že databázová instance bude existovat pouze v jednom vlákně.
* getDatabase() je metoda pro získání instance databáze. Používá Room.databaseBuilder() k vytvoření databáze.
* fallbackToDestructiveMigration() zajistí, že pokud dojde k nekompatibilní změně schématu databáze (např. změna verze), databáze bude zničena a znovu vytvořena.

Kompletní kód:

`package com.example.knowledgemanagement2

import android.content.Context
import androidx.room.Database
import androidx.room.Room
import androidx.room.RoomDatabase

@Database(entities = [User::class, Note::class], version = 4)
abstract class AppDatabase : RoomDatabase() {
    abstract fun userDao(): UserDao
    abstract fun noteDao(): NoteDao

    companion object {
        @Volatile
        private var INSTANCE: AppDatabase? = null

        fun getDatabase(context: Context): AppDatabase {
            return INSTANCE ?: synchronized(this) {
                val instance = Room.databaseBuilder(
                    context.applicationContext,
                    AppDatabase::class.java,
                    "app_database"
                ).fallbackToDestructiveMigration().build()
                INSTANCE = instance
                instance
            }
        }
    }
}`

# Definice MainActivity

* onCreate() metoda inicializuje uživatelské rozhraní pomocí ViewBinding a připravuje databázi pomocí Room.
* Když uživatel klikne na tlačítko Přihlásit, zkontroluje se, zda jsou vyplněna obě pole (uživatelské jméno a heslo), a následně se ověří přihlašovací údaje.
* Pokud jsou údaje správné, přihlášený uživatel se uloží do SharedPreferences a je přesměrován na obrazovku poznámek (NoteActivity).
* ViewBinding je použito pro snadnou manipulaci s uživatelským rozhraním.
* lifecycleScope.launch spustí asynchronní úkol pro přístup k databázi, aby bylo možné prověřit, zda uživatel existuje a zda je heslo správné.
* Po úspěšném přihlášení se používají SharedPreferences pro uložení informací o uživatelském jménu a oblasti.
* Pokud jsou přihlašovací údaje nesprávné nebo nejsou vyplněná pole, zobrazí se uživateli chybová hláška prostřednictvím Toast.

Kompletní kód:

`package com.example.knowledgemanagement2

import android.content.Context
import android.content.Intent
import android.os.Bundle
import android.widget.Toast
import androidx.appcompat.app.AppCompatActivity
import androidx.lifecycle.lifecycleScope
import com.example.knowledgemanagement2.databinding.ActivityMainBinding
import kotlinx.coroutines.launch

class MainActivity : AppCompatActivity() {
    private lateinit var binding: ActivityMainBinding
    private lateinit var database: AppDatabase
    private lateinit var userDao: UserDao

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)

        database = AppDatabase.getDatabase(this)
        userDao = database.userDao()

        binding.btnRegister.setOnClickListener {
            val intent = Intent(this, RegisterActivity::class.java)
            startActivity(intent)
        }

        binding.btnLogin.setOnClickListener {
            val username = binding.etUsername.text.toString()
            val password = binding.etPassword.text.toString()

            if (username.isNotBlank() && password.isNotBlank()) {
                lifecycleScope.launch {
                    val user = userDao.getUserByUsername(username)

                    if (user != null && user.password == password) {
                        val sharedPreferences = getSharedPreferences("AppPrefs", Context.MODE_PRIVATE)
                        with(sharedPreferences.edit()) {
                            putString("USER_NAME", user.username)
                            putString("USER_AREA", user.area)
                            apply()
                        }

                        val intent = Intent(this@MainActivity, NoteActivity::class.java)
                        startActivity(intent)
                        finish()
                    } else {
                        runOnUiThread {
                            Toast.makeText(this@MainActivity, "Špatné přihlašovací údaje", Toast.LENGTH_SHORT).show()
                        }
                    }
                }
            } else {
                Toast.makeText(this, "Vyplňte všechna pole", Toast.LENGTH_SHORT).show()
            }
        }
    }
}`

# Entita Note

* @Entity označuje, že tato třída je entitou, která bude uložena v databázi.
* @PrimaryKey(autoGenerate = true) označuje, že sloupec id bude primární klíč, který se automaticky generuje při vytváření nové poznámky.
* title, description, createdBy, area jsou další sloupce tabulky pro uložení informací o poznámce, jako je název, popis, jméno autora a oblast.

Kompletní kód:

`package com.example.knowledgemanagement2

import androidx.room.Entity
import androidx.room.PrimaryKey

@Entity(tableName = "notes")
data class Note(
    @PrimaryKey(autoGenerate = true) val id: Int = 0,
    val title: String,
    val description: String,
    val createdBy: String,
    val area: String
)`

# NoteActivity

* loadNotes() načítá všechny poznámky pro konkrétní oblast, která je uložena ve SharedPreferences.
* deleteNote() odstraňuje poznámku z databáze.
* showEditNoteDialog() a showAddNoteDialog() zobrazují dialogy pro editaci a přidání poznámky, kde si uživatel může upravit nebo zadat název a popis.
* logoutUser() odhlásí uživatele a přesměruje ho zpět na MainActivity.

Kompletní kód:

`package com.example.knowledgemanagement2

import android.content.Context
import android.content.Intent
import android.os.Bundle
import android.view.LayoutInflater
import android.widget.Button
import android.widget.EditText
import androidx.appcompat.app.AppCompatActivity
import androidx.lifecycle.lifecycleScope
import androidx.recyclerview.widget.LinearLayoutManager
import com.example.knowledgemanagement2.databinding.ActivityNoteBinding
import kotlinx.coroutines.launch

class NoteActivity : AppCompatActivity() {
    private lateinit var binding: ActivityNoteBinding
    private lateinit var database: AppDatabase
    private lateinit var noteDao: NoteDao
    private val noteList = mutableListOf<Note>()
    private lateinit var noteAdapter: NoteAdapter
    private lateinit var userArea: String

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityNoteBinding.inflate(layoutInflater)
        setContentView(binding.root)

        val sharedPreferences = getSharedPreferences("AppPrefs", Context.MODE_PRIVATE)
        userArea = sharedPreferences.getString("USER_AREA", "") ?: ""

        database = AppDatabase.getDatabase(this)
        noteDao = database.noteDao()

        noteAdapter = NoteAdapter(
            notes = noteList,
            onDeleteNote = { deleteNote(it) },
            onEditNote = { showEditNoteDialog(it) }
        )

        binding.rvNotes.layoutManager = LinearLayoutManager(this)
        binding.rvNotes.adapter = noteAdapter

        binding.btnAddNote.setOnClickListener {
            showAddNoteDialog()
        }

        binding.btnLogout.setOnClickListener {
            logoutUser()
        }

        loadNotes()
    }

    private fun loadNotes() {
        lifecycleScope.launch {
            noteList.clear()
            val notes = noteDao.getNotesByArea(userArea)
            noteList.addAll(notes)
            noteAdapter.notifyDataSetChanged()
        }
    }

    private fun deleteNote(note: Note) {
        lifecycleScope.launch {
            noteDao.deleteNote(note)
            noteList.remove(note)
            noteAdapter.notifyDataSetChanged()
        }
    }

    private fun showEditNoteDialog(note: Note) {
        val dialogView = LayoutInflater.from(this).inflate(R.layout.dialog_add_note, null)
        val etTitle = dialogView.findViewById<EditText>(R.id.etNoteTitle)
        val etDescription = dialogView.findViewById<EditText>(R.id.etNoteDescription)
        val btnSave = dialogView.findViewById<Button>(R.id.btnSaveNote)
        val btnCancel = dialogView.findViewById<Button>(R.id.btnCancelNote)

        etTitle.setText(note.title)
        etDescription.setText(note.description)

        val dialog = androidx.appcompat.app.AlertDialog.Builder(this)
            .setView(dialogView)
            .setCancelable(false)
            .create()

        btnSave.setOnClickListener {
            val updatedTitle = etTitle.text.toString().trim()
            val updatedDescription = etDescription.text.toString().trim()

            if (updatedTitle.isNotEmpty() && updatedDescription.isNotEmpty()) {
                val updatedNote = note.copy(title = updatedTitle, description = updatedDescription)
                lifecycleScope.launch {
                    noteDao.updateNote(updatedNote)
                    loadNotes()
                }
                dialog.dismiss()
            }
        }

        btnCancel.setOnClickListener {
            dialog.dismiss()
        }

        dialog.show()
    }

    private fun showAddNoteDialog() {
        val dialogView = LayoutInflater.from(this).inflate(R.layout.dialog_add_note, null)
        val etTitle = dialogView.findViewById<EditText>(R.id.etNoteTitle)
        val etDescription = dialogView.findViewById<EditText>(R.id.etNoteDescription)
        val btnSave = dialogView.findViewById<Button>(R.id.btnSaveNote)
        val btnCancel = dialogView.findViewById<Button>(R.id.btnCancelNote)

        val dialog = androidx.appcompat.app.AlertDialog.Builder(this)
            .setView(dialogView)
            .setCancelable(false)
            .create()

        btnSave.setOnClickListener {
            val title = etTitle.text.toString().trim()
            val description = etDescription.text.toString().trim()

            if (title.isNotEmpty() && description.isNotEmpty()) {
                val newNote = Note(title = title, description = description, createdBy = "Neznámý uživatel", area = userArea)
                lifecycleScope.launch {
                    noteDao.insertNote(newNote)
                    loadNotes()
                }
                dialog.dismiss()
            }
        }

        btnCancel.setOnClickListener {
            dialog.dismiss()
        }

        dialog.show()
    }

    private fun logoutUser() {
        val sharedPreferences = getSharedPreferences("AppPrefs", Context.MODE_PRIVATE)

        // Smazání pouze uživatelských údajů, aby aplikace fungovala správně
        with(sharedPreferences.edit()) {
            remove("USER_NAME")
            remove("USER_AREA")
            apply()
        }

        // Přesměrování na MainActivity s vyčištěním aktivit
        val intent = Intent(this, MainActivity::class.java)
        intent.flags = Intent.FLAG_ACTIVITY_NEW_TASK or Intent.FLAG_ACTIVITY_CLEAR_TASK
        startActivity(intent)
        finish()
    }
}`

# NoteAdapter

* NoteViewHolder: Tato třída drží odkazy na všechny zobrazené prvky v jednotlivé položce seznamu, tedy na TextView pro název a popis poznámky a ImageView pro ikony pro úpravu a smazání.
* onCreateViewHolder: Vytváří nové ViewHolder pro každou položku v seznamu.
* onBindViewHolder: Pro každou položku nastaví text do TextView a při kliknutí na ikony pro úpravu nebo smazání zavolá odpovídající funkce (onEditNote, onDeleteNote).
* getItemCount: Určuje velikost seznamu podle počtu poznámek v seznamu notes.

Kompletní kód:

`package com.example.knowledgemanagement2

import android.view.LayoutInflater
import android.view.View
import android.view.ViewGroup
import android.widget.ImageView
import android.widget.TextView
import androidx.recyclerview.widget.RecyclerView

class NoteAdapter(
    private val notes: MutableList<Note>,
    private val onDeleteNote: (Note) -> Unit,
    private val onEditNote: (Note) -> Unit
) : RecyclerView.Adapter<NoteAdapter.NoteViewHolder>() {

    class NoteViewHolder(view: View) : RecyclerView.ViewHolder(view) {
        val tvTitle: TextView = view.findViewById(R.id.tvNoteTitle)
        val tvDescription: TextView = view.findViewById(R.id.tvNoteDescription)
        val btnEdit: ImageView = view.findViewById(R.id.btnEditNote)
        val btnDelete: ImageView = view.findViewById(R.id.btnDeleteNote)
    }

    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): NoteViewHolder {
        val view = LayoutInflater.from(parent.context).inflate(R.layout.item_note, parent, false)
        return NoteViewHolder(view)
    }

    override fun onBindViewHolder(holder: NoteViewHolder, position: Int) {
        val note = notes[position]
        holder.tvTitle.text = note.title
        holder.tvDescription.text = note.description

        holder.btnEdit.setOnClickListener {
            onEditNote(note)
        }

        holder.btnDelete.setOnClickListener {
            onDeleteNote(note)
        }
    }

    override fun getItemCount(): Int = notes.size
}`

# NoteDao

* @Insert označuje metodu pro vložení nové poznámky do databáze.
* @Update označuje metodu pro aktualizaci existující poznámky.
* @Delete označuje metodu pro odstranění poznámky.
* @Query obsahuje SQL dotaz pro získání poznámek podle oblasti, kterou dostaneme jako parametr do metody.

Kompletní kód:

`package com.example.knowledgemanagement2

import androidx.room.*

@Dao
interface NoteDao {
    @Insert
    suspend fun insertNote(note: Note)

    @Update
    suspend fun updateNote(note: Note)

    @Delete
    suspend fun deleteNote(note: Note)

    @Query("SELECT * FROM notes WHERE area = :area")
    suspend fun getNotesByArea(area: String): List<Note>
}`

# RegisterActivity

Tento kód definuje RegisterActivity, která umožňuje uživatelům zaregistrovat se do aplikace. Uživatelé vyplní formulář, který obsahuje jméno, příjmení, uživatelské jméno, email, heslo, potvrzení hesla a oblast, kterou si vyberou ze Spinneru. Po registraci je uživatel přesměrován na přihlašovací obrazovku (MainActivity).

* Room databáze a UserDao se používají k uložení nového uživatele do databáze.
* ArrayAdapter je použit pro zobrazení možností (oblastí A, B, C) v Spinneru.
* Kontroly formuláře: Zkontroluje se, zda jsou pole vyplněná, zda se hesla shodují a zda uživatelské jméno již neexistuje v databázi.

Kompletní kód:

`package com.example.knowledgemanagement2

import android.content.Intent
import android.os.Bundle
import android.widget.ArrayAdapter
import android.widget.Toast
import androidx.appcompat.app.AppCompatActivity
import androidx.lifecycle.lifecycleScope
import com.example.knowledgemanagement2.databinding.ActivityRegisterBinding
import kotlinx.coroutines.launch

class RegisterActivity : AppCompatActivity() {

    private lateinit var binding: ActivityRegisterBinding
    private lateinit var database: AppDatabase
    private lateinit var userDao: UserDao

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        // Inicializace bindingu
        binding = ActivityRegisterBinding.inflate(layoutInflater)
        setContentView(binding.root)

        // Inicializace databáze a DAO
        database = AppDatabase.getDatabase(this)
        userDao = database.userDao()

        // Nastavení Spinneru s oblastmi A, B, C
        val areas = arrayOf("A", "B", "C")
        val spinnerAdapter = ArrayAdapter(this, android.R.layout.simple_spinner_item, areas)
        spinnerAdapter.setDropDownViewResource(android.R.layout.simple_spinner_dropdown_item)
        binding.spinnerArea.adapter = spinnerAdapter

        // Listener na tlačítko Registrace
        binding.btnRegister.setOnClickListener {
            val firstName = binding.etFirstName.text.toString()
            val lastName = binding.etLastName.text.toString()
            val username = binding.etUsername.text.toString()
            val email = binding.etEmail.text.toString()
            val password = binding.etPassword.text.toString()
            val confirmPassword = binding.etConfirmPassword.text.toString()
            val area = binding.spinnerArea.selectedItem.toString()

            // Kontrola, zda jsou pole vyplněná
            if (firstName.isEmpty() || lastName.isEmpty() || username.isEmpty() ||
                email.isEmpty() || password.isEmpty() || confirmPassword.isEmpty()
            ) {
                Toast.makeText(this, "Vyplňte všechna pole", Toast.LENGTH_SHORT).show()
                return@setOnClickListener
            }

            // Kontrola, zda hesla souhlasí
            if (password != confirmPassword) {
                Toast.makeText(this, "Hesla se neshodují", Toast.LENGTH_SHORT).show()
                return@setOnClickListener
            }

            // Uložení uživatele do Room databáze
            lifecycleScope.launch {
                val existingUser = userDao.getUserByUsername(username)
                if (existingUser != null) {
                    runOnUiThread {
                        Toast.makeText(this@RegisterActivity, "Uživatelské jméno již existuje", Toast.LENGTH_SHORT).show()
                    }
                } else {
                    val user = User(
                        firstName = firstName,
                        lastName = lastName,
                        username = username,
                        email = email,
                        password = password,
                        area = area
                    )
                    userDao.insertUser(user)

                    runOnUiThread {
                        Toast.makeText(this@RegisterActivity, "Registrace úspěšná", Toast.LENGTH_SHORT).show()
                        // Přesměrování na přihlašovací obrazovku
                        val intent = Intent(this@RegisterActivity, MainActivity::class.java)
                        startActivity(intent)
                        finish()
                    }
                }
            }
        }
    }
}`

# Entita User

Tento kód definuje User entitu pro databázi Room, která reprezentuje tabulku uživatelů (users). Tato třída obsahuje všechny potřebné informace o uživatelském účtu, včetně jména, příjmení, uživatelského jména, emailu, hesla a oblasti, ve které uživatel působí.

* @Entity označuje třídu jako entitu, která bude uložena v databázi.
* @PrimaryKey(autoGenerate = true) označuje, že id je primární klíč, který bude automaticky generován pro každého nového uživatele.
* Další vlastnosti zahrnují osobní údaje a údaje pro přihlášení a autentifikaci uživatele.

Kompletní kód:

`package com.example.knowledgemanagement2

import androidx.room.Entity
import androidx.room.PrimaryKey

@Entity(tableName = "users")
data class User(
    @PrimaryKey(autoGenerate = true) val id: Int = 0,
    val firstName: String,
    val lastName: String,
    val username: String,
    val email: String,
    val password: String,
    val area: String
)`

# UserDao

Tento kód definuje UserDao, což je Data Access Object (DAO) pro práci s tabulkou users v databázi Room. Dao poskytuje metody pro vložení nového uživatele a získání uživatele podle uživatelského jména.

* @Insert označuje metodu pro vložení nového uživatele do databáze.
* @Query obsahuje SQL dotaz pro získání uživatele podle jeho uživatelského jména.

Kompletní kód:

`package com.example.knowledgemanagement2

import androidx.room.Dao
import androidx.room.Insert
import androidx.room.Query

@Dao
interface UserDao {
    @Insert
    suspend fun insertUser(user: User)

    @Query("SELECT * FROM users WHERE username = :username LIMIT 1")
    suspend fun getUserByUsername(username: String): User?
}`
