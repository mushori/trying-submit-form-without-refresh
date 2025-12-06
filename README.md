# ⚡ Asynchronous Form Submission (No-Refresh)

A modern, responsive web form designed to handle user data submission without triggering a page reload. This project demonstrates the implementation of **JavaScript Event Handling** and **DOM Manipulation** to create a seamless User Experience (UX).

## 📸 Preview
*(Ganti link di bawah dengan screenshot form kamu yang background gunung itu)*
![Form Preview](https://via.placeholder.com/800x450?text=Form+UI+Preview)

## 🎯 Key Features
* **Zero Page Reload:** Utilizes `event.preventDefault()` to intercept standard form submission, preserving the application state.
* **Modern UI/UX:**
    * Full-screen nature background with overlay.
    * **Glassmorphism** effect on the form container (translucent blur).
    * Responsive layout using **Bootstrap 5**.
* **Interactive Feedback:** Integrated **SweetAlert2** for elegant success popups instead of standard browser alerts.
* **Data Handling:** Captures input using the `FormData` API, ready for backend integration (API/Fetch).

## 🛠️ Technologies Used
* **HTML5** - Semantic structure.
* **Bootstrap 5.3** - Styling & Responsive Grid.
* **JavaScript (ES6+)** - Logic for event interception and data processing.
* **SweetAlert2** - Custom popup library for better UX.

## 💻 Code Highlight
The core logic that prevents the page refresh:

```javascript
form.addEventListener('submit', function(event) {
    // Stops the browser from reloading the page
    event.preventDefault(); 
    
    // Captures data automatically
    const formData = new FormData(form);
    
    // Logic to send data to server (Simulated)
    console.log(Object.fromEntries(formData));
});
