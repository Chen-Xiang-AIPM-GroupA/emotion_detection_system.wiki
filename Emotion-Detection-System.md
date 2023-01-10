# PROJECT OVERVIEW

# Installation

1. Python version 3.10.4

2. Clone this github repository

```
$ git clone https://github.com/Chen-Xiang-AIPM-GroupA/emotion_detection_system.git
```

3. cd to the project directory

```
$ cd emotion_detection_system
```

4. Install all the requirements library

```
$ pip install -r requirements.txt
```

5. Run the emotion detection system

```
$ python emotion_detection_system.py
```

# A. DEFINING THE PROJECT
###  Project Summary
Emotions play a significant role in our daily lives and the decisions we make. Emotion recognition helps businesses understand the moods and behaviors of a customer toward their services. This project uses artificial intelligence to detect and recognize the emotion of a human face, and this help businesses pinpoint the weak area they need to improve on using the evaluation of the client's experience using his/her emotions. This process is also known as emotion detection or analysis and has proven to be effective in many business-customer support systems. A customer’s emotions towards a company’s product or customer service test their loyalty or if they will churn. This is why many companies are embracing emotion detection as a way to improve customer service.

### Customer: Lotus's Malaysia

### Project Name: EMOTION DETECTION SYSTEM

### Team Members: 
1) Sue Chen Xiang - B032010034
2) Lukman Hakim Bin Mamat - B032010400
3) Liyana Syazwani Binti Mohd Saharudin - B032010189

### Objectives:
1) To develop an artificial intelligence system that are able to detect and recognize human face emotion
2) To develop a system that are able to classify the type of emotion in a human face
3) To develop an application programming interface (API) that can integrate the webcam to the system so that emotion can be detected at real time using webcam

# B. PLANNING THE PROJECT

### Project Management Life Cycle

The project management life cycle is represented and documented in the form of Gantt Chart which allows Group A memners to follow the guidelines and achieved the milestone from time to time. The project life cycle WBS breakdown the task and work of every members such as project manager into several modules. Every member have their own roles and part in every stage of the lifecycle based on the constructed WBS.

Project management WBS with Gantt Chart shown below:

<img src="https://github.com/Chen-Xiang-AIPM-GroupA/emotion_detection_system/blob/main/PMP-Plan/assets/wbs with gantt chart.png" width="100%">

### Scope
The work breakdown structure (WBS) above created to map all the necessary tasks and develop the process which the WBS will be maintained and approve.

In this emotion detection project, we are suggested to identify the scope of the project. For this project, it will capture people face to detect and track the state facial of customers in the supermarket,then, to view the customer of this project, of their feedback to enhance the business. Therefore, it is feasible to use emotional knowledge of a person which can be identified by this system.

### Risk Identification Chart (Quality, Cost, Time)

| Control Element | What is likely to go wrong? | How and when will I know? | What will I do about it? |
|-----|----|-------|-----|
|Quality <br> (Poor attitude toward quality; substandard design, materials, and workmanship; inadequate quality assurance program)|1. Inadequate Quality Assurance Program: The system confused the difference of facials that barely have big differences between the facials detected. <br><br> 2. Inadequate Quality Assurance Program: The quality of the AI model is biased towards a certain emotion.  |How: The output result always segmented the wrong part of the emotion <br> <br> When: The quality problem of will be determined during the unit testing phase|Assign one member to keep on collecting the data day to day and increased the dataset until a satisfied result is determined.|
|Cost <br> (Estimating errors; inadequate productivity, cost, change, or contingency)|1. Contigency: The costing of the server will be spike if one of the developer forget to shutdown the EC2 instance when not using it. <br><br> 2. Inadequate productivity: Team members are affected by spreadable disease and unable to deliver what they suppoosed to deliver which lead to extra cost need to allocated for the cloud servers. |How: The monthly bills shows unexpected extra charged to the bills.<br><br>When: The problem most probably will be encountered during the project execution and project implementation.|Notify the owner through email or discord whenever budget exceed threshold in the AWS cloud computing service.
|Time <br> (Errors in estimating time or resource availability; errors in determining the critical path; poor allocation and management of float; early release of competitive products) | 1. Project not able to reach the milestone set  as described in the Gantt Chart. <br><br> 2. Erros in estimating resource availability: There are not enough server to be used to run the emotion detection model training  |How: The members are stuck with a certain problem and drag all the other team members <br><br> When: The problem will be encountered during the project excution and monitoring phase.| Ask support from the other team member and switch their task or job to other job to avoid him/her to stuck in the problem loop.|

### Responsibility Assignment Matrices (RAM)

<img src="https://github.com/Chen-Xiang-AIPM-GroupA/emotion_detection_system/blob/main/PMP-Plan/assets/ram1.png" width="100%">
<img src="https://github.com/Chen-Xiang-AIPM-GroupA/emotion_detection_system/blob/main/PMP-Plan/assets/ram2.png" width="100%">

|Roles|<div style="width: 150px"> Person In Charge </div>|Responsibilities|
|:-----:|:------:|------|
| Project Manager | Sue Chen Xiang |The Project Manager is accountable to the Project Director for all the project office management related activities. The Project Manager plans, guides, and oversees the day-to-day internal activities that support the Project Office, and assists in the development of the master project schedule and all other project work plans. Emotion Detection Project will need to the project manager to identify who we can propose our idea to and who are probably going to accept our idea. Project Manager also need to check and make sure all the initiation and planning documents such as Work Breakdown Structure (WBS) and Gantt chart are constructed in a clear and complete form. <br><br> The Project Manager is accountable for the development, maintenance, and adherence to the Project Office infrastructure and supporting methodologies (e.g. processes, procedures, standards, and templates) that are in compliance with OSI Best Practices and policies. Emotion Detection Project also needs to keep on monitor the project in making sure that the progress follows the project scope and requirement. The project manager needs to work on the corrective action if any problem occur.|
| Procurement Manager | Lukman Hakim | The Procurement Manager oversees and manages the generation of the RFP or RFO and other solicitation documents. Other areas of the project office may be assigned responsibility for specific sections, but the Procurement Manager is responsible for integrating all the pieces and ensuring consistency and continuity throughout the entire procurement process and conforming to procurement standards, rules, and regulations. This includes managing the RFP or RFO development, preparing and maintaining procurement schedule, coordinating contract negotiations and managing evaluation of proposals or offers and selection of vendor. <br><br> The procurement manager needs to negotiate the contract, policies and deadlines of the project with each of the members. Moreover, procurement manager needs to ensure that no staff can buy any stuffs related using company’s money. Every expense needs to be approved by procurement manager.
| Risk Manager | Liyana Syazwani | The Risk Manager is responsible for managing and tracking risks and risk mitigation/contingencies on the project. The Risk Manager also monitors prime contractor risk management efforts to ensure they do not adversely impact the project. The Risk Manager manages and tracks potential and active risks, maintain the risk management tool and documentation information, leads risk identification sessions for the project, monitors prime contractor risk management efforts, and participates in division-level risk management activities for risks that cross project boundaries or are beyond the project's control. <br><br> Any risk in this project need to be listed out. For example, in emotion detection project, the team need to extract the emotion from an image. This session might be dangerous if the team is taking picture of a people randomly without acquire that people's permission. Hence, this problem will be listed out and solutions will be discussed within the team. <br><br> Every step in this project might have unexpected problems. Hence the risk manager is required to list out every single risks so that they can avoid and take precaution to make sure that particular problem will not happen.
| Administrative Manager | Liyana Syazwani | The Administrative Manager The Administrative Manager directs the administrative staff, coordinates tools and services training, ensures that the administrative staff adhere to processes and policies, leads the cost management effort including: sponsoring cost budgeting and tracking activities, facilitating communication on fiscal status, and ensuring the project cost tool and supporting documentation is maintained. The Administrative Manager also provides reports, recommendations, and status on the project budget and expenditures, e.g., planned vs. actual reports, initiates corrective action, and re-planning activities. <br><br> After each process in emotion detection project, the administrative manager needs to list out every possible thing that can be presented in the documentation form. For example, the activity report, and any documentation related to cost. This role is very important to make sure everyone and everything works under a standard procedure according to the documentation, and also avoid wastage in terms of time and money.|
| Financial Analyst | Lukman Hakim | The Financial Analyst is responsible for supporting the Administrative Manager by managing and tracking emotion detection project budget/costs, coordinating/preparing budgetary documents, e.g., Special Project Reports and OSI Budget Change Proposals, reviewing budget/contract expenditures, and collecting and our reporting financial metrics. This includes reconciling the accounting and Work Breakdown Structure cost management processes and developing financial management policies and procedures. <br><br>The Financial Analyst also provides support in project solicitations, evaluations, and award processes - assisting in the evaluation of the cost and administrative sections of the proposals based on the criteria in the Evaluation Plan. <br><br>Next, financial analyst’s main role is to pore over data to identify the opportunities and evaluate the outcomes for this emotion detection project.|
| Project Scheduler | Liyana Syazwani | The Project Scheduler’s role is to coordinate and manage inputs to the plan includes tracking progress against project schedule, merging and identifying dependencies and risks between the project schedule, tracking progress on prime contractor's schedule and counties' schedules. <br><br>In short, the Project Scheduler’s work is to design the progress flow and tracking on it in order to prevent the development progress of system out of control, and also prevent unexpected risk caused by delay/interruption on progress. |
| Quality Manager | Lukman Hakim | The Quality Manager is responsible for overseeing and ensuring the emotion detection system and the quality as well as for the Prime Contractor. The Quality Manager provides insight into the project and contractor methods of doing business by reviewing process and product activities for adherence to standards and plans. <br><br>Quality manager is very important in our project as he/she need to examine all of the quality of the system and evaluate the final output so that the system can produce the output which is recognize the emotion accurately without silly mistakes. Finally, quality manager will conduct a report to upper management such as project manager on the quality standard issues so that improvement can be done on to the project.|
| Stakeholder Coordinator | Sue Chen Xiang | The Stakeholder Coordinator acts as the principle liaison between the stakeholders and the Project Office to ensure successful implementation and ongoing maintenance of the Emotion Detection system. <br><br>In addition to overseeing critical ongoing stakeholder communication, the Coordinator manages stakeholder-related issues and ensures timely resolution. The Coordinator manages stakeholder issues by developing and maintaining the portion of Issue and Escalation Process that affects the stakeholders. The Stakeholder Coordinator communicates risks and issues to the affected stakeholders in report and meetings. Stakeholder Coordinator coordinates stakeholder schedules for Project planning and implementation activities in conjunction with the Project schedule. <br><br>In this role, a stakeholder's sensitive information has to be secure and only accessible by the key person in the project. The stakeholder coordinator need to give priority to those that are important to us and try to make sure they invest or support our project.|
| Technical Manager | Liyana Syazwani | The Technical Manager is responsible for the day-to-day activities of state and vendor technical staff who are engaged in the technical management aspects of the project. The technical manager and system engineer will co-lead in the technical disciplines of the project partially but not go through the whole project. <br><br> Technical Manager’s work is to partner with other IT managers to acquire appropriate technical assistance for such areas as enterprise architecture, database, software development, security, testing, configuration management, change management, release management, and other technical areas of the new system. The Technical Manager will act with the system engineer to provide leadership and support to technical staff that are augmented to the project throughout the project life cycle. <br><br>Other than that, the Technical Manager also in charge to provide technical support to the Project Director, Project Manager, and other managers in the Project Office to establish and execute technical policies, processes, and procedures. |
| Implementation Manager | Lukman Hakim | The Implementation Manager will be responsible for the implementation portion of the project by providing implementation management leadership through planning, organizing, coordinating, and monitoring implementation activities. In addition, the Implementation Manager need to manage all information technology resources assigned by the project manager including implementation strategy, organizational change management, production support, IT training, defect or problem tracking, and Maintenance & Operation. The Implementation Manager will coordinate SOWs and interface directly with contractors to ensure technical obligations satisfy all objectives and expectations. <br><br>The role of Implementation Manager in the project of emotion detection system will be like the intermediate between the project leader and system developer to achieve connection between them, include transferring instruction from manager and help in managing the developer’s work. |
| Test Manager | Sua Chen Xiang | The Test Manager is responsible for coordinating the testing of the Prime Contractor's system. The Manager works with the Quality Management staff to design test cases and data that will best represent "real-life" scenarios for the system. The Test Manager is also responsible for coordinating interface tests with other organizations (county, state, federal), as needed. They plan, monitor, and evaluate prime contractor test plans, problem reporting and resolution process. <br><br>In this project, they will play the role to plan on testing on the system then report issues to developer I order to improve the system. It is important for this task to prevent confusion or accidents after releasing it, that will be causing big trouble for the development team and also the company, the worst case is that it will end up the whole team future. |
| Operations Manager | Liyana Syazwani | The Operations Manager is responsible for coordinating and overseeing the operations of the new system. Any resolutions for problems that are faced during the whole project need to be approved by operation Manager. For example, when they are facing problem on extracting the emotion from an image, operation Manager has the power to determine what action to be taken, whether improve the system in terms of the hardware, or software. Not only that, administration and operation activities also falls under the responsibilities of operation Manager. The operation manager for emotion detection project has the responsibilities to make sure everyone from the team is carrying out their work properly.|
| Customer Support Manager | Lukman Hakim | The Customer Support Manager is responsible for overseeing the M&O Contractor service efforts, and assisting the customer with special requests or problems. The Customer Support Manager provides customer perspective and problem prioritization, monitors contractor service levels and metrics. <br><br>The support manager of this emotion detection project have to help customer in answer the question and faq through email, phone and also social media chat. This role of this is very important as it will make customer feel friendly and important.|
| Executive Steering Committee | Sua Chen Xiang | The Executive Steering Committee acts as the Project stakeholders group, ensuring that the deliverables and functionality of the project are achieved as defined in the project initiation documents and subsequent project management plans. This committee provides high-level project direction, receives project status updates, and addresses and resolves issues, risks, or change requests. <br><br>Furthermore, Executive Steering Committee needs to make decisions concerning our financial management of the project. He measure the progress against the specific objectives, milestones and deliverables of each work page. |
| Group A SDN BHD Representative | Sue Chen Xiang | The Group A SDN BHD Representative acts as the liaison between the Project Office and the Group A SDN BHD in defining required services, assisting the project in determining the feasibility of services, cost estimates, planning, and other technical assistance to aid the project in making informed data center decisions.<br><br>This role is important as its will help our company to determine which technology and stack is important. After determine the technology stack and requirement, we can only check the risk management and assessibility. Therefore, Group A SDN BHD is very important to make sure correct technology stack and cost in a company. |

# C. IMPLEMENTING THE PROJECT PLAN
### Deliverables:
#### Hardware Requirement:
For the hardware, our group uses a laptop (intel core i7 and 16GB RAM) to conduct our project.

#### Software Requirement:
For the software, our group used python programming language to implement the code for intelligent module in emotion detection system.

#### Intelligent System Architecture
The project used a custom Emotion Detector model, which is a Convolutional Neural Network Model.

<img src="https://github.com/Chen-Xiang-AIPM-GroupA/emotion_detection_system/blob/main/PMP-Plan/assets/Network Architecture.jpg" width="50%">

#### Outcomes of the system
Given an input image, the first step of the system would be to detect a face from the input, allowing a rectification of the facial area to a rectangle resembling a frontal view so that the system can run the model only on the face. These rectified detections are then fed into the Emotion Detector model for emotion detection.

<img src="https://github.com/Chen-Xiang-AIPM-GroupA/emotion_detection_system/blob/main/PMP-Plan/assets/Outcome.png" width="100%">

#### Tasks and Estimated Costs

| Task |  Estimated Costs | Notes |
|-----|----|----|
|   Server Maintenance         |RM 1200                         |  Database      |      
|   Cultural resources         |RM 1500                         |  Investigate and evaluate undertaking                                                 |                              |
|   Equipment and equipment use|RM 250                           | Equipment preparation and setup                                                       |                              |
|   TOTAL                      |RM 2750                        |  Estimated     |                              |

#### Milestones

Microsoft Project :

<img src="https://github.com/Chen-Xiang-AIPM-GroupA/emotion_detection_system/blob/main/PMP-Plan/assets/Proj.png" width="100%">


PowerPoint :

<img src="https://github.com/Chen-Xiang-AIPM-GroupA/emotion_detection_system/blob/main/PMP-Plan/assets/Schedule.jpg" width="50%">
<img src="https://github.com/Chen-Xiang-AIPM-GroupA/emotion_detection_system/blob/main/PMP-Plan/assets/PowerPoint.png" width="200%">

# **D. EXECUTING THE PROJECT**

## **Project Design and Coding**

### Flowchart:
![flowchart image](https://github.com/Chen-Xiang-AIPM-GroupA/emotion_detection_system/blob/main/PMP-Plan/assets/flowchart.jpg)

## **Description of the project coding**

### **Libraries and Packages Required:**

Below are the library that will be used in this project

![requirement python library](https://github.com/Chen-Xiang-AIPM-GroupA/emotion_detection_system/blob/main/PMP-Plan/assets/requirement.jpg)

### **Training the Emotion Detection Model**
Firstly, we import the required libraries for Emotion Detector

![coding img 1](https://github.com/Chen-Xiang-AIPM-GroupA/emotion_detection_system/blob/main/PMP-Plan/assets/coding_1.jpg)

Then, we read all the training and testing images and store them in a pandas dataframe. Images contain images with the shape 48x48x1. Labels depict the emotion of that image. Purpose has 2 values T and V. T stand for training and V stand for validation  
The images used are taken from kaggle which can download from [here](https://www.kaggle.com/msambare/fer2013/download)

![coding img 2](https://github.com/Chen-Xiang-AIPM-GroupA/emotion_detection_system/blob/main/PMP-Plan/assets/coding_2.jpg)

![coding img 3](https://github.com/Chen-Xiang-AIPM-GroupA/emotion_detection_system/blob/main/PMP-Plan/assets/coding_3.jpg)

After that, we separate the training data and validation data.  
We creating 2 different data frames, first for the training and second for the validation

![coding img 4](https://github.com/Chen-Xiang-AIPM-GroupA/emotion_detection_system/blob/main/PMP-Plan/assets/coding_4.jpg)

Next, we check the number of each type of emotion label for training data and validation data. From the figure below, we have six classes of emotion that we plan to train the neural network model to detect and recognize. The six classes of emotion include Happy, Neutral, Sad, Fear, Angry and Surprise.

![coding img 5](https://github.com/Chen-Xiang-AIPM-GroupA/emotion_detection_system/blob/main/PMP-Plan/assets/coding_5.jpg)

As we can see in the image below that the labels are very unbalanced in the training data so we will balance them in the next step.

In order to deal with the unbalanced data, we take the initiative to extract equal number of samples from all of the classes. Here we are taking 3171 instances of every emotion and combine them to make one final pandas dataframe.

![coding img 6](https://github.com/Chen-Xiang-AIPM-GroupA/emotion_detection_system/blob/main/PMP-Plan/assets/coding_6.jpg)

After we create the new training data, we check again the values in the labeld column of training data. From figure below, we can see that all the classes are balanced now.

![coding img 7](https://github.com/Chen-Xiang-AIPM-GroupA/emotion_detection_system/blob/main/PMP-Plan/assets/coding_7.jpg)

Next, we declare some of the constants that will be used when we train our neural network model at following step.

![coding img 8](https://github.com/Chen-Xiang-AIPM-GroupA/emotion_detection_system/blob/main/PMP-Plan/assets/coding_8.jpg)

Final step before moving to create the neural network model is replacing the labels of the training and testing data to integer like "Angry" to 0, "Fear" to 1, and so on. Then, these numbers are converted to one-hot encoded using function to_categorical. We doing this because neural network model can better understand number.  
We aldo convert the image column to list and then to a numoy array for training purposes

![coding img 9](https://github.com/Chen-Xiang-AIPM-GroupA/emotion_detection_system/blob/main/PMP-Plan/assets/coding_9.jpg)

Now we can define our convolutional neural network model for this project.  We create four blocks of Conv2D - BatchNormalization - Conv2D - BatchNormalization - MaxPooling2D - Dropout layers, 3 blocks of Dense - Batch - Dropout layers and finally 1 Dense layer consisting of 6 nodes because we have six classes.

![coding img 10](https://github.com/Chen-Xiang-AIPM-GroupA/emotion_detection_system/blob/main/PMP-Plan/assets/coding_10a.jpg)
![coding img 10](https://github.com/Chen-Xiang-AIPM-GroupA/emotion_detection_system/blob/main/PMP-Plan/assets/coding_10b.jpg)

![coding img architecture](https://github.com/Chen-Xiang-AIPM-GroupA/emotion_detection_system/blob/main/PMP-Plan/assets/architecture.png)

The next step is declaring the Checkpoint and EarlyStopping callback.

![coding img 11](https://github.com/Chen-Xiang-AIPM-GroupA/emotion_detection_system/blob/main/PMP-Plan/assets/coding_11.jpg)

Finally, we train the model with 30 epochs and batch size of 64.

![coding img 12](https://github.com/Chen-Xiang-AIPM-GroupA/emotion_detection_system/blob/main/PMP-Plan/assets/coding_12.jpg)
![coding img 12 result](https://github.com/Chen-Xiang-AIPM-GroupA/emotion_detection_system/blob/main/PMP-Plan/assets/coding_12a.jpg)

## **Project Result**

### Live prediction using OpenCV:

```python
from keras.models import load_model
import numpy as np
import cv2

model = load_model('model/6_class_emotion_detector_V2.h5')
cap = cv2.VideoCapture(0)

classifier = cv2.CascadeClassifier('Haarcascades\\haarcascade_frontalface_default.xml')

int2emotions = {0:'angry', 1:'fear', 2:'happy', 3:'neutral', 4:'sad', 5:'surprise'}
emotions2int = {'angry':0, 'fear':1, 'happy':2, 'neutral':3, 'sad':4, 'surprise':5}

def detect_face(frame):
    faces=classifier.detectMultiScale(frame,1.3,4)
    if faces==():
        return frame
    for x,y,w,h in faces:
        cv2.rectangle(frame,(x,y),(x+w,y+h),(172,42,251),2)
        face = frame[y:y+h,x:x+w]
        face = cv2.cvtColor(face,cv2.COLOR_BGR2GRAY)
        face = cv2.resize(face,(48,48))
        face = face.reshape(1,48,48,1)
        cv2.putText(frame,text=int2emotions[np.argmax(model.predict(face))],
                    org=(x,y-15),fontFace=cv2.FONT_HERSHEY_SIMPLEX,fontScale=1,color=(106,40,243),thickness=2)
    return frame

# Live Predictor
while True:
    ret,frame= cap.read()
    if ret==True:
        cv2.imshow('emotion_detection_system',detect_face(frame))
        if cv2.waitKey(1)== ord("q"):
            break
cap.release()
cv2.destroyAllWindows()
```

![img result](https://github.com/Chen-Xiang-AIPM-GroupA/emotion_detection_system/blob/main/PMP-Plan/assets/result_1.jpg)

# **E. COMPLETING THE PROJECT**

## Closing Checklist

1. Customer Acceptance Form

![acceptance form](https://github.com/Chen-Xiang-AIPM-GroupA/emotion_detection_system/blob/main/PMP-Plan/assets/customer_acceptance_form.jpg)

2. Lessons Learned Document

![lesson learned form](https://github.com/Chen-Xiang-AIPM-GroupA/emotion_detection_system/blob/main/PMP-Plan/assets/lesson_learn_document.jpg)

3. Final Project Report

EMOTION DETECTION SYSTEM

1.0 PROJECT OCJECTIVE

1. To develop an artificial intelligence system that are able to detect and recognize human face emotion
2. To develop a system that are able to classify the type of emotion in a human face
3. To develop an application programming interface (API) that can integrate the webcam to the system so that emotion can be detected at real time using webcam

2.0 SUMMARY OF PROJECT RESULT

After the system has been completed, we tested the accuracy of the system. The system can achieve accuracy of 72%

3.0 ORIGINAL AND ACTUAL SCHEDULE

The project member sticks to the Gantt chart scheduled so, the actual progress fits the original schedule.

4.0 ORIGINAL AND ACTUAL BUDGET

The actual budget matches the original budget, which means that the team has followed the budget planned at the beginning of the project and does not use any excessive money.

<br>
<br>

4. Close Contract

![close contract](https://github.com/Chen-Xiang-AIPM-GroupA/emotion_detection_system/blob/main/PMP-Plan/assets/close_contract.jpg)

# ABOUT Group A Sdn Bhd
This company is setup by students of group A of subject Artificial Intelligence in Project Management in UTeM. They are passionate in AI software and products and hope to bring AI closer to everyone in the world.

## OUR MISSION
We want to integrate artificial intelligence in business to help the society moving toward the next big thing.

## Innovation
Bring the technology of artificial intelligence to daily life that can benefit everyone

## OUR TEAM
**CHIEF EXECUTIVE OFFICIAL (CEO)**

<img src="https://github.com/Chen-Xiang-AIPM-GroupA/emotion_detection_system/blob/main/PMP-Plan/assets/chen_xiang.jpg" width="200" height="auto" />

**SUE CHEN XIANG**

Resposiblity:
1. Manage the company staff and organization workflow
2. Making major corporate decisions 
3. Manage and allocate the resources of the company
4. Make sure project meet the dateline

<br>

**CHIEF OPERATING OFFICIAL (COO)**

<img src="https://github.com/Chen-Xiang-AIPM-GroupA/emotion_detection_system/blob/main/PMP-Plan/assets/lukman.jpg" width="200" height="auto" />

**LUKMAN HAKIM BIN MAMAT**

Responsibility:
1. Report directly to CEO on any project progress and status
2. Identify risks and threat that might be happened in the company
3. Aids CEO in attending public events and meet more people on the community
4. Maintain public relations with other members of the company

<br>

**CHIEF TECHNOLOGY OFFICIAL (CTO)**

<img src="https://github.com/Chen-Xiang-AIPM-GroupA/emotion_detection_system/blob/main/PMP-Plan/assets/liyana.jpg" width="200" height="auto" />

**LIYANA SYAZWANI BINTI MOHD SAHARUDIN**

Responsiblity:
1. Make decision on the emotion detection and recognition technology needed
2. Create the policy for the company to ensure a safe and secure development and production environment
3. Communicate with all levels to make sure the ideas and project are able to be delivered
4. Manage the technical staff available in the company and seprate the task based on their expertise
