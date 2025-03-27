## Sprint 1


**Sprint Overview**:

During Sprint 1, our team established the foundation for the SpotlightTrack project by completing essential initial deliverables and conducting necessary research. We successfully created product vison, user stories, personas, and scenarios that will guide our development process. Additionally, we learned about MicroPython and OpenMV camera functionality to prepare for technical implementation.

**Key Accomplishments**：

We successfully completed initial documentation, initialized the OpenMV camera module, and set up the virtual machine environment. Additionally, we began implementing human body detection and tracking functionality, laying the groundwork for future development. These accomplishments helped us align with our Sprint Goal and prepare for more advanced technical integration in upcoming sprints.

**Technical Progress**：

We made initial attempts to work with the OpenMV hardware and discovered that the default model in OpenMV tracks human faces rather than full bodies. This presents a challenge that we'll need to address by either training a new model or connecting to alternative models that can track full body movements. Additionally, we identified a code persistence issue where code doesn't remain when the hardware is disconnected.
The team has begun exploring TensorFlow options and worked on XML transfer to cascade for potential model implementation. These technical investigations will inform our approach in Sprint 2.

**Sprint Retrospective**：


**Stakeholder Feedback and Response**：
The client affirmed our stakeholder analysis and also raised some opinions. As an installation artist, the client hopes that the stakeholders of his products are more related to art or artistic expression. The current stakeholder analysis seems to be a bit too broad. For example, we mentioned in the analysis report that the project results can be used for municipal construction. In response, the client said that the computing power of the processor equipped with the prototype currently developed by our team is very limited, and it is actually difficult to perform related work, because the chip of the camera of this prototype cannot meet the requirements of municipal work in terms of recognition or tracking capabilities. Even upgraded cameras with more powerful computing power and equipped with virtual machines find it difficult to do this. He believes that we should narrow the scope of stakeholders and focus more on the limited range of work that this limited machine can do. We agree with this view and have considered modifying the analysis report.



**Adjustments for Next Sprint**：

For Sprint 2, we will:
- Accelerate code development with more focused technical sessions
- Make a definitive decision on tracking model selection
- Implement solution for code persistence issue
- Create a working prototype of the basic tracking functionality
- Establish clearer task dependencies to improve workflow
