
````markdown
# DevOps Internal Project - Chatbot

## Project Setup

Follow these instructions to get the project up and running on your local machine for development and testing purposes.

### Prerequisites

- [Git](https://git-scm.com/)
- [Node.js and npm](https://nodejs.org/)
- [Docker](https://www.docker.com/) (for containerized deployment)

---

## Local Development Setup

### 1. Clone the Repository

```bash
git clone http://ctcgitserver/DevOps_Internal/DevopsInternal_Project.git
cd DevopsInternal_Project
````

### 2. Switch to the Development Branch

```bash
git checkout mahesh4434/IDP_Internal_Developer_-Platform
```

### 3. Configure Environment Variables

Create a `.env` file in the root of the project directory and add the following:

```env
GOOGLE_GEMINI_API_KEY=your_api_key_here
```

> Replace `your_api_key_here` with your actual Google Gemini API key.

### 4. Install Dependencies

```bash
npm install
```

### 5. Run the Application (Development Mode)

```bash
npm run dev
```

The application should now be running at:

```
http://localhost:3000
```

(or as specified in your project configuration).

---

## Docker Deployment

Follow these steps to build and run the application using Docker:

### 1. Build the Docker Image

Ensure you are in the root directory of the project:

```bash
docker build -t devops-chatbot .
```

### 2. Run the Docker Container

```bash
docker run -d --name chatbot -p 3000:3000 -e GOOGLE_GEMINI_API_KEY=your_api_key_here devops-chatbot
```

> Replace `your_api_key_here` with your actual Google Gemini API key.

This command will:

* Run the container in detached mode (`-d`)
* Name the container `chatbot`
* Map port `3000` of the container to port `3000` on your host

The application will be accessible at:

```
http://localhost:3000
```

---

## License

This project is for internal use. Contact the Mahesh4434 Owner for more information.

```
