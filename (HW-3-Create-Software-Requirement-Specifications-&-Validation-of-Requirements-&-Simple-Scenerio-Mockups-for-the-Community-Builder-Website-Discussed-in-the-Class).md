# Software Requirements Specification for Community Builder Website

## 1. Introduction

### 1.1 Purpose
This document aims to outline the Community Builder website's functionalities, system interactions, user interface, and requirements to guide the development team towards a comprehensive understanding and implementation.

### 1.2 Scope
The Community Builder website is designed to support the creation, management, and engagement within online communities. It encompasses features like community browsing, user profiles, content sharing according to templates, and various interactive elements such as upvoting and downvoting.

## 2. Overall Description

### 2.1 Product Perspective
The Community Builder is envisioned as a standalone platform that facilitates specialized community engagement, content sharing, and interaction, integrating a simplistic login mechanism and user profile management.

### 2.2 Product Features
- **Community Management:** Options to create and archive communities, unique naming, immutable deletion.
- **User Profiles:** Simplified login, profile customization, nickname selection, and anonymity.
- **Content Management:** Template-based content creation, edit tracking, interactive voting.
- **User Interaction:** Following mechanism, activity tracking, specific roles within communities.
- **Reporting System:** Enables reporting of content or users.

### 2.3 User Classes and Characteristics
- **Community Owners:** Control over community management and content templates.
- **Moderators:** Ability to manage content and users, except for removing other moderators.
- **General Users:** Engage in community activities, content interaction, and social following.

## 3. System Features and Requirements

### 3.1 Functional Requirements

1. **Community Creation and Management**
   - Ability to create communities with unique identifiers and descriptions.
   - Archiving instead of deletion for communities.

2. **User Account System**
   - Simplified login with name and password.
   - Profile customization with pictures and nicknames, supporting anonymity.

3. **Content Creation and Interaction**
   - Template-driven content creation.
   - Editing feature with "edited" label indication.
   - Upvoting and downvoting capabilities.

4. **Sorting and Filtering**
   - Options for content sorting: recent, trending, hot.

5. **Reporting and Moderation**
   - Reporting functionalities for users.
   - Defined roles and permissions for community moderation.

6. **User Interaction**
   - User follow system with visibility on follower counts.

### 3.2 Non-Functional Requirements

1. **Performance Requirements**
   - Efficient loading and interaction response times.

2. **Security Requirements**
   - Secure handling of personal data and credentials.

3. **Usability Requirements**
   - Intuitive and accessible user interface.

## 4. External Interface Requirements

### 4.1 User Interfaces
- Designed for clarity and ease of navigation in community and content interaction.

### 4.2 Hardware Interfaces
- Compatibility across various devices and web browsers.

### 4.3 Software Interfaces
- Backend support for web services and database management.

## 5. Other Non-Functional Requirements

### 5.1 Scalability
- Capability to support an increasing volume of users and communities.

### 5.2 Legal Requirements
- Adherence to applicable data protection and privacy laws.

## 6. Validation Requirements
The development process includes:
- **Stakeholder Review:** Feedback collection from users, developers, and investors.
- **Prototype Testing:** Early testing of the website for user feedback.
- **Continuous Feedback Loop:** Regular updates and refinements based on user input.

## 7. Requirements Final 

### Functional Requirements

**Community Management**

1. **Create Communities:** Allow users to create communities by defining community name, post templates, and description.
2. **Post Templates:** Provide a mechanism to create information schemas for posts to define shared information types.
3. **Multiple Schemas:** Allow builders to create multiple schemas as needed.
4. **Data Fields:** Enable adding data fields to schemas, marking them as required or optional, with specified data types (e.g., geolocation, date, text, image, audio, video).
5. **Unlimited Fields:** No limit on the number of data fields in a schema.
6. **Schema Management:** Provide mechanisms to create, update, and delete schemas after community creation.
7. **Enforced Schema Selection:** Require users to choose a community-specific schema before posting.

**Authorization, Roles, and Permissions**

8. **Roles:** Include roles such as "Owner," "Creator," "Moderator," and "User," with "User" as the global default role.
9. **Creator Role:** Assign one "Creator" per community, who cannot be changed.
10. **Promotion/Demotion:** Allow "Creator" to promote/demote "Users" to/from "Owner."
11. **Owner Restrictions:** Prevent "Owners" from demoting or kicking other "Owners."
12. **Moderator Role:** Allow "Creators" and "Owners" to promote/demote "Users" to/from "Moderator."
13. **Moderation Powers:** Allow "Moderators" to kick "Users" and edit/delete their posts.
14. **Reporting:** Enable "Users" to report posts and "Moderators."

**Identity Management**

15. **Profile Page:** Provide a profile page for each "User."
16. **Profile Customization:** Allow "Users" to have an avatar, description, and username.
17. **Manage Identity:** Enable "Users" to create/update/delete profile information.
18. **Community Roles:** Display a list of all communities subscribed to and roles assigned on the profile page.
19. **Manage Subscriptions:** Allow "Users" to manage community subscriptions on the profile page.

**Security and Interaction**

20. **No Direct Messaging:** Disallow direct messaging between "Users."
21. **View Profiles:** Allow "Users" to view other "Users'" avatars, descriptions, and community subscriptions.
22. **Post Interaction:** Allow "Users" to like/upvote and comment on posts.
23. **Authentication:** Provide an authentication mechanism.
24. **Post Priority:** Prioritize most liked/upvoted posts in community main pages.
25. **Community Tags:** Allow "Creators" and "Owners" to tag/label communities.
26. **Community Recommendations:** Recommend communities to "Users" based on tags of subscribed communities.
27. **Private Communities:** Allow communities to be made private, with recruitment via invitation only.
28. **Search Mechanism:** Provide search mechanisms for finding communities and posts.

### Non-Functional Requirements

1. **Scalability:** The system should handle a large number of users, communities, and posts efficiently.
2. **Performance:** Ensure quick response times for all actions, especially searching and schema-related operations.
3. **Usability:** The user interface should be intuitive and easy to navigate for all user roles.
4. **Security:** Implement robust security measures to protect user data and community content.
5. **Reliability:** Ensure high availability and minimal downtime.
6. **Maintainability:** Codebase should be modular and well-documented to facilitate maintenance and updates.
7. **Data Integrity:** Ensure accurate and consistent data, especially in schema management and role assignments.
8. **Compliance:** Adhere to relevant data protection and privacy regulations.


