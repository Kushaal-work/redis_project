# Real-time Geospatial Fleet Monitor using Redis & Python

![Project Demo GIF](<[YOUR-PROJECT-DEMO-GIF-HERE.gif]>)

> **Note:** A live demo GIF is the most effective part of a README. Use a free tool like [GIPHY Capture](https://giphy.com/apps/giphycapture) or [LICEcap](https://www.cockos.com/licecap/) to record your screen showing the map, clicking on it, and the car icons appearing. Then, replace the placeholder link above.

## 📖 Overview

This project is a high-performance, real-time geospatial tracking system designed to simulate and visualize a fleet of moving vehicles. It effectively demonstrates the power of **Redis** as a specialized, in-memory database for solving complex, low-latency problems that are inefficient for traditional relational databases.

The application consists of a Python Flask backend that simulates vehicle movement and a frontend with an interactive Leaflet.js map. Users can click on the map to perform an instantaneous proximity search, finding all vehicles within a given radius.

## ✨ Key Features

-   **Real-time Vehicle Simulation:** A backend service simulates a fleet of vehicles moving realistically within a defined geographical area (Mysuru, India).
-   **Interactive Map Interface:** A clean, browser-based frontend built with Leaflet.js allows for intuitive user interaction.
-   **High-Performance Proximity Search:** Leverages **Redis's Geospatial (GEO) data structures** to execute proximity queries with millisecond latency.
-   **Dynamic Visualization:** Vehicle locations are represented by custom icons, and search results are dynamically updated on the map based on user clicks.
-   **Containerized Deployment:** The entire application (backend + database) is containerized using **Docker and Docker Compose**, allowing for one-command setup and consistent deployment.

## 🛠️ Technology Stack

| Component      | Technology                                                                                                                              | Why?                                                                                                                                                                   |
| -------------- | --------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Backend**    | <img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white" alt="Flask"> | **Python** was chosen for its rapid development speed and extensive libraries. **Flask** provides a lightweight and flexible framework for building the REST API.          |
| **Database**   | <img src="https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white" alt="Redis">                                             | The core of the project. **Redis**'s in-memory nature and specialized GEO data structures (using Geohashing) enable the instantaneous geospatial queries that are central to this application's performance. |
| **Frontend**   | <img src="https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white" alt="HTML5"> <img src="https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black" alt="JavaScript"> [**Leaflet.js**](https://leafletjs.com/) | Standard web technologies for the user interface. **Leaflet.js** is a powerful, lightweight open-source library for creating interactive maps.                          |
| **Deployment** | <img src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white" alt="Docker">                                          | **Docker** and **Docker Compose** are used to containerize the application, ensuring a consistent, isolated, and easily reproducible development and deployment environment. |

## 🏗️ System Architecture

The application follows a simple client-server architecture, with Redis acting as the high-speed data store for location data.

![System Architecture Diagram](<[YOUR-ARCHITECTURE-DIAGRAM-IMAGE-HERE.png]>)

> **Tip:** Create the architecture diagram we discussed using a tool like [draw.io](https://app.diagrams.net/) and link it here.

## 🚀 Getting Started

Follow these instructions to get the project up and running on your local machine.

### Prerequisites

-   [Git](https://git-scm.com/)
-   [Docker](https://www.docker.com/products/docker-desktop/) and Docker Compose

### Installation & Run

1.  **Clone the repository:**
    ```bash
    git clone [YOUR_GITHUB_REPOSITORY_URL]
    cd redis_project
    ```

2.  **Build and run the containers:**
    This single command will build the Python image, pull the Redis image, and start both services.
    ```bash
    docker-compose up --build
    ```
    The backend API will be available at `http://127.0.0.1:5001`.

3.  **View the application:**
    *   Navigate to the `frontend/` directory.
    *   Open the `index.html` file in your favorite web browser.

    You should now see the interactive map. Click anywhere to start finding drivers!

## ⚙️ API Endpoint

The backend provides one primary API endpoint:

### `GET /find-drivers`

Finds all drivers within a given radius of a specified point.

-   **Query Parameters:**
    -   `lat` (float, required): The latitude of the search center.
    -   `lon` (float, required): The longitude of the search center.
    -   `radius` (float, optional): The search radius in kilometers. Defaults to 5.
-   **Example Request:**
    `http://127.0.0.1:5001/find-drivers?lat=12.29&lon=76.63&radius=3`
-   **Success Response (200 OK):**
    ```json
    [
      {
        "distance_km": 0.45,
        "id": "driver_12",
        "lat": 12.2921,
        "lon": 76.6343
      },
      {
        "distance_km": 1.12,
        "id": "driver_5",
        "lat": 12.2819,
        "lon": 76.6298
      }
    ]
    ```

## 🔮 Future Improvements

-   **Implement WebSockets:** Replace the current HTTP polling with WebSockets (`Flask-SocketIO`) for true, push-based real-time updates from the server to the client.
-   **Add Unit Tests:** Implement a testing suite using `pytest` to ensure the API endpoint is reliable and accurate.
-   **Dynamic Controls:** Add frontend controls to allow the user to change the number of simulated drivers or the search radius dynamically.
