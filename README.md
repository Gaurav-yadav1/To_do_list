# To-Do List JavaScript Project

A simple and elegant To-Do List application built with vanilla JavaScript, HTML, and CSS. This project allows users to add, mark as complete, and delete tasks with a beautiful gradient background and intuitive user interface.

## Features

- ✅ **Add Tasks**: Add new tasks to your to-do list
- ✅ **Mark as Complete**: Click on tasks to mark them as completed (with visual feedback)
- ✅ **Delete Tasks**: Remove tasks you no longer need
- ✅ **Persistent Storage**: Tasks are saved in browser's localStorage
- ✅ **Responsive Design**: Clean and modern UI with gradient background
- ✅ **Visual Indicators**: Custom checkboxes with checked/unchecked states

## Screenshots

The application features:
- A beautiful gradient background (purple to blue)
- Clean white container with rounded corners
- Custom checkbox icons for task states
- Hover effects for better user interaction
- Responsive design that works on different screen sizes

## Technologies Used

- **HTML5**: Structure and semantic markup
- **CSS3**: Styling with gradients, flexbox, and custom properties
- **Vanilla JavaScript**: Core functionality and DOM manipulation
- **LocalStorage**: Data persistence across browser sessions

## File Structure

```
To-Do-List_JS/
├── main.html          # Main HTML file
├── index.js           # JavaScript functionality
├── style.css          # CSS styling
├── To-Do-Img/
│   └── images/
│       ├── checked.png    # Checked state icon
│       └── unchecked.png  # Unchecked state icon
└── README.md          # Project documentation
```

## Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge)
- No additional dependencies required

### Installation

1. Clone or download this repository
2. Navigate to the project directory
3. Open `main.html` in your web browser

### Usage

1. **Adding a Task**:
   - Type your task in the input field
   - Click the "Add" button or press Enter
   - The task will appear in your list

2. **Marking Tasks as Complete**:
   - Click on any task to mark it as completed
   - Completed tasks will show a strikethrough and checked icon

3. **Deleting Tasks**:
   - Click the "×" button on the right side of any task
   - The task will be permanently removed

4. **Data Persistence**:
   - All your tasks are automatically saved to your browser's localStorage
   - Tasks will persist even after closing and reopening the browser

## Code Structure

### HTML (`main.html`)
- Clean semantic structure
- Input field for new tasks
- Unordered list container for task items
- External CSS and JavaScript file references

### CSS (`style.css`)
- Modern gradient background
- Flexbox layout for responsive design
- Custom checkbox styling with background images
- Hover effects and smooth transitions
- Mobile-friendly responsive design

### JavaScript (`index.js`)
- `AddTask()`: Function to add new tasks
- Event listeners for task interaction (complete/delete)
- `savedata()`: Saves tasks to localStorage
- `showtask()`: Loads tasks from localStorage on page load
- Input validation to prevent empty tasks

## Key Features Explained

### Local Storage Integration
The app uses browser's localStorage to persist data:
```javascript
function savedata(){
    localStorage.setItem("data", listcontainer.innerHTML)
}
```

### Event Delegation
Efficient event handling for dynamic content:
```javascript
listcontainer.addEventListener("click", function(e){
    if(e.target.tagName=="LI"){
        e.target.classList.toggle("checked");
    }
    else if(e.target.tagName==="SPAN"){
        e.target.parentElement.remove();
    }
})
```

### Visual Feedback
- Custom checkbox icons change based on task state
- Strikethrough text for completed tasks
- Hover effects for better user experience

## Browser Compatibility

- Chrome (recommended)
- Firefox
- Safari
- Edge
- Any modern browser with ES6 support

## Future Enhancements

Potential improvements for this project:
- [ ] Edit existing tasks
- [ ] Task categories or tags
- [ ] Due dates for tasks
- [ ] Task priority levels
- [ ] Dark mode toggle
- [ ] Export/import functionality
- [ ] Keyboard shortcuts
- [ ] Task search/filter

## Contributing

Feel free to fork this project and submit pull requests for any improvements or bug fixes.

## License

This project is open source and available under the [MIT License](LICENSE).

## Author

Created as a JavaScript learning project demonstrating:
- DOM manipulation
- Event handling
- Local storage usage
- CSS styling and layout
- Responsive web design principles

---

**Note**: This is a frontend-only application. All data is stored locally in your browser's localStorage.
