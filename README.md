# BookHere — Property Rental & Booking Mobile App

A cross-platform mobile experience for discovering rental properties, reviewing listings, making booking requests and managing reservations from a single app.

**React Native · Expo · TypeScript · WordPress REST APIs · Payment integrations**

> Professional project showcase · iOS & Android · Developed as part of a team

## Project overview

BookHere brings a property rental marketplace to mobile devices. Instead of moving between a website, checkout and separate account tools, guests can discover properties, review details, enter booking information and access their reservation-related activity through the mobile application.

The project connects a React Native interface to an existing marketplace backend and provides dedicated screens for property search, listing details, booking, checkout and account management.

## Complete booking flow

![Illustrated guest journey from property discovery to reservation management](assets/booking-workflow.svg)

| Stage | Customer experience |
| --- | --- |
| Discover | Explore properties through the home and search screens. |
| Evaluate | Review listing information, pricing, photographs and location. |
| Book | Enter dates, guest information and booking details using dedicated forms, including an instant-booking path. |
| Checkout | Select an available payment method and enter the corresponding checkout flow. |
| Manage | Access bookings, reservations, invoices, messages and account information. |

The diagram is a high-level illustration of the reviewed application modules rather than a recording of a live booking.

## Product modules

| Module | Responsibilities |
| --- | --- |
| Authentication & onboarding | Account access and the initial application experience. |
| Home & property discovery | Property browsing and entry points to listing search. |
| Search results | Browse matching properties and navigate to listing details. |
| Listing details | Property information, images, location and booking entry points. |
| Booking | Dedicated booking and instant-booking forms. |
| Payments | Payment-method selection and provider-specific checkout screens. |
| Account dashboard | Bookings, reservations, invoices, messages, wallet and profile. |
| Device integrations | Dependencies for maps, location, media selection, notifications and secure storage. |

## Booking and payment workflows

![Booking requests, payment method screens and account dashboard](assets/payment-workflow.svg)

The reviewed source contains dedicated modules for **Stripe**, **PayPal** and **Thai QR payments** as well as a payment-selection screen. Keeping provider-specific screens separate allows each checkout experience to be handled independently of the main booking interface.

The account dashboard provides a separate destination for reservation-related information, invoices, messages, wallet and profile management.

Payment availability depends on backend configuration. The presence of payment screens and SDKs does not establish that every provider is enabled in production or that live transactions have been validated.

## Architecture

![BookHere mobile application architecture](assets/system-architecture.svg)

The mobile application is organised around feature-specific screens, shared components and application services, with React Navigation managing the navigation hierarchy. Axios supports HTTP communication with the marketplace backend. Native capabilities are integrated through Expo and React Native libraries, while the checkout area has provider-specific screens and a Stripe native SDK dependency.

The architecture is a conceptual integration view; the backend implementation and production infrastructure are outside the reviewed mobile repository.

## Engineering highlights

- **Cross-platform development.** A shared React Native and TypeScript codebase for Android and iOS, supported by Expo tooling.
- **Feature-oriented organisation.** Authentication, discovery, listing details, booking, payments and dashboard workflows are organised into distinct screen modules.
- **Structured navigation.** React Navigation's stack, bottom-tab and drawer packages support both linear journeys and account navigation.
- **Backend integration.** The mobile client communicates with the marketplace through REST API-based application services.
- **Booking-oriented interfaces.** React Hook Form and calendar dependencies support the data-entry and date-selection needs of a rental marketplace.
- **Payment separation.** Different checkout providers are represented by dedicated screens rather than a single payment interface.
- **Native capabilities.** The dependency set includes maps, location, image selection, notifications, secure storage, document printing and sharing.
- **Build tooling.** Expo development client and EAS configuration are present in the reviewed source, providing a foundation for native build and release workflows.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Mobile framework | React Native, Expo |
| Language & UI | TypeScript, React |
| Navigation | React Navigation — stacks, tabs and drawer |
| API communication | Axios, WordPress REST API integration |
| Forms & dates | React Hook Form, React Native Calendars |
| Maps & device features | React Native Maps, Expo Location, ImagePicker, Notifications |
| Payment integration | Stripe React Native SDK; PayPal and Thai QR checkout screens |
| Device utilities | Expo SecureStore, Print, Sharing, WebBrowser and WebView |
| Build tooling | Expo development client, EAS CLI and EAS configuration |

The reviewed source snapshot declares Expo SDK 51, React Native 0.74, React 18.2, TypeScript 5.3 and React Navigation 6. These versions describe that snapshot, not necessarily the currently deployed application.

## Professional contribution

My work on BookHere focuses on cross-platform mobile development with React Native and Expo, integrating marketplace REST APIs and working on payment-related flows and mobile release workflows.

The project was developed as part of a team. This showcase describes the application and its engineering approach without implying sole ownership of the entire platform.

## Project documentation

[BookHere Documentation](https://github.com/dot-create/BookHere-documentation) is a separate public project documentation hub, built to make product guides easier to navigate and search.

## About this repository

This repository contains the project overview and original architecture and workflow illustrations. The mobile application source code is not included. The diagrams are illustrative, and the live booking, payment and app-store release status were not independently tested during this review.
