## Table of Context 
1. [Introduction](#introduction)
2. [Actors / Roles](#actors--roles) 
3. [Use Case](#Use-Case)
4. [Context Diagram](#Context-Diagram)
5. [Functional Requirements](#Functional-Requirements)
6. [Quality Attributes](#Quality-Attributes)
7. [Constraints](#Constraints)
8. [Assumptions](#Assumptions)



# Introduction
The Veterinary Appointment Booking System (VABS) is a web-based application that will enable pet owners to schedule appointments online for their pets with the veterinary clinic. Clinic staff will also be able to utilize the system to manage appointments, view pet and owner information, and track appointment history.

# Actors / Roles
1. Clinic Staff: Manage appointments, pet profiles and generate reports.
2. Pet Owner: Book and manage appointments, also create  accounts.
# Use Case
![](https://github.com/EmanHammash03/Online-appointment-booking-system/blob/main/usecase.png)



### Use Case: Search for Available Appointments

| **Field**             | **Description**                                           |
|-----------------------|-----------------------------------------------------------|
| **ID**                | 1                                                         |
| **Brief Description** | The pet owner searches for available appointments.         |
| **Primary Actors**    | Pet Owner                                                 |
| **Secondary Actors**  | None                                                      |
| **Preconditions**     | The pet owner is logged into the system.                  |
| **Main Flow**         | 1. The use case starts when the pet owner navigates to the appointment booking page.<br>2. The system displays a calendar showing available appointment slots.<br>3. The pet owner selects a date and time slot for the appointment.<br>4. The system confirms the appointment booking. |
| **Postconditions**    | The appointment is successfully booked for the selected date and time. |
| **Alternative Flows** | None                                                      |

### Use Case: Book Appointment

| **Field**             | **Description**                                           |
|-----------------------|-----------------------------------------------------------|
| **ID**                | 4                                                         |
| **Brief Description** | The pet owner books an appointment.                       |
| **Primary Actors**    | Pet Owner                                                 |
| **Secondary Actors**  | None                                                      |
| **Preconditions**     | The pet owner is logged into the system.                  |
| **Main Flow**         | 1. The use case starts when the pet owner selects the "Book Appointment" option.<br>2. The system displays available appointment slots.<br>3. The pet owner selects a date and time for the appointment.<br>4. The system confirms the appointment booking and sends a confirmation to the pet owner. |
| **Postconditions**    | The appointment is successfully booked for the selected date and time. |
| **Alternative Flows** | None                                                      |

### Use Case: Manage Appointments

| **Field**             | **Description**                                           |
|-----------------------|-----------------------------------------------------------|
| **ID**                | 7                                                         |
| **Brief Description** | Users manage appointments.                                |
| **Primary Actors**    | Pet Owner, Clinic Staff                                   |
| **Secondary Actors**  | None                                                      |
| **Preconditions**     | The user (pet owner or clinic staff) is logged into the system. |
| **Main Flow**         | 1. The use case starts when the user navigates to the appointment management section.<br>2. The system displays a list of upcoming appointments.<br>3. The user can view details of each appointment, reschedule, or cancel appointments as needed.<br>4. For clinic staff: they can mark appointments as completed.<br>5. The system updates the appointment status accordingly. |
| **Postconditions**    | The user successfully manages appointments.              |
| **Alternative Flows** | None                                                      |

### Use Case: Manage Pet Profile (Pet Owner)

| **Field**             | **Description**                                           |
|-----------------------|-----------------------------------------------------------|
| **ID**                | 8                                                         |
| **Brief Description** | The pet owner manages their pet's profile.                |
| **Primary Actors**    | Pet Owner, Clinic Staff                                   |
| **Secondary Actors**  | None                                                      |
| **Preconditions**     | The pet owner is logged into the system.                  |
| **Main Flow**         | 1. The use case starts when the pet owner navigates to the "My Pets" section.<br>2. The system displays a list of the pet owner's registered pets.<br>3. The pet owner can view, update, or remove pet details such as name, breed, age, and medical history.<br>4. The system updates the pet's profile accordingly. |
| **Postconditions**    | The pet owner successfully manages their pet's profile.  |
| **Alternative Flows** | None                                                      |

### Use Case: Generate Reports (Clinic Staff)

| **Field**             | **Description**                                           |
|-----------------------|-----------------------------------------------------------|
| **ID**                | 10                                                        |
| **Brief Description** | Clinic staff generate reports.                            |
| **Primary Actors**    | Clinic Staff                                              |
| **Secondary Actors**  | None                                                      |
| **Preconditions**     | The clinic staff is logged into the system.               |
| **Main Flow**         | 1. The use case starts when the clinic staff navigates to the "Reports" section.<br>2. The system provides options for various types of reports such as appointment summaries, revenue reports, and patient statistics.<br>3. The clinic staff selects the desired report type.<br>4. The system generates the report based on selected parameters.<br>5. The clinic staff can view, download, or print the generated report. |
| **Postconditions**    | The clinic staff successfully generates a report.         |
| **Alternative Flows** | None                                                      |



# Context Diagram 
![](https://github.com/EmanHammash03/Online-appointment-booking-system/blob/c238ad8efc72692240df8cd83afa097b165b0ab6/Screenshot%202024-05-18%20201003.png)

# Functional Requirements
1. The system shall allow online appointment booking for pet owners enabling them to search for available appointments Like date, time, veterinarian, and pet.
2. The system shall enable clinic staff to manage  Like creation, editing, searching, cancellation, and marking of appointments as completed
3. The system shall manage pet and owner profiles (medical history, contact details).
4. The system shall be accessible through a web browser on various devices (desktop, laptop, tablet, smartphone)

# Quality Attributes
1. The system should have User-Friendly Interface. Both clinic staff and pet owners, should find the system clear, straightforward, and easy to learn and use.
2. The system should be responsive to users.
3. The system shall be designed to achieve high uptime, ensuring smooth appointment booking for pet owners and facilitating efficient clinic operation management by staff.

# Constraints
1. Develop and maintain the system within a reasonable cost that fits the veterinary clinic's budget.
2. Keep all pet medical records and owner information safe and secure within the system.
3. The system should be reliable for smooth booking and clinic operations.
4. Make scheduling appointments online a breeze for pet owners, even those not great with technology.


# Assumptions 
1. The target audience includes potential clients interested in booking appointments for their pets.
2. Users are familiar with basic web browsing and form submission.


