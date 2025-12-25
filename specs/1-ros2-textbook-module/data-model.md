# Data Model: ROS 2 Textbook Module

## Content Entities

### Chapter
- **name**: string (title of the chapter)
- **id**: string (unique identifier for routing)
- **content**: Markdown string (the actual chapter content)
- **description**: string (brief summary of the chapter)
- **order**: integer (sequence in the module)
- **prerequisites**: array of strings (required knowledge)
- **learning_objectives**: array of strings (what student will learn)

### Module
- **id**: string (unique identifier for the module)
- **title**: string (display title)
- **description**: string (summary of the module)
- **chapters**: array of Chapter entities
- **target_audience**: string (who the module is for)
- **estimated_time**: integer (time to complete in minutes)

### Key Entity: ROS 2 Architecture
- **name**: string (ROS 2 Architecture)
- **description**: string (middleware framework connecting AI agents to robots)
- **components**: array of strings (nodes, topics, services, actions)
- **purpose**: string (serves as "nervous system" for robotics applications)

### Key Entity: URDF Model
- **name**: string (URDF Model)
- **description**: string (robot representation containing links and joints)
- **elements**: array of strings (links, joints, kinematic chains)
- **purpose**: string (enables ROS 2 to control physical robot structures)

### Key Entity: AI Agent
- **name**: string (AI Agent)
- **description**: string (software entity that processes information and makes decisions)
- **interface**: string (interfacing with ROS 2 to control robots)
- **capabilities**: array of strings (decision making, control sending)

### Key Entity: Humanoid Robot
- **name**: string (Humanoid Robot)
- **description**: string (robot with human-like characteristics)
- **control_method**: string (controlled through ROS 2 using URDF models)
- **characteristics**: array of strings (bipedal, anthropomorphic)

## Validation Rules from Requirements

### Content Requirements
- All content MUST be in Markdown format (FR-007)
- Content MUST prioritize concepts over implementation details (FR-008)
- Content MUST be suitable for Python-literate students (FR-009)
- Content MUST not require simulation or hardware (FR-010)

### Learning Requirements
- Students MUST understand ROS 2 fundamentals (FR-001, SC-001, SC-002)
- Students MUST understand communication patterns (FR-002, FR-003, SC-003)
- Students MUST understand URDF concepts (FR-005, SC-004, SC-005)

## Relationships

- Module contains multiple Chapters
- Chapters explain Key Entities
- Key Entities relate to each other (AI Agent connects to Humanoid Robot via ROS 2 Architecture)