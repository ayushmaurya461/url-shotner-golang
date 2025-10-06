# URL Shortener

This is a simple URL shortener service built with Go, Fiber, and Redis. It provides an API to shorten long URLs and a redirection service for the shortened URLs.

## Features

*   **URL Shortening:** Convert long URLs into short, easy-to-share links.
*   **Custom Short URLs:** Users can specify a custom short name for their URL.
*   **URL Expiration:** Set an expiration time for shortened URLs.
*   **Rate Limiting:** The API has a rate limit to prevent abuse.
*   **Redirection:** Redirects shortened URLs to their original destination.
*   **Dockerized:** The application is fully containerized for easy deployment.

## Getting Started

These instructions will get you a copy of the project up and running on your local machine for development and testing purposes.

### Prerequisites

*   [Docker](https://www.docker.com/get-started)
*   [Docker Compose](https://docs.docker.com/compose/install/)

### Running the application

1.  **Clone the repository:**

    ```bash
    git clone https://github.com/ayushmaurya461/url-shortner.git
    cd url-shortner
    ```

2.  **Run with Docker Compose:**

    ```bash
    docker-compose up -d
    ```

The application will be running at `http://localhost:3000`.

## API Endpoints

### Shorten a URL

*   **Endpoint:** `POST /api/v1`
*   **Method:** `POST`
*   **Body:**

    ```json
    {
      "url": "https://www.example.com/a-very-long-url",
      "short": "custom-short",
      "expiry": 24
    }
    ```

    *   `url` (string, required): The original URL to be shortened.
    *   `short` (string, optional): A custom short name for the URL. If not provided, a random 6-character short URL will be generated.
    *   `expiry` (integer, optional): The expiration time for the URL in hours. The default is 24 hours.

*   **Success Response:**

    *   **Code:** `200 OK`
    *   **Content:**

        ```json
        {
          "url": "https://www.example.com/a-very-long-url",
          "short": "http://localhost:3000/custom-short",
          "expiry": 24,
          "rate_limit": 9,
          "rate_limit_reset": 29
        }
        ```

*   **Error Response:**

    *   **Code:** `400 Bad Request` (if the JSON is invalid or the URL is not valid)
    *   **Code:** `403 Forbidden` (if the custom short URL is already in use)
    *   **Code:** `429 Too Many Requests` (if the rate limit is exceeded)

### Resolve a URL

*   **Endpoint:** `GET /:url`
*   **Method:** `GET`

This endpoint redirects the user to the original URL. For example, if you have a shortened URL `http://localhost:3000/custom-short`, making a `GET` request to this URL will redirect you to `https://www.example.com/a-very-long-url`.

## Technologies Used

*   [Go](https://golang.org/)
*   [Fiber](https://gofiber.io/) - A Go web framework.
*   [Redis](https://redis.io/) - An in-memory data store.
*   [Docker](https://www.docker.com/) - A platform for developing, shipping, and running applications in containers.
