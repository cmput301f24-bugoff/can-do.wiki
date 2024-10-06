# Event Management

### Event
| Responsibilities                                                                                  | Collaborators                |
|---------------------------------------------------------------------------------------------------|------------------------------|
| Store event details such as date, location, capacity, registration period, and event description. | EventManager, Firebase       |
| Track the list of entrants who have joined the waiting list.                                      | WaitingList                  |
| Generate unique QR codes for event promotion.                                                     | QRCodeScannerView            |
| Manage event state (open for registration, closed, ongoing, canceled).                            | EventManager, EventOrganizer |

### EventManager
| Responsibilities                                                                        | Collaborators                   |
|-----------------------------------------------------------------------------------------|---------------------------------|
| Create and manage multiple events, including updating event details or deleting events. | Event, Firebase, EventOrganizer |
| Handle participant selection for events from the waiting list using the lottery system. | WaitingList, Entrant            |
| Notify selected entrants and manage re-selection in case of declines.                   | Entrant, Firebase               |
| Track the status of events and waiting lists to facilitate organizer decisions.         | Event, WaitingList              |
| Handle cancellations and initiate new draws when necessary.                             | WaitingList, Entrant            |

### WaitingList 
| Responsibilities                                                            | Collaborators          |
|-----------------------------------------------------------------------------|------------------------|
| Maintain a list of entrants who are interested in joining a specific event. | Event, Entrant         |
| Allow entrants to join or unjoin the waiting list.                          | Entrant                |
| Randomly draw entrants from the list when instructed by the EventManager.   | EventManager, Firebase |
| Notify entrants about their position in the waiting list, if applicable.    | Entrant, Firebase      |
| Update waiting list when entrants cancel or event requirements change.      | EventManager, Entrant  |

### WaitingListView
| Responsibilities                                                                                  | Collaborators         |
|---------------------------------------------------------------------------------------------------|-----------------------|
| Display current status of the waiting list, including position for specific events.               | WaitingList, Entrant  |
| Allow entrants to manage their interest in events, including joining or leaving the waiting list. | WaitingList           |
| Provide notifications about changes in waiting list status.                                       | WaitingList, Firebase |

### WaitingListController
| Responsibilities                                                                                  | Collaborators         |
|---------------------------------------------------------------------------------------------------|-----------------------|
| Manage logic for displaying the current status of the waiting list, including position for specific events.               | WaitingList, Entrant  |
| Handle joining or leaving the waiting list for events. | WaitingList           |
| Manage notifications about changes in waiting list status.                                       | WaitingList, Firebase |

### EventListView
| Responsibilities                                                                 | Collaborators    |
|----------------------------------------------------------------------------------|------------------|
| Display a list of available events for entrants to view and join.                | Event, Entrant   |
| Allow filtering of events based on location, type, or availability.              | EventManager     |
| Provide navigation to EventDetailsView for more information on a selected event. | EventDetailsView |

### EventListController
| Responsibilities                                                                 | Collaborators    |
|----------------------------------------------------------------------------------|------------------|
| Handle logic for displaying a list of available events for entrants to view and join.                | Event, Entrant   |
| Manage filtering of events based on location, type, or availability.              | EventManager     |
| Handle navigation to EventDetailsController for more information on a selected event. | EventDetailsController |

### EventDetailsView
| Responsibilities                                                                        | Collaborators                     |
|-----------------------------------------------------------------------------------------|-----------------------------------|
| Display detailed information about an event, including description, date, and location. | Event                             |
| Allow entrants to join or unjoin the waiting list for the event.                        | WaitingList, Entrant              |

### EventDetailsController
| Responsibilities                                                                        | Collaborators                     |
|-----------------------------------------------------------------------------------------|-----------------------------------|
| Handle logic for displaying detailed information about an event, including description, date, and location. | Event                             |
| Manage joining or unjoining the waiting list for the event.                        | WaitingList, Entrant              |

### JoinedEventsView
| Responsibilities                                                                                  | Collaborators         |
|---------------------------------------------------------------------------------------------------|-----------------------|
| Display a list of events that the entrant has joined.                                             | Entrant, Event        |
| Allow entrants to manage their participation in joined events, including cancellations.           | EventManager, Entrant |
| Provide detailed information on each joined event.                                                | EventDetailsView      |

### JoinedEventsController
| Responsibilities                                                                | Collaborators         |
|---------------------------------------------------------------------------------|-----------------------|
| Handle logic for displaying the list of events an entrant has joined.            | Entrant, Event        |
| Manage the cancellation of participation in joined events.                       | EventManager, Entrant |
| Coordinate with JoinedEventsView to update the displayed information.            | JoinedEventsView      |

### AllEventsFragment
| Responsibilities                                                                               | Collaborators                 |
|------------------------------------------------------------------------------------------------|-------------------------------|
| Displays all events, provide filtering and sorting options.                                    | EventListView, Firebase       |

### HomeFragment
| Responsibilities                                                                               | Collaborators                 |
|------------------------------------------------------------------------------------------------|-------------------------------|
| Display a summary of suggested events, including upcoming events and user notifications.       | EventListView, Firebase       |
| Provide quick links to event registration and profile management.                              | RegistrationView, ProfileView |
| Enable access to user-specific actions such as joining waiting lists or viewing event details. | EventDetailsView              |

# User and Profile Management

### Entrant
| Responsibilities                                                           | Collaborators          |
|----------------------------------------------------------------------------|------------------------|
| Provide personal information such as name, email, and contact details.     | Firebase               |
| Join and unjoin event waiting lists.                                       | WaitingList, Event     |
| Accept or decline invitations to register for an event.                    | EventManager           |
| Receive notifications regarding lottery outcomes or event updates.         | EventManager, Firebase |
| Update profile information, including uploading/removing profile pictures. | ProfileView, Firebase  |

### ProfileView
| Responsibilities                                                                     | Collaborators     |
|--------------------------------------------------------------------------------------|-------------------|
| Display entrant profile information, including personal details and profile picture. | Entrant, Firebase |
| Allow entrants to update their personal information and preferences.                 | Entrant           |
| Allow uploading or removing of profile pictures.                                     | Entrant, Firebase |

### ProfileController
| Responsibilities                                                                     | Collaborators     |
|--------------------------------------------------------------------------------------|-------------------|
| Handle logic for displaying entrant profile information, including personal details and profile picture. | Entrant, Firebase |
| Manage updating of personal information and preferences.                 | Entrant           |
| Handle uploading or removing of profile pictures.                                     | Entrant, Firebase |

### RegistrationView
| Responsibilities                                                          | Collaborators         |
|---------------------------------------------------------------------------|-----------------------|
| Allow entrants to complete their registration for an event when selected. | EventManager, Entrant |
| Confirm registration and provide details about event participation.       | Event                 |

### RegistrationController
| Responsibilities                                                          | Collaborators         |
|---------------------------------------------------------------------------|-----------------------|
| Manage registration process for an event when an entrant is selected. | EventManager, Entrant |
| Confirm registration and provide details about event participation.       | Event                 |

### ProfileFragment
| Responsibilities                                                              | Collaborators         |
| ----------------------------------------------------------------------------- | --------------------- |
| Display entrant profile information, including name, contact details, and profile picture. | Entrant, Firebase     |
| Allow entrants to update personal details and manage profile picture.         | ProfilePictureGenerator, Entrant, Firebase |
| Provide options to manage notification preferences and opt-in/out options.    | NotificationManager, Entrant, Firebase     |

### DeviceIdentifier
| Responsibilities                                                           | Collaborators          |
| -------------------------------------------------------------------------- | ---------------------- |
| Manage the identification of entrants through their devices to support "username-less" login functionality. | Entrant, AuthenticationManager, Firebase |
| Generate unique device identifiers for entrants.                          | Entrant, Firebase      |

### ProfilePictureGenerator
| Responsibilities                                                                                       | Collaborators          |
| ------------------------------------------------------------------------------------------------------ | ---------------------- |
| Generate deterministic profile pictures based on the entrant's profile name if no picture is uploaded. | Entrant, ProfileView   |

### SignUpLoginView
| Responsibilities                                                                                   | Collaborators               |
|----------------------------------------------------------------------------------------------------|-----------------------------|
| Display options for signing up or logging in to the application.                                   | AuthenticationManager       |
| Provide an option for device ID logon to facilitate "username-less" authentication.                | DeviceIdentifierController  |
| Allow users to enter their credentials for account-based logon.                                    | AuthenticationController    |

### AuthenticationController
| Responsibilities                                                                                   | Collaborators               |
|----------------------------------------------------------------------------------------------------|-----------------------------|
| Handle user input for logging in or signing up with an account.                                    | Firebase, AuthenticationManager |
| Validate credentials and initiate the user session.                                                | AuthenticationManager       |
| Provide error handling and feedback for incorrect login attempts.                                  | SignUpLoginView             |

### AuthenticationManager
| Responsibilities                                                                                   | Collaborators          |
| -------------------------------------------------------------------------------------------------- | ---------------------- |
| Handle user authentication and identification, including device-based identification for entrants. | MainActivity, Firebase |
| Manage login and session handling for entrants, organizers, and administrators.                    | Firebase               |

# Organizer and Administrator

### EventOrganizer
| Responsibilities                                                                       | Collaborators               |
|----------------------------------------------------------------------------------------|-----------------------------|
| Create and post event details, including date, location, capacity, and waiting period. | Admin, Firebase             |
| Monitor sign-ups and manage the waiting list.                                          | Entrants, Firebase          |
| Draw participants from the waiting list once the sign-up period is over.               | Entrants, Admin, Firebase   |
| Handle event changes like cancellations or rescheduling.                               | Entrants, Admin             |
| Upload event poster images.                                                            | Firebase                    |
| Cancel sign-ups if necessary, triggering the system to pick another participant.       | Entrants, Firebase          |
| Set event visibility options and promotional efforts, including QR code generation.    | QRCodeScannerView, Firebase |

### OrganizerDashboardView
| Responsibilities                                                                | Collaborators       |
|---------------------------------------------------------------------------------|---------------------|
| Provide an overview of events created by the organizer.                         | Event, EventManager |
| Show waiting list details and selected participants for each event.             | WaitingList         |
| Allow organizers to manage event settings, including cancellations and updates. | Event, Firebase     |

### OrganizerDashboardController
| Responsibilities                                                                | Collaborators       |
|---------------------------------------------------------------------------------|---------------------|
| Handle logic for providing an overview of events created by the organizer.                         | Event, EventManager |
| Display waiting list details and selected participants for each event.             | WaitingList         |
| Manage event settings, including cancellations and updates. | Event, Firebase     |

### Administrator
| Responsibilities                                                        | Collaborators        |
|-------------------------------------------------------------------------|----------------------|
| Remove events that violate app policies or no longer meet requirements. | Event, EventManager  |
| Manage user profiles, including removing profiles if necessary.         | Entrant, ProfileView |
| Manage uploaded images and remove inappropriate content.                | Event, ProfileView   |

### AdminDashboardView
| Responsibilities                                                             | Collaborators            |
|------------------------------------------------------------------------------|--------------------------|
| Provide administrators with an overview of all events, profiles, and images. | Event, Entrant, Firebase |
| Allow administrators to remove inappropriate events, profiles, or images.    | Event, Entrant           |
| Handle flagged content and policy violations across the platform.            | Event, QRCodeScannerView |

### AdminDashboardController
| Responsibilities                                                             | Collaborators            |
|------------------------------------------------------------------------------|--------------------------|
| Provide logic for administrators to get an overview of all events, profiles, and images. | Event, Entrant, Firebase |
| Handle removal of inappropriate events, profiles, or images.    | Event, Entrant           |
| Manage flagged content and policy violations across the platform.            | Event, QRCodeScannerController |

### DashboardFragment
| Responsibilities                                                                                     | Collaborators                              |
|------------------------------------------------------------------------------------------------------|--------------------------------------------|
| Provide a consolidated view of actions and options available to users, depending on their role.      | OrganizerDashboardView, AdminDashboardView |
| Display personalized content for organizers, administrators, or entrants based on login credentials. | Firebase                                   |
| Allow switching between different dashboard views based on user roles.                               | OrganizerDashboardView, AdminDashboardView |

# Notification and Interaction

### NotificationManager
| Responsibilities                                                                                  | Collaborators          |
|---------------------------------------------------------------------------------------------------|------------------------|
| Manage the creation, storage, and retrieval of notifications for entrants.                        | Firebase, Entrant      |
| Send notifications to entrants based on events or system updates.                                 | EventManager, Firebase |
| Handle notification preferences for entrants, including enabling or disabling specific types.     | Entrant, NotificationsView |

### NotificationsView
| Responsibilities                                                                                   | Collaborators          |
|----------------------------------------------------------------------------------------------------|------------------------|
| Display a list of notifications for the entrant.                                                   | NotificationManager    |
| Allow individual notifications to be clicked and expanded into a pop-up style message.             | NotificationController |
| Provide interactive buttons on the expanded notification for further actions (e.g., dismiss, respond). | NotificationController |

### NotificationController
| Responsibilities                                                                | Collaborators          |
|---------------------------------------------------------------------------------|------------------------|
| Handle logic for displaying and managing individual notifications.               | NotificationManager    |
| Manage interactions with notifications, including expanding, dismissing, and responding. | NotificationsView   |
| Coordinate with NotificationsView to update the displayed list of notifications. | NotificationsView      |

### QRCodeManager
| Responsibilities                                                     | Collaborators                      |
| -------------------------------------------------------------------- | ---------------------------------- |
| Handle generation and storage of QR codes for event promotions.      | Event, Firebase, QRCodeScannerView |
| Store hash data of generated QR codes.                               | Event, Firebase                    |

### QRCodeScannerView
| Responsibilities                                                     | Collaborators    |
|----------------------------------------------------------------------|------------------|
| Allow entrants to scan promotional QR codes to view event details.   | EventDetailsView |
| Allow entrants to join waiting lists directly by scanning a QR code. | WaitingList      |

### QRCodeScannerController
| Responsibilities                                                     | Collaborators    |
|----------------------------------------------------------------------|------------------|
| Handle scanning of promotional QR codes to view event details.   | EventDetailsController |
| Manage joining waiting lists directly by scanning a QR code. | WaitingList      |

### GeolocationVerifier
| Responsibilities                                                            | Collaborators                |
| --------------------------------------------------------------------------- | ---------------------------- |
| Verify the geolocation of entrants when they join waiting lists.            | Event, WaitingList, Firebase |
| Ensure entrants meet any location-based requirements for event eligibility. | EventManager                 |

# System Management

### MainActivity
| Responsibilities                                                                         | Collaborators          |
|------------------------------------------------------------------------------------------|------------------------|
| Serve as the entry point for the application.                                            | HomeActivity, Firebase |
| Provide navigation options to various sections, including event lists and user profiles. | HomeActivity           |
| Handle authentication and user identification for session management.                    | Firebase               |

### RoleManager
| Responsibilities                                                         | Collaborators         |
| ------------------------------------------------------------------------ | --------------------- |
| Manage role-based permissions and access control for entrants, organizers, and administrators. | EventManager, EventOrganizer, Administrator, AuthenticationManager |
| Ensure only authorized actions are performed by users depending on their roles.   | EventManager, Firebase |

### FirebaseManager
| Responsibilities                                                              | Collaborators         |
| ----------------------------------------------------------------------------- | --------------------- |
| Manage interactions between the application and Firebase, including data storage, retrieval, and updates. | EventManager, Entrant, NotificationManager, Firebase |
| Handle authentication, user sessions, and secure data access through Firebase. | AuthenticationManager, Entrant, EventOrganizer       |
| Manage real-time synchronization of event details, waiting lists, and notifications. | Event, WaitingList, NotificationManager, Firebase    |