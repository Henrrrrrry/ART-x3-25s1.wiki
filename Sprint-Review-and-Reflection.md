## Sprint 1


### **Sprint Overview**:

During Sprint 1, our team established the foundation for the SpotlightTrack project by completing essential initial deliverables and conducting necessary research. We successfully created product vison, user stories, personas, and scenarios that will guide our development process. Additionally, we learned about MicroPython and OpenMV camera functionality to prepare for technical implementation.

### **Key Accomplishments**：

We successfully completed initial documentation, initialized the OpenMV camera module, and set up the virtual machine environment. Additionally, we began implementing human body detection and tracking functionality, laying the groundwork for future development. These accomplishments helped us align with our Sprint Goal and prepare for more advanced technical integration in upcoming sprints.

**Technical Progress**：

We made initial attempts to work with the OpenMV hardware and discovered that the default model in OpenMV tracks human faces rather than full bodies. This presents a challenge that we'll need to address by either training a new model or connecting to alternative models that can track full body movements. Additionally, we identified a code persistence issue where code doesn't remain when the hardware is disconnected.
The team has begun exploring TensorFlow options and worked on XML transfer to cascade for potential model implementation. These technical investigations will inform our approach in Sprint 2.

**Sprint Retrospective**：



**Stakeholder Feedback and Response**:

**1. Tutor Feedback**：

After meeting with our tutor, we received valuable advice regarding our project documentation:
1. Regarding our scenario, the tutor suggested we should address potential privacy concerns by:
   * Explaining why a person might be uncomfortable with cameras/spotlights tracking them
   * Including some form of privacy notification in the system design
2. The tutor recommended splitting our last user story into two separate stories for better clarity and implementation tracking.
3. We were advised to add team responsibility information to our wiki to make project roles and accountabilities more transparent.

These suggestions have been incorporated into our planning for Sprint 2, with specific tasks created to address privacy considerations and improve our user stories.

**2. Client Feedback**：

Our client, Sui Jackson, provided positive feedback on our progress during Sprint 1. He was particularly impressed with our scenario development and product vision, noting that they effectively captured the artistic intent of the installation.

The client suggested some refinements to our stakeholder analysis, recommending that we focus more on art-related applications given the project's creative nature. He helpfully clarified the technical limitations of our hardware, which will guide our implementation approach in future sprints.

Sui expressed enthusiasm about our team's understanding of the project goals and appreciated our attention to detail in documenting the user experience. We will continue to work closely with him to ensure the final product aligns with his artistic vision.

**Adjustments for Next Sprint**：

For Sprint 2, we will:
- Accelerate code development with more focused technical sessions
- Make a definitive decision on tracking model selection
- Implement solution for code persistence issue
- Create a working prototype of the basic tracking functionality
- Establish clearer task dependencies to improve workflow
