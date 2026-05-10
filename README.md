📚 Angular Blog Application

A modern blog platform built with Angular, demonstrating real-world frontend architecture with authentication, role-based access, and full CRUD functionality.

🚀 Features
🔐 User Authentication (Register / Login / Logout)
📝 Create, Read, Update, Delete (CRUD) Articles
👤 Users can only edit/delete their own articles
🛡️ Route Protection using Angular Guards
📦 Module-Based Architecture
🔗 API Integration using JSON Server (or any REST API)
⚡ Reactive Forms with validation
🎯 Form validation (required fields, min length, etc.)
⏳ Loading / Empty / Error UI states
💾 Persistent session using localStorage
📄 Pages / Routes
/login → User login page
/register → New user registration
/articles → View all blog articles
/editor → Create & edit articles (protected route)

🏗️ Tech Stack
Angular
TypeScript
RxJS
JSON Server (Mock API)
HTML5 / CSS3
📁 Project Architecture
📦 Module-Based Structure
⚙️ Services for API & business logic
🛡️ Guards for route protection
🧠 Reactive Forms for all inputs
🔄 State handling for loading / errors / empty data

⚙️ Setup & Installation
# Clone repository
git clone https://github.com/USERNAME/REPO_NAME.git

# Navigate to project
cd angular-blog-app

# Install dependencies
npm install

# Run development server
ng serve

Then open:

http://localhost:4200
🧪 Backend (JSON Server)

If you're using JSON Server:

npm install -g json-server

json-server --watch db.json --port 3000

📌 Notes
Users are stored in localStorage after login
Only article owners can modify/delete their content
Non-authenticated users can only read articles
Proper error handling is implemented for API failures
 
🎯 Learning Goals

This project was built to practice:

Angular architecture in real projects
Authentication flow handling
Route protection strategies
Reactive Forms best practices
API integration patterns
UI state management
