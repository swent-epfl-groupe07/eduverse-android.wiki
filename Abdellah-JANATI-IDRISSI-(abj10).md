## Overview

During this sprint, I worked on various aspects of the project, including the implementation of key features, improvement of the user experience, ensuring that the app’s structure and functionality remain robust, and reviewing my collaborators work. The primary areas of focus were authentication, loading screen, user experience enhancements, and a calculator feature. Throughout the process, I prioritized organizing the codebase, enhancing usability, and maintaining consistent testing to prevent regressions.

## Achievements

1. **Authentication and Login Testing**  
   I completed the authentication folder and the implementation of a `SignIn` component, which included both the sign-in functionality and comprehensive login tests. This was critical to improve the organization of the project and to ensure the login feature was robust. I verified that users could successfully log in with valid credentials and receive appropriate error messages for invalid inputs. Additionally, I tested the navigation to the dashboard after a successful login.

2. **Navigation and Loading Screen Integration**  
   I worked on integrating a new `LoadingScreen` into the navigation flow to ensure smoother transitions between the login screen, loading screen, and dashboard. This task involved updates to `MainActivity`, `SignInScreen`, and `NavigationActions`. 

3. **Permission Denied Screen**
   Additionally, I added a `PermissionDeniedScreen` into a new class to handle camera permission requests more gracefully, improving both user experience and app reliability. I also made UX improvements by ensuring transitions were smooth and user-friendly.

4. **Calculator Feature**  
   The addition of the calculator in `CalculatorScreen` feature represented a significant expansion of the app’s functionality. I added the necessary files in the UI, main, and test directories and ensured that this feature was well-integrated into the existing navigation flow. I also updated `MainActivity` and `NavigationActions` to support the new functionality. This feature was tested thoroughly to ensure that navigation to and from the calculator screen worked as expected.

## Challenges

- **Technical Issues with Emulator**: During this sprint, I encountered several technical difficulties, particularly with the Android emulator, which didn't work correctly. This caused delays in testing the implemented features, especially during the integration of the calculator and loading screens.
  
- **Balancing Feature Development with Testing**: While I focused heavily on developing new features, I realized that more emphasis on automated testing was needed. I relied on manual testing for most of the sprint but recognized that adding unit tests and integrating them into the CI pipeline would be essential for maintaining the app's quality over time.

## Lessons Learned

1. **The Need for Continuous Testing**: I’ve realized that thorough testing is critical, not just during development but continuously. Automating the testing process and ensuring that all critical features are covered will be a priority moving forward.

2. **User Experience as a Priority**: Throughout this sprint, I understood the importance of focusing on the app’s transitions smoothness and intuitiveness, which highlight how critical UX is for user retention.

## Next Steps

- Focus on adding unit tests for all new features and integrating these tests into the CI pipeline to prevent regressions in future releases.
- Improve documentation for newly added components, such as the `SignIn` component and the calculator feature, to ensure maintainability.
- Continue enhancing user experience, and ensure that new features are consistently aligned with the app's overall design, functionalities, and User Stories.
