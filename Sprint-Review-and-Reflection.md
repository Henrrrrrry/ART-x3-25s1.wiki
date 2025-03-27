# Sprint 1


**Sprint Overview**:

During Sprint 1, our team established the foundation for the SpotlightTrack project by completing essential initial deliverables and conducting necessary research. We successfully created product vison, user stories, personas, and scenarios that will guide our development process. Additionally, we learned about MicroPython and OpenMV camera functionality to prepare for technical implementation.

**Key Accomplishments**:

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

Sui suggested we refine our stakeholder analysis to focus more on artistic applications, which better suits the creative nature of the project. He also helped us understand the technical limitations of our hardware, which will be valuable for our implementation planning.

The client expressed enthusiasm about our team's grasp of the project goals and appreciated our detailed documentation of the user experience. We plan to maintain close collaboration with him to ensure our final product matches his artistic vision.

**Sprint Retrospective**:

**1. Start (What to Begin)**:

1. **Strengthen Technical Development**
   * Schedule more targeted technical meetings focused on resolving specific OpenMV camera issues
   * Clearly assign research tasks to make final decisions on tracking model selection
   * Establish clear timelines and milestones for each technical task

2. **Improve Documentation and Communication**
   * Add detailed team responsibility information to the Wiki, making project roles and responsibilities more transparent
   * Break down the last user story into smaller, more explicit parts
   * Develop privacy notification mechanisms and related documentation to address concerns raised by our mentor

3. **Optimize Task Management**
   * Implement a more rigorous dependency tracking system to ensure tasks are completed in the correct order
   * Create more detailed weekly progress checkpoints to identify and resolve blockers promptly

**2. Stop (What to Cease)**:

1. **Avoid Technical Direction Uncertainty**
   * Stop exploring multiple technical paths simultaneously without making decisions
   * Avoid starting new development work without clear solutions

2. **Reduce Scattered Research**
   * Focus research efforts and avoid exploring multiple unrelated areas simultaneously
   * Stop conducting personal technical investigations without clear documentation and sharing

3. **Overcome Documentation Over-generalization**
   * Stop creating overly general user stories; ensure each story is specific enough to be implemented and tested

**3. Continue (What to Maintain)**:

1. **Maintain Active Client Communication**
   * Continue working closely with Sui Jackson to ensure the work aligns with his artistic vision
   * Maintain regular feedback loops to keep the client informed of our progress

2. **Technical Exploration and Learning**
   * Continue deepening knowledge of MicroPython and OpenMV camera capabilities
   * Maintain exploration of TensorFlow options and XML cascade implementations

3. **Team Collaboration and Documentation**
   * Continue refining product vision, user stories, personas, and scenarios
   * Maintain good communication and knowledge sharing between team members

**4. Next Steps Action Plan**:

The team will create and assign corresponding issues in GitLab based on the priorities identified in this retrospective meeting. We will focus particularly on tracking model selection, resolving code persistence issues, and implementing privacy notification mechanisms as key tasks. Each issue will include clear completion criteria, deadlines, and assignees, with progress tracked in daily stand-ups. Through more granular task breakdown and dependency management, we will ensure a smoother and more efficient workflow in Sprint 2, delivering the working prototype as planned.

**Adjustments for Next Sprint**：

- Accelerate code development with more focused technical sessions
- Make a definitive decision on tracking model selection
- Implement solution for code persistence issue
- Create a working prototype of the basic tracking functionality
- Establish clearer task dependencies to improve workflow
