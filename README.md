# DEVELOPING-AN-ADDRESS-BOOK-ANDROID-APPLICATION
To design and develop an Address Book Android application using Android Studio

# AIM
To design and develop an Address Book Android application using Android Studio that allows users to add, store, view and manage contact details such as name, phone number and email address through a user-friendly graphical interface.

# SOFTWARE REQUIREMENTS
•	Android Studio
•	Java Programming Language
•	XML Layout Editor
•	Android Emulator or Android Mobile
•	Android SDK

# THEORY
Android Studio is an Integrated Development Environment (IDE) used for developing Android applications using Java and XML.
An Address Book application is used to maintain and manage personal contact information. It provides a graphical user interface for entering and displaying contact details.
The application uses the following Android UI components:
•	EditText: To enter the contact name, phone number and email address.
•	Button: To add and save contact details.
•	TextView: To display contact information.
•	LinearLayout: To arrange the user interface components.
•	ListView: To display the list of saved contacts.
Java event-handling methods are used to process user inputs and perform contact management operations.

# PROCEDURE
1.	Open Android Studio.
2.	Select New Project and choose Empty Views Activity.
3.	Enter the project name as AddressBook.
4.	Select Java as the programming language.
5.	Design the user interface using the XML Layout Editor.
6.	Add EditText fields to enter the contact name, phone number and email address.
7.	Add a Button to save the contact details.
8.	Add a ListView to display the saved contacts.
9.	Open MainActivity.java and write the Java program to process contact information.
10.	Use setOnClickListener() to handle the Save Contact button event.
11.	Store the entered contact details in an appropriate data structure.
12.	Display the saved contacts in the ListView.
13.	Execute the application using an Android Emulator or physical Android device.
14.	Enter contact details and click the Save Contact button.
15.	Verify that the contact information is displayed successfully.

# ALGORITHM
1.	Start the application.
2.	Initialize the Android user interface components.
3.	Accept the contact name from the user.
4.	Accept the phone number and email address.
5.	Validate the entered contact details.
6.	Click the Save Contact button.
7.	Store the contact information.
8.	Display the saved contact in the contact list.
9.	Repeat the process to add additional contacts.
10.	Stop

# xml program
<?xml version="1.0" encoding="utf-8"?>

<ScrollView
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <LinearLayout
        android:orientation="vertical"
        android:gravity="center"
        android:padding="20dp"
        android:layout_width="match_parent"
        android:layout_height="wrap_content">

        <TextView
            android:text="ADDRESS BOOK"
            android:textSize="26sp"
            android:textStyle="bold"
            android:gravity="center"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"/>

        <EditText
            android:id="@+id/name"
            android:hint="Enter Name"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"/>

        <EditText
            android:id="@+id/phone"
            android:hint="Enter Phone Number"
            android:inputType="phone"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"/>

        <EditText
            android:id="@+id/email"
            android:hint="Enter Email"
            android:inputType="textEmailAddress"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"/>

        <Button
            android:id="@+id/add"
            android:text="Add Contact"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"/>

        <Button
            android:id="@+id/view"
            android:text="View Contacts"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"/>

        <Button
            android:id="@+id/delete"
            android:text="Delete Contact"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"/>

        <TextView
            android:id="@+id/result"
            android:textSize="18sp"
            android:padding="15dp"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"/>

    </LinearLayout>

</ScrollView>

# main activity java 
package com.example.addressbook;

import android.app.Activity;
import android.os.Bundle;
import android.database.Cursor;
import android.database.sqlite.SQLiteDatabase;
import android.widget.*;

public class MainActivity extends Activity {

    EditText name, phone, email;
    Button add, view, delete;
    TextView result;

    SQLiteDatabase db;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        name = findViewById(R.id.name);
        phone = findViewById(R.id.phone);
        email = findViewById(R.id.email);

        add = findViewById(R.id.add);
        view = findViewById(R.id.view);
        delete = findViewById(R.id.delete);
        result = findViewById(R.id.result);

        db = openOrCreateDatabase(
                "AddressBook", MODE_PRIVATE, null);

        db.execSQL("CREATE TABLE IF NOT EXISTS contacts(" +
                "id INTEGER PRIMARY KEY AUTOINCREMENT," +
                "name TEXT, phone TEXT, email TEXT)");

        add.setOnClickListener(v -> {

            String n = name.getText().toString().trim();
            String p = phone.getText().toString().trim();
            String e = email.getText().toString().trim();

            if (n.isEmpty() || p.isEmpty() || e.isEmpty()) {
                Toast.makeText(this, "Enter all details",
                        Toast.LENGTH_SHORT).show();
            } else {
                db.execSQL(
                        "INSERT INTO contacts(name,phone,email) VALUES(?,?,?)",
                        new Object[]{n, p, e});

                Toast.makeText(this, "Contact Added",
                        Toast.LENGTH_SHORT).show();

                name.setText("");
                phone.setText("");
                email.setText("");
            }
        });

        view.setOnClickListener(v -> {

            Cursor c = db.rawQuery(
                    "SELECT * FROM contacts", null);

            StringBuilder data = new StringBuilder();

            while (c.moveToNext()) {
                data.append("ID: ").append(c.getInt(0))
                    .append("\nName: ").append(c.getString(1))
                    .append("\nPhone: ").append(c.getString(2))
                    .append("\nEmail: ").append(c.getString(3))
                    .append("\n\n");
            }

            c.close();

            result.setText(data.length() == 0 ?
                    "No contacts found" : data.toString());
        });

        delete.setOnClickListener(v -> {

            String p = phone.getText().toString().trim();

            if (p.isEmpty()) {
                Toast.makeText(this, "Enter phone number",
                        Toast.LENGTH_SHORT).show();
                return;
            }

            db.execSQL(
                    "DELETE FROM contacts WHERE phone=?",
                    new Object[]{p});

            Toast.makeText(this, "Delete operation completed",
                    Toast.LENGTH_SHORT).show();

            phone.setText("");
        });
    }
}
# EXPECTED OUTPUT
ADDRESS BOOK APPLICATION
Input Details:
•	Name: Arun Kumar
•	Phone Number: 9876543210
•	Email Address: arun@gmail.com
After clicking the Save Contact button, the application displays:
Saved Contacts
Contact 1:
•	Name: Arun Kumar
•	Phone: 9876543210
•	Email: arun@gmail.com
Contact 2:
•	Name: Priya
•	Phone: 9876501234
•	Email: priya@gmail.com
<img width="1725" height="912" alt="image" src="https://github.com/user-attachments/assets/74dcd640-dd1a-42bb-b3cb-b3b48fe897e7" />

# APPLICATION FEATURES
•	User-friendly graphical interface.
•	Add new contact details.
•	Store name, phone number and email address.
•	Display saved contacts in a list.
•	Validate user-entered information.
•	Manage multiple contact entries.

# RESULT
Thus, the Address Book Android application was successfully designed and developed using Android Studio with Java and XML. The application allows users to enter, save and display contact details successfully.

# CONCLUSION
The experiment provides practical knowledge of Android application development, XML-based user interface design, Java programming, event handling and contact management using Android Studio.

