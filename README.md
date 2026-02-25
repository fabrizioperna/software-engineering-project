# Automated Office Hours Booking System – Software Engineering Project

## Overview

This project presents the full software engineering design of an automated university office hours booking system. The goal of the system is to reduce email-based coordination between students and professors by providing a structured platform for booking, managing, and notifying appointments. The system is designed to integrate with an existing university legacy system (Delphi), with particular attention to security and data consistency.

## System Actors

- **Student**
  - Select professor
  - Book office hour slots
  - Cancel bookings
  - View booking status
  - Receive notifications

- **Professor**
  - Manage calendar and time slots
  - Accept / reject bookings
  - Cancel appointments
  - Manage notice board
  - Configure default slot settings

## System Architecture

The system is composed of two main subsystems:

- **Booking Manager**
  - Manages booking lifecycle
  - Ensures state consistency
  - Handles slot allocation

- **Notification Subsystem**
  - Notifies students and professors
  - Reacts to booking state changes

## Functional Requirements

Key functionalities include:

- Booking creation and cancellation
- Slot management (fixed or variable duration)
- Booking state transitions (pending, confirmed, rejected, cancelled)
- Professor notice board management
- Default configuration management

## Non-Functional Requirements

- **Usability**
- **Availability**
- **Performance**
- **Reliability**
- **Security (legacy protection)**
- **Maintainability**

## UML Modeling

The project includes:

- Use Case Diagrams
- Sequence Diagrams
- Activity Diagrams
- Class Diagram
- OCL constraints for model validation

## Design Patterns Used

### Observer
Used to notify students and professors when booking states change, ensuring consistency between the Booking Manager and user views.

### Decorator
Used to extend notice board announcements with additional features such as:
- Surveys
- Events
- Comments
