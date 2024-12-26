## **Architecture**

![](https://github.com/saivarma10/apiflowmonitor/blob/main/docs/architecture/arch.png)

# **apiflowmonitor**

`apiflowmonitor` is a project designed to simplify API transaction management by allowing you to define and execute API transactions at specified frequencies. This makes API validation and monitoring easier and more automated.

## **Project Overview**

The project allows users to create, update, delete, and retrieve API monitoring tasks. Each task can define an API transaction (such as sending a POST request) that runs at a specified frequency.


# **API Documentation**

The `apiflowmonitor` project exposes a set of APIs to manage tasks. Below are the details for each API endpoint.

### **Important Note**

- All request and response payloads must be in **JSON** format. Other formats such as XML or YAML are not supported currently but may be introduced in the future.

---

## **1. Create Task** - `/create`

### **Method**: `POST`

This endpoint creates a new task for monitoring an API transaction at a specified frequency.

### **Request Payload**:

```json
{
    "TaskID": "1234",
    "TaskName": "Monitor API",
    "Frequency": 60,
    "Config": [
        {
            "Url": "https://reqres.in/api/users",
            "Method": "POST",
            "Auth": "",
            "Payload": "{\"name\": \"morpheus\", \"job\": \"leader\"}"
        }
    ]
}
```

### **Description**:
- **TaskID**: A unique identifier for the task.
- **TaskName**: The name of the task to be executed.
- **Frequency**: The frequency (in seconds) at which the task should run.
- **Config**: A list of task configurations, each containing:
  - **Url**: The API URL the task interacts with.
  - **Method**: The HTTP method (e.g., POST, GET).
  - **Auth**: Optional authentication token.
  - **Payload**: Optional data to send with the HTTP request.

### **Response**:

- **Success**:
  ```json
  {
      "message": "Task added successfully"
  }
  ```

- **Failure**: If there's an issue with the request, you will receive an error message with an appropriate HTTP status code.

---

## **2. Update Task** - `/update`

### **Method**: `POST`

This endpoint updates an existing task with new details.

### **Request Payload**:

```json
{
    "TaskID": "1234",
    "TaskName": "Updated Task Name",
    "Frequency": 120,
    "Config": [
        {
            "Url": "https://reqres.in/api/users",
            "Method": "PUT",
            "Auth": "Bearer token",
            "Payload": "{\"name\": \"neo\", \"job\": \"leader\"}"
        }
    ]
}
```

### **Description**:
- **TaskID**: The ID of the task to be updated.
- **TaskName**: The new name for the task.
- **Frequency**: The new frequency (in seconds) at which the task should run.
- **Config**: A list of updated task configurations.

### **Response**:

- **Success**:
  ```json
  {
      "message": "Task updated successfully"
  }
  ```

- **Failure**: If the task update fails, an error message with an appropriate HTTP status code is returned.

---

## **3. Delete Task** - `/delete`

### **Method**: `POST`

This endpoint deletes a task by its `TaskID`.

### **Request Payload**:

```json
{
    "TaskID": "1234"
}
```

### **Description**:
- **TaskID**: The ID of the task to be deleted.

### **Response**:

- **Success**:
  ```json
  {
      "message": "Task deleted successfully"
  }
  ```

- **Failure**: If the task could not be found or deleted, you will receive an error message.

---

## **4. Get Task** - `/get`

### **Method**: `POST`

This endpoint retrieves the details of a specific task by providing its `TaskID`.

### **Request Payload**:

```json
{
    "TaskID": "1234"
}
```

### **Description**:
- **TaskID**: The ID of the task to retrieve.

### **Response**:

- **Success**:
  ```json
  {
      "TaskID": "1234",
      "TaskName": "Monitor API",
      "Frequency": 60,
      "Config": [
          {
              "Url": "https://reqres.in/api/users",
              "Method": "POST",
              "Auth": "",
              "Payload": "{\"name\": \"morpheus\", \"job\": \"leader\"}"
          }
      ]
  }
  ```

- **Failure**: If the task with the given `TaskID` is not found, you will receive an error message.

---

## **General Notes:**

- **Content-Type**: All API endpoints expect request bodies in **JSON** format.
- **HTTP Methods**: Use `POST` for all endpoints in this example.
- **Error Handling**: The APIs will return error messages with appropriate HTTP status codes if there is an issue with the request.

---

# **Getting Started**

### **Prerequisites:**
- A system with **linux** and **go** installed .
- A running instance of the `apiflowmonitor` server.

### **Installation**:
1. Clone the repository:
   ```bash
   git clone https://github.com/saivarma10/apiflowmonitor.git
   ```

2. Install dependencies:
   ```bash
   cd apiflowmonitor
   
   ```

3. Start the server:
   ```./apimonitor
   ```

### **Usage**:
Once the server is running, you can interact with the API using tools like `Postman` or `curl`. You can use the endpoints to manage tasks related to API monitoring and validation.

---

# **Contributing**

We welcome contributions to `apiflowmonitor`. If you'd like to contribute, please fork the repository, make your changes, and submit a pull request. Make sure to follow the code style and include tests where applicable.

---

# **License**

This project is licensed under the MIT License - see the [[LICENSE] file for details.

