# Authentication Process Flow

This application's authentication and navigation system is built on a declarative architecture using two primary libraries: **Riverpod** for state management and **`go_router`** for navigation.

The core principle is that the UI never tells the app where to go. Instead, the UI changes the application's state, and the router reacts to those state changes to determine the correct screen to display.

### Login Process

The login process is a state-driven flow that results in a seamless redirection to the dashboard.

1.  **User Action:** A user enters their credentials on the Login Screen and taps the "Login" button.
    
2.  **State Update:** The UI triggers the `login()` method on the **`AuthNotifier`**.
    
3.  **Authentication:** The `AuthNotifier` makes an API call to the backend. Upon a successful response, it saves the received token using the `UserSessionService`.
    
4.  **Navigation Trigger:** The `AuthNotifier` then updates a shared state provider, `isAuthenticatedProvider`, to `true`.
    
5.  **Automatic Redirection:** The `go_router` is configured to listen to `isAuthenticatedProvider`. When it detects the state has changed to `true`, it automatically redirects the user from the login screen to the dashboard.
    

### Logout Process

The logout process is the inverse of the login process, driven by the same state change principle.

1.  **User Action:** The user taps the "Logout" button on the Dashboard Screen.
    
2.  **State Update:** The UI triggers the `logout()` method on the **`AuthNotifier`**.
    
3.  **Token Removal:** The `AuthNotifier` clears the authentication token using the `UserSessionService`.
    
4.  **Navigation Trigger:** The `AuthNotifier` then updates the `isAuthenticatedProvider` to `false`.
    
5.  **Automatic Redirection:** The `go_router` detects that the user's authentication status has changed. It automatically redirects the user back to the login screen, effectively ending their session.
    

By separating state management from navigation, this architecture ensures the app's flow is predictable, maintainable, and scalable.