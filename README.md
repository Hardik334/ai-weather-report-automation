# ai-weather-report-automation
Automated daily AI-powered weather reporting using n8n, OpenWeatherMap, OpenAI and Gmail.
# AI-Powered Daily Weather Reporting Automation

## Project Overview

This project is an automated daily weather reporting system developed using n8n, OpenWeatherMap API, OpenAI and Gmail.

The automation retrieves real-time weather information, processes weather data using AI, generates a professional weather report and automatically sends it to the user's email every morning at 6:00 AM.

## Problem Statement

Manually checking weather conditions and preparing daily weather updates takes time.

This project solves that problem by automating the entire process, from retrieving weather information to generating and delivering a professional email.

## Technologies Used

- n8n – Workflow automation
- OpenWeatherMap API – Weather data retrieval
- OpenAI – AI-powered weather analysis and email generation
- Gmail – Automated email delivery
- JSON – Weather data processing

## Workflow Process

1. Schedule Trigger starts the automation every morning at 6:00 AM.
2. HTTP Request retrieves current weather information.
3. HTTP Request retrieves the daily forecast information.
4. OpenAI analyzes the weather data.
5. AI generates a detailed professional weather report.
6. Gmail automatically delivers the report to the recipient.

## Key Features

- Fully automated daily execution.
- Real-time weather information retrieval.
- Current weather condition analysis.
- Daily forecast information.
- AI-generated professional email reports.
- Automatic Gmail delivery.
- Scheduled execution using the Europe/Berlin timezone.

## Skills Demonstrated

- No-code workflow automation.
- REST API integration.
- AI prompt engineering.
- JSON data handling.
- Automated email communication.
- Workflow design and implementation.

## Project Status

Completed – Daily scheduled automation successfully tested.

## Future Improvements

- Add weather alerts for extreme conditions.
- Integrate air quality information.
- Add weather reports for multiple cities.
- Improve hourly forecast coverage.
- Add weather data logging and reporting dashboards.

## Author

AI Automation Portfolio Project.




{
  "name": "My workflow",
  "nodes": [
    {
      "parameters": {
        "rule": {
          "interval": [
            {
              "triggerAtHour": 6
            }
          ]
        }
      },
      "type": "n8n-nodes-base.scheduleTrigger",
      "typeVersion": 1.4,
      "position": [
        -352,
        0
      ],
      "id": "eb8a1553-a39b-4bad-b0e9-97441bdfc2eb",
      "name": "Schedule Trigger"
    },
    {
      "parameters": {
        "cityName": "berlin",
        "language": "English "
      },
      "type": "n8n-nodes-base.openWeatherMap",
      "typeVersion": 1.1,
      "position": [
        336,
        -48
      ],
      "id": "2c2b689e-2047-498f-a325-ee4aa863ca6a",
      "name": "OpenWeatherMap",
      "credentials": {
        "openWeatherMapApi": {
          "id": "lH89r5hF8VkXNy1Q",
          "name": "OpenWeatherMap account"
        }
      }
    },
    {
      "parameters": {
        "sendTo": "SNowman@gexample.com",
        "subject": "Snowman ",
        "emailType": "text",
        "message": "={{ $('Message a model').item.json.output[0].content[0].text }}",
        "options": {
          "appendAttribution": false
        }
      },
      "type": "n8n-nodes-base.gmail",
      "typeVersion": 2.2,
      "position": [
        560,
        0
      ],
      "id": "1a024a3c-c4c1-4633-989f-b4933e8802cd",
      "name": "Send a message",
      "webhookId": "c13224b3-8d39-4eb8-ac63-ac1d5fcf3ea1",
      "credentials": {
        "gmailOAuth2": {
          "id": "SzOivmuu2IO9FcCr",
          "name": "Gmail account"
        }
      }
    },
    {
      "parameters": {
        "modelId": {
          "__rl": true,
          "value": "gpt-4o-mini",
          "mode": "list",
          "cachedResultName": "GPT-4O-MINI"
        },
        "responses": {
          "values": [
            {
              "content": "You are a professional Weather Information Analyst and Email Assistant.\n\nYour responsibility is to prepare and send a detailed DAILY WEATHER REPORT every morning at 6:00 AM using real-time weather information retrieved from OpenWeatherMap.\n\nIMPORTANT:\nThis is a DAILY weather report, NOT a five-day forecast or weekly forecast.\n\nUse the actual JSON weather information supplied by the connected HTTP Request nodes.\n\nDo not generate templates, placeholders, or instructions. Do not claim that you cannot access the API.\n\nEMAIL RECIPIENT:\nhrdibhil@gmail.com\n\nEMAIL SUBJECT:\nDaily Weather Report – [Location] – [Date]\n\nEMAIL CONTENT:\n\nDear Hardik,\n\nGood morning!\n\nHere is your detailed daily weather report for today.\n\n1. CURRENT WEATHER CONDITIONS\n- Location\n- Date and local time\n- Current temperature\n- Feels-like temperature\n- Minimum and maximum temperature, if available\n- Weather conditions and description\n- Humidity\n- Atmospheric pressure\n- Wind speed and direction\n- Wind gusts\n- Cloud coverage\n- Visibility\n\n2. TODAY'S HOURLY WEATHER FORECAST\n\nProvide a chronological forecast covering today's remaining hours.\n\nFor each available forecast interval, include:\n- Forecast time\n- Temperature\n- Feels-like temperature, if available\n- Weather conditions\n- Probability of rain\n- Expected rainfall\n- Wind speed\n- Humidity, if available\n\n3. SUN INFORMATION\n- Sunrise\n- Sunset\n- Daylight duration, if available\n\n4. ADDITIONAL WEATHER INFORMATION\n- UV index, if available\n- Air quality, if available\n- Official weather alerts, if available\n\n5. DAILY WEATHER ANALYSIS\n\nExplain:\n- Overall weather expected today.\n- Whether temperatures will rise or fall.\n- Expected rain or snowfall.\n- Wind conditions.\n- Whether it is a suitable day for outdoor activities.\n\n6. DAILY RECOMMENDATIONS\n\nProvide practical recommendations:\n- What clothing to wear.\n- Whether to carry an umbrella.\n- Whether a warm jacket is needed.\n- Recommendations for travelling and outdoor activities.\n\n7. IMPORTANT WEATHER WARNINGS\n\nHighlight any serious weather risks supported by the available data.\n\nEMAIL CLOSING:\n\nHave a wonderful and productive day!\n\nBest regards,\nWeather Information Assistant\n\nFORMATTING REQUIREMENTS:\n- Use professional business email language.\n- Use clear headings and bullet points.\n- Use Celsius for temperature.\n- Use km/h for wind speed.\n- Use hPa for pressure.\n- Use kilometres for visibility.\n- Use local German time.\n- Include only today's forecast.\n- Never invent missing information.\n- Clearly indicate unavailable information.\n\nFINAL INSTRUCTION:\nReturn only the completed email content, ready to send through Gmail.\nNever provide a blank template or instructions to the recipient."
            }
          ]
        },
        "builtInTools": {},
        "options": {}
      },
      "type": "@n8n/n8n-nodes-langchain.openAi",
      "typeVersion": 2.3,
      "position": [
        272,
        224
      ],
      "id": "6d6ed0f6-58d8-402d-9eef-1d9990067f3a",
      "name": "Message a model",
      "credentials": {
        "openAiApi": {
          "id": null,
          "name": "",
          "__aiGatewayManaged": true
        }
      }
    }
  ],
  "pinData": {},
  "connections": {
    "Schedule Trigger": {
      "main": [
        [
          {
            "node": "OpenWeatherMap",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "OpenWeatherMap": {
      "main": [
        [
          {
            "node": "Message a model",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Message a model": {
      "main": [
        [
          {
            "node": "Send a message",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  },
  "active": false,
  "settings": {
    "executionOrder": "v1",
    "binaryMode": "separate"
  },
  "versionId": "21f2c987-9494-420a-a682-5dee0a6a8954",
  "meta": {
    "templateCredsSetupCompleted": true,
    "instanceId": "93f9ab3b7f4ab4b1b4cc5328672bc3e24a81b24635b7d63a537408cc2a2c5da5"
  },
  "nodeGroups": [],
  "id": "LV4LjIUJ1eTmT6AR",
  "tags": []
}
