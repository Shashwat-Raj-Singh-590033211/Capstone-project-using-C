# Hospital Patient Record & Appointment Management System

A menu-driven C application for managing hospital patient records and appointments using persistent binary file storage.

## 1. Project Title and Problem Statement

### Project Title
**Hospital Patient Record & Appointment Management System**

### Problem Statement
Hospitals handle many patient records and appointment requests. Managing these records manually can make searching, updating, deleting, and scheduling slow and error-prone.

This project provides a console-based Hospital Patient Record & Appointment Management System written in C. It allows users to maintain patient information and appointment records through a simple menu-driven interface. Records are stored in files so that data remains available after the program is closed.

## 2. Team Details

- **Team Name:** [Enter Team Name]
- **Batch No.:** [Enter Batch Number]
- **Team Members:**
  - [Member 1]
  - [Member 2]
  - [Member 3]
  - [Member 4]

## 3. Objectives and Features

### Objectives

- Develop a practical hospital management prototype using the C programming language.
- Maintain patient records in persistent file storage.
- Manage hospital appointments efficiently.
- Apply modular programming by separating different operations into multiple source files.
- Demonstrate structures, functions, pointers, strings, file handling, loops, conditions, and input validation.
- Handle invalid IDs, missing files, duplicate records, and other common input errors.

### Features

#### Patient Management
- Add a new patient.
- View all registered patients.
- Search for a patient using Patient ID.
- Update an existing patient record.
- Delete a patient record.
- Prevent duplicate Patient IDs.
- Validate patient age and Patient ID.

#### Appointment Management
- Book a new appointment.
- Automatically retrieve the patient's name using Patient ID.
- View all appointments.
- Search appointments using Patient ID.
- Reschedule an appointment.
- Cancel an appointment.
- Prevent duplicate Appointment IDs.
- Prevent appointments from being created for unregistered patients.
- Maintain appointment status such as `Scheduled`, `Rescheduled`, and `Cancelled`.

#### File Handling
- Patient records are stored in `patients.dat`.
- Appointment records are stored in `appointments.dat`.
- Binary file operations are used for persistent storage.
- A temporary file is used while deleting patient records.

## 4. Algorithm / Pseudocode / Program Flow

### High-Level Algorithm

1. Start the program.
2. Display the main menu.
3. Ask the user to enter a menu choice.
4. Validate the menu input.
5. Perform the selected operation:
   - Patient management, or
   - Appointment management.
6. Validate required IDs and input values.
7. Read from or write to the appropriate data file.
8. Display a success, error, or not-found message.
9. Return to the main menu.
10. Repeat until the user selects **Exit**.
11. Terminate the program.

### Pseudocode

```text
START

REPEAT
    Display Main Menu
    Read user choice

    IF choice is invalid
        Display error message
        Clear input buffer
        CONTINUE
    END IF

    SWITCH choice
        CASE 1:
            Add Patient
        CASE 2:
            View All Patients
        CASE 3:
            Search Patient
        CASE 4:
            Update Patient
        CASE 5:
            Delete Patient
        CASE 6:
            Book Appointment
        CASE 7:
            View All Appointments
        CASE 8:
            Search Patient Appointments
        CASE 9:
            Reschedule Appointment
        CASE 10:
            Cancel Appointment
        CASE 11:
            Display exit message
            STOP
        DEFAULT:
            Display invalid-choice message
    END SWITCH
FOREVER
```

### Patient Registration Flow

```text
Read Patient ID
        |
Validate ID
        |
Check duplicate ID
        |
Read patient details
        |
Validate age
        |
Open patients.dat
        |
Write patient record
        |
Close file
        |
Display success message
```

### Appointment Booking Flow

```text
Read Appointment ID
        |
Validate Appointment ID
        |
Check duplicate Appointment ID
        |
Read Patient ID
        |
Check whether patient exists
        |
Retrieve patient name
        |
Read doctor, date and time
        |
Set status = "Scheduled"
        |
Open appointments.dat
        |
Save appointment
        |
Display booking details
```

## 5. C Programming Concepts Used

The project demonstrates the following C programming concepts:

- **Structures (`struct`)**  
  `struct Patient` and `struct Appointment` are used to organize related data.

- **Functions**  
  Operations such as adding, searching, updating, deleting, booking, rescheduling, and cancelling are implemented as separate functions.

- **Modular Programming**  
  The program is divided into multiple source files:
  - `main.c`
  - `patient.c`
  - `appointment.c`
  - `utility.c`
  - `hospital.h`

- **Header Files**  
  `hospital.h` contains structure definitions, constants, function prototypes, and standard library includes.

- **File Handling**  
  The project uses functions such as:
  - `fopen()`
  - `fclose()`
  - `fread()`
  - `fwrite()`
  - `fseek()`
  - `remove()`
  - `rename()`

- **Pointers**  
  Pointers are used for file handling and for passing structures to functions such as `getPatientByID()`.

- **Strings and Character Arrays**  
  Patient names, gender, phone numbers, diseases, doctor names, dates, times, and appointment status are stored as character arrays.

- **String Functions**  
  Functions including `strcpy()`, `strcmp()`, and `strcspn()` are used.

- **Loops**  
  `while` loops are used for the main menu and for reading records from files.

- **Conditional Statements**  
  `if`, `else`, and `switch` statements control validation and menu operations.

- **Input Validation**  
  The program checks numeric input, positive IDs, duplicate IDs, patient existence, and valid patient age.

- **Preprocessor Directives**  
  Include guards and `#define` constants are used in `hospital.h`.

## 6. Instructions to Compile and Execute

### Requirements

- GCC compiler
- Linux, Kali Linux, Windows with MinGW, or another environment with a C compiler

### Source Files

Keep the following files in the same directory:

```text
hospital.h
main.c
patient.c
appointment.c
utility.c
```

### Compile

Open a terminal in the project directory and run:

```bash
gcc main.c patient.c appointment.c utility.c -o hospital
```

For additional compiler warnings:

```bash
gcc -Wall -Wextra main.c patient.c appointment.c utility.c -o hospital
```

### Execute on Linux / Kali Linux

```bash
./hospital
```

### Execute on Windows

```bash
hospital.exe
```

The program creates the required data files when records are added:

```text
patients.dat
appointments.dat
```

## 7. Sample Test Cases

| Test Case | Input / Action | Expected Output | Actual Output |
|---|---|---|---|
| Add a new patient | Enter a unique positive Patient ID and valid patient details | Patient is registered successfully | Patient registered successfully |
| Duplicate Patient ID | Enter a Patient ID that already exists | Duplicate-ID error is displayed | Error: Patient ID already exists |
| Invalid age | Enter age outside 1-120 | Validation message is displayed | Please enter a valid age between 1 and 120 |
| Search existing patient | Enter an existing Patient ID | Correct patient details are displayed | Patient found successfully and details displayed |
| Search missing patient | Enter a Patient ID that does not exist | Not-found message is displayed | Patient with the entered ID not found |
| Book valid appointment | Enter a unique Appointment ID and an existing Patient ID | Appointment is stored with status `Scheduled` | Appointment booked successfully |
| Book for missing patient | Enter an unregistered Patient ID | Booking is rejected | Patient ID does not exist; register patient first |
| Reschedule appointment | Enter an existing active Appointment ID and new date/time | Date/time are updated and status becomes `Rescheduled` | Appointment rescheduled successfully |
| Cancel appointment | Enter an existing Appointment ID | Status becomes `Cancelled` | Appointment cancelled successfully |
| Reschedule cancelled appointment | Select a cancelled Appointment ID | Rescheduling is rejected | Cancelled appointment cannot be rescheduled |
| Invalid menu choice | Enter a number outside 1-11 | Invalid-choice message is displayed | Invalid choice; enter 1 to 11 |
| Missing/empty data file | View records before records exist | Program handles condition without crashing | No records/appointments available message displayed |

## Main Menu

```text
--------------- PATIENT MANAGEMENT ----------------
1. Add New Patient
2. View All Patients
3. Search Patient
4. Update Patient Record
5. Delete Patient

------------- APPOINTMENT MANAGEMENT --------------
6. Book Appointment
7. View All Appointments
8. Search Patient Appointments
9. Reschedule Appointment
10. Cancel Appointment

11. Exit
```

## Project Structure

```text
Hospital-Management-System/
|
|-- hospital.h
|-- main.c
|-- patient.c
|-- appointment.c
|-- utility.c
|-- README.md
|
|-- patients.dat        # Generated when patient data is stored
`-- appointments.dat    # Generated when appointment data is stored
```

## Current Project Scope

The current working implementation focuses on:

- Patient record management
- Appointment booking and maintenance
- Searching, updating, and deleting records
- Persistent binary file storage
- Menu-driven console interaction
- Input validation and error handling

## Future Enhancements

Possible extensions include:

- Doctor record management
- Diagnosis and prescription records
- Consultation billing
- Doctor time-slot conflict detection
- Reports and dashboard
- Role-based login
- Database integration
- Graphical or web interface
- Backup, encryption, and audit logs

## Conclusion

The **Hospital Patient Record & Appointment Management System** demonstrates how core C programming concepts can be combined to create a practical, modular, file-based application. The project provides a working foundation for managing patient information and hospital appointments while allowing additional hospital-management modules to be added in the future.
