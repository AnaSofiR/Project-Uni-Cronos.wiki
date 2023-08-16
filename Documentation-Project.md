# **1. Introduction**
## **1.1. Purpose**
The purpose of the web application is to generate customized schedules for university students from a database of course subjects. The application is being developed with the goal of allowing students to configure their individual preferences and restrictions, such as preferred teachers, desired subjects and other similar criteria. The fundamental purpose of this application is to optimize and simplify the process of creating schedules, considering the unique preferences of each student. In short, the application seeks to provide students with an efficient tool to generate academic schedules that fit their specific needs and preferences.

## **1.2. Scope**
**a)** The software product to be produced is a university timetable generation web application.

**b)** The application will allow university students to enter their schedule preferences, preferred professors, desired subjects and other relevant criteria. With this information, the application will generate personalized academic schedules for each student.

**c)** The application aims to simplify the process of creating schedules for university students. Benefits include the ability to create schedules that are tailored to each student's preferences and constraints, which in turn enhances the academic experience and reduces the complexity of the manual class scheduling process.

**d)** This scope description is consistent with the overall focus of the application and aligns with the goals of providing customized schedules based on student preferences and the college course database.

## **1.3. Product Overview**
### **1.3.1. Product Perspective**
Uni-Cronos is a web application that optimizes the creation of university schedules based on the user's needs and preferences. Unlike manual schedule creation, our service saves users time and recommends schedules based on preferred professors, preferred class times, and more. The goal of Uni-Cronos is to provide students with an easy-to-use tool that simplifies the process of creating personalized university schedules, ultimately making the scheduling experience efficient and enjoyable for students.

**System Interfaces:**
Uni-Cronos interacts with university systems to access course information, professors, and available schedules, allowing seamless integration with the existing infrastructure.

**User Interfaces:**
The Uni-Cronos user interface allows users to input their preferences and needs for schedule creation in an intuitive and efficient manner.

**Hardware Interfaces:**
The application runs on standard web browsers and doesn't require specific hardware beyond standard computing devices.

**Software Interfaces:**
Uni-Cronos could interact with existing Learning Management Systems (LMS) to access course and user information.

**Communication Interfaces:**
The application could communicate with servers to access course and schedule databases, as well as to provide recommendations and results to users.

**Memory:**
Uni-Cronos uses system memory to temporarily store user data and preferences while generating schedules.

**Operations:**
Users interact with Uni-Cronos by inputting their preferences, reviewing recommended schedules, and adjusting as necessary.

**Site Adaptation Requirements:**
Uni-Cronos must be adaptable to different university systems and their respective course and schedule structures.

This detailed product perspective provides a clearer understanding of how Uni-Cronos integrates into the university environment and operates to provide an efficient and satisfying solution for students.

### **1.3.2. Product Functions**
Uni-Cronos offers several key functions to optimize the efficient and personalized creation of university schedules:

**1.** Schedule Generation: Uni-Cronos automatically creates university schedules based on user preferences, such as preferred professors, class times, and available days.

**2.** Schedule Recommendations: The application suggests multiple alternative schedules, allowing users to select the option that best fits their needs.

**3.** Schedule Customization: Users can make manual adjustments to recommended schedules, such as changing classes, adding notes, and managing overlaps.

**4.** Course Management: Uni-Cronos allows users to easily view and manage the courses they are enrolled in, eliminating the need to manually track information.

**5.** Notifications and Reminders: The application can send reminders and notifications to users about schedule changes, deadlines, and other important events.

### **1.3.3. User Characteristics**
Uni-Cronos is designed to meet the needs and characteristics of the following user groups:

**1.** University Students: Mainly students from educational institutions who need to create effective and convenient class schedules.

**2.** Professors and Academic Staff: Those who need to coordinate their schedules and classes with student preferences.

**3.** Academic Administrators: Personnel responsible for institutional course and schedule management and planning.

### **1.3.4. Limitations**
The following is an overview of other elements that will limit the provider's options, including:

**a)** Regulatory Policies: Uni-Cronos must comply with current educational regulations and norms at academic institutions where it will be implemented, which may influence how information is collected, stored, and presented.

**b)** Hardware Limitations: The system must operate on a variety of devices and platforms, which may entail restrictions regarding hardware requirements and compatibility.

**c)** Interfaces with Other Applications: Uni-Cronos must be capable of integrating with Learning Management Systems (LMS) and other relevant applications in the university environment, which may require the implementation of standard interfaces.

**d)** Parallel Operation: The application must be able to function simultaneously with other tools and systems used by users, which may impact resource availability.

**e)** Audit Functions: Uni-Cronos may require audit functions to track changes in schedules and user preferences, which could influence the resources needed for record storage.

**f)** Control Functions: The application must provide clear controls for users to manage and adjust their schedules, which could require an intuitive interface and specific functionalities.

**g)** Signal Handshake Protocols: In the case of interaction with other systems, Uni-Cronos must follow standard signal handshake protocols to ensure effective communication.

**h)** Quality Requirements: System reliability and availability are critical to providing a positive user experience, which could influence testing and code quality.

**i)** Application Criticality: While Uni-Cronos is not related to critical security or health functions, it is still essential for users' academic experience, requiring a high level of performance and usability.

**j)** Security and Protection Considerations: Uni-Cronos must implement security measures to protect user data privacy, which could influence architecture and data management.

**k)** Physical/Mental Considerations: The user interface must be accessible and understandable for a variety of users with different physical and mental abilities, which may require customization options and additional support.

## **1.4. Technical Concepts**

- Automated Schedule Creation: The process by which Uni-Cronos automatically and efficiently generates university schedules based on user preferences.
- Recommended Schedule: A schedule proposed by Uni-Cronos that aligns with the user's preferences and needs.
- Intuitive User Interface: The design of the Uni-Cronos interface that allows users to interact in a simple and understandable manner.
- User Preferences: Options and constraints provided by the user, such as preferred schedules and favorite professors, that guide schedule generation.
- Users with Functional Diversity: Individuals with different physical, cognitive, or sensory abilities who may require specific adaptations to access and use Uni-Cronos effectively.
- Usability: Uni-Cronos' ability to be easily and effectively used by users, regardless of their level of technical expertise.
- Schedule Customization: A feature that allows users to manually adjust schedules generated by Uni-Cronos according to their preferences and needs.

# **2. References**
**a) Input/output forms, cost analysis studies or user surveys:**
The SRS will include examples of the schedule preference formats that students will enter, as well as the formats of the schedules generated as output. In addition, the results of a cost analysis that examines the time and resource savings of using the application compared to manual creation of schedules will be provided. User surveys will not be conducted as part of this SRS.

**b) Supporting or background information:**
Background information will be provided on common challenges faced by students when creating college schedules, including the difficulty of adjusting classes according to individual preferences and constraints.

**c) Description of the problems to be solved by the software:**
The software aims to address the problems of inefficiency and complexity in creating academic schedules for college students. It seeks to solve the difficulty of accommodating individual preferences, such as choice of teachers, subjects and schedules.

**d) Special packaging instructions and requirements:**
SRS will provide detailed instructions for packaging code and media securely, especially considering student data privacy and software export regulations. These instructions are an integral part of the SRS requirements.

# **3. Specific Requirements**
## **3.1. External Interfaces**
**a) Item Name:** Student Preferences
**b) Description of Purpose:** This interface allows students to enter their schedule preferences, including preferred teachers, desired subjects and restrictions.
**c) Input source or output destination:** Input from students through forms in the web application.
**d) Valid range, accuracy and/or tolerance:**  Students can enter multiple preferences and restrictions, ensuring that they are consistent and within system limits.
**e) Units of measurement:** N/A
**f) Time synchronization:** Preferences are entered prior to schedule generation, and students can adjust them at any time before the end of the process.
**g) Relationships to other inputs/outputs:** Student preferences directly affect the generation of customized schedules.
**h) Formats/screen layout**: Students will see online forums where they will enter their schedule preferences.
**i) Window formats/organization**: N/A
**j) Data formats:** Students will provide data such as preferred teacher lists and desired subjects in a specific format.
**k) Command formats:** N/A
**l) Final messages:** Students will receive a confirmation message once they enter their preferences.

## **3.2. Functions**
1. The system must allow students to enter their schedule preferences.
2. The system must validate the preferences entered to ensure that they are consistent.
3. The system must access the university course database.
4. The system must consider teacher availability when generating schedules.
5. The system must assign courses so that there are no scheduling conflicts for a student.
6. The system must consider classroom location restrictions when generating schedules.
7. The system should generate multiple scheduling options for students to choose from.
8. The system must allow students to adjust their preferences after initial generation.
9. The system should display the generated schedules in an easy-to-understand format.
10. The system should allow students to print or export their schedules.
11.The system should alert students if all of their preferences cannot be met due to restrictions.
12. The system should allow students to save their schedules for future reference.
13. The system should have an intuitive and user-friendly interface for students.
14. The system should generate schedules in a reasonable amount of time even with a large number of preferences.
15. The system should provide an option to reset preferences to default values.
16. The system must provide a search function to find specific courses in the database.
17. The system must allow university administrators to manage the course database.
18. The system must ensure the security and privacy of student data.
19. The system must generate schedules that meet the minimum credit requirements per semester.
20. The system must provide a feedback option for students to report problems with the generated schedules.

## **3.3. Usability Requirements**
**Effectiveness:** The system should generate accurate and personalized schedules that reflect student preferences at least 95% of the time.

**Efficiency:** The system should generate schedules within a maximum of 10 seconds after the student has entered his or her preferences.

**Satisfaction:** At least 80% of surveyed users should express satisfaction with ease of use and schedule generation.

**Ease of Learning:** New users should be able to enter their preferences and generate schedules without additional instructions after no more than two attempts.

**Adaptation Time:** Existing users should adapt to interface updates in a period of no more than one week.

**Error Capability:** The system should display clear error messages and provide solutions when users enter inconsistent or invalid preferences.

**Recoverability:** Users must be able to correct and adjust their preferences even after the initial generation of schedules.

**Flexibility:** The system should allow users to adjust their preferences even after initial schedules have been generated.

**Consistency:** Interface elements, such as buttons and menus, should maintain a consistent location and appearance across all screens.

**Accessibility:** The web application must be accessible to users with visual, hearing and motor disabilities, complying with relevant accessibility guidelines.

## **3.4. Performance Requirements**
a) The system must be capable of supporting at least 100 terminals simultaneously. 

b) The system must be capable of supporting at least 500 simultaneous users in peak load situations. 

c) The system must be capable of handling detailed information for at least 1000 university courses, including course names, codes, professors and schedules. 

**Dynamic Numerical Requirements:** 

(a) The system must be capable of processing at least 200 transactions per minute during peak hours. 

b) The system must generate schedules for a minimum of 100 students in less than 5 seconds in normal situations. 

c) The system must process schedule changes and updates for at least 50 students in less than 1 second. 

## **3.5. Logical Database Requirements**
1. **Types of Information and Frequency of Use:** 

a) **Types of Information:** Student Data (name, student number, enrolled courses, schedules). 

b) **Frequency of Use:** High - Accessed each time a student logs in and during schedule generation. 

2. **Access Capabilities:** 

a) **Read Access:** Students can view their schedules and enrolled courses. 

b) **Write Access:** Administrators can modify course and schedule information. 

3. **Data Entities and Their Relationships:** 

a) **Data Entities:** Student, Course, Professor, Schedule. 

b) **Relationships:** A student is enrolled in multiple courses; a professor teaches various courses.   

4. **Integrity Constraints:** 

a) Course schedules cannot overlap. 

b) Each student must have a unique student number. 

c) Courses must have at least one assigned professor (can be pending assignment). 
  
5. **Data Retention Requirements:** 

a) Schedule records must be retained for at least one year after the course is completed. 

b) Student data must be maintained throughout their enrollment at the university. 

## **3.6. Design Constraints**
For the project you mentioned, design constraints impose immovable limits and boundaries on solution designers. These constraints may be the result of legacy elements, provided systems or certain specific requirements. They can also include constraints imposed by external standards, regulatory requirements or project constraints. Here are some design constraints specific to your project: 

**Integration with Existing University System:** 2. 

   The timetabling system must be compatible with the university’s existing technology infrastructure. This includes the ability to integrate with student registration systems and course databases. 

**Protection of Student Privacy:** ** The system must comply with privacy regulations. 

   The system must comply with privacy regulations, such as the GDPR, to ensure that students’ personal information, such as preferences and schedules, is adequately protected. 

**Web Accessibility Standards**. 

   The user interface of the web application must comply with web accessibility standards, such as WCAG, to ensure that it is accessible to people with disabilities. 

**University Data Integration:** ** The system must be capable of importing and integrating university data. 

   The system must be able to import and export course data, schedules and other details to and from the university’s academic management system. 

**Server Load Limitations. 

   The system must be designed to handle a maximum of 1000 simultaneous requests for timetable generation without significant performance degradation. 

**Supported Browser Platforms:** ** The web application must be compatible with all major web platforms. 

   The web application must be compatible with the most common web browsers, such as Chrome, Firefox and Safari, in their most recent versions. 





