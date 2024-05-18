## Table of Context 
1. [Introduction](#1.Introduction)
2. [System Architecture](#2.SystemArchitecture)
3. [Design Patterns and Principles](#3.DesignPatternsandPrinciples)
4. [Data Design](#4.DataDesign)
5. [User Interface](#5.UserInterface)
6. [Dependencies](#6.Dependencies)

## 1.Introduction
This Software Design Document (SDD) outlines the design specifications for the Veterinary Appointment Booking System (VABS). VABS is a web-based application designed to streamline appointment scheduling and management for a veterinary clinic. The system caters to two primary user roles: clinic staff and pet owners.

### 1.1 Purpose
* Clearly define VABS functionalities (online booking, pet profiles, etc.)
* Establish a foundation for development, testing, and maintenance. 

### 1.2 Scope
* Online appointment booking for pet owners.
* Secure user access for clinic staff and pet owners (optional account).
* Pet and owner profile management.
* Appointment notifications and reminders.

## 2. System Architecture
* Presentation Layer: Web interface for clinic staff and pet owners.
* Application Layer: Handles appointment management, user authentication, profile management, and notifications.
* Data Layer: Stores appointment, user, and pet information.
* Security Layer: Ensures data security and user authentication.
* Integration Layer (Optional): Integrates with payment gateways and third-party APIs.
* Infrastructure Layer: Hosts web and database servers, with backup systems in place.
### 2.1 Architecture
![](https://github.com/EmanHammash03/Online-appointment-booking-system/blob/main/ar.png)

### 2.2 Sequence diagram
![](https://github.com/EmanHammash03/Online-appointment-booking-system/blob/main/seq.png)

## 3. Design Patterns and Principles
![](https://github.com/EmanHammash03/Online-appointment-booking-system/blob/main/SoWkIImgAStDuShCAqajIajCJbLmpClCJSnHgEPI009jXTp4xDJW_DAy50rDAuMo_CmKhbekhkISnE9Y1PVyT6AKEIUMu5M6ORTROd99Vb4bN5DoKMfYIIf43gGFma9n1z5Q46uYNWiqH6ngzFH0TY7pGGPneRWQhWpAHvM5Qy8kgwjROmUpc0je1aBS3cmpI2D226ovGsfU2Z020G00.png)

## 4. Data Design 
ERD
![](https://github.com/EmanHammash03/Online-appointment-booking-system/blob/main/Screenshot%202024-05-18%20205644.png)
![](https://github.com/EmanHammash03/Online-appointment-booking-system/blob/main/hP913eCW44Ntd8Abjde1L_O2riGJK9rG4aK3s2wQthqWA5H9LtMZVkQ_-GoKKX6Xvg57RK-an3Ke_49OFpdcP802DqemJfqa9sWPo9rAgAvZNBdVySb15FXgNcZHpeQRXBniZyesIlO5I1s0WggqFqbNWzEbqqEuhdcChFFEnlOwclsIZnD7NAZfRV9vhz7Mr0V3ajvObWzlidgunTNwHl.png)

## 5. User Interface
### 5.1 Wireframe
![](https://github.com/EmanHammash03/Online-appointment-booking-system/blob/main/Sign%20in%20Page%20wireframe.png)
![](https://github.com/EmanHammash03/Online-appointment-booking-system/blob/main/Sign%20up%20Page%20wireframe.png)
![](https://github.com/EmanHammash03/Online-appointment-booking-system/blob/main/Home1.png)
![](https://github.com/EmanHammash03/Online-appointment-booking-system/blob/main/Detail%20Doctors1.png)
![](https://github.com/EmanHammash03/Online-appointment-booking-system/blob/main/verification%20page1.png)
### 5.2 Mockup
![](https://github.com/EmanHammash03/Online-appointment-booking-system/blob/main/Sign%20in%20Page.png)
![](https://github.com/EmanHammash03/Online-appointment-booking-system/blob/main/Sign%20up%20Page.png)
![](https://github.com/EmanHammash03/Online-appointment-booking-system/blob/main/Home.png)
![](https://github.com/EmanHammash03/Online-appointment-booking-system/blob/main/Detail%20Doctors.png)
![](https://github.com/EmanHammash03/Online-appointment-booking-system/blob/main/Home-1.png)

### 5.3 Prototype link
[Figma link](https://www.figma.com/proto/MkLWlCdiu5FwmHQKbJDKjs/VBS?type=design&node-id=1-175&t=eLsMM6VylDZzxQeo-1&scaling=min-zoom&page-id=0%3A1&starting-point-node-id=1%3A175&mode=design)


## 6. Dependencies

