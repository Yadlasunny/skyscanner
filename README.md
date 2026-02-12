# Skyscanner Hoen Scanner Microservice

A Dropwizard-based REST microservice for searching hotels and rental cars by city.

## Project Structure

```
src/main/java/com/skyscanner/
├── Search.java                    - Request model for search queries
├── SearchResult.java              - Response model for search results
├── SearchResource.java            - REST endpoint handler
├── HoenScannerApplication.java    - Main application class
└── HoenScannerConfiguration.java  - Configuration class (provided in starter)

src/main/resources/
├── rental_cars.json               - Rental car data
└── hotels.json                    - Hotel data
```

## Setup Instructions

### Prerequisites
- IntelliJ IDEA
- OpenJDK 19
- Maven
- Git

### Installation Steps

1. **Fork and Clone the Repository**
   ```bash
   git clone [your-forked-repo-url]
   cd [repo-directory]
   ```

2. **Open in IntelliJ**
   - Open IntelliJ IDEA
   - Select "Open" and navigate to the project directory
   - Wait for IntelliJ to index the project

3. **Load Maven Dependencies**
   - A popup should appear in the bottom right corner
   - Click "Load Maven Project"
   - Wait for dependencies to download

4. **Run the Application**
   - Click the green run arrow in the upper right corner
   - Look for "Welcome to Hoen Scanner!" in the logs
   - The service will start on `http://localhost:8080`

## API Documentation

### Search Endpoint

**Endpoint:** `POST /search`

**Request Body:**
```json
{
  "city": "petalborough"
}
```

**Response:**
```json
[
  {
    "city": "petalborough",
    "kind": "hotel",
    "title": "Grand Hotel Petalborough"
  },
  {
    "city": "petalborough",
    "kind": "rental_car",
    "title": "Budget Rentals"
  }
]
```

## Testing with Postman

1. **Download and Install Postman**
   - Visit https://www.postman.com/downloads/
   - Install and open Postman

2. **Create a New Request**
   - Click "Create a Request" in the Get Started sidebar
   - Change method from GET to **POST**
   - Enter URL: `http://localhost:8080/search`

3. **Configure Request Body**
   - Select the **Body** tab
   - Select **raw** radio button
   - Select **JSON** from the dropdown
   - Enter test body:
   ```json
   {"city": "petalborough"}
   ```

4. **Send Request**
   - Click **Send**
   - View results in the response section below

### Test Cases

Try these cities (all lowercase):
- `petalborough` - Should return hotels and rental cars
- `rustburg` - Should return hotels and rental cars
- `shaleport` - Should return hotels and rental cars
- `invalidcity` - Should return empty array `[]`

## Implementation Details

### Search.java
- Simple POJO with `@JsonProperty` annotation
- Contains a single `city` field for filtering

### SearchResult.java
- Contains three fields: `city`, `title`, and `kind`
- Matches the structure of JSON files in resources folder
- Used for both deserialization (reading files) and serialization (API responses)

### SearchResource.java
- Defines the `/search` endpoint
- Accepts JSON POST requests
- Filters the complete search results by city
- Returns matching results as JSON

### HoenScannerApplication.java
- Main application entry point
- Loads `rental_cars.json` and `hotels.json` at startup
- Combines both lists into a single searchResults collection
- Registers the SearchResource with Dropwizard

## Troubleshooting

### Port Already in Use
If port 8080 is already in use, stop any other services or modify the port in the configuration file.

### Maven Build Failures
Ensure you have OpenJDK 19 installed and properly configured in IntelliJ.

### JSON Files Not Found
Verify that `rental_cars.json` and `hotels.json` exist in `src/main/resources/`.

## Submission

1. Commit your changes:
   ```bash
   git add .
   git commit -m "Complete Task 1: Search microservice implementation"
   git push origin main
   ```

2. Submit your repository URL through the task submission form.

## Files Modified/Created

- ✅ `Search.java` - Search request model
- ✅ `SearchResult.java` - Search result model  
- ✅ `SearchResource.java` - REST endpoint resource
- ✅ `HoenScannerApplication.java` - Main application with data loading

---

Built with ❤️ for Skyscanner Software Engineering Job Simulation
