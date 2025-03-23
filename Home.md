# Task Manager

## Overview
Task Manager is a comprehensive yet simple-to-use web application built with HTML, CSS, and JavaScript. It helps users organize and track tasks with features including categorization, due dates, and status management. All task data is stored locally in the browser using localStorage.

## Features
- Create tasks with descriptions, categories, and due dates
- Mark tasks as complete/incomplete 
- Delete tasks when no longer needed
- Filter tasks by category
- Filter to show completed tasks only
- Persistent storage using localStorage (tasks remain after closing browser)

## Technical Implementation

### Project Structure
```flow
task-manager/
│
├── index.html          # Main HTML document
├── styles.css          # CSS styling
└── script.js           # JavaScript functionality
```

### HTML Structure
The application uses a clean HTML structure with the following key elements:

- Task input form with text field, date picker, and category dropdown
- Add button to create new tasks
- Filter controls to sort and filter the task list
- Container for displaying the list of tasks

Key HTML elements include:
- `taskInput`: Text field for entering task descriptions
- `taskDueDate`: Date input for setting due dates
- `taskCategory`: Dropdown for selecting task categories
- `addTask`: Button for adding new tasks
- `filterCategory`: Dropdown for filtering tasks by category
- `filterCompleted`: Checkbox for showing only completed tasks
- `tasks`: Container where tasks are displayed

### CSS Styling
The application features a clean, modern design with:

- Responsive layout (max-width container)
- Card-like appearance with subtle shadows
- Clear visual hierarchy
- Distinct styling for buttons and interactive elements
- Visual feedback for completed tasks (strikethrough text)
- Hover states for better user interaction

### JavaScript Functionality
The JavaScript implementation powers all the application logic:

#### Initialization
- Sets up event listeners
- Retrieves existing tasks from localStorage
- Renders tasks on page load

#### Task Management
- `addNewTask()`: Creates and stores new task objects
- `renderTasks()`: Displays tasks with appropriate filtering
- `toggleComplete()`: Changes a task's completion status
- `deleteTask()`: Removes tasks from storage
- `saveTasks()`: Persists tasks to localStorage

#### Data Structure
Each task is represented as an object with the following properties:
```javascript
{
  id: 1678945238000,  // Unique identifier (timestamp)
  text: "Buy groceries",  // Task description
  dueDate: "2025-03-25",  // Due date (if any)
  category: "Shopping",  // Task category
  completed: false  // Completion status
}
```
## User Guide
## Adding a Task

1. Enter a description in the task input field
2. Select a due date (optional)
3. Choose a category from the dropdown
4. Click "Add" or press Enter

## Managing Tasks

* Completing a Task: Click the "Complete" button next to a task to mark it as done (the task text will be crossed out)
* Undoing Completion: Click the "Undo" button on a completed task to revert its status
* Deleting a Task: Click the "Delete" button to permanently remove a task

## Filtering Tasks

* Use the "Filter by Category" dropdown to view tasks in a specific category
* Check the "Show Completed" box to view only completed tasks

## Installation & Setup
## Download or Clone the Repository

```git
git clone https://github.com/yourusername/task-manager.git
```

## Open the Application

1. Navigate to the project folder
2. Open index.html in any modern web browser

## Start Using the Application

* Begin adding tasks
* No additional setup or installation required

## Browser Compatibility

* Chrome (recommended)
* Firefox
* Safari
* Edge
* Opera

## Customization Options

## Adding New Categories
To add new categories, modify the <select> elements in the HTML:

```html <select>
<select id="taskCategory">
    <option value="all">All</option>
    <option value="Work">Work</option>
    <option value="Personal">Personal</option>
    <option value="Shopping">Shopping</option>
    <option value="Other">Other</option>
    <!-- Add new categories here -->
    <option value="Health">Health</option>
</select>
```
Remember to update both dropdowns (taskCategory and filterCategory).
## Changing Colors
Edit the CSS file to customize colors:

* Main color: Change #4CAF50 in .addTask
* Complete button: Change #2196F3 in .complete-btn
* Delete button: Change #f44336 in .delete-btn

## Troubleshooting
## Tasks Not Saving

* Make sure localStorage is enabled in your browser
* Check if you're in private/incognito mode (localStorage might be restricted)
* Clear browser cache and reload

## Filters Not Working

* Verify element IDs match those in the JavaScript code
* Check browser console for any JavaScript errors

## Future Enhancements

* Task editing functionality
* Priority levels for tasks
* Enhanced sorting options
* Data export/import features
* Task notifications
* Subtasks and checklists
* Drag and drop reordering

## Code Documentation
## Key JavaScript Functions
### addNewTask()
Creates a new task object and adds it to storage.

```javascript
function addNewTask() {
    const taskText = taskInput.value.trim();
    const dueDate = taskDueDate.value;
    const category = taskCategory.value;

    if (taskText !== '') {
        const task = {
            id: Date.now(),
            text: taskText,
            dueDate: dueDate,
            category: category,
            completed: false
        };

        tasks.push(task);
        saveTasks();
        renderTasks();

        taskInput.value = '';
        taskDueDate.value = '';
        taskInput.focus();
    }
}
```
## renderTasks()
Displays tasks based on current filters.
## toggleComplete(id)
Changes a task's completion status.
## deleteTask(id)
Removes a task from storage.
## saveTasks()
Persists tasks to localStorage.

