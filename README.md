# PIXPIN - Social Media Platform with OAuth2 Authentication

A full-stack social media application built with Node.js, Express, MongoDB, and EJS templating. Features include OAuth2 social login, post creation/management, user profiles, and comments system.

## 🚀 Features

- User Authentication (OAuth2)
- Post Creation and Management
- User Profile System
- Comments System
- Image Upload Support
- Responsive Design
- Password Reset Functionality
- Saved Posts Collection

## 📁 Project Structure
```
PIXPIN/
├── bin/
│   └── www                 # Server entry point
├── public/
│   ├── images/
│   │   ├── uploads/        # Post image uploads
│   │   └── uploadsP/       # Profile picture uploads
│   ├── javascripts/
│   │   └── javascriptF.js  # Frontend JavaScript
│   └── stylesheets/        # CSS files for different pages
├── routes/
│   ├── comments.js         # Comment routes
│   ├── index.js           # Main routes
│   ├── multer.js          # Image upload configuration
│   ├── multerP.js         # Profile picture upload config
│   ├── posts.js           # Post management routes
│   └── users.js           # User authentication routes
├── views/                  # EJS template files
│   ├── add.ejs            # Create post page
│   ├── comments.ejs       # Comments page
│   ├── error.ejs          # Error page
│   ├── feed.ejs           # Main feed
│   ├── forgot-password.ejs
│   ├── index.ejs          # Landing page
│   ├── login.ejs          # Login page
│   ├── profile.ejs        # User profile
│   ├── reset-password.ejs
│   ├── savedpost.ejs      # Saved posts view
│   └── showpost.ejs       # Individual post view
├── app.js                 # Express app configuration
├── package.json           # Project dependencies
└── README.md             # This file
```

## 🛠️ Technologies Used

- **Backend**: Node.js, Express
- **Database**: MongoDB
- **View Engine**: EJS
- **Authentication**: Passport.js, OAuth2
- **File Upload**: Multer
- **Styling**: CSS3
- **Frontend**: JavaScript

## 📦 Prerequisites

- Node.js (v14 or higher)
- MongoDB (v4.4 or higher)
- Git

## 🚀 Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/Ankushkr03/PIXPIN-OAuth2-Social-Login.git
   cd PIXPIN
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start MongoDB:
   ```bash
   # Ensure MongoDB is running on your system
   mongod
   ```

4. Start the application:
   ```bash
   npm start
   ```

5. Open your browser and navigate to:
   ```
   http://localhost:3000
   ```

## 💻 Development

To run the application in development mode:

```bash
DEBUG=backend3:server npm start
```

## 🔐 Environment Variables

Create a `.env` file in the root directory with these variables:

```env
PORT=3000
MONGODB_URI=mongodb://127.0.0.1:27017/pixpin
JWT_SECRET=your_jwt_secret
EMAIL_SERVICE=your_email_service
EMAIL_USER=your_email
EMAIL_PASS=your_email_password
```

## 📝 API Endpoints

### Authentication
- `POST /users/register` - Register new user
- `POST /users/login` - User login
- `POST /users/forgot-password` - Password reset request
- `POST /users/reset-password` - Reset password

### Posts
- `GET /posts` - Get all posts
- `POST /posts/create` - Create new post
- `GET /posts/:id` - Get specific post
- `PUT /posts/:id` - Update post
- `DELETE /posts/:id` - Delete post

### Comments
- `POST /comments/:postId` - Add comment
- `GET /comments/:postId` - Get post comments
- `DELETE /comments/:id` - Delete comment

## 📸 Features in Detail

### Post Management
- Create, read, update, and delete posts
- Upload images with posts
- Save posts for later
- Like/unlike posts

### User Profile
- Custom profile pictures
- View user's posts
- Edit profile information
- Password reset functionality

### Social Features
- Follow/unfollow users
- Comment on posts
- View user profiles

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/YourFeature`)
3. Commit your changes (`git commit -m 'Add YourFeature'`)
4. Push to the branch (`git push origin feature/YourFeature`)
5. Open a Pull Request

## 📜 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👤 Author

**Ankush Kumar**
- GitHub: [@Ankushkr03](https://github.com/Ankushkr03)
- GitHub: [@Aayush-Jena](https://github.com/Aayush-Jena)
