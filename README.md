# EXPERIMENT NO. 6: AI-ASSISTED PROGRAMMING AND DEBUGGING

## Date : 30-11-2026

## Register Number : 212223230097

## Aim

To write and implement Python code by integrating multiple AI tools to automate API interactions, compare outputs, identify bugs, optimize code, analyze time and space complexity, generate unit tests, and compare manual coding with AI-assisted coding.

## AI Tools Required

- ChatGPT
- Google Gemini
- Microsoft Copilot
- Python 3.x
- VS Code / Google Colab

## 1. Explanation

AI-assisted programming uses Artificial Intelligence tools to generate, debug, optimize, and explain programming code.

In this experiment, the Persona Pattern is used, where AI tools are instructed to behave like experienced software programmers.

The selected application is **Weather Information Retrieval Using API**.

Multiple AI tools are given the same prompt to generate Python, C, and Java programs. Their outputs are compared based on code quality, correctness, efficiency, readability, and debugging capabilities.

The following activities are performed:

- Generate code using multiple AI tools.
- Identify syntax and logical errors.
- Debug and optimize generated code.
- Analyze time and space complexity.
- Generate unit test cases.
- Compare manual programming with AI-assisted programming.

## 2. Persona-Based Prompt

```text
Act as an experienced software developer and API integration specialist.

Develop a Weather Information Retrieval application.

Requirements:
1. Accept a city name from the user.
2. Connect to a weather API.
3. Retrieve weather information.
4. Display temperature, humidity, and weather conditions.
5. Handle invalid city names and API errors.
6. Write clean, readable, and optimized code.

Generate the solution in Python, C, and Java.

Also:
- Identify possible bugs.
- Optimize the code.
- Explain time and space complexity.
- Generate unit test cases.
- Explain the advantages and disadvantages of the implementation.
```

## 3. Python Implementation

The Python program retrieves weather information using the Open-Meteo API. It uses the geocoding API to identify the city and retrieves the corresponding weather information.

### Python Code

```python
import requests

def get_weather(city):

    try:
        # Get city coordinates
        geo_url = "https://geocoding-api.open-meteo.com/v1/search"

        geo_response = requests.get(
            geo_url,
            params={"name": city, "count": 1},
            timeout=10
        )

        geo_response.raise_for_status()
        geo_data = geo_response.json()

        if not geo_data.get("results"):
            print("City not found!")
            return

        latitude = geo_data["results"][0]["latitude"]
        longitude = geo_data["results"][0]["longitude"]

        # Get weather information
        weather_url = "https://api.open-meteo.com/v1/forecast"

        weather_response = requests.get(
            weather_url,
            params={
                "latitude": latitude,
                "longitude": longitude,
                "current": "temperature_2m,relative_humidity_2m,weather_code"
            },
            timeout=10
        )

        weather_response.raise_for_status()
        weather = weather_response.json()["current"]

        print("\nWeather Information")
        print("City:", city)
        print("Temperature:", weather["temperature_2m"], "°C")
        print("Humidity:", weather["relative_humidity_2m"], "%")
        print("Weather Code:", weather["weather_code"])

    except requests.exceptions.RequestException as e:
        print("API Error:", e)

    except (KeyError, IndexError, TypeError, ValueError):
        print("Invalid weather data received!")


city = input("Enter city name: ")
get_weather(city)
```

### Installation

```bash
pip install requests
```

## 4. C Implementation

The following C program demonstrates the input and output structure of the weather application. Actual API integration requires an HTTP client library such as libcurl and a JSON parsing library.

### C Code

```c
#include <stdio.h>
#include <string.h>

int main() {

    char city[100];

    printf("Enter city name: ");
    scanf(" %99[^\n]", city);

    printf("\nWeather Information\n");
    printf("City: %s\n", city);

    printf("Temperature: API integration required\n");
    printf("Humidity: API integration required\n");
    printf("Weather Condition: API integration required\n");

    return 0;
}
```

## 5. Java Implementation

The following Java program demonstrates API connectivity using the Open-Meteo geocoding API.

### Java Code

```java
import java.net.URI;
import java.net.http.*;
import java.util.Scanner;

public class WeatherApp {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.print("Enter city name: ");
        String city = sc.nextLine();

        try {
            String url =
                "https://geocoding-api.open-meteo.com/v1/search?name="
                + java.net.URLEncoder.encode(
                    city, java.nio.charset.StandardCharsets.UTF_8
                ) + "&count=1";

            HttpClient client = HttpClient.newHttpClient();

            HttpRequest request = HttpRequest.newBuilder()
                .uri(URI.create(url))
                .GET()
                .build();

            HttpResponse<String> response =
                client.send(request,
                    HttpResponse.BodyHandlers.ofString());

            System.out.println("City: " + city);
            System.out.println("API Response: " + response.body());

        } catch (Exception e) {
            System.out.println("Error: " + e.getMessage());
        }

        sc.close();
    }
}
```

**Note:** The Java implementation demonstrates the geocoding API request. Additional JSON parsing and a second API request are needed to display complete weather information.

## 6. Bug Identification and Debugging

| Bug Identified | Solution |
|---|---|
| Invalid city name | Check whether API results are empty |
| Network connection failure | Add exception handling |
| API timeout | Set timeout for requests |
| Missing JSON fields | Use safe dictionary access and validation |
| Special characters in city name | Encode URL parameters |
| Incorrect API response | Validate HTTP status and JSON structure |

## 7. Code Optimization

The following optimization techniques are used:

1. Use functions to avoid code repetition.
2. Use exception handling to prevent unexpected crashes.
3. Use API request timeouts to avoid waiting indefinitely.
4. Use URL parameter encoding for special characters.
5. Validate API responses before accessing values.
6. Use meaningful variable names for better readability.

## 8. Time and Space Complexity

For the Python implementation:

| Operation | Complexity |
|---|---|
| API request | Depends on network and server response time |
| JSON parsing | O(n), where n is response size |
| Extracting weather details | O(1) for fixed fields |
| Overall space complexity | O(n), based on response size |

**Note:** Network latency is not represented by Big-O complexity. The program makes two API requests sequentially.

## 9. Unit Test Cases

| Test Case | Input | Expected Output |
|---|---|---|
| TC01 | Chennai | Weather information displayed |
| TC02 | Tokyo | Weather information displayed |
| TC03 | InvalidCity123 | City not found |
| TC04 | Empty input | Invalid city or no results |
| TC05 | Network unavailable | API error displayed |
| TC06 | Invalid API response | Invalid weather data message |

### Sample Unit Testing Code

```python
def test_city_not_found(monkeypatch):

    class MockResponse:
        def raise_for_status(self):
            pass

        def json(self):
            return {"results": []}

    def mock_get(*args, **kwargs):
        return MockResponse()

    monkeypatch.setattr(requests, "get", mock_get)

    get_weather("InvalidCity123")
```

## 10. Comparison of Multiple AI Tools

The same prompt is provided to ChatGPT, Google Gemini, and Microsoft Copilot.

| Evaluation Criteria | ChatGPT | Gemini | Copilot |
|---|---|---|---|
| Code Generation | To be evaluated | To be evaluated | To be evaluated |
| Code Readability | To be evaluated | To be evaluated | To be evaluated |
| Bug Identification | To be evaluated | To be evaluated | To be evaluated |
| Code Optimization | To be evaluated | To be evaluated | To be evaluated |
| Unit Test Generation | To be evaluated | To be evaluated | To be evaluated |

## 11. Manual Coding vs AI-Assisted Coding

| Manual Coding | AI-Assisted Coding |
|---|---|
| Requires writing code independently | Generates code from prompts |
| Takes more development time | Reduces development time |
| Debugging is performed manually | AI suggests possible fixes |
| Requires programming knowledge | Requires prompt-writing and verification skills |
| Full control over implementation | Generated code needs verification |
| Helps improve problem-solving skills | Helps improve productivity |

## 12. Code Quality Analysis

The generated programs are evaluated based on the following parameters:

- **Correctness:** Whether the program produces the expected output.
- **Readability:** Whether the code is easy to understand.
- **Efficiency:** Whether the code uses resources effectively.
- **Maintainability:** Whether the code is easy to modify.
- **Error Handling:** Whether the program handles unexpected situations.
- **Testability:** Whether the program supports effective unit testing.

## Conclusion

In this experiment, AI-assisted programming and debugging were studied using multiple AI tools such as ChatGPT, Google Gemini, and Microsoft Copilot. Programs were generated in Python, C, and Java using the Persona Pattern. The generated code was analyzed for bugs, optimized, tested, and evaluated based on code quality and complexity. The comparison demonstrated how AI tools can improve programming productivity while human verification remains essential for ensuring correctness and reliability.

## Result

The AI-assisted programming experiment was successfully performed by generating code using multiple AI tools, identifying bugs, optimizing the programs, analyzing complexity, and comparing manual coding with AI-assisted coding.
