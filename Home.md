# Folder Structure API

Welcome to the **Folder Structure API**, a service designed to help you efficiently manage and organize folder structures for your projects. This API simplifies how you define, visualize, and retrieve folder structures for development projects.

## Features

- **Dynamic Folder Structure Generation**: Create and retrieve customized folder structures for your projects.
- **API-driven**: Interact with the service via RESTful APIs.
- **Fast and Scalable**: Built with performance and scalability in mind.
- **Visualization Support**: Visualize folder structures in an organized manner.

## API Documentation

The API base URL is:
```
https://folder-structure-production.up.railway.app/
```

### Endpoints

#### 1. **Create Folder Structure**

**POST** `/create`

**Request Body:**
```json
{
  "projectName": "MyProject",
  "folders": [
    {
      "name": "src",
      "subfolders": [
        { "name": "components" },
        { "name": "services" }
      ]
    },
    { "name": "public" },
    { "name": "tests" }
  ]
}
```

**Response:**
```json
{
  "message": "Folder structure created successfully",
  "data": {
    "projectId": "12345",
    "structure": {
      "src": {
        "components": {},
        "services": {}
      },
      "public": {},
      "tests": {}
    }
  }
}
```

#### 2. **Get Folder Structure**

**GET** `/get/{projectId}`

**Response:**
```json
{
  "projectId": "12345",
  "structure": {
    "src": {
      "components": {},
      "services": {}
    },
    "public": {},
    "tests": {}
  }
}
```

#### 3. **Delete Folder Structure**

**DELETE** `/delete/{projectId}`

**Response:**
```json
{
  "message": "Folder structure deleted successfully"
}
```

## Getting Started

### Prerequisites

- Node.js or any API testing tool (e.g., Postman, cURL) to interact with the API.
- Internet access to reach the hosted service.

### Installation (For local development)

If you want to set up the API locally:

1. Clone the repository:
   ```bash
   git clone https://github.com/your-repo/folder-structure-api.git
   cd folder-structure-api
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the server:
   ```bash
   npm start
   ```

4. Access the API locally at:
   ```
   http://localhost:3000/
   ```

## Deployment

The API is deployed using **Railway** and can be accessed at:
```
https://folder-structure-production.up.railway.app/
```

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository.
2. Create a new branch:
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. Commit your changes:
   ```bash
   git commit -m "Add some feature"
   ```
4. Push to the branch:
   ```bash
   git push origin feature/your-feature-name
   ```
5. Open a pull request.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## Contact

For questions or support, contact:

- Email: support@folderstructureapi.com
- GitHub Issues: [GitHub Issues](https://github.com/your-repo/folder-structure-api/issues)

---

Happy coding!
