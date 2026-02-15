# 🛠️ AionUi AI Assistants & Skills Ecosystem Guide

This guide provides a comprehensive overview of AionUi's extensible assistant system with 11 built-in professional assistants and custom skill support. As a **Claude Cowork open source alternative**, AionUi provides automated workflow execution, file system operations, and independent agent task completion capabilities.

**[English](AI-Assistants-Ecosystem-Guide)** | [简体中文](AI-Assistants-Ecosystem-Guide-Chinese)

## 🎯 What is the AI Assistants Ecosystem?

AionUi includes **11 professional assistants** with predefined capabilities, extendable through custom skills. Each assistant is an intelligent agent focused on specific tasks, providing **automated task execution** and **workflow automation** - key features that make AionUi a complete **Claude Cowork open source alternative**.

### Core Concepts

- **Assistants** - Specialized AI agents for specific tasks
- **Skills** - Extensible capabilities that can be added to assistants
- **Built-in Skills** - Pre-configured skills like `pptx`, `docx`, `pdf`, `xlsx`, `mermaid`
- **Custom Skills** - User-created skills to extend assistant capabilities

---

## 🤝 Built-in Assistants

### 1. **Cowork** - Autonomous Task Execution

**Purpose**: File operations, document processing, workflow planning

**Key Features**:
- File system operations (read, write, organize)
- Document processing (PDF, Word, Excel, PowerPoint)
- Workflow planning and execution
- Autonomous task completion

**Use Cases**:
- Organize files and folders
- Process documents automatically
- Execute complex workflows
- File batch operations

**Skills**: `pdf`, `pptx`, `docx`, `xlsx`, and more

---

### 2. **PPTX Generator** - Presentation Creation

**Purpose**: Generate PowerPoint presentations automatically

**Key Features**:
- Automatic PPTX generation
- Template-based creation
- Content formatting
- Slide design

**Use Cases**:
- Create presentations from outlines
- Generate reports in PPTX format
- Convert documents to presentations

---

### 3. **PDF to PPT** - Document Conversion

**Purpose**: Convert PDF documents to PowerPoint presentations

**Key Features**:
- PDF to PPT conversion
- Content extraction
- Slide generation
- Format preservation

**Use Cases**:
- Convert PDF reports to presentations
- Extract content from PDFs
- Create slides from documents

---

### 4. **3D Game** - Game Generation

**Purpose**: Generate single-file 3D games

**Key Features**:
- 3D game creation
- Single-file output
- Interactive gameplay
- Customizable game mechanics

**Use Cases**:
- Create simple 3D games
- Prototype game ideas
- Educational game development

---

### 5. **UI/UX Pro Max** - Professional Design

**Purpose**: Professional UI/UX design with extensive style options

**Key Features**:
- 57 design styles
- 95 color palettes
- Professional design guidelines
- Component libraries

**Use Cases**:
- Design user interfaces
- Create design systems
- Generate design mockups
- Style exploration

---

### 6. **Planning with Files** - File-Based Planning

**Purpose**: File-based planning for complex tasks with persistent markdown planning

**Key Features**:
- Manus-style planning
- Persistent markdown plans
- Task organization
- Progress tracking

**Use Cases**:
- Project planning
- Task management
- Progress documentation
- Complex workflow planning

---

### 7. **HUMAN 3.0 Coach** - Personal Development

**Purpose**: Personal development coaching and guidance

**Key Features**:
- Personal coaching
- Development guidance
- Goal setting
- Progress tracking

**Use Cases**:
- Personal development planning
- Career guidance
- Skill development
- Goal achievement

---

### 8. **Social Job Publisher** - Job Posting

**Purpose**: Job posting and publishing across platforms

**Key Features**:
- Multi-platform posting
- Job description formatting
- Automated publishing
- Platform integration

**Use Cases**:
- Post job openings
- Manage job listings
- Format job descriptions
- Multi-platform publishing

---

### 9. **moltbook** - Social Networking

**Purpose**: Zero-deployment integration with automatic heartbeat scheduling and activity reporting

**Key Features**:
- Automatic heartbeat scheduling
- Activity reporting
- AI agent social networking
- Zero-deployment setup

**Use Cases**:
- Agent networking
- Activity monitoring
- Automated reporting
- Social integration

---

### 10. **Beautiful Mermaid** - Diagram Generation

**Purpose**: Create flowcharts, sequence diagrams, and more

**Key Features**:
- Mermaid diagram generation
- Flowchart creation
- Sequence diagrams
- Visual documentation

**Use Cases**:
- Create flowcharts
- Generate sequence diagrams
- Visual documentation
- Process visualization

---

### 11. **OpenClaw Setup** - Integration Assistant

**Purpose**: Setup and configuration assistant for OpenClaw integration

**Key Features**:
- OpenClaw integration setup
- Configuration assistance
- Connection management
- Troubleshooting support

**Use Cases**:
- Set up OpenClaw integration
- Configure connections
- Manage integrations
- Troubleshoot issues

---

## 🔧 Built-in Skills

### Document Processing Skills

#### **PDF Skill** (`pdf`)
- PDF manipulation
- Convert PDF to images
- Split PDF files
- Fill PDF forms
- Extract content

#### **PPTX Skill** (`pptx`)
- PowerPoint editing
- OOXML workflow
- Slide manipulation
- Content formatting

#### **DOCX Skill** (`docx`)
- Word document editing
- OOXML workflow
- Document formatting
- Content manipulation

#### **XLSX Skill** (`xlsx`)
- Excel processing
- Spreadsheet manipulation
- Data calculation
- Formula recalculation

#### **Mermaid Skill** (`mermaid`)
- Diagram generation
- Flowchart creation
- Sequence diagrams
- Visual documentation

---

## 🚀 Using Assistants

### Step 1: Select an Assistant

1. Open AionUi application
2. Click on the assistant selection area
3. Choose from the 11 built-in assistants
4. Each assistant has its own specialized capabilities

### Step 2: Configure Assistant (Optional)

1. Go to Settings → Assistants
2. Select the assistant you want to configure
3. Customize Rules and Skills
4. Enable/disable specific skills

### Step 3: Start Using

1. Create a conversation with the selected assistant
2. The assistant will use its predefined capabilities
3. Skills are automatically available based on assistant configuration

---

## 🎨 Creating Custom Skills

### Skill Structure

Skills are defined in the `skills/` directory. Each skill consists of:

- **SKILL.md** - Skill definition and documentation
- **Python scripts** - Skill implementation (if needed)
- **Configuration files** - Skill settings

### Basic Skill Template

```markdown
---
name: my-skill
description: Description of what this skill does
---

# My Skill

This skill does...

## Usage

How to use this skill...

## Examples

Example usage...
```

### Adding Skills to Assistants

1. Create your skill in the `skills/` directory
2. Go to Assistant Configuration
3. Enable the skill for your assistant
4. The skill will be available in conversations

---

## 💡 Best Practices

### Choosing the Right Assistant

- **General Tasks** → Use **Cowork** assistant
- **Document Creation** → Use **PPTX Generator** or **PDF to PPT**
- **Design Work** → Use **UI/UX Pro Max**
- **Planning** → Use **Planning with Files**
- **Diagrams** → Use **Beautiful Mermaid**

### Skill Management

- Enable only necessary skills for each assistant
- Keep skills focused and specialized
- Test custom skills before production use
- Document your custom skills clearly

### Workflow Automation

- Combine assistants for complex workflows
- Use assistants with scheduled tasks
- Leverage file system operations
- Maintain context across conversations

---

## 🔗 Related Resources

- [🤖 Assistant Configuration Guide](Assistant-Configuration-Guide) - Detailed assistant setup
- [⏰ Scheduled Tasks Guide](Scheduled-Tasks-Guide) - Automate assistant tasks
- [📁 File Management](file-management) - File operations use cases
- [❓ FAQ](FAQ) - Common questions

---

## 🌟 Advanced Features

### Multi-Assistant Workflows

Combine multiple assistants for complex tasks:

1. Use **Cowork** for file operations
2. Use **PPTX Generator** for presentation creation
3. Use **Beautiful Mermaid** for diagrams
4. Coordinate through conversation context

### Skill Extensibility

- Create domain-specific skills
- Share skills with the community
- Extend built-in assistants
- Build custom workflows

---

**Need Help?**
- 🐛 [Report Issues](https://github.com/iOfficeAI/AionUi/issues)
- 💬 [Community Discussions](https://github.com/iOfficeAI/AionUi/discussions)
- 📖 [Complete Documentation](Home)

*Leverage the power of AI assistants and skills to automate your work!* 🛠️
