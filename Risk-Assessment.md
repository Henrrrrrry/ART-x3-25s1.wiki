| Risk ID | Risk Item | Risk probability | Risk Effect | Overall Risk Marks |
|--------|--------|--------|--------|--------|
| 1 | Motor doesn't rotate | 3 | 5 | 15|
| 2 | Hardware performance | 4 | 3 | 12 |
| 3 | Hardware problems | 2 | 3 | 6 |
| 4 | Data/code loss | 1 | 5 | 5 |
| 5 | Team member conflict | 1 | 3 | 3 |
| 6 | Conflict between team and a client | 1 | 4 | 4 |

1. Motor doesn't rotate: This is one of the most serious problems. As of the seventh week, we still haven't solved the problem of motor movement. There is a high probability that the motor will fail, and once this problem occurs, it will have a huge impact on our project and even cause the project progress to stagnate. So we consider setting its probability of occurrence to three points and the project to five points.


2. Hardware performance: This problem is also quite serious. We set its probability of occurrence to four points because the low performance of the chip has been almost verified by the seventh week. When loading multiple tracking models and maintaining medium accuracy, the tracking ability of the camera will be significantly reduced. Especially compared with the project team next door using raspberry pi, the performance of Openmv H7 is almost completely backward. We can only maintain the approximate function operation when using lower accuracy, although it can roughly meet the needs of customers, but we are not satisfied with it.


3. Hardware problems: This problem is mainly about whether the hardware equipment will be damaged. Regarding this problem, we think the probability of occurrence is not high. On the one hand, expensive components such as camera chips and motion chips are not easy to burn out due to overload. On the other hand, even if some cheap parts, such as wires, short circuit and burn, there are many replacement components for replacement. So the threat of this problem is generally low.


4. Data/code loss: The problem of data and code loss is more serious, but in terms of overall probability, this problem is unlikely to occur. Because of the characteristics of Openmv IDE (each time you open Openmv IDE, the code will be reset and the old code will be lost), we have developed the habit of manually saving the code locally. Therefore, the possibility of code loss is infinitely close to 0, and we can always find a sufficiently new local code.


5. Team member conflict: Although there is a certain probability, this problem is unlikely to occur, and our team is generally harmonious.


6. Conflict between team and a client: Although there is a certain probability. But it is unlikely to happen, because we have been advancing the project progress according to the client's wishes. So far, we have no conflicts.
