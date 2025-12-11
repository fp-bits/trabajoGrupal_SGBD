# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Gimnasio Management System MVP** - Educational project for SGBD (Database Management Systems) course.

This is a simple gym class management system built with SQLite and Python as a Minimum Viable Product (MVP). The system manages rooms, staff (monitors), students, classes, schedules, and student enrollments.

## Database Schema Architecture

The database consists of 6 interrelated tables:

- **salas**: Gym rooms with capacity (aforo)
- **trabajadores**: Staff/monitors who teach classes
- **usuarios**: Students enrolled in the gym
- **clases**: Class types with description, duration, and assigned room (sala_id → salas)
- **horarios**: Class schedules linking classes to monitors with time slots (clase_id → clases, monitor_id → trabajadores)
- **clases_usuario**: Many-to-many relationship between students and classes (usuario_id → usuarios, clase_id → clases)

**Key Design Decisions**:
- Uses SQLite with AUTOINCREMENT primary keys
- Foreign keys are enabled via `PRAGMA foreign_keys = ON`
- The SQL file includes commented MySQL commands for compatibility reference
- Date fields use DATE type, time fields use TIME type
- fecha_baja in usuarios is nullable (students may still be active)

## Running the Application

### Initial Setup and Execution

```bash
python mvp.py
```

This command:
1. Creates `gimnasio.db` if it doesn't exist
2. Executes `gimnasio.sql` to create tables and insert sample data
3. Displays a list of all available classes with their details

### Working with the Database

To reset the database (delete and recreate):
```bash
rm gimnasio.db
python mvp.py
```

To interact with the database directly:
```bash
sqlite3 gimnasio.db
```

Useful SQLite commands:
```sql
.schema              -- Show all table structures
.tables              -- List all tables
PRAGMA foreign_keys; -- Check if foreign keys are enabled
```

## File Structure

- **gimnasio.sql**: Complete schema definition and sample data inserts
- **mvp.py**: Python script that initializes the database and demonstrates basic queries
- **gimnasio.db**: SQLite database file (auto-generated, not tracked in git)

## Development Context

- **Branch structure**: `master` (main) and `dev` branches
- **Database engine**: SQLite3 (Python standard library)
- **Educational context**: Part of SGBD coursework focusing on relational database design
- The SQL is written to be compatible with both SQLite and MySQL (with minor syntax differences commented)

## Extending Functionality

When adding new features:
1. Update `gimnasio.sql` with new table definitions or schema changes
2. Consider whether changes require foreign key relationships
3. Add corresponding Python code in `mvp.py` for queries/operations
4. Remember to enable foreign keys in any new database connections
5. Test with sample data to ensure referential integrity
