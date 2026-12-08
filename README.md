# Rent Collection Tracker

Rent Collection Tracker is an iOS application designed to help landlords and property owners manage rental properties, maintain tenant information, and track monthly rent payments in one place.

The application provides a centralized dashboard and an organized rental management workflow, helping landlords monitor their rental activities and maintain their records efficiently.

## 1. Application Overview

The application is designed for landlords and property owners who want to simplify their daily rental management activities.

### Key Objectives

- Simplify tenant and property management.
- Track monthly rent payments.
- Maintain individual landlord profiles.
- Provide secure authentication.
- Organize rental information in one application.

## 2. Features

### Authentication

- Landlord registration.
- Email and password login.
- Security PIN authentication.
- Forgot password functionality.
- Secure credential storage using Apple Keychain.
- Logout and session management.

### Landlord Profile Management

- Create and manage landlord profiles.
- Store landlord details.
- Upload and display profile photos.
- Maintain individual account information.

### Dashboard

- Centralized landlord dashboard.
- Overview of rental management information.
- Quick access to application modules.

### Tenant Management

- Maintain tenant information.
- Organize tenant records.
- Associate tenants with the appropriate landlord and property.

### Rent and Payment Tracking

- Maintain rent payment records.
- Track payment status.
- Organize rental payment information.

### Multiple Landlord Accounts

- Support multiple landlord accounts on the same device.
- Maintain separate landlord profiles.
- Associate properties, tenants, and payment records with their respective landlord IDs.
- Ensure account-specific data access.

## 3. Technology Stack

| Technology | Purpose |
|---|---|
| Swift | Application development |
| SwiftUI | User interface development |
| Xcode | Development environment |
| Apple Keychain | Secure credential storage |
| Local Persistence | Application data storage |

## 4. Application Architecture

The application follows a modular architecture to separate the user interface, business logic, authentication, and data management.


RentCollectionTracker
│
├── RentCollectionTrackerApp.swift
│
├── Authentication
│   ├── AuthenticationView.swift
│   ├── RegistrationView.swift
│   └── AuthViewModel.swift
│
├── OwnerProfile
│   ├── OwnerProfile.swift
│   ├── OwnerProfileService.swift
│   └── OwnerProfileView.swift
│
├── Dashboard
│   ├── DashboardView.swift
│   └── DashboardViewModel.swift
│
├── Services
│   ├── BiometricAuthService.swift
│   └── PersistenceService.swift
│
└── TenantManagement
    └── TenantRepository.swift


## 5. Security and Data Management

Security is an important part of the Rent Collection Tracker application.

- Apple Keychain is used for secure authentication-related storage.
- Sensitive credentials should not be stored as plain text.
- Landlord records should be associated with unique landlord identifiers.
- Each landlord should access only their own rental information.
- Authentication errors should be handled with meaningful messages.
- Authentication sessions should be managed securely.
