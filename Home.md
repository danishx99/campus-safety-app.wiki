### Tools and Technologies

- **Frontend**: 
  - **Figma**: We chose Figma for UI/UX design because of its collaborative features, ease of use, and the ability to create detailed mockups and prototypes efficiently.
  - **HTML, CSS, TailwindCSS**: HTML and CSS are standard technologies for structuring and styling web pages. TailwindCSS was selected for its utility-first approach, which speeds up development and ensures consistency in design without writing custom CSS.
  
- **Backend**: 
  - **Node.js, Express**: Node.js and Express were chosen for their scalability, non-blocking architecture, and vast ecosystem, making them ideal for building high-performance, real-time applications.
  - **Firebase, JWT**: Firebase provides real-time database and authentication services, which are essential for handling real-time notifications and user authentication. JWT is used for secure token-based authentication, ensuring that user sessions are safely managed.
  
- **Database**: 
  - **MongoDB**: MongoDB was selected for its flexibility in handling unstructured data and its scalability, which is crucial for managing varying data structures in incident reports and notifications.
  
- **Deployment**: 
  - **Azure App Service**: We chose Azure App Service for its seamless integration with the Microsoft ecosystem, robust scalability options, and ease of deployment, which simplifies the CI/CD pipeline.
  
- **CI/CD**: 
  - **GitHub, GitHub Actions**: GitHub and GitHub Actions were chosen for their integrated version control and CI/CD capabilities, providing automated testing, deployment, and a streamlined workflow.
  
- **Testing**: 
  - **Jest**: Jest was selected for its simplicity, speed, and powerful testing features, making it an ideal choice for ensuring code quality in a JavaScript-based project.
  
- **Project Management Tool**: 
  - **Trello**: Trello was chosen for its intuitive interface and flexibility, allowing us to track tasks and manage workflows effectively.
  
- **Communication**: 
  - **Discord**: Discord is used for its real-time communication features, which help the team stay connected and collaborate efficiently.
  
- **Development Environment**: 
  - **VS Code**: VS Code was chosen for its versatility, extensive library of extensions, and user-friendly interface, making it the preferred development environment for the team.

---

### Key Features: Design and Development Plan

#### 1. **Two Types of Users: Admin and User**

##### **Design Plan:**
- Define user roles and permissions in the database.
- Create separate dashboard views for Admins and Users.
- Implement role-based access control using middleware in Express.

##### **Development Plan:**
- **Backend**: Set up user roles in MongoDB. Implement middleware for role-based access control in Express.
- **Frontend**: Design and develop distinct dashboard views for Admins and Users in Figma, and implement them using HTML, CSS, and TailwindCSS.
  
##### **User Stories:**
- As an Admin, I want to access additional features that allow me to manage content and users.
- As a User, I want to have a simplified interface that allows me to interact with the system without seeing admin-specific controls.

##### **Acceptance Tests:**
- Ensure Admins can access and use all admin features.
- Verify that Users cannot access admin-specific features.

---

#### 2. **Authentication**

##### **Design Plan:**
- Design user flows for login, signup, and password reset.
- Integrate third-party authentication services.
- Implement JWT-based session management.

##### **Development Plan:**
- **Backend**: Implement routes for email-based login, third-party authentication (using Firebase), signup, and password reset. Implement JWT for session management.
- **Frontend**: Create login, signup, and password reset forms using Figma designs. Implement these in HTML, CSS, and TailwindCSS.

##### **User Stories:**
- As a User, I want to be able to log in using my email or a third-party service.
- As a User, I want to be able to reset my password using my email.

##### **Acceptance Tests:**
- Verify that users can log in using their email or a third-party service.
- Confirm that the password reset process sends a reset link to the user's email.
- Ensure JWT tokens are correctly issued and validated.

---

#### 3. **Emergency Alerts**

##### **Design Plan:**
- Create an admin interface for sending emergency alerts.
- Design a notification system that delivers alerts in real-time to all users.

##### **Development Plan:**
- **Backend**: Implement real-time notification services using Firebase for push notifications and MongoDB for storing alert data.
- **Frontend**: Develop the admin interface for sending alerts and user interfaces for receiving them.

##### **User Stories:**
- As an Admin, I want to send real-time emergency alerts to all users.
- As a User, I want to receive real-time emergency alerts from admins.

##### **Acceptance Tests:**
- Verify that admins can send emergency alerts.
- Ensure users receive emergency alerts in real-time.

---

#### 4. **Incident Reporting**

##### **Design Plan:**
- Design a form for users to report incidents.
- Create an admin interface for viewing and managing incident reports.
- Implement a status tracking system for reported incidents.

##### **Development Plan:**
- **Backend**: Create API endpoints for submitting and managing incident reports. Implement status tracking in MongoDB.
- **Frontend**: Develop user interfaces for incident reporting and admin interfaces for incident management.

##### **User Stories:**
- As a User, I want to report incidents directly through the app.
- As an Admin, I want to view, manage, and respond to reported incidents.

##### **Acceptance Tests:**
- Verify that users can report incidents and track their status.
- Confirm that admins can view, manage, and respond to incident reports.

---

#### 5. **Safety Resources**

##### **Design Plan:**
- Design an interface for admins to upload safety resources.
- Develop a user interface for viewing safety resources.

##### **Development Plan:**
- **Backend**: Implement routes for uploading, storing, and retrieving safety resources.
- **Frontend**: Create user and admin interfaces for managing and viewing safety resources.

##### **User Stories:**
- As an Admin, I want to upload safety tips, locations, and contact numbers for users.
- As a User, I want to view safety resources like tips, locations, and important contact numbers.

##### **Acceptance Tests:**
- Verify that admins can upload safety resources.
- Ensure users can view all uploaded safety resources.

---

#### 6. **Real-time Notifications**

##### **Design Plan:**
- Design an admin interface for sending custom notifications.
- Create a user interface for receiving real-time notifications.

##### **Development Plan:**
- **Backend**: Implement real-time notification services using Firebase.
- **Frontend**: Develop interfaces for sending and receiving notifications.

##### **User Stories:**
- As an Admin, I want to send custom notifications to users in real-time.
- As a User, I want to receive custom notifications sent by admins.

##### **Acceptance Tests:**
- Verify that admins can send custom notifications.
- Ensure users receive custom notifications in real-time.

---

#### 7. **Location Services**

##### **Design Plan:**
- Design user interfaces for live location sharing and viewing transportation API data.
- Create admin interfaces for sending location-based notifications.

##### **Development Plan:**
- **Backend**: Integrate with the transportation group's API for location tracking. Implement location-based notifications.
- **Frontend**: Develop user interfaces for live location sharing and admin interfaces for location-based notifications.

##### **User Stories:**
- As a User, I want to share my location in real-time.
- As an Admin, I want to send notifications to users based on their location.

##### **Acceptance Tests:**
- Verify that users can share their location in real-time.
- Ensure admins can send notifications to users in a specific area based on their location.

#### 8. **Rental Services for Emergencies**

##### **Design Plan:**
- Create admin interfaces for rental services in order to respond to emergencies.

##### **Development Plan:**
- **Backend**: Integrate with the transportation group's API for rental services.
- **Frontend**: Develop user interfaces and show routes on a map.

##### **User Stories:**
- As an Admin, I want to rent transport so I can respond to user emergencies.

##### **Acceptance Tests:**
- Ensure admins can send rent transport services and view routes.

#### 9. **Event Safety Notifications**

##### **Design Plan:**
- Design user interfaces to display notifications about safety measures during large campus events.
- Create admin interfaces for configuring and sending event-based safety alerts.

##### **Development Plan:**
- **Backend**: Integrate with the Events & Activities App’s API to retrieve data about large events. Implement logic to trigger safety notifications when certain event criteria are met.
- **Frontend**: Develop user interfaces for displaying event-related safety notifications to users and admin interfaces for managing these alerts.

##### **User Stories:**
- As a User, I want to receive safety notifications during large campus events to stay informed about potential risks.
- As an Admin, I want to send safety alerts to users during large events to ensure their safety.

##### **Acceptance Tests:**
- Verify that users receive safety notifications when attending large events.
- Ensure admins can configure and send event-based safety notifications effectively.


### Collaboration Goals and Technical Specifications

The Campus Safety App will collaborate with the Campus Navigation and Transportation App to provide real-time access to rental services, allowing Campus Protection Services to respond to incidents efficiently by optimizing transport routes. Additionally, integration with the Events & Activities App will enable the delivery of safety notifications during large events, ensuring users are alerted to potential risks in real-time. The technical implementation will involve API integration for accessing transportation data, including availability and location of rental services, and event data for identifying high-traffic areas. This integration will support route optimization and push notifications for safety protocols. The infrastructure will prioritize secure data transmission and storage, with scalable systems capable of managing real-time data from multiple sources.


