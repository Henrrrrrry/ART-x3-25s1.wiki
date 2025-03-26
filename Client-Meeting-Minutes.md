## Client Meeting Minutes

### Week 3

###### Date: 05/03/2025
###### Client: Sui Jackson
###### Attendees: Qianwen Shen, Jia hou, Muchen Li, Hongyu Li, Leliang Wang, Zijun Zhou
###### Minute Taker: Qianwen Shen

#### Agenda:
1. Team introductions
2. Project overview
3. Hardware requirements
4. Project timeline and next steps
5. Team role assignments

#### Discussion Points

##### 1. Introductions
- New team members were introduced to the client
- This semester's project is completely different from last semester's work

##### 2. Project Overview
- The client presented their vision for this semester's project
- Main goal: Develop a system that can track human movement
  - Camera captures and follows a person
  - Spotlight moves in coordination with the camera
  - System tracks one person at a time
  - When the current tracked person disappears, system will track the next person

##### 3. Hardware Components
- Client provided initial hardware design
- Technology stack will include MicroPython
- Hardware components:
  - 2 camera modules
  - Active spotlight
  - System will track people's bodies and faces

##### 4. Next Steps
- Team will need to create user stories, PBIs, and SBIs
- All team members will spend the next 1-2 weeks learning necessary skills for the project

##### 5. Team Role Assignments
- Scrum Master: Jia Hou
- DevOps: Hongyu Li
- Product Owner: Muchen Li
- PM/Spokesman: Zijun Zhou
- Technical Leads (2): Qianwen Shen & Leliang Wang

#### Action Items
- Create user stories, PBIs, and SBIs
- Complete individual learning of required skills within 1-2 weeks
- Prepare for next client meeting

#### Next Meeting
12/03/2025

***
### Week 4



###### Date: 12/03/2025
###### Client: Sui Jackson
###### Attendees: Qianwen Shen, Muchen Li, Hongyu Li, Leliang Wang, Zijun Zhou
###### Minute Taker: Qianwen Shen

#### Agenda
1. Progress update
2. Presentation of movement solution options
3. Client feedback and decision
4. Hardware discussion
5. Next steps

#### Discussion Points

##### 1. Progress Update
- Team reported completion of user stories and PBIs
- Presented documentation of work completed since last meeting

##### 2. Movement Solution Options
Two possible tracking solutions were presented to the client:
- **Option 1:** Centered Tracking
  - Detected person remains centered in frame at all times
  - Camera moves immediately when person moves
  - Continuous tracking and adjustment

- **Option 2:** Threshold-Based Tracking
  - Define a scaled-down area within the screen as a "safe zone"
  - Camera only moves when person's center point exceeds this area
  - Reduces constant minor adjustments

##### 3. Client Feedback
- Client preferred Option 1 (Centered Tracking)
- Rationale: Client wants the camera and spotlight to follow the person continuously
- Spotlight will be positioned adjacent to the camera and move together with it

##### 4. Hardware Discussion
- Discussed OpenMV server shield implementation
- Confirmed that spotlight will be mounted next to the camera
- Both components will move in unison to track subjects

##### 5. Next Steps
- Begin implementation of the centered tracking solution
- Continue with planned sprint activities
- Prepare hardware integration plan

#### Action Items
- Talking about the algorithms

#### Next Meeting
19/03/2025

***
### Week 5

**Date:** 12/03/2025

**Client:** Sui Jackson

**Attendees:** Qianwen Shen, Muchen Li, Hongyu Li, Leliang Wang, Zijun Zhou

**Minute Taker:** Qianwen Shen

#### Agenda:
1. Review of user stories and personas
2. Technical approach discussion
3. Hardware implementation challenges
4. Project next steps

#### Discussion Points

1. **User Stories and Personas Review**
  * Team presented completed user stories and personas to the client
  * Client provided feedback on the materials
  * The "Campus Pathway Experience" scenario was well-received

2. **Technical Approach**
  * Discussed potential implementation methods for tracking system
  * Self-trained model may be used for detection and tracking
  * Final decision on model implementation will depend on runtime performance
  * Need to evaluate processing requirements for real-time tracking

3. **Hardware Challenges**
  * Team reported issue with OpenMV hardware
  * Code is not persisting when hardware is disconnected and reconnected
  * Need to establish protocol for code backup and storage

4. **Next Steps**
  * Finalize technical approach based on performance testing
  * Develop solution for code persistence issue
  * Begin implementation of basic tracking functionality

#### Action Items
* Research and test self-trained model options
* Develop backup system for OpenMV code
* Create implementation plan for tracking system
* Prepare progress update for next meeting

#### Next Meeting
19/03/2025


#### [Go back to home page](https://github.com/Henrrrrrry/ART-x3-25s1/wiki/)
