# 🚀 SecureCloud Drive

![Node.js](https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-404D59?style=for-the-badge)
![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)

> A modern, secure cloud storage solution for managing your files with ease 📁

## ✨ Features

- **👤 User Authentication**
  - Secure signup and login
  - JWT token-based security
  - Encrypted passwords with bcrypt

- **📂 File Management**
  - Drag-and-drop file uploads
  - Secure file storage in Firebase
  - Easy file downloads
  - User-specific file access

- **🎨 Modern UI**
  - Responsive design
  - Clean interface with Tailwind CSS
  - Intuitive user experience

## 🛠️ Tech Stack

```
Frontend     : EJS, Tailwind CSS, Flowbite UI
Backend      : Node.js, Express.js, MongoDB, Mongoose
Security     : JWT, Bcrypt
Storage      : Firebase Cloud Storage
```

## 🚀 Quick Start

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/securecloud-drive.git
   cd securecloud-drive
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   Create a `.env` file:
   ```env
   PORT=3000
   MONGODB_URI=your_mongodb_connection_string
   JWT_SECRET=your_jwt_secret_key
   ```

4. **Set up Firebase**
   - Add your Firebase configuration file
   - Update firebase-config.js

5. **Start the server**
   ```bash
   npm start
   ```

## 📁 Project Structure

```
securecloud-drive/
├── config/          # App configuration files
├── middlewares/     # Authentication middleware
├── models/          # Database models
├── public/          # Static files
├── routes/          # API routes
└── views/           # EJS templates
```

## 🔒 Security Features

- JWT token authentication
- Password hashing with bcrypt
- Secure cookie management
- Protected file access
- Firebase security rules

## 🖥️ Screenshots

[Add your application screenshots here]

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

Your Name - [@yourgithub](https://github.com/yourusername)

---
⭐️ Star this repo if you find it helpful!