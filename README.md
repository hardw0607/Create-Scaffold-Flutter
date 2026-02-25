# Create-Scaffold-Flutter
Create Scaffold Flutter
import 'package:flutter/material.dart';

void main() {
  runApp(
    MaterialApp(
      home: Scaffold(
        backgroundColor: Colors.red,
        appBar: AppBar(
          title: Text('I Am Rich'),
          backgroundColor: Colors.blue,
        ),
        body: Center(
          child: Image.network('https://wallpaperaccess.com/full/398864.jpg'),
        )
      )
    ),
  );
}
// output
<img width="1024" height="1536" alt="ChatGPT Image Feb 25, 2026, 11_33_47 PM" src="https://github.com/user-attachments/assets/d78e9463-f28d-4d21-b7d0-c8c0af8c52db" />

