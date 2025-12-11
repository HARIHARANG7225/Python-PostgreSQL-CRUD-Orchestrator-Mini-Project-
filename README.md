# Python-PostgreSQL-CRUD-Orchestrator-Mini-Project-

This repository is a mini project demonstrating CRUD (Create, Read, Update, Delete) operations in PostgreSQL using Python’s psycopg2 library. It showcases database connectivity, transaction handling, and modular function design — perfect for learning and interview preparation

✨ Features
- 🔗 Database Connection: Secure connection handling with error checks.
- 📝 Insert: Add new student records with transaction safety (commit/rollback).
- 📊 Select: Fetch rows or columns dynamically from student_tb.
- ✏️ Update: Modify records with flexible condition and update columns.
- 🗑️ Delete: Remove records safely with rollback support.
- ⚙️ CRUD Orchestrator: A single controller function (CRUD_operation_func) to choose operations interactively.
- ✅ Safe Resource Management: Connections and cursors closed gracefully in finally.

📂 Structure
- conn_func() → Establishes DB connection
- insert() → Handles row insertion
- select_func_student() → Reads data
- updation_fun() → Updates records
- delete_func() → Deletes records
- CRUD_operation_func() → Orchestrates all CRUD operations

🔑 Learning Highlights
- Transaction management with commit and rollback
- Error handling using try/except/finally
- Modular design for reusability
- Interview-ready demonstration of backend CRUD logic





