# Chuka University Go Server Toolkit

A simple HTTP server built with Go featuring health checks and home endpoints.
Moringa AI Capstone Project
Building a Simple High-Performance Web Service with Go (Golang)
📍 1. Title & Objective
Technology Chosen:

Go (Golang)

# Why I Chose It:

I chose Go because it is a fast, modern programming language widely used in backend development, cloud systems, and high-performance applications. I wanted to learn how to build lightweight and efficient web services using Go’s standard library.

# Project Goal:

To build a simple web server with:

A Home route displaying a welcome message
A Health-check API endpoint returning JSON data
# Quick Summary of the Technology

Go is a compiled programming language developed by Google, designed for simplicity, performance, and concurrency. It is commonly used to build backend services, APIs, and cloud infrastructure tools.

# Where it is used:
Web servers and APIs
Cloud systems (Docker, Kubernetes)
Command-line tools
Real-world example:

Kubernetes, a container orchestration platform, is built using Go.
## Features

- **Home Endpoint** (`/`) - Welcome page with greeting
- **Health Check** (`/health`) - JSON health status of the server
- Lightweight and fast HTTP server

## Requirements

- Go 1.26.1 or higher

## Installation

1. Clone or download this repository
2. Navigate to the project directory:
   ```bash
   cd chuka-go-toolkit
   ```

## Running the Server

### Quick Start
```bash
go run main.go
```

The server will start on `http://localhost:8080`

### Build and Run
```bash
go build -o chuka-server.exe
.\chuka-server.exe
```

## API Endpoints

### Home
- **URL:** `http://localhost:8080/`
- **Method:** GET
- **Response:** HTML greeting message

### Health Check
- **URL:** `http://localhost:8080/health`
- **Method:** GET
- **Response:** JSON
```json
{
  "status": "OK",
  "code": 200,
  "message": "Server is running smoothly"
}
```

## Troubleshooting

### Port 8080 Already in Use
If you get a "bind: address already in use" error:

**Find what's using port 8080:**
```powershell
netstat -ano | findstr :8080
```

**Kill the process:**
```powershell
taskkill /PID <PID> /F
```

Then run the server again.

## Project Structure

```
├── main.go       - Main server code with handlers
├── go.mod        - Go module definition
└── README.md     - This file
```
f err != nil {
		log.Fatal("Server failed to start:", err)
	}
}
Expected Output
Home Route:
Habari, Elizabeth! 👋  
Welcome to the Chuka University Go Server Toolkit.
Health Endpoint:
{
  "status": "OK",
  "code": 200,
  "message": "Server is running smoothly"
}
# AI Prompt Journal
Prompt 1:

“Create a simple Go web server with a home route and JSON health check endpoint.”

AI Response Summary:
The AI generated a basic Go server using net/http and showed how to return JSON using encoding/json.

Reflection:
This helped me understand how Go handles HTTP requests and responses quickly.

Prompt 2:

“How do I improve error handling in a Go web server?”

AI Response Summary:
The AI suggested adding error checks for server startup and JSON encoding.

Reflection:
This improved my code quality and made it more professional.

Prompt 3:

“How to restrict HTTP methods in Go handlers?”

AI Response Summary:
The AI showed how to check request methods using r.Method.

Reflection:
This helped me understand how real APIs control request types.

# Common Issues & Fixes
Issue	Cause	Solution
go: command not found	Go not installed	Install Go and restart terminal
Port already in use	Another app using 8080	Change port to 3000 or 9090
JSON not displaying	Missing header	Add Content-Type: application/json
404 error	Wrong route	Ensure correct URL pat

# References
Go Official Docs: https://golang.org/doc/
Go by Example: https://gobyexample.com/http-servers
Postman: https://www.postman.com/

# Conclusion

This project demonstrated how to build a simple, high-performance web server using Go. I learned how to handle HTTP requests, return JSON responses, and structure backend applications using Go’s standard library. The use of AI significantly improved my learning speed and helped me debug and refine my code efficiently.

## Images
## Screenshots

### Home Page
![Home Screenshot](images/Home.png)

### Health Endpoint
![Health Screenshot](images/Health.png)

### Server Running
![Terminal Screenshot](images/Server.png)
Chuka University
