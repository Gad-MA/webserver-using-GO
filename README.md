# Go Web Server

This project is a lightweight web server built with **Go (Golang)** that demonstrates handling HTTP requests, serving static files, and processing form submissions. It is a foundational example of backend web development using Go's standard `net/http` library.

---

## 📂 Project Structure
```text
gad-ma-webserver-using-go/
├── go.mod               # Go module definition
├── main.go              # Main entry point for the server application
└── static/              # Directory containing static assets
    ├── form.html        # HTML form for POST request demonstration
    └── index.html       # Static landing page
```

---

## ✨ Features

* **Static File Serving:** Serves HTML files directly from the `/static` directory at the root URL (`/`).
* **API Endpoint:** A simple `/hello` endpoint that responds to GET requests.
* **Form Handling:** A `/form` endpoint that processes POST requests, parses form data (Name and Address), and echoes the result back to the user.
* **Error Handling:** Includes basic validation for 404 (Not Found) and unsupported HTTP methods.

---

## 🚀 Getting Started

Follow these instructions to get the project up and running on your local machine.

### Prerequisites

* [Go](https://go.dev/dl/) (Version 1.24.2 or higher recommended)

### Installation

1. **Clone the repository** (or download the source code):
```bash
git clone https://github.com/Gad-MA/webserver-using-GO.git
cd <cloned directory name>
```


2. **Verify dependencies:**
The project uses standard libraries, but ensure your `go.mod` is active.
```bash
go mod tidy
```



### Running the Server

1. Run the application using the Go command:
```bash
go run main.go
```


2. You should see the following output indicating the server is active:
```text
Starting server at port 8080
```



---

## 📖 Usage

Once the server is running, you can access the following routes in your web browser:

### 1. Static Index Page

* **URL:** `http://localhost:8080/`
* **Description:** Displays the static HTML content from `static/index.html`.

### 2. Hello Handler

* **URL:** `http://localhost:8080/hello`
* **Description:** Returns a simple text greeting.
* **Note:** If you try a different path or method (non-GET), it will return an error.

### 3. Form Submission

* **URL:** `http://localhost:8080/form.html`
* **Action:**
1. Navigate to `http://localhost:8080/form.html`.
2. Fill in the "Name" and "Address" fields.
3. Click **Submit**.


**Result:** The server processes the POST request at the `/form` route and displays the submitted data.
